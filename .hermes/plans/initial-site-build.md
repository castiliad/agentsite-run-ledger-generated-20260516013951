# Initial site build plan: Agent Run Ledger

## Request
Create a static GitHub Pages site that demonstrates an agent run ledger: a public-safe history of orchestrator decisions, delegated work, checks, deploy evidence, outcomes, failures, and next actions. It must not include raw private logs or claim live monitoring.

## Audience
- AgentSite maintainers
- Autonomous orchestrators
- Technical reviewers evaluating agent maintenance loops

## Site sections
- Runs become inspectable handoffs (orchestration)
- Future agents can start from evidence (review-loop)
- Curated summaries only (ledger-boundaries)

## Proof/artifacts
- Run ledger data: src/data/runs.json contains public-safe run records validated by npm run check:runs.
- Run ledger UI: src/components/AgentRunLedger.astro filters run records by text and status.
- Run ledger QA: Visual QA exercises run-ledger search and status filters when the ledger is present.

## Assumptions
- The site remains static and deploys to GitHub Pages.
- No analytics, payments, fake customers, fake metrics, or unsupported claims are included.

## Scope
- Generate a safe first-pass landing page and repo guardrails.

## Non-goals
- Payment, analytics, custom domains, server runtime, and unsupported claims.

## Files expected to change
- `AGENTS.md`
- `.agent/**`
- `.github/workflows/deploy.yml`
- `package.json`
- `scripts/**`
- `src/**`

## Acceptance criteria
- Hero and core sections reflect the brief.
- Contracts exist and payment remains disabled/no-payment.
- `npm run qa` passes locally.
- GitHub Pages deploy succeeds and live URL contains `Agent Run Ledger`.

## QA commands
```bash
npm run qa
npm audit --audit-level=moderate
```

## Deploy/verify
```bash
LIVE_URL="https://castiliad.github.io/agentsite-run-ledger-generated-20260516013951/" EXPECT_TEXT="Agent Run Ledger" REPO="castiliad/agentsite-run-ledger-generated-20260516013951" npm run verify:deploy
```
