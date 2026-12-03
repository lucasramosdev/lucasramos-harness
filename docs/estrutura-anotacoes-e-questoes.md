# Estrutura de dados — Anotações e Questões (Escrib)

Documento de referência para **inserir dados manualmente** (seed, testes, carga do banco de questões).
Fonte: migrations em `projects/backend/database/migrations/` e rotas em `projects/backend/internal/web/routes/`.

- §1 a §4: **anotações** (tabela, ciclo real de criação, como inserir por SQL).
- §5 a §7: **questões** (payload do admin) e **atividades** (histórico/painel).

---

# 1. Tabela `annotations`

Criada em `000003`, alterada por `000005`, `000006`, `000010`, `000015`, `000017`.

| Coluna | Tipo | Nulo | Default | Observação |
|---|---|---|---|---|
| `id` | `BIGSERIAL` | não | auto | PK |
| `user_id` | `BIGINT` | **não** | — | FK → `users(id)`, `ON DELETE CASCADE` |
| `title` | `VARCHAR(255)` | sim | — | preenchido pela sumarização |
| `summary` | `TEXT` | sim | — | resumo (usado na busca e na prática) |
| `complete` | `TEXT` | sim | — | anotação completa em markdown |
| `transcription` | `TEXT` | sim | — | transcrição agregada dos áudios |
| `hash` | `VARCHAR(64)` | **não** | — | **único global**, hex de 64 chars |
| `profile_id` | `BIGINT` | sim | — | FK → `profiles(id)`, `ON DELETE SET NULL` |
| `folder_id` | `BIGINT` | sim | — | FK → `annotation_folders(id)`, `ON DELETE SET NULL` |
| `tags` | `TEXT[]` | não | `'{}'` | normalizadas (minúsculas, sem duplicatas) |
| `total_audios_hash` | `INTEGER` | sim | `0` | quantos áudios a gravação tem |
| `deleted` | `BOOLEAN` | não | `false` | soft delete |
| `created_at` | `TIMESTAMP` | sim | `CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | sim | — | |

Índices: `idx_annotations_hash` (unique), `idx_annotations_user_id`, `idx_annotations_deleted`,
`idx_annotations_folder_id`, `idx_annotations_tags` (GIN), `idx_annotations_profile_id`.

> `folder_path` **não existe na tabela**: é calculado em memória a partir de `folder_id`
> (campo `gorm:"-"` na entidade).

### Tabela `annotations_audios` (áudio de cada trecho da gravação)

| Coluna | Tipo | Nulo | Default | Observação |
|---|---|---|---|---|
| `id` | `BIGSERIAL` | não | auto | PK |
| `annotation_id` | `BIGINT` | não | — | FK → `annotations(id)`, `ON DELETE CASCADE` |
| `hash` | `VARCHAR(64)` | não | — | **único global**, hash do arquivo de áudio |
| `position` | `INTEGER` | não | — | ordem do trecho (1..N) |
| `transcription` | `TEXT` | sim | — | transcrição do trecho |
| `created_at` / `updated_at` | `TIMESTAMP` | sim | `CURRENT_TIMESTAMP` / — | |

---

# 2. Como a anotação nasce no fluxo real (desktop)

```
1. App grava áudio e calcula um hash sha256 (64 hex) da gravação
2. POST /api/annotations            body { hash, profile_id?, folder_id? }                (USER)
3. PATCH /api/annotations?hash=<hash>&totalAudios=<n>        (query params, sem body)     (USER)
4. POST /api/annotations/send-audio/:hash  (o :hash é o da ANOTAÇÃO)
   multipart: file=<áudio>, hash=<hash do áudio>, position=<1..n>
   -> grava o .wav no object storage (R2) em audio/<annotation_id>/<audio_id>.wav
   -> publica na fila audio_processing_queue apenas
      {"audio_id": 8, "storage_key": "audio/6/8.wav"}
