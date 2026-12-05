# Habitat — Current State

> Canonical restart point. Read this before making a material change.

**Last reconciled:** 2026-12-05 (production commit `241b9d0b842171367026e871c91cb214f28f1934`; current source branch `main` is newer)  
**Repository:** `buttercode101/Habitat`  
**Default branch:** `main`  
**Package version:** `1.3.0`  
**Python:** `>=3.10`  
**Runtime dependencies:** none; optional Ed25519 signing dependency  
**License:** MIT


## Reconciliation — 2026-11-27

### Current production and user workflows

- Production: `https://habitat-za.vercel.app`, Vercel deployment `dpl_Gip93uMahAsLJdZhApT5VETgETrf`, source commit `241b9d0b842171367026e871c91cb214f28f1934` — **READY**. This is behind current `main`; the newer dependency merges have not reached production.
- The homepage now contains a no-account local quickstart: clone/install → initialize → record explicitly labelled sample data → generate portable proof → verify with the standalone verifier.
- The dashboard and claim inspector expose an in-place verification action for backend-backed claims. The UI reports the verifier's actual verdict, ledger response and digest; it does not infer success when no verdict is returned.
- When the hosted backend is unavailable, the dashboard explicitly switches to demo mode and identifies the checked-in proof as sample data. The hosted deployment is still a presentation/demo surface, not a hosted evidence service.
- The proof inspector's browser workflow was exercised end to end: digest match, simulated tampering → mismatch, reset → restored digest, and JSON download.
- Browser QA on production: 4 routes × 8 widths (320, 360, 375, 390, 430, 768, 1024, 1440) — 32/32 without horizontal overflow. Quickstart clipboard, mobile navigation and reduced-motion behavior passed; no browser runtime errors.
- Current local Python suite: 107 passed, 5 skipped. Next.js production build and TypeScript checks pass. GitHub Actions test and web workflows passed for the final responsive-fix PR.

### Current limitations — still explicit

- No persistent hosted Habitat backend is deployed. The live dashboard's demo fallback is not live agent telemetry.
- Hosted claim verification requires a configured Habitat service; without it, the API proxy correctly reports the backend as unavailable.
- Authentication, persistent hosted operations, operational runbooks and a production service SLA are not claimed.
- A valid proof establishes structural validity, content integrity and internal consistency only to the extent checked by the verifier. It does not independently establish publisher trust or external-world truth.

## What Habitat is today

Habitat is a local-first supervision and accountability runtime for autonomous agents. It records structured agent/job activity, maintains a trusted local ledger, correlates claims to runs, evaluates evidence and policy, raises supervision signals, and exports portable proof bundles for independent verification.

The current product is **Habitat**. Forge / project-truth-layer remains a product hypothesis discovered during validation; it is **not shipped functionality**.

## Verified live state

- `main` is the default branch and the repository is public and unarchived.
- `https://habitat-za.vercel.app` was browser-verified after the repository became public.
- Landing, dashboard, proof interaction, tamper simulation, reset, JSON download, responsive behavior and the GitHub CTA were exercised successfully.
- The GitHub CTA reaches the public canonical repository.
- GitHub Actions on commit `aa1a6f25fd8a6f970e8b40f540d4c44d24ee37d9` passed on Python 3.10, 3.11, 3.12, 3.13 and dependency audit.
- The dashboard explicitly discloses that the live backend is unavailable and falls back to checked-in demo proof; it is not presented as live backend data.

## 10× integration boundary

- optional local external tip anchoring via `habitat.anchor`
- Hermes bridge/adapter is production-shaped but not claimed live until exercised against a real Hermes installation
- reusable evidence-policy presets
- read-only AgentScope proof source/integration guidance
- proof + optional tip verification workflows
- monetization material remains hypothesis, not traction

## Reconciliation finding

The live verification did not exercise the Evidence archive route. Repository inspection then found that the previous public archive contained stale/mislabeled proof paths: multiple paths pointed to identical payloads whose claim/run identity belonged to a different project. The previous “22 proofs / 8 projects” presentation was therefore not safe to claim as evidence.

