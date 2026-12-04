# WISE-Q governance policy

## 1. Ownership

- The organisation owner is **Rob Nyari** (`robnyari`).
- **AI Whisperers** (`kyrianWVDP`) is the engineering partner and organisation admin.
- Every repository has an owning team in `CODEOWNERS`. Changes to a lane go
  through that team's review.

## 2. Read-only doctrine

No code in this organisation writes to WiseQ, Shopify, bol.com, Trengo or PostNL.
Enforcement is layered:

1. A `READ_ONLY_TOOLS` allowlist in the MCP bridge.
2. A read-only-scoped client token (`catalogue:read`, `stock:read`,
   `approvals:read`, `reports:read`).
3. A redaction pass that strips token-shaped strings from free text.

**Never add a write tool to the allowlist.** If a task appears to need a write,
stop and raise it.

## 3. Communication

`ops/policy/communication_policy.json` is the single authoritative
communications policy and is owned by Rob.

Precedence, highest first:

1. A workflow-specific prohibition beats a general permission.
2. A general permission never overrides a specific prohibition.
3. Unknown or missing state **blocks** the action.
4. Explicit human approval where required.
5. Read-only keeps working.

Every recipient of an outbound message is gated, not only the visible one. The
recipient allowlist lives in the mail module and is changed deliberately.

## 4. Decision register

Every blocking decision has exactly one owner and one deadline. It is recorded
in `wiseq-index` and mirrored in the questionnaire repository. An unanswered
decision is a blocked lane, not a default.

## 5. Phase gates

Work that reaches a live system is gated:

| Phase | Meaning | Requires |
|---|---|---|
| 0 | build | none |
| 1 | calculation and classification | correctness tests |
| 2 | shadow mode: scheduled run, durable log, internal delivery | two weeks of reproducible output |
| 3 | human-reviewed recommendations | an end-to-end run with the owner |
| 4 | controlled execution | explicit authorisation |

A monthly report is Phase 2. It is not authorised to act on its own.
