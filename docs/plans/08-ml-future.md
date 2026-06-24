# Fase 8 — ML futuro (opcional)

**Objetivo:** evolução pós-apresentação — MCTS pesado, Q-learning tabular, PyTorch self-play, bot neural via ONNX.

**Repos:** `backend/services/war-bots`, `war-benchmark`, novo `war-train`

**Estimativa:** 2–4 semanas (projeto paralelo)

**Depende de:** [Fase 7](./07-presentation.md) completa

**Não bloqueia** entrega acadêmica de Probabilidade 1.

---

## Escopo

| Item | Prioridade | Onde roda |
|------|------------|-----------|
| `bot_mcts` leve (≤200 rollouts) | Alta | `war-bots` Go |
| `bot_mcts` pesado | Média | Python `simulate.mcts` job |
| Q-learning tabular | Média | `war-train` Python |
| Policy network PyTorch | Baixa | `war-train` + ONNX em `war-bots` |
| TensorFlow | Só se equipe preferir | Alternativa a PyTorch |

---

## Entregáveis

- [ ] MCTS em Go para partida ao vivo
- [ ] Job `simulate.mcts` no benchmark worker
- [ ] `war-train/` — self-play loop
- [ ] Export ONNX → inferência
- [ ] Notebook Jupyter com curva de aprendizado
- [ ] Slide “future work” (já coberto se não implementar)

---

## Tarefas

### 8.1 MCTS leve (Go)

```go
type MCTSBot struct {
    Rollouts int // default 100
    ProbabilityClient
    EngineClient // rollouts
}
```

UCB1 sobre ações de ataque; simulação aleatória até fim ou limite de turnos.

### 8.2 MCTS pesado (Python)

Job Redis `simulate.mcts` — mesma API de benchmark, 1 partida com rollouts 10k+.

### 8.3 Estado abstraído (Q-learning)

Features (não estado completo):

```text
- ratio exércitos fronteira
- territórios vizinhos inimigos
- bônus continente ameaçado
- fase do jogo normalizada
```

Tabela Q em disco; `bot_qtable` no lobby.

### 8.4 PyTorch policy network

```text
war-train/
├── train.py
├── self_play.py
├── model.py          # PolicyNet
├── export_onnx.py
└── notebooks/learning_curve.ipynb
```

Job `train.rl`:

```json
{
  "type": "train.rl",
  "payload": { "epochs": 100, "gamesPerEpoch": 50, "modelId": "uuid" }
}
```

### 8.5 Inferência ONNX

`war-bots` carrega `model.onnx` via `onnxruntime_go` ou callback para worker — ADR necessário.

### 8.6 Minimax como demo teórica

Página ou modo “minimax depth=2” mostrando explosão x^n — **não** bot de produção.

---

## Critérios de pronto

1. `bot_mcts` vence `bot_random` em benchmark 500 jogos (&gt;60% win rate).
2. Notebook mostra curva de reward (Q-learning ou RL).
3. Documentado em `docs/ML.md` sem quebrar escopo Probabilidade 1.

---

## Commits sugeridos

```text
feat(bots): implement light mcts for live games
feat(benchmark): add simulate.mcts job
feat(train): add self-play training scaffold
feat(train): add pytorch policy and onnx export
docs: add ml future work documentation
```

---

## Referências acadêmicas

- Monte Carlo Tree Search (Browne et al.)
- Risk battle probabilities (análise combinatória)
- Sutton & Barto — cap. Q-learning e policy gradient (citacao no relatório)
