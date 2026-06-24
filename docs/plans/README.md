# Planos de implementação — War

Documentação detalhada por fase. Começar sempre pela [Fase 0](./00-foundation.md).

## Índice

| Fase | Documento | Entrega principal |
|------|-----------|-------------------|
| 0 | [00-foundation.md](./00-foundation.md) | Monorepo backend, proto, docker-compose, health |
| 1 | [01-war-engine.md](./01-war-engine.md) | Motor de regras, batalhas, mapa, fixtures |
| 2 | [02-war-probability.md](./02-war-probability.md) | Serviço de probabilidade analítica |
| 3 | [03-war-bots.md](./03-war-bots.md) | Bots random e EV + DecisionLog |
| 4 | [04-war-api.md](./04-war-api.md) | API pública, Postgres, WebSocket |
| 5 | [05-frontend.md](./05-frontend.md) | Mapa, controles, cliente WS |
| 6 | [06-war-benchmark.md](./06-war-benchmark.md) | Worker Python, batch, conformidade |
| 7 | [07-presentation.md](./07-presentation.md) | Modo aula, humano, polish |
| 8 | [08-ml-future.md](./08-ml-future.md) | MCTS pesado, PyTorch (opcional) |

## Roadmap visual

```text
F0 ──► F1 ──► F2 ──► F3 ──┐
           └──► F6 ────────┼──► F7 ──► F8
                F4 ──► F5 ──┘
```

## Como usar estes planos

1. Abra a fase atual.
2. Execute tarefas na ordem listada.
3. Marque critérios de pronto antes de avançar.
4. Commit no **submódulo correto** (`backend/` ou `frontend/`) + bump no umbrella se necessário.

## Onde commitar

| Mudança | Repo |
|---------|------|
| `backend/services/*`, `proto/`, compose | `war-backend` |
| `frontend/*` | `war-frontend` |
| `docs/`, `README.md` umbrella | `war` (este repo) |