5. Worker transcreve cada áudio
6. Quando todos os áudios têm transcrição, publica annotation_processing_queue
7. Sumarização preenche title / summary / complete / tags / folder
8. Evento de indexação -> Meilisearch (annotations_v1)
```

Regras relevantes:

- `hash` é **único global** (não é por usuário) e precisa casar `^[a-fA-F0-9]{64}$`.
- Usuário `FREE` tem limite semanal de anotações (2/semana) validado no backend.
- "Anotação duplicada" não dá erro para o usuário: o `INSERT` viola `annotations_hash_key` e o
  backend ignora silenciosamente.
- **Para a prática funcionar**, a anotação precisa de conteúdo em `title`/`summary`/`complete`
  (ou `transcription`) — sem isso, `POST .../activities` retorna `400 "anotação sem conteúdo para praticar"`.

---

# 3. Inserir anotação por SQL (seed / teste)

Pré-requisitos: um usuário existente com `plan <> 'FREE'` (a prática bloqueia `FREE`), e
opcionalmente uma pasta e um perfil.

```sql
-- opcional: pasta (path é derivado de parent_id + name)
INSERT INTO annotation_folders (user_id, parent_id, name)
VALUES (1, NULL, 'Direito Constitucional')
RETURNING id;

-- anotação completa, já com conteúdo sumarizado
INSERT INTO annotations
    (user_id, title, summary, complete, transcription, hash,
     profile_id, folder_id, tags, total_audios_hash, deleted)
VALUES (
    1,
    'Controle de constitucionalidade',
    'Resumo: o controle pode ser difuso ou concentrado...',
    '## Controle difuso\n\nQualquer juiz pode afastar a norma...',
    'transcrição opcional',
    repeat('a', 64),               -- 64 hex chars; troque por algo único
    NULL,                          -- ou um profiles.id
    1,                             -- ou NULL
    ARRAY['constitucional', 'controle'],
    0,
    false
)
RETURNING id;
```

Notas práticas:

- Gere um `hash` único por anotação para não colidir com o índice único:
  ```sql
  -- 64 hex a partir de um texto qualquer
  SELECT encode(sha256('minha-anotacao-1'::bytea), 'hex');
  ```
- `total_audios_hash = 0` significa "gravação sem áudios pendentes" — é o valor adequado para seed
  manual (não há áudio para transcrever).
- Não é necessário inserir em `annotations_audios` para praticar; a prática só usa o texto.
- Para o app **listar** a anotação, ela precisa de `deleted = false` e `user_id` do usuário logado.
- A prática busca questões pelo texto da anotação (`title + summary + complete`, caindo para
  `transcription` se os três estiverem vazios) — então `summary`/`complete` com conteúdo real
  melhoram bastante o resultado da busca.

---

# 4. Tornar o usuário apto a praticar por SQL

```sql
-- plano diferente de FREE libera a prática
UPDATE users SET plan = 'PREMIUM' WHERE id = 1;

