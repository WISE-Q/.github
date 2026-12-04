# Contributing to WISE-Q

## House rules

These are non-negotiable and apply to every repository in this organisation:

1. **Nothing writes to a production system.** Scripts fetch and measure. The only
   writes are to GitHub itself (branches, pull requests, releases) and to local
   scratch space.
2. **No live credentials in the tree.** No tokens, no passwords, no customer
   identifiers, no supplier contact details, no invoice share links. Use the
   vault; reference secrets by name only.
3. **Commercial material stays internal.** `wiseq-internal` holds commercial
   doctrine and negotiation prep. It is never quoted into a client-facing
   repository, a pull request, or a commit message.
4. **Every measured number is traceable.** A figure lands in a document or a
   dashboard only with the dated artifact that produced it in `wiseq-evidence`.
5. **The customer-contact hold is absolute.** No outbound customer
   communication from a repository, a script, or a workflow. Communication
   policy lives in `ops/policy/communication_policy.json` and is owned by Rob.

## Workflow

1. Branch off `main` with a descriptive name.
2. Open a pull request. CI runs on every push and pull request.
3. Two approvals are required on `wiseq-ai-onboarding`; one elsewhere.
4. Merge with squash. The pull request title becomes the commit subject.

## Branches

- `main` — the trunk. Always deployable.
- `platform` — long-running automation branches that do not merge into `main`.
- `archive/*` — kept for history, never built.
- `fix/*`, `feat/*`, `docs/*` — short-lived work.

## Secrets

Organisation-level secrets (`VPS_HOST`, `VPS_KEY`, `VPS_USER`) are available to
every repository. Add repository-specific secrets as repository secrets, never
as organisation secrets.
