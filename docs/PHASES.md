# Roadmap — War (Probabilidade 1)

Plano de implementação em fases. Detalhes, tarefas e critérios de pronto em [plans/](./plans/).

---

## Visão geral

```text
Fase 0  Fundação          proto, monorepo backend, docker-compose, health
Fase 1  war-engine        regras, batalha, mapa, fixtures
Fase 2  war-probability   P(batalha), EV, gRPC
Fase 3  war-bots          random, EV, DecisionLog
Fase 4  war-api           Postgres, partidas, WebSocket, lobby
Fase 5  frontend          mapa, controles labirinto, WS, modo aula
Fase 6  war-benchmark     Python batch, conformidade, gráficos
Fase 7  Apresentação      humano, animações, polish, URL share
Fase 8  ML futuro         MCTS pesado, PyTorch (opcional)
```

---

## Dependências entre fases

```mermaid
flowchart LR
  F0[Fase 0] --> F1[Fase 1]
  F1 --> F2[Fase 2]
  F2 --> F3[Fase 3]
  F1 --> F4[Fase 4]
  F3 --> F4
  F4 --> F5[Fase 5]
  F1 --> F6[Fase 6]
  F4 --> F6
  F5 --> F7[Fase 7]
  F6 --> F7
  F7 --> F8[Fase 8]
```

---

## Status

| Fase | Nome | Status | Doc |
|------|------|--------|-----|
| 0 | Fundação | Não iniciado | [00-foundation.md](./plans/00-foundation.md) |
| 1 | war-engine | Não iniciado | [01-war-engine.md](./plans/01-war-engine.md) |
| 2 | war-probability | Não iniciado | [02-war-probability.md](./plans/02-war-probability.md) |
| 3 | war-bots | Não iniciado | [03-war-bots.md](./plans/03-war-bots.md) |
| 4 | war-api | Não iniciado | [04-war-api.md](./plans/04-war-api.md) |
| 5 | frontend | Não iniciado | [05-frontend.md](./plans/05-frontend.md) |
| 6 | war-benchmark | Não iniciado | [06-war-benchmark.md](./plans/06-war-benchmark.md) |
| 7 | Apresentação | Não iniciado | [07-presentation.md](./plans/07-presentation.md) |
| 8 | ML futuro | Planejado | [08-ml-future.md](./plans/08-ml-future.md) |

---

## Ordem de implementação (sprints sugeridos)

| Sprint | Fases | Entrega |
|--------|-------|---------|
| 1 | 0 | `docker compose up` — 4 Go + Redis + Postgres com `/health` |
| 2 | 1 | Batalha 3×2 testada + fixtures JSON |
| 3 | 2 + 3 | gRPC probabilidade + bots random/EV |
| 4 | 4 | Criar partida, WS, replay no DB |
| 5 | 5 | Mapa + controles + espectador 6 bots |
| 6 | 6 | Benchmark 1000 partidas + painel |
| 7 | 7 | Modo aula, humano, animação batalha |
| 8+ | 8 | PyTorch / MCTS (pós-apresentação) |

---

## Commits esperados (por fase)

| Fase | Mensagem sugerida |
|------|-------------------|
| 0 | `feat(backend): scaffold monorepo, proto, docker-compose` |
| 1 | `feat(engine): battle rules and conformance fixtures` |
| 2 | `feat(probability): gRPC battle odds and EV tables` |
| 3 | `feat(bots): random and EV decision service` |
| 4 | `feat(api): games, websocket, migrations` |
| 5 | `feat(frontend): war map, controls, ws client` |
| 6 | `feat(benchmark): python batch worker` |
| 7 | `feat: lesson mode, human player, battle animations` |
| 8 | `feat(train): optional rl worker` |

---

## Princípios (não negociar)

1. **Go** é dono das regras ao vivo (`war-engine`).
2. **war-api** é dono do Postgres e migrações.
3. **Frontend** não implementa regras de jogo.
4. **Python** só para jobs assíncronos (benchmark; treino na fase 8).
5. **Microserviço** = container; **submódulo Git** = `backend` + `frontend` apenas.

---

## Referências

- [ARCHITECTURE.md](./ARCHITECTURE.md)
- [SUBMODULES.md](./SUBMODULES.md)
- [labirinto](../../../unipe/5-grafo/labirinto) — UI e controles

---

*Última atualização: junho/2026*
