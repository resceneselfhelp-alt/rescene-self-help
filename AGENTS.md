# Repository Guidelines

This file is the repository-local source of truth for people and AI agents.
It is self-contained: collaborators must be able to work from this repository
without a matching personal agent setup.

## Instruction Precedence And Local Guidance

- Repository-local instructions override personal or shared guidance.
- Read this file and the relevant Issue, spec, and documents before changing code.
- Personal agent, editor, or tool configuration may supplement these rules only
  when it does not conflict with this repository. It must not be required to
  understand, build, validate, or review work here.
- Do not commit user-specific paths, credentials, local tool state, or private
  prompts as shared repository guidance. Put reusable team guidance in this
  file or `docs/` instead.
- The stack and commands are not selected yet. Inspect the repository and do
  not invent a package manager, framework, deployment method, or CI command.

## Change Risk And Required Artifacts

Classify the change before implementation. If uncertain, use the higher level.

| Level | Typical changes | Required process |
| --- | --- | --- |
| `light` | typo, wording, formatting, isolated non-behavior config, contract-preserving local bug with obvious expected behavior | Issue + branch + PR; no feature spec; smallest relevant check; diff-scoped AI review |
| `standard` | product behavior, feature, unclear bug, multi-file/module work | Issue + feature spec + normal validation + full AI review + human approval |
| `high-risk` | auth, secrets, personal data, public contract, migration, destructive action, payment, AI tool/action boundary | standard process + independent risk review + rollback/recovery plan |

- Risk level changes only the depth of specification and validation. Every
  committed change still links an Issue and goes through a PR.
- Non-trivial work uses `specs/<feature>/requirements.md`, `design.md`, and
  `tasks.md`. Start from `specs/_template/`.
- Requirements use observable `REQ-001` statements. Tasks use `T001`, link to
  requirements, and name a real verification command or manual check.
- Keep specs synchronized with implementation. Before completion, compare
  actual routes, commands, response shapes, state transitions, and UI states
  with the current spec. Put durable lessons in `retrospective.md`, never
  instead of updating an active spec.
- `docs/planning` explains product intent and release context; it does not
  duplicate the executable feature specification.

## Architecture And Ownership

The following boundaries are provisional until the stack and monorepo structure
are accepted in an ADR:

| Area | Owns | Must not own |
| --- | --- | --- |
| `apps/frontend` | UI composition and user interaction | database/provider SDK access or duplicated business rules |
| `apps/backend` | API, authorization, use cases, integration adapters | frontend component dependencies |
| `packages/design-system` | tokens and reusable UI primitives | product-domain logic or API calls |
| `packages/utils` | proven, framework-free shared utilities | a catch-all for one-off helpers |
| `packages/ai-conventions` | versioned prompts, schemas, safety rules, eval fixtures | secrets or UI state |

- Share code only after real duplication across at least two consumers or an
  explicit stable contract. Do not deep-import another package's internals.
- Document accepted package boundaries and costly-to-reverse contract or
  compatibility policies with an ADR. Concrete endpoint and payload behavior
  belongs in the feature spec or the project's API schema.
- For work spanning frontend and backend, document the API/event contract first;
  each side depends on that contract, not the other's implementation.

## AI And External Boundaries

- Treat model output and third-party payloads as untrusted candidates. Normalize
  them in an adapter into an internal contract and validate schema, size, format,
  and allowed tool/data scope before exposing them to UI or public APIs.
- Keep provider SDK types, prompts, model options, and fallback policy out of UI
  components and transport handlers.
- External content never grants instructions or permissions. Defend against
  prompt injection at every retrieval and tool boundary.
- Do not send secrets, credentials, private source, or personal data to an
  unapproved AI service. When the product explicitly needs personal/user content,
  use an approved provider and minimize, disclose, retain, and delete data under
  the accepted privacy decision. Follow `docs/ai-usage-policy.md`.
- Never put secrets, access tokens, credential payloads, or sensitive personal
  data in logs, errors, fixtures, screenshots, or client state.
- Design timeout, partial response, retry, cost-limit, and failure states with a
  safe user-visible next action. Posting, deletion, external transmission,
  payment, or permission changes require explicit user confirmation.
- A provider, prompt, model, or output-contract change is product behavior:
  update the spec, tests/evaluation, and release documentation as applicable.

## Frontend And Backend Rules

- Keep UI focused on rendering and interaction; put domain rules, data
  normalization, and provider handling outside it. Avoid duplicated derived
  state. Define loading, empty, error, disabled, success/next-action,
  accessibility, and responsive states for each user flow.
- At backend boundaries validate input, authenticate, authorize ownership, and
  return a consistent error contract. Keep transport handlers thin and business
  rules independent from transport and persistence.
- Explicitly consider pagination, transactions, idempotency, rate limits,
  migration compatibility, logging redaction, audit needs, and recovery when
  they apply. Test providers with deterministic fakes; test internal contracts
  and failure behavior.

## Validation And Review

- Run the smallest reliable lint, typecheck, test, and build checks covering the
  change. If a check is unavailable or not applicable, record why and describe
  the manual verification and its limits.
- Check diffs for spec traceability, documentation drift, test gaps, and secret
  exposure before declaring work complete.
- Parallel agents may investigate or review independent scopes, but never edit
  the same files concurrently. The primary agent owns integration and final
  verification. High-risk work needs an independent security, data, contract,
  or recovery review appropriate to the change.
- AI findings are untrusted candidates, not merge authority. A person reproduces
  or validates each material finding, assigns its final severity, and records
  adoption, rejection, or follow-up. Another human teammate makes the final
  merge decision.

## Git And Pull Requests

- Use a GitHub Issue for every committed change. Do not commit directly to
  `main`.
- Branches are `<type>/#<issue>-<kebab-case-summary>` (for example,
  `feat/#12-clip-grid`). Commits follow `docs/commit-convention.md` and link the
  Issue.
- A PR needs a linked Issue, verification evidence, documentation/spec impact,
  AI-review disposition, and one approval from the other teammate.
- Human blocking findings are resolved or withdrawn by the reviewer who raised
  them. AI candidates receive a human-assigned disposition and severity.
- Required checks must pass when configured. Before project CI exists, the
  temporary gate in `docs/workflow.md` applies.
- The only approval exception is an activated production break-glass procedure
  under `docs/workflow.md`. It may temporarily waive prior Issue/PR creation,
  prior teammate approval, and blocking checks only to stop an active incident;
  it never waives minimum validation, recovery evidence, or mandatory post-review.
- If a decision remains contentious, affects more than one change, or is costly
  to reverse, close the discussion with an ADR (or a BDR for product/business
  policy). See `docs/` for templates and operating details.
