## Cursor Cloud specific instructions

### Project structure

TruthLens (D-Fake) is a 3-component monorepo: frontend (`client/`), smart contract (`contract/`), and backend (`backend/`). See `.claude/CLAUDE.md` for full architecture details.

### Running services

| Component | Directory | Start command | Port |
|-----------|-----------|---------------|------|
| Frontend | `client/` | `yarn dev` | 3000 (HTTPS, self-signed cert) |
| Contract tests | `contract/` | `yarn test` | N/A |
| Backend | `backend/` | No source files yet — only `requirements.txt` exists | 8000 (planned) |

- The frontend dev server uses `--experimental-https` and auto-generates a self-signed certificate via mkcert on first run. When testing with `curl`, use `-sk` to skip cert validation.
- The `yarn dev` script includes `--turbopack` for fast compilation.

### Lint / test / build commands

- **Frontend lint:** `cd client && yarn lint`
- **Frontend format check:** `cd client && yarn format:check` (pre-existing formatting issues in config files; not blocking)
- **Frontend build:** `cd client && yarn build` (currently fails due to missing `lib/utils.ts` — a scaffolding gap from shadcn/ui init. The dev server still works since the main page doesn't import those components.)
- **Contract typecheck:** `cd contract && yarn typecheck`
- **Contract tests:** `cd contract && yarn test` (4 tests via Vitest)
- **Contract build:** `cd contract && yarn build`

### Docker / blockchain infrastructure

The `docker-compose.yml` at the repo root defines 3 Midnight blockchain services (node, indexer, proof server). These are only needed for on-chain operations and are not required for frontend or contract development/testing in isolation. Docker must be installed separately if full end-to-end blockchain testing is needed.

### Key gotchas

- The `backend/` directory currently has no Python source files — only `requirements.txt` and an empty `Dockerfile`. FastAPI, PyTorch, and Transformers are installed but there's no server to run yet.
- The `client/.husky/pre-commit` hook runs `cd client && yarn lint-staged`. Husky is configured from the repo root via `cd .. && husky client/.husky` (in the client's `prepare` script).
- The contract has pre-compiled Compact outputs in `contract/src/managed/`. The `compact` CLI compiler is a separate binary, not an npm package — pre-compiled outputs should be sufficient for most development.
