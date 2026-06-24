# Organização de submódulos — War

Como estruturar repos Git para o projeto com **microserviços Go**, **worker Python** e **frontend**, seguindo o padrão já usado em [Minecraft Campus](../../../minecraft/faculdade/.gitmodules) e [Máquina de Cortes](../../../youtube/maquina-de-cortes/.gitmodules).

---

## Resumo executivo

| Repo (submódulo) | Conteúdo | Microserviço = repo separado? |
|------------------|----------|-------------------------------|
| **`war`** (umbrella) | docs, Makefile raiz, `.gitmodules` | — |
| **`war-backend`** | todos os serviços Go + Python + proto + compose | **Não** — pastas dentro de um repo |
| **`war-frontend`** | Next.js, só UI | Sim (runtime diferente) |

**Recomendação:** microserviços são **pastas** em `backend/services/`, não **submódulos Git** cada um.

---

## Por quê não um submódulo por microserviço?

| Abordagem | Prós | Contras |
|-----------|------|---------|
| **1 submódulo `backend/`** (recomendado) | Um clone, `go.work`, proto compartilhado, CI único, igual Máquina de Cortes | “Microserviço” é deploy/container, não repo |
| **1 submódulo por serviço** (5+ repos) | Versionamento independente | `git submodule update` pesado, proto drift, overkill acadêmico |
| **Tudo no umbrella sem submódulo** | Simples | Frontend e backend misturados no histórico; foge do padrão woragis |

Minecraft separa `plugin` e `bedrock` porque são **runtimes diferentes** (Java Paper, Bedrock), não porque a API Go é um microserviço.

War: 4 serviços Go + 1 worker Python = **mesmo time, mesmo compose, mesmos contratos gRPC** → um repo `war-backend`.

---

## Árvore recomendada

### Repo umbrella — `war`

```text
war/                                    # github.com/.../war (ou ufpb-...)
├── README.md                           # como clonar: git clone --recursive
├── Makefile                            # make up → cd backend && docker compose up
├── .gitmodules
├── docs/
│   ├── ARCHITECTURE.md                 # visão do sistema (produto)
│   └── SUBMODULES.md                   # este arquivo
├── backend/                            # → submodule war-backend
└── frontend/                           # → submodule war-frontend
```

**Fica no umbrella:** documentação de produto, links, Makefile fino que delega.

**Não fica no umbrella:** código de serviço, `proto/`, `migrations/`, `docker-compose` com build contexts.

### Repo `war-backend` (submódulo `backend/`)

```text
backend/
├── README.md
├── docs/                               # SERVER_LAYERS, ADRs, runbooks
├── proto/                              # contratos gRPC (buf)
├── go.work                             # liga os módulos Go
├── docker-compose.yml
├── docker-compose.dev.yml
├── .env.example
├── migrations/                         # só war-api aplica
├── scripts/
│   ├── buf-generate.sh
│   └── test-conformance.sh
└── services/
    ├── war-api/
    │   ├── go.mod
    │   ├── cmd/server/main.go
    │   └── internal/
    ├── war-engine/
    │   ├── go.mod
    │   ├── cmd/server/main.go
    │   ├── internal/
    │   └── testdata/conformance/
    ├── war-bots/
    │   ├── go.mod
    │   └── ...
    ├── war-probability/
    │   ├── go.mod
    │   └── ...
    └── war-benchmark/                  # Python — mesmo repo, pasta separada
        ├── requirements.txt
        ├── Dockerfile
        └── war_benchmark/
```

Espelha Máquina de Cortes:

```text
backend/server/     →  backend/services/war-api/
backend/worker/     →  backend/services/war-benchmark/
```

### Repo `war-frontend` (submódulo `frontend/`)

```text
frontend/
├── package.json
├── src/ ou app/                        # Next.js App Router
├── ...
└── README.md
```

Sem motor de jogo. Consome `war-api` via REST + WebSocket.

---

## `.gitmodules` alvo

```ini
[submodule "backend"]
	path = backend
	url = git@github.com:woragis/war-backend.git

[submodule "frontend"]
	path = frontend
	url = git@github.com:woragis/war-frontend.git
```

**Não adicionar** (por enquanto):

```ini
# evitar no MVP
[submodule "backend/services/war-engine"]
[submodule "proto"]
[submodule "workers"]
```

