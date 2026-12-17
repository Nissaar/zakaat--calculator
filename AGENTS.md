# AGENTS.md: Zakat Calculator

Briefing for an AI assistant opening this repo (written 2026-12-17). If code and this file disagree, the code wins; fix this file in the same change.

## Start here
- **What it is:** a web app that calculates Zakat on gold and cash savings (Hanafi benchmarks: gold and silver Nisaab, purity conversion, combined assets).
- **Stack / layout:** Vite + React + TypeScript (`src/`), `Dockerfile` for a container build, deployed as a static site on Cloudflare Pages (`pages.yml`).
- This repo is one of the owner's homelab projects (GitHub `Nissaar/<name>`). The whole homelab is documented in the private repo `Nissaar/self-hosted` (`AGENTS.md` root map, `docs/ARCHITECTURE.md`, `docs/OPERATIONS.md`); you do not need it to work here.
- **Checks before a PR (CI runs the same):** `npm ci && npm run lint && npm run build` (`lint` is `tsc --noEmit`); workflow `CI` also builds the Docker image.
- The religious calculations and benchmarks are the owner's content decisions: do not change a threshold, formula or wording without being asked.

## Rules (always)
- **No private details in this public repo or its PRs**: no server IPs or hostnames, SSH details, env-file paths, tokens, DSNs, recovery codes, tailnet names. Use placeholders. Real values live outside git.
- Stage files by name (`git status --short` first, never `git add -A`); no signature or attribution lines in commits, PRs or release notes; keep commit titles plain.
- Everything must stay free: no new paid service, no new hosted dependency without the owner's say.
- Floating image tags are the owner's decision (no pinning).
- Docs change in the same PR as the code: this file and `README.md` must stay true.
- `Mirror to GitLab` may show red: GitLab refuses the force-push to its protected branch. It says nothing about your change; do not "fix" it in code.