The public Evidence surface and manifest have now been narrowed to the two artifacts whose checked-in path, run ID and claim were directly reconciled during this pass. The remaining historical proof paths are deliberately excluded rather than relabeled or replaced with invented evidence.

## Assurance boundary

The verifier distinguishes structural validity, content integrity, internal consistency, signature presence/cryptographic validity, publisher trust, and external-world truth. A cryptographically valid signature is not automatically publisher-trusted.

## Current gate

The corrected Evidence route and manifest have been independently browser-verified, and the current CI matrix is green on Python 3.10–3.13 plus dependency audit. The reproducible project-state workflow is now documented in `PROJECT_STATE.md` and `HANDOFF.md`.

## Final phase (2026-11-08) — QA + verdict

- **QA re-run on `2194d58`:** `python3.13 -m pytest -q` → **116 passed**; `examples/prove_run.py` → **Standalone verification: VALID**; fresh-DB smoke (`init → demo → prove --run-id run-42 → tools/verify_proof.py`) → **VALID, exit 0 throughout**. The UX_AUDIT headline first-run defect (README prove on a fresh DB) is fixed via `habitat demo` and re-verified.
- **Verdict (see `RELEASE_VERDICT.md`): NOT READY as a production evidence service (73/100); READY as a library + CLI + demo site.** All phases (PRODUCT_IDENTITY, COMPETITIVE_BENCHMARK, UX_AUDIT, DESIGN_SYSTEM) and the five-perspective `INDEPENDENT_REVIEW.md` converge on this.
- **Monetization (see `MONETIZATION.md`): hypothesis only.** No pricing, revenue, or traction claimed; dev-tool adoption first, transactional trust-events as the ranked hypothesis, seat SaaS deprioritized (D-013).
- **Demo labelling audited:** `sample: true` travels inside `proof.json`; dashboard demo fallback and `UNVERIFIED` Rosendäl card remain disclosed. No service claims added in this phase.
- Phase docs added: `MONETIZATION.md`, `INDEPENDENT_REVIEW.md`, `RELEASE_VERDICT.md` (+ untracked Phase 1–4 set committed alongside).

## Remaining validation

The Truth Layer experiments remain deliberately open: cold takeover, truth decay, agent switching, broken-project rescue, and buyer/economic-value testing. They are not product features and must not be described as completed until executed with recorded evidence.

## Anti-drift rule

> **Never make the project look more complete than it actually is.**

No fake functionality, metrics, verification, security claims, or undocumented assumptions.

## Maintenance update — 5 December 2026

- Merged the reviewed Next.js patch update from 16.4.5 to 16.4.6 in commit `0f87b8c3e9b2e0c22118ea450d6133cfdd6ea8ec` (PR #24).
- The PR's Python test and web-build workflows passed, and its Vercel preview reached READY.
- The post-merge Vercel production deployment was rate-limited by the account's daily deployment cap. Do not assume the production site is running the updated dependency until a later deployment is verified.
- The separate `@types/node` 24→26 development-dependency update was merged as PR #25 (`e8d833e`). Its Python and web CI workflows passed on the merge commit.
- A React/React DOM 19.3.1 pair update is under review in PR #14. The initial one-sided Dependabot update failed npm peer resolution; the branch now updates both packages together and all Python/web CI checks pass. A preview deployment for the exact PR head does not exist. An explicit Vercel deployment attempt returned HTTP 402 (`api-deployments-free-per-day`, retry after 24 hours); the PR remains unmerged and production remains on commit `241b9d0`.
- Closed stale Dependabot PRs #10 and #11: the existing `cryptography` and `setuptools` lower-bound ranges already admit the newer compatible releases, so those metadata-only bumps were redundant.
- AgentScope's vendored Habitat runtime remains at `b823836d826a73f1edcea3ff0c5b7ba7399a6219`. The inspected Habitat changes through `241b9d0b842171367026e871c91cb214f28f1934` did not modify vendored runtime source, so no runtime vendor sync is required by this update.
