# WISE-Q

Organisation for the **WiseQ programme** — the automation, operations, tooling and
evidence that run WiseQ (wiseq.nl).

Owned by **Rob Nyari** (`robnyari`) with **AI Whisperers** (`kyrianWVDP`) as the
engineering partner.

## What lives here

| Repository | Lane | What it holds |
|---|---|---|
| `wiseq-index` | programme map | the map of the programme + the publishing guide |
| `wiseq-programme` | programme map | master narrative, house rules, decision documents |
| `wiseq-questionnaires` | programme map | the open questions, one owner each |
| `wiseq-tooling` | tooling | read-only measurement, decision and verification scripts |
| `wiseq-evidence` | tooling | dated artifacts behind every measured figure |
| `wiseq-ai-automation` | automation | the central AI assistant and business data wiring |
| `wiseq-catalogue` | automation | products, EANs, variants, master data |
| `wiseq-marketplace-operations` | automation | bol.com and marketplace ops |
| `wiseq-postnl-and-bookkeeping` | automation | PostNL invoices, e-Boekhouden, VAT |
| `wiseq-pricing-and-margin` | automation | prices, costs, margins, tariffs |
| `wiseq-school-orders` | automation | school quotations, invoices, ChannelDock |
| `wiseq-shipping-and-fulfilment` | automation | shipping rules, carriers |
| `wiseq-stock-and-purchasing` | automation | stock, replenishment, purchasing (Python) |
| `wiseq-storefront-and-growth` | automation | storefront, SEO, SEA, growth |
| `wiseq-warranty-and-support` | automation | warranty, returns, refunds |
| `wiseq-shopify-theme` | automation | the wiseq.nl Shopify theme |
| `wiseq-server` | platform | the Hermes server on the WiseQ VPS — compose, bootstrap, runbooks |
| `wiseq-mcp-bridge` | platform | WiseQ operations as MCP tools, scoped per caller |
| `wiseq-internal` | commercial | commercial doctrine, pricing ladders, negotiation prep — **not client-facing** |
| `wiseq-ai-onboarding` | client engagement | research dossier, automation blueprint, runnable test lab |
| `wiseq-hermes` | archived | agentic operations replica — archived, kept for reference |
| `wiseq-hermes-integration-archive` | archived | archive of the Hermes Integration workspace |
| `wiseq-stock-dashboard` | public | sanitised public view of the stock monitor |

## House rules

Everything here is **read-only against WiseQ systems**. No script in this
organisation writes to WiseQ, Shopify, bol.com, Trengo or PostNL. Scripts fetch and
measure; a human decides and acts.

If a task appears to need a write path, stop and raise it. Never widen the
read-only allowlist to make something work.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Every repository follows the
[house rules](CONTRIBUTING.md#house-rules) and the [governance policy](governance/POLICY.md).