---

## O que vive onde — checklist

| Artefato | Umbrella `war/` | `war-backend` | `war-frontend` |
|----------|-----------------|---------------|----------------|
| ARCHITECTURE.md (produto) | ✅ | link | — |
| ADRs / layers Go | — | ✅ `backend/docs/` | — |
| `proto/*.proto` | — | ✅ | — |
| `go.work` | — | ✅ | — |
| `migrations/` | — | ✅ | — |
| `docker-compose.yml` | — | ✅ | — |
| Dockerfiles por serviço | — | ✅ em cada `services/*` | ✅ |
| CI workflow Go | — | ✅ `.github/workflows/` | — |
| CI workflow frontend | — | — | ✅ |
| OpenAPI / WS docs | — | ✅ (gerado ou em docs) | tipos TS opcionais |

---

## Módulos Go (`go.mod`)

Um módulo por serviço, ligados por `go.work`:

```text
# backend/go.work
use (
    ./services/war-api
    ./services/war-engine
    ./services/war-bots
    ./services/war-probability
)
```

Pacote compartilhado (se precisar) — **dentro do mesmo repo**, não submodule:

```text
backend/pkg/warcore/          # tipos puros, helpers (sem HTTP)
# ou
backend/services/war-engine/pkg/  # export só via gRPC, sem import cruzado
```

**Regra:** serviços não importam `internal/` um do outro. Só `proto` gerado + eventual `pkg/warcore` mínimo.

---

## Python (`war-benchmark`) dentro ou fora do `backend`?

| Opção | Quando |
|-------|--------|
| **`backend/services/war-benchmark/`** (recomendado) | Mesmo compose, mesmo CI, fixtures com `war-engine` |
| Submódulo `war-benchmark` separado | Time diferente ou release muito independente |
| Pasta `workers/` no umbrella | Evitar — quebra padrão woragis |

Futuro `war-train` (PyTorch): nova pasta `backend/services/war-train/`, mesmo repo.

---

## `docker-compose` — só no backend

```yaml
# backend/docker-compose.yml
services:
  postgres:
  redis:
  war-api:
    build: ./services/war-api
  war-engine:
    build: ./services/war-engine
  war-bots:
    build: ./services/war-bots
  war-probability:
    build: ./services/war-probability
  war-benchmark:
    build: ./services/war-benchmark
  # frontend opcional em dev:
  # war-frontend:
  #   build: ../frontend   # context fora do submodule — ver nota abaixo
```

**Dev com frontend:** rodar `npm run dev` no submodule `frontend/` apontando para `localhost:8080`, ou compose com `context: ../frontend` se o compose rodar a partir do umbrella (menos comum).

---

## Fluxo de clone e dev

```bash
git clone --recursive git@github.com:.../war.git
cd war/backend
cp .env.example .env
docker compose up

# outro terminal
cd war/frontend
npm install && npm run dev
```

---

## Quando extrair um segundo submódulo backend

Só considere novo repo Git se:

1. **Runtime diferente** e ciclo de vida isolado (ex.: plugin Java — caso Minecraft).
2. **Dependências pesadas** que poluem o clone (ex.: CUDA/PyTorch gigante) — aí `war-train` pode virar repo próprio.
3. **Outro time** com permissões de merge separadas.

Até lá: **um `war-backend` com N pastas `services/`**.

---

## Comparação com projetos de referência

| Projeto | Submódulos umbrella | Backend interno |
|---------|---------------------|-----------------|
| Minecraft Campus | backend, frontend, plugin, bedrock | `server/` Go monolítico |
| Máquina de Cortes | backend, frontend | `server/` + `worker/` Python |
| **War (plano)** | backend, frontend | `services/war-*` (4 Go + 1 Python) |

War tem mais **bins** que CampusWorld, mas o **granularidade Git** é a mesma da Máquina de Cortes: um backend, vários processos.

---

## Decisões em aberto

1. **Org GitHub:** `woragis/war-*` (atual) vs `ufpb/war-*` para entrega acadêmica.
2. **Frontend:** manter Next.js (já scaffolded) vs migrar para Vite como labirinto — afeta só `war-frontend`, não estrutura de submódulos.
3. **CI:** pipeline único em `war-backend` que testa todos os `services/*` vs workflow por pasta.

---

*Última atualização: junho/2026*
