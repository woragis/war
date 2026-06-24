# Fase 7 — Apresentação (polish)

**Objetivo:** preparar demo para Probabilidade 1 — modo aula, animações, humano em qualquer slot, compartilhar URL, conteúdo didático.

**Repos:** `frontend/`, `war-api` (eventos extras), docs umbrella

**Estimativa:** 1 semana

**Depende de:** [Fase 5](./05-frontend.md), [Fase 6](./06-war-benchmark.md)

---

## Entregáveis

- [ ] Modo aula completo (`PlayerDecisionPanel`)
- [ ] Animação batalha: vermelho → cor vencedor
- [ ] Evento `BOT_DECISION` rico no stream
- [ ] Humano em qualquer um dos 6 slots
- [ ] URL compartilhável `?gameId=` ou seed
- [ ] Slides outline / roteiro de demo em `docs/DEMO.md`
- [ ] Gráfico convergência Monte Carlo na UI
- [ ] Legenda de cores e painel “quem é quem”

---

## Tarefas

### 7.1 Modo aula

Toggle no header (labirinto `lessonMode`):

- Sidebar: `alternatives[]` do último `BOT_DECISION`
- Destaque território da ação escolhida
- Texto contextual: “Bot EV escolheu ataque com P(win)=58% porque…”

Componente `PlayerDecisionPanel` — espelho de `DataStructureView`.

### 7.2 Animações

| Evento | Animação | Duração (lento) |
|--------|----------|-----------------|
| `ATTACK_DECLARED` | pulso origem/destino | 400ms |
| `BATTLE_ROUND` | flash vermelho ambos | 600ms |
| `TERRITORY_CONQUERED` | fill cor vencedor | 500ms |

Em turbo: pular animações, aplicar estado final.

### 7.3 Painel de jogadores

```text
● J0 EV (azul)    12 territórios
● J1 Random (laranja)  8 territórios
...
```

Territórios eliminados: riscado, cinza.

### 7.4 URL share

```text
/game/{uuid}?speed=30&lesson=1
```

Ou query no lobby para reabrir benchmark id.

### 7.5 DEMO.md

Roteiro 15–20 min:

1. Probabilidade 1×1 e 3×2 (tabela + Monte Carlo ao vivo)
2. 6 bots turbo — mapa conquistando
3. Modo lento + passo — uma batalha explicada
4. Humano substitui bot 3
5. Benchmark 1000 jogos — gráfico vitórias EV vs random

### 7.6 Acessibilidade e estabilidade

- Reconnect WS com resync `GET events?since=seq`
- Loading states
- Mensagem de erro amigável se API down

### 7.7 Conteúdo Probabilidade 1

Card lateral fixo:

```text
P(atacante vence 3×2) = 0.…
Simulação 10k: 0.… (±0.01)
```

Atualizar ao selecionar batalha no log.

---

## Critérios de pronto

1. Demo completa roda em 20 min sem travar.
2. Professor entende P(batalha) olhando a tela.
3. Replay após refresh funciona.
4. `docs/DEMO.md` commitado com roteiro.

---

## Commits sugeridos

```text
feat(frontend): add lesson mode and decision panel
feat(frontend): add battle animations and player legend
feat(api): add BOT_DECISION metadata on bot turns
feat(frontend): add url share and ws reconnect
docs: add demo script for presentation
```

---

## Próxima fase (opcional)

→ [08-ml-future.md](./08-ml-future.md)
