# Fase 4 — war-api

**Objetivo:** API pública — CRUD de partidas, orquestração engine+bots, Postgres, WebSocket, lobby 6 slots, enqueue benchmark.

**Repo:** `backend/services/war-api`

**Estimativa:** 1–2 semanas

**Depende de:** [Fase 1](./01-war-engine.md), [Fase 3](./03-war-bots.md)

**Bloqueia:** Fase 5, 6

---

## Entregáveis

- [ ] Postgres + migrações SQL
- [ ] Domínios: `game`, `replay`, `benchmark`, `job`
- [ ] REST `/v1/games`, `/v1/benchmarks`
- [ ] WebSocket `/v1/ws/games/{id}`
- [ ] Loop de simulação: bot turn → engine → events → WS
- [ ] Pausa em `AWAIT_HUMAN_ACTION`
- [ ] `POST /v1/internal/benchmarks/{id}/complete` (worker callback)
- [ ] Handler → service → repository (padrão Woragis)

---

## Tarefas

### 4.1 Migrações

```sql
-- 000001_games.sql
CREATE TABLE games (
  id UUID PRIMARY KEY,
  status TEXT NOT NULL,  -- lobby | running | paused | finished
  config JSONB NOT NULL,
  state JSONB,
  seed BIGINT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL
);

-- 000002_game_events.sql
CREATE TABLE game_events (
  id BIGSERIAL PRIMARY KEY,
  game_id UUID REFERENCES games(id),
  seq INT NOT NULL,
  type TEXT NOT NULL,
  turn INT,
  player_id INT,
  payload JSONB,
  created_at TIMESTAMPTZ NOT NULL,
  UNIQUE(game_id, seq)
);

-- 000003_benchmarks.sql
CREATE TABLE benchmarks (
  id UUID PRIMARY KEY,
  status TEXT NOT NULL,
  config JSONB NOT NULL,
  results JSONB,
  created_at TIMESTAMPTZ NOT NULL,
  completed_at TIMESTAMPTZ
);
```

### 4.2 REST

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/v1/games` | Cria partida (6 slots) |
| GET | `/v1/games/{id}` | Estado + meta |
| GET | `/v1/games/{id}/events` | Replay paginado |
| POST | `/v1/games/{id}/actions` | Ação humana |
| POST | `/v1/games/{id}/start` | Inicia simulação |
| POST | `/v1/games/{id}/pause` | Pausa |
| POST | `/v1/games/{id}/step` | Um passo (modo manual) |
| POST | `/v1/benchmarks` | Enfileira batch |
| GET | `/v1/benchmarks/{id}` | Status + results |

### 4.3 WebSocket

Mensagens servidor → cliente:

```json
{ "type": "event", "event": { ... } }
{ "type": "state", "game": { ... } }
{ "type": "await_human", "slot": 2, "legalActions": [...] }
{ "type": "game_end", "winner": 1 }
```

Cliente → servidor:

```json
{ "type": "action", "action": { ... } }
{ "type": "subscribe" }
```

### 4.4 Orquestrador de turno

```go
func (s *GameService) Advance(ctx context.Context, gameID uuid.UUID) error {
    state := load...
    if state.CurrentPlayer().IsHuman() && needsInput {
        emit AwaitHuman; return nil
    }
    if state.CurrentPlayer().IsBot() {
        legal := engine.GetLegalActions(...)
        decision := bots.Decide(...)
        emit BOT_DECISION event
        state, events := engine.ApplyAction(decision.Action)
    }
    persist events; push WS
}
```

### 4.5 Redis enqueue

```go
func (s *BenchmarkService) Create(ctx, config) (id, error) {
    insert benchmarks status=queued
    redis.Publish job simulate.batch
}
```

### 4.6 Internal callback

```text
POST /v1/internal/benchmarks/{id}/complete
Header: X-Worker-Key
Body: { results: { winsByBot: {...}, avgTurns: 42 } }
```

### 4.7 Clientes gRPC

- `engine.Client`
- `bots.Client`
- Config via env: `WAR_ENGINE_GRPC`, `WAR_BOTS_GRPC`

### 4.8 apperrors

```text
GAME_CREATE_V1_SERVICE_INVALID_SLOTS
GAME_ACTION_V1_SERVICE_NOT_YOUR_TURN
GAME_ACTION_V1_SERVICE_ILLEGAL_ACTION
```

---

## Critérios de pronto

1. `POST /v1/games` + `start` → WS recebe eventos até `GAME_END` (6 bots).
2. Slot humano pausa até `POST actions`.
3. Replay: `GET events` reconstrói partida.
4. `POST /v1/benchmarks` grava job no Redis (handler mock ok).

---

## Commits sugeridos

```text
feat(api): add postgres migrations for games and events
feat(api): add game repository and service
feat(api): add rest handlers for games
feat(api): add websocket hub
feat(api): add game orchestrator with engine and bots clients
feat(api): add benchmark enqueue and internal callback
test(api): add handler integration tests
```

---

## Próxima fase

→ [05-frontend.md](./05-frontend.md)