-- ADMIN é necessário para cadastrar questões
UPDATE users SET role = 'ADMIN' WHERE id = 1;
```

Papéis: `USER`, `ADMIN`, `SERVICE` (enum `internal/enums`).
Planos: `FREE` (default) e qualquer outro valor é tratado como pago.

---

# 5. Tabela `questions` (banco global de questões)

Migrations `000018_create_questions_and_activities.up.sql` + `000019_add_segmentation_to_questions.up.sql`.

| Coluna | Tipo | Nulo | Default | Observação |
|---|---|---|---|---|
| `id` | `BIGSERIAL` | não | auto | PK (= id no Meilisearch) |
| `external_id` | `VARCHAR(120)` | não | — | **único**; chave de upsert do upload |
| `type` | `VARCHAR(20)` | não | — | `MULTIPLE_CHOICE` \| `OPEN` |
| `prompt` | `TEXT` | não | — | enunciado |
| `options` | `JSONB` | não | `'[]'` | `[{"key":"A","text":"..."}]` |
| `correct_option` | `VARCHAR(10)` | sim | — | **gabarito** de múltipla escolha |
| `expected_answer` | `TEXT` | sim | — | **gabarito** de questão aberta |
| `explanation` | `TEXT` | sim | — | comentário mostrado após responder |
| `topic` | `VARCHAR(160)` | sim | — | tema livre |
| `exam` | `VARCHAR(120)` | sim | — | **concurso** (ex.: `STF`, `Receita Federal`) |
| `board` | `VARCHAR(60)` | sim | — | **banca** (ex.: `FGV`, `CESPE`) |
| `year` | `SMALLINT` | sim | — | **ano da prova** (1900..2100) |
| `role` | `VARCHAR(120)` | sim | — | **cargo** (ex.: `Analista Judiciário`) |
| `tags` | `TEXT[]` | não | `'{}'` | |
| `difficulty` | `SMALLINT` | sim | — | 1..5 |
| `deleted` | `BOOLEAN` | não | `false` | soft delete (sai do índice) |
| `created_at` / `updated_at` | `TIMESTAMP` | sim | `CURRENT_TIMESTAMP` / — | |

Índices: `uq_questions_external_id` (unique), `idx_questions_type`, `idx_questions_tags` (GIN),
`idx_questions_exam`, `idx_questions_board`, `idx_questions_year`.

Toda a segmentação (`exam`, `board`, `year`, `role`) é **opcional**: questão sem segmentação continua
sendo entregue quando a prática é feita sem filtro; ela apenas não aparece em filtro por
concurso/banca/ano/cargo.

`correct_option` e `expected_answer` **nunca** vão para o Meilisearch nem para o usuário antes de
ele responder.

---

# 6. Como inserir questões (upload do admin)

Autenticação: `Authorization: Bearer <token de usuário com role ADMIN>`.

## 6.1 Uma questão — `POST /api/questions`

Questão de múltipla escolha, com segmentação:

```json
{
  "external_id": "stf-fgv-2024-analista-0001",
  "type": "MULTIPLE_CHOICE",
  "prompt": "Qual órgão exerce o controle concentrado de constitucionalidade no Brasil?",
  "options": [
    { "key": "A", "text": "STJ" },
    { "key": "B", "text": "STF" },
    { "key": "C", "text": "TSE" },
    { "key": "D", "text": "CNJ" }
  ],
  "correct_option": "B",
  "explanation": "O STF é o guardião da Constituição (art. 102, CF).",
  "topic": "Controle de constitucionalidade",
  "exam": "STF",
  "board": "FGV",
  "year": 2024,
  "role": "Analista Judiciário",
  "tags": ["constitucional", "stf"],
  "difficulty": 2
}
```

Questão aberta (segmentação parcial é permitida — todos os campos são opcionais):

```json
{
  "external_id": "constitucional-aberta-0002",
  "type": "OPEN",
  "prompt": "Explique, em uma frase, o que é o controle difuso de constitucionalidade.",
  "expected_answer": "É o controle exercido por qualquer juiz no caso concreto",
  "explanation": "Também chamado de controle por via de exceção.",
  "topic": "Controle de constitucionalidade",
  "exam": "STF",
  "board": "FGV",
  "year": 2024,
  "tags": ["constitucional"],
  "difficulty": 3
}
```

Questão sem segmentação (banco genérico):

```json
{
  "external_id": "geral-0003",
  "type": "OPEN",
  "prompt": "O que é jurisprudência?",
  "expected_answer": "Conjunto de decisões reiteradas dos tribunais"
}
```

Resposta: `201` com a questão criada (`id`, `external_id`, `created_at`, campos de segmentação
quando informados).

## 6.2 Lote — `POST /api/questions/bulk`

Corpo = **array** dos mesmos objetos. Resposta:

```json
{
  "created": 2,
  "updated": 1,
  "skipped": 1,
  "invalid": [{ "index": 3, "message": "Questão aberta precisa de uma resposta esperada." }]
}
```

Semântica de cada item:

| Situação | Efeito |
|---|---|
| `external_id` novo | `created` |
| `external_id` existente e não deletado | `updated` (update em linha, mantém `created_at`) |
| `external_id` existente e **deletado** | `skipped` — não ressuscita, não altera nada |
| inválido | entra em `invalid[]` com o índice, não aborta o lote |

## 6.3 Regras de validação (400 / item inválido)

| Regra | Erro |
|---|---|
| `type` ∈ {`MULTIPLE_CHOICE`, `OPEN`} | `Tipo de questão inválido...` |
| `prompt` não vazio | `Informe o enunciado da questão.` |
| `MULTIPLE_CHOICE` com ≥ 2 opções, `key` e `text` preenchidos e `key` única | `As alternativas precisam de chave e texto únicos.` |
| `correct_option` presente e **existente** entre as opções | `Informe uma alternativa correta válida.` |
| `OPEN` com `expected_answer` não vazio | `Questão aberta precisa de uma resposta esperada.` |
| `difficulty` entre 1 e 5 (opcional) | `A dificuldade deve estar entre 1 e 5.` |
| `year` entre 1900 e 2100 (opcional) | `O ano deve estar entre 1900 e 2100.` |
| `exam`/`board`/`role`/`topic`/`explanation` em branco | viram `NULL` (trim automático) |

Campos que não pertencem ao tipo são **descartados**: em `MULTIPLE_CHOICE`, `expected_answer` é
zerado; em `OPEN`, `options`/`correct_option` são zerados.

## 6.4 `external_id` — como funciona

- É a **chave de idempotência** do upload (ex.: `stf-fgv-2024-analista-0001`).
- **Opcional**: se ausente, o backend deriva `sha256(type + "|" + prompt em minúsculas)`.
  Reenviar o mesmo enunciado não duplica; **editar** o enunciado sem `external_id` cria questão nova.
- Reenviar o mesmo `external_id` → **update** (bom para corrigir enunciado, gabarito e para
  preencher a segmentação em questões já existentes).
- Questão deletada **não volta** por reenvio (vai para `skipped`); para recadastrar use outro
  `external_id`.

## 6.5 Demais rotas

```
GET    /api/questions?type=OPEN&topic=...&tag=...&search=...&exam=STF&board=FGV&role=...&year=2024&page=1&page_size=10   (ADMIN)
GET    /api/questions/facets                                                                                              (USER)
PATCH  /api/questions/:id     { qualquer subconjunto dos campos acima }
DELETE /api/questions/:id      soft delete + remoção do índice
```

`page` default 1, `page_size` default 10 (máx 100).

### `GET /api/questions/facets`

Usado pela UI de prática para montar os selects. Retorna só valores que existem em questões não
deletadas, sem nulos/vazios e ordenados (`years` desc):

```json
{
  "exams": ["Receita Federal", "STF"],
  "boards": ["CESPE", "FGV"],
  "years": [2024, 2023, 2022],
  "roles": ["Analista Judiciário", "Técnico"]
}
```

Aceita `USER` e `ADMIN` (o middleware sempre permite ADMIN). Se nenhuma questão tiver segmentação,
retorna arrays vazios e os selects mostram apenas "Todos".

## 6.6 Índice no Meilisearch (`questions_v1`)

Documento indexado (gerado pelo backend, **sem gabarito**):

```json
{
  "id": "42",
  "type": "MULTIPLE_CHOICE",
  "prompt": "Qual órgão exerce o controle concentrado...",
  "topic": "Controle de constitucionalidade",
  "exam": "STF",
  "board": "FGV",
  "year": 2024,
  "role": "Analista Judiciário",
  "tags": ["constitucional", "stf"],
  "difficulty": 2,
  "explanation": "O STF é o guardião da Constituição...",
  "created_at": "2026-12-02T10:00:00Z"
}
```

- Campos nulos são indexados como **string vazia** (`""`) e `year` como **`0`**, para que o filtro
  seja previsível.
- `searchableAttributes`: `prompt`, `topic`, `tags`, `explanation`
- `filterableAttributes`: `id`, `type`, `topic`, `tags`, `difficulty`, `exam`, `board`, `year`, `role`
- `sortableAttributes`: `difficulty`, `year`
- Embedder `questions` (OpenAI `text-embedding-3-small`) registrado **somente se `OPENAI_API_KEY`
  estiver definido**; sem a chave a busca funciona em full-text.
- O template de embedding é `prompt + topic + tags + explanation` — **segmentação não entra**, então
  reenviar uma questão só para preencher `exam/board/year/role` não gera custo novo de embedding.

## 6.7 Atualizar questões já existentes (prod)

Não existe endpoint de reindexação em massa — **não precisa**: `POST /questions/bulk` com o mesmo
`external_id` faz `UPDATE` e publica o evento de indexação, que reescreve o documento no Meili.

Ordem obrigatória:

1. Deploy do backend novo (aplica `filterableAttributes` no `Configure()` e habilita
   `entity: "question"` no consumer).
2. Aguardar a task de settings no Meili (`GET /tasks`).
3. Reenviar **todas** as questões com os campos novos — as não reenviadas continuam sem segmentação.
4. Conferir `GET /questions?exam=STF` e `GET /questions/facets`.

## 6.8 Inserir questão por SQL (alternativa sem API)

Só é recomendado para seed em massa; **não indexa no Meilisearch** (a indexação passa por evento
na fila `annotation_search_index_queue`). Reenviar depois pelo bulk para reindexar.

```sql
INSERT INTO questions
    (external_id, type, prompt, options, correct_option, explanation, topic,
     exam, board, year, role, tags, difficulty)
