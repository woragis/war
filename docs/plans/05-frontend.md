# Fase 5 — frontend

**Objetivo:** UI de visualização — mapa War, controles estilo labirinto, WebSocket, lobby 6 slots, playback de eventos.

**Repo:** `frontend/` (submódulo `war-frontend`)

**Estimativa:** 1–2 semanas

**Depende de:** [Fase 4](./04-war-api.md) (API + WS estáveis)

**Bloqueia:** Fase 7 (polish)

---

## Entregáveis

- [ ] Cliente REST + WebSocket para `war-api`
- [ ] `LobbyPanel` — 6 slots (humano / bot_random / bot_ev)
- [ ] `WarMapCanvas` — SVG ou Canvas, cores por jogador
- [ ] `GameControls` — ▶ pausar, → passo, ⟳ reset, lento…turbo
- [ ] `eventPlayer` — buffer + velocidade (padrão `useMazeSolver`)
- [ ] `ProbabilityLog` — scroll de eventos
- [ ] Layout responsivo, tema escuro (labirinto)

---

## Tarefas

### 5.1 API client

```text
src/lib/api/
├── client.ts       # fetch wrapper, base URL env
├── games.ts        # create, get, start, action
└── ws.ts           # WebSocket hook
```

```env
NEXT_PUBLIC_WAR_API_URL=http://localhost:8080
```

### 5.2 Hook `useWarGame`

Espelho de `useMazeSolver`:

| Estado | Uso |
|--------|-----|
| `speed` | SPEED_OPTIONS: 80 lento, 30 médio, 8 rápido, 1 turbo |
| `isRunning` | Simulação ativa |
| `events` | Buffer do WS |
| `displayIndex` | Evento visível (playback) |
| `lessonMode` | Painel lateral expandido |

```typescript
export const SPEED_OPTIONS = [
  { value: 80, label: 'lento' },
  { value: 30, label: 'médio' },
  { value: 8, label: 'rápido' },
  { value: 1, label: 'turbo' },
] as const
```

### 5.3 WarMapCanvas

Estados visuais por território:

| Estado | Cor |
|--------|-----|
| normal | cor do `owner` |
| selected | borda branca |
| contested | flash vermelho (`tick % 2`) |
| conquering | transição para cor vencedor |

Dados do mapa: `public/map/world.json` (cópia ou fetch da API).

### 5.4 LobbyPanel

```text
Slot 0: [bot_ev ▼]
Slot 1: [bot_random ▼]
...
Slot 5: [humano ▼]
[ Criar partida ]
```

### 5.5 GameControls

Copiar padrão visual de `labirinto/src/App.tsx`:

- `speed-group` com botões
- ▶ Iniciar / Pausar
- → Passo
- ⟳ Nova partida

### 5.6 ProbabilityLog

Linha por evento:

```text
T12 · Bot EV · atacou Argentina←Brasil · P(win)=58% · 6,4,3 vs 5,2
```

Expandir `BOT_DECISION` no modo aula.

### 5.7 Páginas Next.js

```text
app/
├── page.tsx              # lobby + jogo
├── game/[id]/page.tsx    # partida direta por URL
└── layout.tsx
```

### 5.8 Sem motor local

**Proibido** `src/engine/` com regras. Apenas `playback/` e tipos espelhando eventos da API.

---

## Critérios de pronto

1. Criar partida 6 bots → mapa anima até fim.
2. Velocidade turbo vs lento visivelmente diferentes.
3. Passo avança 1 evento.
4. Humano: UI mostra ações legais e envia `POST actions`.

---

## Commits sugeridos

```text
feat(frontend): add api client and websocket hook
feat(frontend): add lobby panel with six slots
feat(frontend): add war map canvas with territory colors
feat(frontend): add game controls and speed options
feat(frontend): add event player and probability log
```

---

## Próximas fases

→ [06-war-benchmark.md](./06-war-benchmark.md) (paralelo possível)  
→ [07-presentation.md](./07-presentation.md)
