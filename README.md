# OmniQuant

OmniQuant explores a design problem in market-research automation. Incoming requests and scheduled jobs need different entry points, while user preferences and journal entries need to persist across runs. This historical architecture case study shows how the prototype separated routing, agent tools and storage.

## Workflow and state boundaries

| Component | Role in the prototype |
| --- | --- |
| Request router | Telegram trigger, code steps, a conditional branch and a workflow invocation. |
| Agent workflow | Workflow trigger, LLM agent, bounded message-window component and two code tools. |
| Scheduled workflow | Schedule trigger, database helper invocation and code steps. |
| Database helper | PostgreSQL client with user creation and updates, lookup, asset-list updates, user listing and journal writes. |
| Quote helper | HTTP retrieval paths for crypto and traditional-finance data with normalized output fields. |

```mermaid
flowchart LR
  I[Incoming request] --> R[Router and conditional workflow call]
  A[Agent workflow] --> T[Model and code-tool contracts]
  S[Scheduled workflow] --> H[Database helper command]
  H --> D[User and asset state]
  J[Journal command in helper] --> D
```

Keeping command routing separate from storage makes missing-state behaviour explicit. The diagram shows the observed component boundaries. The router’s invoked target and the agent tools’ runtime paths remain unverified. The historical Telegram trading assistant described elsewhere in the portfolio has a separate evidence record.

## Verification and rights

The three exports leave activation status unspecified. Separate December runtime metadata describes inactive definitions with conditional reads, preference, watchlist or journal state, and missing-state fallbacks. The relationship between those definitions and the three exports remains unverified.

Five private offline checks exercised user lookup and crypto quote functions with in-memory stubs. They covered a present record, a missing record, empty assets, normalized quote fields and a provider error. The [synthetic inputs](examples/state-boundaries.json) illustrate those boundaries. Live n8n, PostgreSQL and market-data behavior remain unverified.

This edition contains documentation and synthetic inputs with a [rights notice](LICENSE). Mohammad Mazloom directed the project. AI assistance contributed to implementation and preparation of the case study.
