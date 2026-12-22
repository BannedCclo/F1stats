# F1stats

Enciclopédia de Fórmula 1: temporadas, corridas com resultados no formato
de *timing tower*, classificações de pilotos e construtores, páginas de
pilotos, equipes e circuitos (com o traçado da pista), comparação
*head-to-head* e busca. Interface em português e inglês, com tema escuro e
claro.

| Pasta | O que é | Stack | Vercel |
|---|---|---|---|
| [`client/`](./client) | frontend (SPA) | React 19, TypeScript, Vite, Tailwind v4, TanStack Query, React Router, anime.js, Lenis | `f1stats-client` |
| [`server/`](./server) | API REST com o histórico completo da F1 | Express, PostgreSQL + Drizzle, TypeScript, Playwright | `f1stats-server` |

O `server/` é um fork do [F1api.dev](https://github.com/Rafacv23/F1-api)
(por isso o README dele é o original, em inglês), migrado para Postgres e
estendido com jobs de sincronização automática (abaixo).

## Rodando localmente

```bash
cd server && npm install && cp .env.example .env   # preencher DATABASE_URL
cd ../client && npm install && cp .env.example .env
cd ../server
npm run dev:all    # API (porta 3000) + client (Vite) juntos
```

Montagem do banco (schema e dados) em [`server/README.md`](./server/README.md#-running-locally).
O client também funciona sem API local: basta apontar `VITE_F1_API_BASE`
para `https://f1api.dev/api` (é o padrão quando a variável não existe).

### Variáveis de ambiente

| Onde | Variável | Uso |
|---|---|---|
| `server/.env` | `DATABASE_URL` | Postgres do F1stats (em produção: Neon, ver `infra-notes.md` no Workstation) |
| `server/.env` | `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` | opcionais — ligam o rate limit (`src/middleware/rateLimit.ts`) |
| `client/.env` | `VITE_F1_API_BASE` | base da API (local: `http://localhost:3000/api`) |
| GitHub Actions | secret `DATABASE_URL` | banco de produção usado pelos jobs de sync |

## Sincronização automática (GitHub Actions)

Os workflows em [`.github/workflows/`](./.github/workflows) mantêm o banco
de produção atualizado sem intervenção (todos também podem ser disparados
manualmente via `workflow_dispatch`):

| Workflow | Quando | O que faz |
|---|---|---|
| `session-sync.yml` | a cada 5 min | `check-active-sessions.js` vê se há sessão em janela de coleta; só então instala o Chromium e roda `sync-active-sessions.js` (raspa resultados com Playwright e insere) |
| `season-entities-sync.yml` | diário, 06:17 UTC | `npm run sync:season` — cadastra pilotos, equipes, circuitos e calendário novos vindos do f1api.dev |
| `season-refresh.yml` | 2×/dia de nov. a mar., 1×/dia no resto do ano | `npm run sync:season-refresh` — atualiza entidades já existentes e o grid da temporada (`season_entries`) |

Os mesmos scripts rodam localmente com `npm run sync:check`, `sync:run`,
`sync:season` e `sync:season-refresh` dentro de `server/`.