VALUES (
    'stf-fgv-2024-analista-0001',
    'MULTIPLE_CHOICE',
    'Qual órgão exerce o controle concentrado de constitucionalidade no Brasil?',
    '[{"key":"A","text":"STJ"},{"key":"B","text":"STF"},{"key":"C","text":"TSE"}]'::jsonb,
    'B',
    'O STF é o guardião da Constituição (art. 102, CF).',
    'Controle de constitucionalidade',
    'STF',
    'FGV',
    2024,
    'Analista Judiciário',
    ARRAY['constitucional', 'stf'],
    2
);
```

# 7. Tabela `annotation_activities` (prática do usuário)

| Coluna | Tipo | Nulo | Default | Observação |
|---|---|---|---|---|
| `id` | `BIGSERIAL` | não | auto | PK |
| `user_id` | `BIGINT` | não | — | FK → `users(id)` |
| `annotation_id` | `BIGINT` | não | — | FK → `annotations(id)` |
| `question_id` | `BIGINT` | não | — | FK → `questions(id)` |
| `status` | `VARCHAR(20)` | não | `PENDING` | `PENDING` \| `ANSWERED` |
| `answer` | `TEXT` | sim | — | resposta enviada |
| `is_correct` | `BOOLEAN` | sim | — | calculado no backend |
| `answered_at` | `TIMESTAMP` | sim | — | |
| `created_at` / `updated_at` | `TIMESTAMP` | sim | `CURRENT_TIMESTAMP` / — | |

Índices (as duas regras de negócio):

```sql
-- uma anotação nunca repete a mesma questão
UNIQUE (annotation_id, question_id)
-- uma questão por vez: no máximo 1 PENDING por anotação
UNIQUE (annotation_id) WHERE status = 'PENDING'
```

> Não insira atividades manualmente: elas são criadas por
> `POST /api/annotations/mine/:id/activities`, que aplica dedupe, plano, conteúdo e busca.

### Fluxo da prática (referência rápida)

```
POST /annotations/mine/:id/activities
  { "type": "MULTIPLE_CHOICE" | "OPEN" | "ANY",       (obrigatório)
    "exam": "STF", "board": "FGV", "role": "Analista", "year": 2024 }   (todos opcionais)
  -> 200 { activity, resumed }          (resumed=true quando já havia PENDING: devolve a mesma)
  -> 200 { activity: null, reason: "no_new_questions" }
  -> 400 "anotação sem conteúdo para praticar"
  -> 403 "Para praticar, assine o Escrib Premium."
  -> 503 "Busca temporariamente indisponível."

