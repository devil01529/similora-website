# Similora website workstream — coordinated Android parity

Status: isolated development branch opened; no production code or deployment changed.

The Android workstream is tracked in https://github.com/devil01529/similora-update/blob/work/major-improvements-2026/docs/MAJOR_IMPROVEMENTS_EXECUTION_PLAN.md. Both projects use the branch name `work/major-improvements-2026`; changes must be reviewed together before any production release.

## Protected production boundary
- Production Cloudflare Worker and D1 remain unchanged until the full cross-platform scope passes.
- Do not run `.github/workflows/cloudflare-deploy.yml` from this branch. That workflow provisions/migrates and deploys production resources.
- Only the existing reviewed `.github/workflows/checks.yml` source checks may run during branch development.
- Do not alter live account rows, approval decisions, sessions, migration markers, or private clinical datasets.
- Use synthetic accounts and isolated test databases only.

## Work sequence
1. Map current Worker/D1 authorization, protected clinical asset delivery, browser-local case policy, and test coverage.
2. Improve responsive UI, navigation, accessibility, themes and reduced-motion behavior in coordination with the Android web layer.
3. Improve repertory search/analysis, Materia Medica navigation and case workflow without changing clinical grades, provenance or scoring semantics.
4. Validate account/session isolation, owner controls, revocation, offline/recovery behavior and privacy boundaries.
5. Coordinate shared acceptance criteria and regression coverage with the Android repository.
6. Run source, browser, responsive, backend, migration and real-device checks before a coordinated release.

## Release gate
No merge to production main and no Cloudflare deploy until all agreed Android and website changes are complete, all required tests pass, the APK upgrade is verified using its existing signing identity, and the live website has a tested rollback path. A source-check pass alone is not production approval.
