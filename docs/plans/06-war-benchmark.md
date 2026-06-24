# Fase 6 — war-benchmark

**Objetivo:** worker Python — `simulate.batch`, conformidade com fixtures Go, callback para API, suporte ao BenchmarkPanel.

**Repo:** `backend/services/war-benchmark`

**Estimativa:** 1 semana

**Depende de:** [Fase 1](./01-war-engine.md) (fixtures), [Fase 4](./04-war-api.md) (enqueue + callback)

---

## Entregáveis

- [ ] Consumer Redis `simulate.batch`
- [ ] Engine Python espelhando regras Go
- [ ] Testes de conformidade contra `war-engine/testdata`
- [ ] Handler `probability.montecarlo` (opcional MVP)
- [ ] `api_client` — callback `X-Worker-Key`
- [ ] Resultados: vitórias por bot, turnos médios, histogramas

---

## Tarefas

### 6.1 Estrutura Python

```text
war_benchmark/
├── __main__.py
├── consumer.py
├── config.py
├── api_client.py
├── handlers/
│   ├── simulate_batch.py
│   └── montecarlo.py
└── engine/
    ├── game.py
    ├── battle.py
    ├── map.py
    └── bots/
        ├── random_bot.py
        └── ev_bot.py
```

### 6.2 Consumer Redis

```python
def handle_job(job: dict):
    match job["type"]:
        case "simulate.batch":
            return simulate_batch(job["payload"])
        case "probability.montecarlo":
            return montecarlo(job["payload"])
```

Loop blocking com `redis.brpop` ou `redis-py` streams.

### 6.3 simulate.batch

```python
def simulate_batch(payload):
    results = {
        "gameCount": payload["gameCount"],
        "winsBySlot": defaultdict(int),
        "avgTurns": 0,
        "avgBattles": 0,
    }
    for i in range(payload["gameCount"]):
        seed = payload["seed"] + i
        winner, stats = run_full_game(payload["players"], seed)
        results["winsBySlot"][winner] += 1
        ...
    api_client.complete_benchmark(payload["benchmarkId"], results)
```

### 6.4 Engine port

- Carregar `world.json` (mesmo do Go).
- `battle.py`: mesma semântica de dados e perdas.
- RNG: `random.Random(seed)` reproduzível.

### 6.5 Conformidade

```text
tests/conformance/
├── test_battle_fixtures.py    # carrega JSON do Go via path ou submodule path
└── test_full_game_short.py
```

CI backend:

```bash
go test ./services/war-engine/... -run ExportFixtures  # gera JSON
pytest services/war-benchmark/tests/conformance/
```

Ou fixtures commitados em `backend/testdata/conformance/` compartilhado.

### 6.6 montecarlo

```python
def montecarlo(attack_dice, defend_dice, n, seed):
    # retorna série [(n, estimate)] para gráfico de convergência
```

Salvar em `benchmarks.results` ou arquivo em `/data/`.

### 6.7 Docker

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY war_benchmark ./war_benchmark
CMD ["python", "-m", "war_benchmark"]
```

Env: `REDIS_URL`, `WAR_API_URL`, `WORKER_API_KEY`.

---

## Critérios de pronto

1. `POST /v1/benchmarks` com 100 jogos → status `completed` em &lt;2 min local.
2. Conformidade: 100% fixtures de batalha passam.
3. Frontend `BenchmarkPanel` exibe gráfico de vitórias.
4. Worker sobrevive restart (job idempotente ou status check).

---

## Commits sugeridos

```text
feat(benchmark): add redis consumer skeleton
feat(benchmark): port battle and game engine to python
feat(benchmark): implement simulate.batch handler
feat(benchmark): add api callback client
test(benchmark): add conformance tests against go fixtures
feat(benchmark): add montecarlo handler
```

---

## Próxima fase

→ [07-presentation.md](./07-presentation.md)
