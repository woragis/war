# Fase 0 — Fundação

**Objetivo:** monorepo `war-backend` com estrutura de microserviços, contratos proto, infra Docker e healthchecks — sem regras de jogo ainda.

**Repo:** `backend/` (submódulo `war-backend`)

**Estimativa:** 2–3 dias

**Bloqueia:** todas as outras fases

---

## Entregáveis

- [ ] Estrutura `backend/services/{war-api,war-engine,war-bots,war-probability,war-benchmark}`
- [ ] `proto/` com mensagens base + buf generate
- [ ] `go.work` ligando os 4 módulos Go
- [ ] `docker-compose.yml` (postgres, redis, 4 Go, benchmark Python)
- [ ] Cada serviço Go: `GET /health` ou gRPC health
- [ ] `.env.example`, `Makefile`, `README.md` no backend
- [ ] CI mínimo: `go test ./...` (mesmo vazio)

---

## Tarefas

### 0.1 Estrutura de pastas

```text
backend/
├── proto/
│   ├── buf.yaml
│   └── war/
│       ├── common/v1/common.proto
│       ├── engine/v1/engine.proto      # stubs mínimos
│       ├── bots/v1/bots.proto
│       └── probability/v1/probability.proto
├── go.work
├── docker-compose.yml
├── docker-compose.dev.yml
├── .env.example
├── Makefile
├── migrations/                         # vazio até Fase 4
├── scripts/
│   └── buf-generate.sh
└── services/
    ├── war-api/
    │   ├── Dockerfile
    │   ├── go.mod
    │   └── cmd/server/main.go
    ├── war-engine/
    ├── war-bots/
    ├── war-probability/
    └── war-benchmark/
        ├── Dockerfile
        ├── requirements.txt
        └── war_benchmark/__main__.py
```

### 0.2 Módulos Go

```text
module github.com/woragis/war-backend/services/war-api
module github.com/woragis/war-backend/services/war-engine
module github.com/woragis/war-backend/services/war-bots
module github.com/woragis/war-backend/services/war-probability
```

`go.work`:

```go
go 1.22

use (
    ./services/war-api
    ./services/war-engine
    ./services/war-bots
    ./services/war-probability
)
```

### 0.3 Proto mínimo (`common.proto`)

```protobuf
message PlayerSlot {
  int32 slot = 1;
  string controller = 2;  // human | bot_random | bot_ev | bot_mcts
  string display_name = 3;
}

message TerritoryId {
  string id = 1;
}
```

Serviços com RPC `Ping` até implementação real.

### 0.4 Docker Compose

| Serviço | Porta | Build |
|---------|-------|-------|
| postgres | 5432 | imagem |
| redis | 6379 | imagem |
| war-api | 8080 | `./services/war-api` |
| war-engine | 9081 | `./services/war-engine` |
| war-bots | 9082 | `./services/war-bots` |
| war-probability | 9083 | `./services/war-probability` |
| war-benchmark | — | `./services/war-benchmark` |

`war-api` `depends_on`: postgres, redis, engine, bots, probability.

### 0.5 Makefile (backend)

```makefile
up:        docker compose up -d --build
down:      docker compose down
proto:     ./scripts/buf-generate.sh
test:      go work sync && go test ./...
logs:      docker compose logs -f
```

### 0.6 war-benchmark esqueleto Python

```python
# war_benchmark/consumer.py — loop Redis stub ou sleep + log
# requirements: redis, httpx, numpy
```

Consumer conecta Redis; imprime "ready"; sem handler real até Fase 6.

### 0.7 CI (`.github/workflows/backend-ci.yml`)

- `go work sync`
- `buf lint` (se buf configurado)
- `go test ./...` em cada service
- `docker compose build` (opcional)

---

## Critérios de pronto

1. `make up` sobe todos os containers sem crash loop.
2. `curl localhost:8080/health` → 200.
3. `buf generate` produz stubs em cada serviço Go.
4. README do backend documenta variáveis de ambiente.

---

## Commits sugeridos

```text
feat(backend): add services folder structure and go.work
feat(proto): add buf config and common message types
feat(docker): add compose with postgres redis and services
feat(ci): add backend github workflow
docs(backend): add README and env example
```

---

## Próxima fase

→ [01-war-engine.md](./01-war-engine.md)