GET  .../activities/current      -> { activity } | { activity: null }
POST .../activities/:id/answer   { "answer": "B" }  -> atividade corrigida (gabarito + explicação)
GET  .../activities?page=1&page_size=10
GET  .../activities/summary      -> { total, answered, correct, percent, by_type }
```

Filtro aplicado na busca (cada campo só entra se for enviado):

```
type = "MULTIPLE_CHOICE" AND exam = "STF" AND board = "FGV" AND role = "Analista"
AND year = 2024 AND id NOT IN [questões já usadas nesta anotação]
```

- `resumed` tem precedência: havendo atividade `PENDING`, os filtros são ignorados e a pendente é
  devolvida.
- O dedupe é **global por anotação**: praticar STF consome a questão, ela não volta em FGV.
- Sem filtro, todas as questões do banco concorrem (inclusive as sem segmentação).

Correção:

- `MULTIPLE_CHOICE`: igualdade com `correct_option` (case-insensitive).
- `OPEN`: comparação textual normalizada (minúsculas, sem acento/pontuação, sem stopwords) com
  acerto se: texto igual, **ou** um contém o outro com razão de tamanho ≥ 0,6, **ou** ≥ 80% dos
  tokens significativos da resposta esperada aparecem na resposta.
- Percentual do painel = `correct / answered` (respondidas, não total).

---

# 8. Armazenamento de áudio (R2 / S3 / disco)

O áudio **não trafega pela fila**. Ele é gravado em object storage e a mensagem leva só a chave
(~60 bytes). Isso elimina limite de tamanho de mensagem do broker e torna a transcrição
reprocessável.

## 8.1 Fluxo

```
1. upload (desktop -> API)            multipart, ~12 MB por parte
2. API grava no storage               audio/<annotation_id>/<audio_id>.wav
3. API publica o job                  {"audio_id": 8, "storage_key": "audio/6/8.wav"}
4. consumer baixa do storage          -> transcreve (Groq) -> grava transcription
5. sucesso                            -> DELETE do objeto no storage
   falha                              -> mensagem vai para a deadletter (retry a cada 120s)
