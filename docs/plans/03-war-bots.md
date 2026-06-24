# Fase 3 — war-bots

**Objetivo:** serviço de decisão para bots — `random`, `ev` (valor esperado), metadados para modo aula (`DecisionLog`).

**Repo:** `backend/services/war-bots`

**Estimativa:** 4–6 dias

**Depende de:** [Fase 1](./01-war-engine.md), [Fase 2](./02-war-probability.md)

**Bloqueia:** Fase 4 (partida automática com bots)

---

## Entregáveis

- [ ] `bot_random` — ação legal aleatória
- [ ] `bot_ev` — maximiza EV via `war-probability`
- [ ] gRPC `BotsService.Decide`
- [ ] `DecisionLog` com `alternatives[]` ordenadas
- [ ] Cliente gRPC para `war-probability`
- [ ] Testes com estado mock

---

## Tarefas

### 3.1 Interface de bot

```go
type Bot interface {
    Decide(ctx context.Context, state *GameState, legal []Action) (Decision, error)
}

type Decision struct {
    Action       Action
    Alternatives []Alternative
    BotType      string
    Reason       string
}

type Alternative struct {
    Action      Action
    Score       float64
    PWin        float64
    EVDelta     float64
    Label       string
}
```

### 3.2 bot_random

- Reforço: território aleatório entre fronteira ou qualquer próprio.
- Ataque: par aleatório legal ou passar com 50%.
- Fortify: opcional / passar.

### 3.3 bot_ev

Por fase:

| Fase | Heurística |
|------|------------|
| REFORÇO | Concentrar em fronteira com maior ameaça |
| ATAQUE | Para cada ataque legal, `BattleOdds` + EV conquista; escolher max score |
| FORTIFY | Mover para fronteira mais pressionada |

Score exemplo:

```text
score = P(win battle) * value(territory) - P(loss) * cost(armies)
```

Consultar `war-probability` via gRPC para cada alternativa de ataque.

### 3.4 gRPC

```protobuf
service BotsService {
  rpc Decide(DecideRequest) returns (DecideResponse);
}

message DecideRequest {
  GameState state = 1;
  repeated Action legal_actions = 2;
  string bot_type = 3;
}
```

`DecideResponse` inclui `DecisionLog` serializado.

### 3.5 bot_mcts (stub)

- Registrar tipo `bot_mcts` no proto.
- Implementação retorna `Unimplemented` ou delega para `bot_ev` até Fase 8.
- Evita quebrar lobby com 6 tipos de bot.

### 3.6 Wiring

`internal/clients/probability.go` — pool gRPC com retry e timeout 200ms.

---

## Critérios de pronto

1. `Decide` com `bot_random` e `bot_ev` passa testes.
2. `bot_ev` nunca escolhe ação ilegal.
3. `alternatives` tem ≥2 entradas em cenário com múltiplos ataques.
4. Integração docker: `war-bots` → `war-probability` funciona.

---

## Commits sugeridos

```text
feat(bots): add bot interface and decision types
feat(bots): implement bot_random
feat(bots): implement bot_ev with probability client
feat(bots): add grpc BotsService
test(bots): add decision tests with mock state
```

---

## Próxima fase

→ [04-war-api.md](./04-war-api.md)
