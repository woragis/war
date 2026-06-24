# War — Probabilidade 1

Simulador do jogo **War** com bots, probabilidade explícita e visualização web — projeto acadêmico de **Probabilidade 1** (UFPB).

## Repositórios

| Submódulo | Repo | Conteúdo |
|-----------|------|----------|
| `backend/` | [war-backend](https://github.com/woragis/war-backend) | Microserviços Go + worker Python |
| `frontend/` | [war-frontend](https://github.com/woragis/war-frontend) | Next.js — visualização |

## Clone

```bash
git clone --recursive git@github.com:woragis/war.git
cd war
```

## Documentação

| Documento | Descrição |
|-----------|-----------|
| [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) | Arquitetura de microserviços |
| [docs/SUBMODULES.md](./docs/SUBMODULES.md) | Organização Git e pastas |
| [docs/PHASES.md](./docs/PHASES.md) | Roadmap consolidado |
| [docs/plans/](./docs/plans/) | Planos detalhados por fase |

## Dev (após Fase 0)

```bash
cd backend
cp .env.example .env
docker compose up

# outro terminal
cd frontend
npm install && npm run dev
```

## Stack

- **Go** — `war-api`, `war-engine`, `war-bots`, `war-probability`
- **Python** — `war-benchmark`
- **PostgreSQL**, **Redis**, **gRPC**, **WebSocket**
- **Next.js** — frontend
