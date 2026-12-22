# F1stats — client

Frontend do F1stats (React 19 + TypeScript + Vite + Tailwind v4). Visão
geral do projeto e variáveis de ambiente no [README da raiz](../README.md).

```bash
npm install
cp .env.example .env   # VITE_F1_API_BASE=http://localhost:3000/api
npm run dev            # Vite
npm run build          # tsc -b + vite build → dist/
npm run lint           # oxlint
npm run preview        # serve o build localmente
npm run probe-api      # confere se os campos que o app usa ainda existem na API
```

Sem `VITE_F1_API_BASE`, o client usa a API pública `https://f1api.dev/api`.

## Estrutura de `src/`

```
App.tsx          rotas: seasons, races/:year/:round, standings (pilotos/construtores),
                 drivers, teams, circuits, search
routes/          uma página por rota
api/             cliente HTTP, endpoints, queries do TanStack Query (com cache
                 persistido no navegador) e dados extras da Wikipedia
domain/          normalização dos dados da API, cores das equipes, traçado dos
                 circuitos, formatação
components/      layout (header com busca, footer, status strip), timing tower,
                 comparação head-to-head, gráficos, ui/ (peças genéricas)
i18n/            textos em pt-BR e en + hook useI18n
motion/          Lenis, tokens de movimento e suporte a reduced motion
theme/           tema escuro/claro
```
