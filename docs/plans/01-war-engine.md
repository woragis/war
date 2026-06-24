# Fase 1 — war-engine

**Objetivo:** motor determinístico do War — mapa, turnos, reforço, ataque, batalha por dados, eliminação, geração de eventos.

**Repo:** `backend/services/war-engine`

**Estimativa:** 1–2 semanas

**Depende de:** [Fase 0](./00-foundation.md)

**Bloqueia:** Fase 2, 3, 4, 6

---

## Escopo MVP (regras)

| Incluir | Excluir (MVP) |
|---------|---------------|
| 6 jogadores, distribuição inicial | Cartas / objetivos secretos |
| Reforço por territórios (+ bônus continente opcional fase 1b) | Negociação entre jogadores |
| Ataque adjacente, até 3 dados vs 2 | Modo online ranking |
| Eliminação (0 territórios) | Variantes house rules |
| Vitória: último sobrevivente | |

---

## Entregáveis

- [ ] `internal/state` — `GameState`, territórios, exércitos, fase, turno
- [ ] `internal/map` — grafo de adjacências (mapa clássico War ou subconjunto documentado)
- [ ] `internal/battle` — rolagem, comparação par a par, perda de exércitos
- [ ] `internal/rules` — movimentos legais, validação, fim de jogo
- [ ] `internal/events` — `Event` tipado para replay
- [ ] gRPC `EngineService`: `GetState`, `ApplyAction`, `GetLegalActions`, `SimulateStep`
- [ ] `testdata/conformance/*.json` — casos exportáveis para Python
- [ ] Testes unitários: batalha, turno, conquista

---

## Tarefas

### 1.1 Modelo de estado

```go
type GamePhase string // REINFORCE, ATTACK, FORTIFY, END

type TerritoryState struct {
    ID       string
    Owner    int32  // slot 0-5, -1 none
    Armies   int32
}

type GameState struct {
    ID           string
    Turn         int32
    CurrentSlot  int32
    Phase        GamePhase
    Territories  map[string]TerritoryState
    Players      []PlayerSlot
    Eliminated   []int32
    Winner       *int32
    RNGSeed      int64
}
```

### 1.2 Mapa

- JSON estático `internal/map/world.json` com ~42 territórios (ou Américas+África para MVP reduzido — **documentar escolha**).
- Função `Neighbors(id) []string`.
- Função `Continents()` para bônus de reforço (pode ser fase 1b).

### 1.3 Batalha

```go
type BattleRound struct {
    AttackDice  []int32
    DefendDice  []int32
    AttackerLoss int32
    DefenderLoss int32
}

func ResolveBattle(round BattleInput, rng RNG) BattleRound
func RollDice(count int, rng RNG) []int32
```

Testes com **seed fixo** para reprodutibilidade.

### 1.4 Ações

```go
type ActionKind string // PLACE_REINFORCE, ATTACK, FORTIFY, END_PHASE, END_TURN

type Action struct {
    Kind     ActionKind
    From     string
    To       string
    Count    int32
    // ...
}
```

`ApplyAction(state, action) (newState, []Event, error)`

### 1.5 Eventos (stream para UI)

```text
GAME_STARTED
REINFORCE_PLACED
ATTACK_DECLARED
BATTLE_ROUND
BATTLE_ENDED
TERRITORY_CONQUERED
PHASE_CHANGED
TURN_ENDED
PLAYER_ELIMINATED
GAME_ENDED
```

Cada evento: `seq`, `turn`, `playerId`, `payload` JSON.

### 1.6 gRPC

Implementar em `internal/grpc/server.go`:

| RPC | Descrição |
|-----|-----------|
| `NewGame(config)` | 6 slots, seed, layout inicial |
| `GetState(gameId)` | snapshot |
| `GetLegalActions(gameId)` | lista para humano/bot |
| `ApplyAction(gameId, action)` | state + events |
| `SimulateStep(gameId)` | avança 1 evento interno (bot pipeline depois) |

### 1.7 Fixtures de conformidade

```text
testdata/conformance/
├── battle_3v2_seed42.json
├── battle_2v1_all_outcomes.json
├── single_turn_attack.json
└── full_game_2_players_short.json
```

Formato:

```json
{
  "name": "battle_3v2_seed42",
  "input": { "attackArmies": 3, "defendArmies": 2, "seed": 42 },
  "expected": { "attackDice": [6,4,2], "defenderLoss": 2 }
}
```

Script `scripts/export-fixtures.sh` para CI.

### 1.8 Testes

| Pacote | Casos |
|--------|-------|
| `battle` | todos os pares de dados 1v1 |
| `rules` | ataque ilegal, reforço excessivo |
| `engine` | partida 2 jogadores termina |

---

## Critérios de pronto

1. `go test ./...` passa em `war-engine`.
2. gRPC `NewGame` + `ApplyAction` funciona via grpcurl ou teste de integração.
3. Pelo menos 5 fixtures JSON commitados.
4. Documento `services/war-engine/docs/RULES.md` descreve regras implementadas.

---

## Commits sugeridos

```text
feat(engine): add game state and territory model
feat(engine): add world map and adjacency graph
feat(engine): implement battle resolution with seeded rng
feat(engine): add action application and phase transitions
feat(engine): add event stream generation
feat(engine): add grpc EngineService
test(engine): add conformance fixtures
docs(engine): document war rules subset
```

---

## Próximas fases

→ [02-war-probability.md](./02-war-probability.md) (paralelo após battle pronto)  
→ [04-war-api.md](./04-war-api.md) (após Fase 3 ou em paralelo)
