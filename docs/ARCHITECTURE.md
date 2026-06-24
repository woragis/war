# Arquitetura — War (Probabilidade 1)

Documento de referência baseado nos padrões [Minecraft](../../../minecraft/ARCHITECTURE.md), [Woragis Management](../../../woragis/management/backend/docs/ARCHITECTURE.md) e [Máquina de Cortes](../../../youtube/maquina-de-cortes/docs/ARCHITECTURE.md).

**Decisões fixas:**

- **Go desde o início** — motor, partidas ao vivo, bots síncronos, persistência.
- **Python desde o início** — benchmark em massa (worker assíncrono).
- **Microserviços desde o início** — serviços Go especializados + worker Python + frontend.
- **Frontend** — apenas visualização (labirinto); **sem** motor de jogo em TypeScript.

---

## Índice

1. [Visão do produto](#1-visão-do-produto)
2. [Microserviços e runtimes](#2-microserviços-e-runtimes)
3. [Comunicação entre serviços](#3-comunicação-entre-serviços)
4. [Camadas Go (por serviço)](#4-camadas-go-por-serviço)
5. [Serviço Python — benchmark](#5-serviço-python--benchmark)
6. [Frontend](#6-frontend)
7. [Motor do jogo e eventos](#7-motor-do-jogo-e-eventos)
8. [Bots e machine learning](#8-bots-e-machine-learning)
9. [HTTP, gRPC, WebSocket](#9-http-grpc-websocket)
10. [Job types (Redis)](#10-job-types-redis)
11. [Layout de pastas](#11-layout-de-pastas)
12. [Infra e docker-compose](#12-infra-e-docker-compose)
13. [O que não fazer](#13-o-que-não-fazer)
14. [Roadmap](#14-roadmap)

---

## 1. Visão do produto

Simulador do jogo **War** para **Probabilidade 1**:

- **6 jogadores** por padrão (slot = bot ou humano).
- **Visualização web** (estilo [labirinto](../../../unipe/5-grafo/labirinto)): mapa 2D, lento→turbo, passo, modo aula.
- **Probabilidade explícita** em cada batalha e decisão de bot.
- **Benchmark** assíncrono em Python (N partidas, gráficos, relatório).

---

## 2. Microserviços e runtimes

```text
                         ┌─────────────────┐
                         │    frontend     │  React / Vite
                         │  (só UI + WS)   │
                         └────────┬────────┘
                                  │ REST + WebSocket
                                  ▼
                         ┌─────────────────┐
                         │     war-api     │  Go — porta pública, Postgres, Redis enqueue
                         └────────┬────────┘
                    gRPC         │         gRPC
              ┌──────────────────┼──────────────────┐
              ▼                  ▼                  ▼
     ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
     │  war-engine    │ │   war-bots     │ │ war-probability│
     │  regras, dados │ │ random,ev,mcts │ │ P(batalha), EV │
     └────────────────┘ └────────────────┘ └────────────────┘
              ▲
              │ engine portado + fixtures compartilhados
              │
     ┌────────────────┐         ┌────────────────┐
     │ war-benchmark  │◄────────│     Redis      │
     │    (Python)    │  jobs   │                │
     └────────┬───────┘         └────────────────┘
              │ POST /v1/internal/benchmarks/{id}/complete
              ▼
         war-api

     ┌────────────────┐
     │   PostgreSQL   │  ← migrações só em war-api
     └────────────────┘
```

### Tabela de serviços

| Serviço | Lang | Exposto? | Responsabilidade |
|---------|------|----------|------------------|
| **war-api** | Go | Sim (`:8080`) | REST `/v1`, WebSocket, CRUD partidas, replay, lobby, enqueue benchmark |
| **war-engine** | Go | Não (gRPC `:9081`) | Estado, turnos, batalhas, eventos, validação de ações |
| **war-bots** | Go | Não (gRPC `:9082`) | Decisão de bots + metadados (`alternatives`, scores) |
| **war-probability** | Go | Não (gRPC `:9083`) | Probabilidades analíticas, tabelas de batalha, EV |
| **war-benchmark** | Python | Não (worker) | `simulate.batch`, Monte Carlo em massa |
| **frontend** | TS/React | Sim (`:5173`) | Mapa, controles, logs, modo aula — **zero regra de jogo** |
| **postgres** | — | Interno | Partidas, eventos, benchmarks |
| **redis** | — | Interno | Fila de jobs |

### Princípios

| Princípio | Detalhe |
|-----------|---------|
| **war-api é dono do estado** | Postgres, migrações SQL, status de partida/benchmark |
| **war-engine é dono das regras** | Única fonte da verdade para partida **ao vivo** |
| **war-benchmark tem engine espelhado** | Port Python validado por fixtures JSON gerados pelo Go |
| **Frontend nunca decide** | Só renderiza eventos e envia ações humanas |

---

## 3. Comunicação entre serviços

### Síncrono (partida ao vivo)

```mermaid
sequenceDiagram
  participant FE as frontend
  participant API as war-api
  participant ENG as war-engine
  participant BOT as war-bots
  participant PROB as war-probability
  participant DB as PostgreSQL

  FE->>API: WS connect /v1/ws/games/{id}
  API->>ENG: gRPC ApplyStep / GetState
  alt turno de bot
    API->>BOT: gRPC Decide(state, botType)
    BOT->>PROB: gRPC BattleOdds / ExpectedValue
    PROB-->>BOT: probabilities
    BOT-->>API: action + alternatives[]
    API->>ENG: gRPC ApplyAction
  end
  ENG->>PROB: gRPC BattleOdds (batalha)
  ENG-->>API: events[] + newState
  API->>DB: persist events
  API-->>FE: WS event stream
```

### Assíncrono (benchmark)

```mermaid
sequenceDiagram
  participant FE as frontend
  participant API as war-api
  participant R as Redis
  participant B as war-benchmark
  participant DB as PostgreSQL

  FE->>API: POST /v1/benchmarks { gameCount, players }
  API->>DB: benchmark status=queued
  API->>R: job simulate.batch
  API-->>FE: 202 { benchmarkId }
  B->>R: consume job
  B->>B: N partidas (engine Python)
  B->>API: POST /v1/internal/benchmarks/{id}/complete
  API->>DB: results
  FE->>API: GET /v1/benchmarks/{id} (poll ou WS)
```

### Contratos compartilhados

```text
proto/
├── engine/v1/engine.proto      # State, Action, Event, Apply*
├── bots/v1/bots.proto          # Decide, BotType, DecisionLog
├── probability/v1/probability.proto
└── common/v1/common.proto      # PlayerSlot, TerritoryId, DiceRoll
```

Buf generate → cada serviço Go importa seu stub; Python benchmark importa apenas mensagens necessárias ou usa JSON fixtures.

---

## 4. Camadas Go (por serviço)

Padrão Woragis/Minecraft em **cada** serviço Go:

```text
handler/grpc  →  service  →  (repository só em war-api)
```

### war-api

| Módulo | Responsabilidade |
|--------|------------------|
| `game` | CRUD partida, orquestra engine+bots |
| `replay` | Event log, paginação |
| `player` | 6 slots, humano vs bot |
| `simulation` | Metadados: pausa, velocidade (UI) |
| `benchmark` | Criar run, status, resultados |
| `job` | Enqueue Redis |
| `ws` | Hub WebSocket por `gameId` |

### war-engine

| Módulo | Responsabilidade |
|--------|------------------|
| `state` | Territórios, exércitos, fase, turno |
| `rules` | Legal moves, vitória, eliminação |
| `battle` | Rolagem, resolução par a par |
| `events` | Geração de `Event[]` para replay |

Sem Postgres — serviço **stateless**; estado trafega no gRPC (ou snapshot compacto).

### war-bots

| Módulo | Responsabilidade |
|--------|------------------|
| `random` | Baseline |
| `ev` | Escolha por valor esperado (consulta war-probability) |
| `mcts` | MCTS leve (rollouts limitados, síncrono) |
| `decision` | Monta `DecisionLog` para UI |

### war-probability

| Módulo | Responsabilidade |
|--------|------------------|
| `battle` | P(vitória \| k×m dados) — analítico |
| `tables` | Tabelas pré-computadas |
| `montecarlo` | Amostragem rápida (Go) para validação; massa fica no Python |

---

## 5. Serviço Python — benchmark

**Pasta:** `services/war-benchmark/`

```text
war-benchmark/
├── war_benchmark/
│   ├── consumer.py           # Redis loop
│   ├── handlers/
│   │   ├── simulate_batch.py
│   │   └── montecarlo.py
│   ├── engine/               # port das regras (espelho war-engine)
│   │   ├── game.py
│   │   ├── battle.py
│   │   └── bots/             # mesmos tipos: random, ev
│   └── api_client.py         # callback war-api internal
├── tests/
│   └── conformance/          # fixtures JSON do Go
└── requirements.txt
```

| Job | Handler | Saída |
|-----|---------|-------|
| `simulate.batch` | `simulate_batch.py` | vitórias por bot, duração média, histogramas |
| `probability.montecarlo` | `montecarlo.py` | convergência P(batalha) para gráfico da aula |

**Conformidade:** `war-engine` exporta `testdata/conformance/*.json`; CI Python roda os mesmos casos.

**Por que Python no benchmark e não outro serviço Go?**

- NumPy vetorizado, notebooks Jupyter para relatório da matéria.
- Não bloqueia latência da partida ao vivo.
- Ecossistema futuro (PyTorch) no mesmo runtime.

---

## 6. Frontend

Base: [labirinto](../../../unipe/5-grafo/labirinto). **Sem `engine/` em TypeScript.**

```text
frontend/src/
├── hooks/useWarGame.ts         # WS + estado derivado dos eventos
├── api/                        # REST client → war-api
├── components/
│   ├── WarMapCanvas.tsx
│   ├── GameControls.tsx        # ▶ → ⟳ lento…turbo (controla consumo de eventos)
│   ├── LobbyPanel.tsx
│   ├── PlayerDecisionPanel.tsx
│   ├── ProbabilityLog.tsx
│   └── BenchmarkPanel.tsx
└── playback/                   # buffer de eventos, speed, step
    └── eventPlayer.ts
```

### Velocidade (lento → turbo)

O backend emite eventos o mais rápido possível (ou em lotes). O **frontend** controla ritmo de exibição — igual labirinto, mas a fonte é WS/API, não motor local.

| Modo | Comportamento |
|------|---------------|
| Pausado | Buffer cresce, nada renderiza |
| Passo | +1 evento do buffer |
| lento…turbo | `requestAnimationFrame` + `speedRef` (padrão labirinto) |
| Humano | API para de emitir até `POST .../actions` |

---

## 7. Motor do jogo e eventos

### Tipos de evento (stream)

```text
GAME_CREATED
REINFORCE_PLACED
ATTACK_DECLARED
BATTLE_ROUND             # flash vermelho; inclui pWin
BATTLE_RESOLVED
TERRITORY_CONQUERED
FORTIFY
TURN_END
BOT_DECISION             # alternatives[] para modo aula
AWAIT_HUMAN_ACTION
PLAYER_ELIMINATED
GAME_END
```

Exemplo `BOT_DECISION`:

```json
{
  "type": "BOT_DECISION",
  "turn": 12,
  "playerId": 3,
  "payload": {
    "botType": "bot_ev",
    "chosen": { "kind": "attack", "from": "brazil", "to": "argentina" },
    "alternatives": [
      { "action": "attack:brazil→argentina", "pWin": 0.58, "evDelta": 1.2, "score": 0.82 },
      { "action": "attack:brazil→peru", "pWin": 0.41, "evDelta": 0.3, "score": 0.45 }
    ]
  }
}
```

---

## 8. Bots e machine learning

### Onde roda cada bot

| Bot | Serviço | Síncrono? |
|-----|---------|-----------|
| `bot_random` | war-bots | sim |
| `bot_ev` | war-bots + war-probability | sim |
| `bot_mcts` | war-bots (rollouts leves) | sim (&lt; 200 ms) |
| benchmark com N jogos | war-benchmark (Python) | assíncrono |
| `bot_nn` (futuro) | war-benchmark ou novo `war-train` | assíncrono treino; inferência via ONNX em war-bots |

### Upgrade futuro (PyTorch)

Novo worker Python `war-train` (opcional, pós-MVP):

```text
train.rl → self-play → checkpoint.pt → ONNX → war-bots carrega
```

Não é necessário para a apresentação de Probabilidade 1.

---

## 9. HTTP, gRPC, WebSocket

### REST (war-api)

| Item | Convenção |
|------|-----------|
| Prefixo | `/v1` |
| IDs | UUID |
| JSON | camelCase |
| Erros | `{ "code", "message" }` |

```text
POST   /v1/games
GET    /v1/games/{id}
GET    /v1/games/{id}/events
POST   /v1/games/{id}/actions          # humano
POST   /v1/games/{id}/tick             # opcional: pede próximo passo (modo step server-driven)
POST   /v1/benchmarks
GET    /v1/benchmarks/{id}

WS     /v1/ws/games/{id}

POST   /v1/internal/benchmarks/{id}/complete    # X-Worker-Key
GET    /health, /ready                          # cada serviço
```

### gRPC (interno)

```text
war.engine.v1.EngineService     ApplyAction, GetState, GetLegalActions, SimulateStep
war.bots.v1.BotsService         Decide
war.probability.v1.ProbabilityService   BattleOdds, ExpectedValue, Distribution
```

---

## 10. Job types (Redis)

```json
{
  "schema_version": 1,
  "type": "simulate.batch",
  "payload": {
    "benchmarkId": "uuid",
    "gameCount": 1000,
    "players": [
      { "slot": 0, "controller": "bot_ev" },
      { "slot": 1, "controller": "bot_random" }
    ],
    "seed": 42
  }
}
```

| type | Consumer | Descrição |
|------|----------|-----------|
| `simulate.batch` | war-benchmark | N partidas, estatísticas |
| `probability.montecarlo` | war-benchmark | curva de convergência |

Fila única `war:jobs` no MVP; separar filas por tipo se necessário.

---

## 11. Layout de pastas

```text
war/
├── docs/
│   └── ARCHITECTURE.md
├── proto/                          # contratos gRPC compartilhados
├── services/
│   ├── war-api/
│   │   ├── cmd/server/main.go
│   │   ├── migrations/
│   │   └── internal/...
│   ├── war-engine/
│   │   ├── cmd/server/main.go
│   │   ├── internal/...
│   │   └── testdata/conformance/
│   ├── war-bots/
│   │   └── ...
│   ├── war-probability/
│   │   └── ...
│   └── war-benchmark/              # Python
│       ├── war_benchmark/
│       └── requirements.txt
├── frontend/
├── docker-compose.yml
├── docker-compose.dev.yml
└── Makefile                        # buf generate, up, test-all
```

**Módulo Go (monorepo ou multi-module):**

```text
github.com/woragis/war/services/war-api
github.com/woragis/war/services/war-engine
...
```

Alternativa: `go.work` na raiz ligando os 4 serviços Go.

---

## 12. Infra e docker-compose

```text
services:
  postgres:
  redis:
  war-api:         depends_on [postgres, redis, war-engine, war-bots, war-probability]
  war-engine:
  war-bots:        depends_on [war-probability]
  war-probability:
  war-benchmark:   depends_on [redis, war-api]
  frontend:        depends_on [war-api]
```

Variáveis (`.env.example`):

```env
WAR_API_ADDR=:8080
WAR_ENGINE_GRPC=war-engine:9081
WAR_BOTS_GRPC=war-bots:9082
WAR_PROBABILITY_GRPC=war-probability:9083
DATABASE_URL=postgres://...
REDIS_URL=redis://...
WORKER_API_KEY=...
```

---

## 13. O que não fazer

| Evitar | Motivo |
|--------|--------|
| Motor de jogo no frontend | Duplica regras, quebra replay |
| Um único binário Go gigante depois de definir microserviços | Mantenha limites gRPC claros desde o dia 1 |
| Benchmark síncrono no war-api | Trava API — sempre Redis |
| PyTorch no caminho crítico da partida | Só treino offline |
| Migrações em mais de um serviço | Só **war-api** |
| Minimax profundo como bot default | Não escala |

---

## 14. Roadmap

### Sprint 1 — Esqueleto

- [ ] `proto/` + `docker-compose` com 4 Go + Redis + Postgres + benchmark Python (health only)
- [ ] war-engine: batalha 3×2 + testes + fixtures
- [ ] war-probability: tabela P(batalha)
- [ ] war-api: `POST /v1/games`, health

### Sprint 2 — Partida ao vivo

- [ ] war-engine: partida completa 6 jogadores
- [ ] war-bots: random + ev
- [ ] war-api: WebSocket + replay em Postgres
- [ ] frontend: mapa + controles labirinto + WS

### Sprint 3 — Benchmark

- [ ] war-benchmark: `simulate.batch` + conformance tests
- [ ] war-api: `POST /v1/benchmarks` + internal callback
- [ ] frontend: BenchmarkPanel

### Sprint 4 — Apresentação

- [ ] Modo aula + ProbabilityLog + BOT_DECISION events
- [ ] Humano em qualquer slot
- [ ] Animação batalha (vermelho → cor vencedor)
- [ ] `probability.montecarlo` + gráfico convergência

### Futuro

- [ ] war-bots: MCTS leve
- [ ] war-train (Python/PyTorch): self-play + ONNX

---

## Referências

- [minecraft/ARCHITECTURE.md](../../../minecraft/ARCHITECTURE.md)
- [woragis/management/backend/docs/ARCHITECTURE.md](../../../woragis/management/backend/docs/ARCHITECTURE.md)
- [maquina-de-cortes/docs/ARCHITECTURE.md](../../../youtube/maquina-de-cortes/docs/ARCHITECTURE.md)
- [labirinto](../../../unipe/5-grafo/labirinto)

---

*Última atualização: junho/2026*
