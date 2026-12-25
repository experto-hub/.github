# Repository Instructions (`experto-hub/.github`)

## 1. Domain & Public Surface Boundary

`experto-hub/.github` owns the public GitHub organization profile (`profile/README.md` and `profile/assets/*`) displayed at `https://github.com/experto-hub`. It sits outside the Experto Hub runtime control plane (`expertoctl`) and contains zero runtime code, drivers, or deployment logic.

Because this repository is **public**:
- Never commit secrets, tokens, private endpoints, internal hostnames, private IP addresses, or internal topology details (`ADR-03`, `ADR-08`).
- Do not advertise archived repositories (`ci-images`, `experto-sandbox`, `expert-confirmations`) as active projects.

## 2. Capabilities-First Governance (`EXP-REF-009`)

- **XWiki Single Source of Truth (`xwiki-mcp`):** `ExpertoHub/Repositories/StandaloneAndRetiringRepos` and `ExpertoHub/WebHome` (never write under the admin-locked system namespace `Experto.*`).
- **OpenProject Work Tracking (`openproject-mcp`):** Track non-trivial updates under an `OP#<id>` work package in `Experto Hub` (`identifier: experto-hub`, project `id: 3`), passing explicit `lockVersion` on status transitions.

## 3. Branch & Hygiene Rules

- Write all documentation, commits, and pull requests in English.
- `main` is the sole persistent branch. Use short-lived `codex/...` branches and pull requests; never force-push.
- Before committing or opening a pull request, verify clean formatting and whitespace checks matching `.github/workflows/public-baseline.yml`:
  ```bash
  git diff --check
  ```
