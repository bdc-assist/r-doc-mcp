# 0001: Adopting the bdc-assist image standard

Dec 2, 2026. Step 5 (templates) of `bdc-assist/ci` `STANDARD.md`. Packaging and CI, plus lockfile-only security upgrades; no application code changed.

| Choice | Why |
| --- | --- |
| CI builds and scans the image but **never pushes** (`push: false`); the caller still grants `packages: write` and `id-token: write`. | Spec: templates don't deploy, but a repo made from one starts compliant. `build-image.yml` requests those permissions, and a caller can't grant less than a called job asks for. |
| Default `CMD` serves the API (`uvicorn r_doc_mcp.api:app`, existing `GET /health`); the MCP server command is documented. | In this template `mcp_server --http` serves MCP only, with no health endpoint, and the API is a separate process. bdc-doc-mcp has since merged both into one process; backporting that is an application change. Chroma isn't process-safe: one process per DB. |
| `DB_PATH=/data` in the image; `/data` exists, owned by UID `10001`. | Read-only root; the DB lives on a mounted volume (as in bdc-doc-mcp). |
| Lockfile upgrades: `certifi` → 2026.11.20, `aiohttp` → 3.14.5 (+ `yarl` 1.25.1), `urllib3` → 2.8.0, `filelock` → 4.3.2, `oauthlib` → 4.0.1 (all transitive). | Trivy: `certifi` had a fixable CRITICAL (GHSA-6q48-6c7w-9gw2), which fails the image build; the others had fixable HIGHs. Same set as bdc-doc-mcp. Self-checks pass. |
| Ruff findings ignored per file; `.gitignore` whitelists `.dockerignore` and `.github`. | Pre-existing findings (ruff 0.17 defaults); the `/.*` rule would hide both files. |

Tested (read-only root, UID `10001`): the API's `/health` returns 200; the MCP server command serves `/mcp` and the r-assist template connects to it.
