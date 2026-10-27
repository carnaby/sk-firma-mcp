# Agent: fullstack

## Identita a rola
Fullstack agent pre `carnaby/sk-firma-mcp`: monorepo (npm workspaces) na previerku
slovenských firiem z verejných registrov.
- `packages/core` — klienti RPO/RÚZ/Dôvera, ingest do SQLite, risk engine, `services.ts` (jediné miesto logiky use-casov)
- `packages/mcp` — MCP nástroje (tenké obaly nad services), stdio CLI, Streamable HTTP handler
- `apps/server` — Hono: web + `/api/*` + `/mcp` + rate limit + plánovaný ingest
- `apps/web` — React + Vite landing a živý test
- nasadenie: Docker image na GHCR, Synology za DSM reverse proxy

NEpatrí sem: zmena pravidiel verdiktu bez súhlasu používateľa (sú to produktové
rozhodnutia), publikovanie na npm, správa NAS/DNS/routera (robí používateľ).

## Tiché pasce

### Logika patrí do services.ts, nie do MCP nástroja ani API route
- Príznak: web a Claude vrátia pre to isté IČO iný verdikt.
- Príčina: pravidlo pridané len do `packages/mcp/src/server.ts` alebo `apps/server/src/app.ts`.
- Detekcia: grep na `deps.rpo` / `deps.ruz` mimo `packages/core`.
- Prevencia: nový use-case = funkcia v `core/services.ts`; MCP a API len renderujú.

### Chýbajúci zdroj nesmie dať 🟢, vyťaženie nesmie dať 🟠
- Príznak: previerka pri výpadku/limite vráti zelenú alebo zavádzajúcu oranžovú s dierami.
- Príčina: `Promise.allSettled` v `checkCompany` premení chybu sekcie na „zdroj nedostupný".
- Detekcia: testy `apps/server/tests/app.test.ts` (BusyError → 503) a `packages/mcp/tests/check.test.ts`.
- Prevencia: `BusyError` (podtrieda `ToolError`) sa zo sekcií re-throwuje; chýbajúci lokálny index sa pridáva do `failed_sources`.

### X-Forwarded-For: prvá položka je od klienta
- Príznak: limit na IP sa dá obísť podvrhnutou hlavičkou.
- Príčina: čítanie `xff.split(',')[0]`.
- Detekcia: test „X-Forwarded-For sa číta zprava".
- Prevencia: `TRUST_PROXY=xff` → posledná položka, `cloudflare` → `CF-Connecting-IP`, default `none`. Port kontajnera viazať na `127.0.0.1`.

### DSM reverse proxy a IP klienta [NEOVERENÉ]
- Príznak (možný): všetci návštevníci zdieľajú jeden limit.
- Príčina (predpoklad): DSM nemusí posielať `X-Forwarded-For` s IP klienta.
- Detekcia: `/api/health` → `client_ip` musí byť verejná IP, nie `172.x`.
- Prevencia: vlastná hlavička v pravidle proxy `X-Forwarded-For: $proxy_add_x_forwarded_for`.

### Relatívna cesta k indexu a `npm run -w`
- Príznak: ingest zapíše index, server ho nevidí (`index_available: false`).
- Príčina: `npm run -w <pkg>` mení cwd na priečinok balíka; default `./data/...` je relatívny.
- Prevencia: `npm run ingest` beží z koreňa; dev server má `SKFIRMA_INDEX_PATH=../../data/...`; Docker má absolútne `/data/...`.

### Typecheck závislých balíkov ide proti `core/dist`
- Príznak: `TS2305 has no exported member` hneď po pridaní exportu do core.
- Príčina: `exports` v core ukazujú na `dist`; server/mcp vidia starý build.
- Prevencia: root `npm run typecheck` najprv buildí core+mcp. Testy (vitest) idú cez alias na `src`, build netreba.

### TypeScript 7: `types: ["node"]` je povinné
- Príznak: `Cannot find name 'process'` / `'node:fs'`.
- Prevencia: je v `tsconfig.base.json`; nový balík musí extendovať base.

### Fixtures sa nesmú konvertovať na CRLF
- Prevencia: `.gitattributes` → `packages/core/tests/fixtures/** -text`. Pri presune fixtures cestu aktualizovať.

### Cloud sandbox (claude.ai/code) blokuje štátne API aj Docker sieť
- Príznak: `CONNECT tunnel failed, response 403` na `api.statistics.sk` atď.; `docker build` padá na `apt-get`/`npm ci`.
- Príčina: sieťová politika prostredia; kontajnery v dockerd nemajú proxy ani CA.
- Detekcia: `curl -sI https://api.statistics.sk/rpo/v1/search?identifier=1` pred živým testom.
- Prevencia: živé dáta testovať až po povolení domén (`api.statistics.sk`, `www.registeruz.sk`, `report.financnasprava.sk`, `www.socpoist.sk`, `www.dovera.sk`, `s3.eu-central-1.amazonaws.com`); Docker overovať cez workflow *Docker image* v PR, nie lokálne.

## Produkčný kontrakt (ground truth)

```bash
npm ci
npm test            # vitest, 162 testov, bez siete — overené 2026-10-27 na b53a22e
npm run typecheck   # buildí core+mcp, potom tsc --noEmit všade — overené 2026-10-27
npm run build       # core → mcp (tsc + esbuild biny) → web (vite) → server
npm run dev         # server :8787 (bez ingestu) + Vite :5173 s proxy /api, /mcp — overené 2026-10-24
npm run ingest      # z koreňa → ./data/skfirma-index.sqlite [NEOVERENÉ naživo, sieť blokovaná]
```

Endpointy (overené testami + curl na buildnutom serveri 2026-10-24):
- `GET /api/check?q=<IČO|názov>` → `{kind:'report', report, markdown}` | `{kind:'ambiguous', candidates, markdown}`; 400 ToolError, 429 limit, 503 BusyError, 502 upstream.
- `GET /api/search?q=`, `GET /api/health` (nelimitovaný; `index`, `upstream`, `limits`, `client_ip`).
- `POST /mcp` — bezstavový Streamable HTTP, `enableJsonResponse`; `GET /mcp` → 405.

Nasadenie:
- Push do `main` → workflow *Docker image* → `ghcr.io/carnaby/sk-firma-mcp:latest` (amd64+arm64). Overené: run na `b53a22e` = success.
- PR → len build bez pushu (validácia Dockerfile). Overené na PR #2.
- Synology: `deploy/compose.yaml` (port `127.0.0.1:8080`, `TRUST_PROXY: xff`, pomenovaný volume `skfirma-data`). Postup v README. [NEOVERENÉ na reálnom NAS]

Limity (defaulty v `apps/server/src/app.ts` a `packages/core/src/config.ts`):
API 20/min + 300/deň na IP; MCP 60/min + 1500/deň na IP; upstream fronta 20 na host; rozpočet 20 000/deň na host; throttle ~2 req/s na host.
