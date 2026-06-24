# Fase 2 — war-probability

**Objetivo:** serviço gRPC de probabilidade analítica para batalhas War — P(vitória), distribuição de perdas, valor esperado.

**Repo:** `backend/services/war-probability`

**Estimativa:** 4–6 dias

**Depende de:** [Fase 1](./01-war-engine.md) (definição de batalha alinhada)

**Bloqueia:** Fase 3 (bot EV)

---

## Entregáveis

- [ ] Cálculo exato P(atacante vence confronto | 1d vs 1d)
- [ ] Tabelas para combinações (2v1, 3v2, 3v1, 2v2, etc.)
- [ ] `ExpectedArmiesDelta(attack, defend)` para decisão de bot
- [ ] gRPC `ProbabilityService`
- [ ] Cache em memória das tabelas (startup)
- [ ] Testes cruzados com simulação Monte Carlo (Go, N=100k)

---

## Tarefas

### 2.1 Probabilidade de um confronto 1×1

Dados de 1–6; maior vence; empate = defensor.

```go
func PAttackerWinsSingle() float64 // 15/36
```

### 2.2 Batalha completa (até 3 pares)

Abordagem: enumeração combinatória ou DP sobre resultados dos pares.

```go
type BattleOdds struct {
    PAttackerWinsBattle float64
    PDefenderHolds      float64
    ExpectedAttackerLoss float64
    ExpectedDefenderLoss float64
    DistributionLosses  map[string]float64 // "a2_d1" -> p
}

func ComputeBattleOdds(attackDice, defendDice int) BattleOdds
```

### 2.3 Tabelas pré-computadas

```go
// internal/tables/tables.go
var BattleTable map[string]BattleOdds // key: "3x2"
```

Carregar no `main()`; expor via gRPC.

### 2.4 gRPC

```protobuf
service ProbabilityService {
  rpc BattleOdds(BattleOddsRequest) returns (BattleOddsResponse);
  rpc ExpectedValue(EVRequest) returns (EVResponse);
  rpc Ping(PingRequest) returns (PingResponse);
}
```

`EVRequest`: contexto simplificado (attacker armies, defender armies, dice counts).

### 2.5 Validação Monte Carlo

```go
func TestBattleOdds_MonteCarlo(t *testing.T) {
    analytical := ComputeBattleOdds(3, 2)
    simulated := monteCarlo(3, 2, 100_000, seed)
    assert.InDelta(t, analytical.PAttackerWinsBattle, simulated, 0.01)
}
```

Útil para **slide da apresentação** (convergência).

### 2.6 Endpoint interno opcional

`POST /v1/internal/probability/montecarlo` na API (Fase 4) que enfileira job Python — ou só na Fase 6.

---

## Critérios de pronto

1. `BattleOdds(3,2)` bate com referência conhecida (literatura Risk/War).
2. Monte Carlo 100k com tolerância ±1%.
3. gRPC callable de `war-bots` em compose.
4. `docs/PROBABILITY.md` com fórmulas usadas.

---

## Commits sugeridos

```text
feat(probability): add single dice pair probability
feat(probability): add full battle odds computation
feat(probability): add precomputed lookup tables
feat(probability): add grpc ProbabilityService
test(probability): monte carlo validation
docs(probability): add formulas and references
```

---

## Próxima fase

→ [03-war-bots.md](./03-war-bots.md)