```

O objeto **permanece no storage enquanto a transcrição não concluir**. Como o retry é a deadletter,
enquanto houver DLQ o áudio continua disponível para nova tentativa.

## 8.2 Configuração (env)

```bash
# Cloudflare R2 (recomendado: egress grátis)
AUDIO_STORAGE_DRIVER=s3
AUDIO_STORAGE_BUCKET=escrib-audio
AUDIO_STORAGE_ENDPOINT=https://<account-id>.r2.cloudflarestorage.com
AUDIO_STORAGE_REGION=auto
AUDIO_STORAGE_ACCESS_KEY_ID=<r2 token id>
AUDIO_STORAGE_SECRET_ACCESS_KEY=<r2 token secret>

# Disco local (dev / VPS sem cloud)
AUDIO_STORAGE_DRIVER=disk
AUDIO_STORAGE_PATH=/var/lib/escrib/audio
```

Regras de fallback:

- sem `AUDIO_STORAGE_BUCKET` → driver `disk`;
- driver `s3`/`r2` com credencial inválida → cai para `disk` e loga o motivo (não perde áudio).

No R2: criar o bucket, gerar um **API token** com permissão *Object Read & Write* no bucket, e usar
`region=auto` (o código usa path-style quando há `endpoint`).

## 8.3 Custo com "apagar após transcrever"

| Item | Volume | R2 |
|---|---|---|
| Storage | apenas áudio em processamento (minutos) | dentro dos 10 GB free |
| Escritas (Class A) | 1 PUT por parte | 1 M/mês free |
| Leituras (Class B) | 1 GET por transcrição | 10 M/mês free |
| **Egress** | download para o Groq | **grátis, sempre** |
