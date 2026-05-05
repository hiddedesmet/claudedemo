<!--
SYNC IMPACT REPORT
==================
Version change: [template] → 1.0.0
Added sections:
  - Core Principles (5 principles fully populated)
  - Development Quality Standards (Section 2)
  - Workflow Enforcement (Section 3)
  - Governance
Modified principles:
  - [PRINCIPLE_1_NAME] → I. Architecture-First Decision Making
  - [PRINCIPLE_2_NAME] → II. Spec Traceability
  - [PRINCIPLE_3_NAME] → III. Mandatory Test Coverage (NON-NEGOTIABLE)
  - [PRINCIPLE_4_NAME] → IV. Security by Design
  - [PRINCIPLE_5_NAME] → V. Human Approval Gates
Removed sections: none
Templates requiring updates:
  ✅ .specify/templates/plan-template.md — Constitution Check section aligns with all 5 principles
  ✅ .specify/templates/spec-template.md — FR/SC traceability IDs align with Principle II
  ✅ .specify/templates/tasks-template.md — Test task phases align with Principle III
  ✅ .specify/templates/checklist-template.md — No conflicts found
Deferred TODOs: none
-->

# iasaclaudedemo Constitution

## Core Principles

### I. Architecture-First Decision Making

Architecture design MUST precede any implementation work. No code may be written
until the system design is documented, reviewed, and approved by the team.

- Every new feature or significant change MUST begin with an architectural review
  captured in `specs/[###-feature]/plan.md` before any code is authored.
- Architectural decisions MUST be explicitly justified with tradeoffs documented.
- Changes to an established architecture MUST follow the formal amendment procedure
  defined in the Governance section — ad-hoc drift is prohibited.
- If a time constraint makes pre-implementation design impractical, the team MUST
  retrospectively document the decision within 48 hours and flag it for review.

**Rationale**: Discovering architectural flaws during implementation is 10–100× more
expensive than catching them at design time. This principle protects the project from
compounding technical debt caused by "code first, think later."

### II. Spec Traceability

Every requirement MUST trace to at least one test, one implementation artifact, and
one task. Features without a specification MUST NOT be implemented.

- All requirements MUST carry IDs (e.g., `FR-001`, `SC-001`) defined in `spec.md`.
- Spec IDs MUST be referenced in: PR descriptions, commit messages, code comments
  at the relevant boundary, and task definitions in `tasks.md`.
- Code that cannot be traced to a spec ID is considered orphaned and MUST be flagged
  for removal or retroactive specification within the next sprint.
- The spec MUST be updated before implementation changes — not after.

**Rationale**: Traceability prevents feature creep, ensures nothing is built without
validated purpose, and makes auditing and regression analysis tractable.

### III. Mandatory Test Coverage (NON-NEGOTIABLE)

A minimum of 80% test coverage is a hard CI gate. No feature branch may be merged
below this threshold. Test-Driven Development (TDD) is mandatory.

- Tests MUST be written before implementation: Red → Green → Refactor.
- The failing test MUST be committed before any implementation code.
- All three test layers are required: unit, integration, and end-to-end (E2E).
- Coverage reports MUST be generated and reviewed on every PR.
- Skipping or mocking tests to inflate coverage is a governance violation.

**Rationale**: Tests are the primary mechanism for verifiable correctness. Coverage
floors prevent the accumulation of untested code paths that become maintenance
liabilities and production incidents.

### IV. Security by Design

Security MUST be considered at the architecture phase, not retrofitted. All code
touching user input, authentication, data storage, or external APIs MUST pass a
security review before merge.

- Threat modeling MUST be performed for every new data flow or trust boundary
  introduced in `plan.md`.
- All inputs MUST be validated at system boundaries using schema-based validation;
  never trust external data.
- Secrets MUST NEVER be hardcoded; environment variables or a secret manager MUST
  be used. Any exposed secret MUST be rotated immediately.
- The **security-reviewer** agent MUST be invoked before any commit touching
  authentication, authorization, user input handling, or data persistence.
- Error messages MUST NOT leak internal state, stack traces, or sensitive data.

**Rationale**: Security flaws discovered post-deployment carry regulatory, reputational,
and financial costs that dwarf the upfront cost of secure design.

### V. Human Approval Gates

All irreversible or high-blast-radius operations MUST pause for explicit human
confirmation before execution. Agents and automation MUST NEVER bypass this gate.

Irreversible operations requiring human approval include (non-exhaustive):
- Production deployments and environment promotions
- Database migrations, schema drops, and data deletions
- Force-pushes and branch deletions on shared/protected branches
- External communications (emails, Slack messages, GitHub issues/PRs)
- Billing, subscription, or permission changes on external services

Rules:
- Agents MUST surface a clear description of the action and its consequences before
  proceeding, and MUST wait for explicit confirmation (`yes`/approval token).
- Auto-accept mode (`--dangerously-skip-permissions`) is prohibited in production
  contexts.
- Approval decisions MUST be logged (who approved, what was approved, timestamp).
- A single prior approval does NOT constitute standing authorization for future
  similar actions unless explicitly granted in a durable policy document.

**Rationale**: Irreversible mistakes in production systems — lost data, unintended
communications, broken deployments — have outsized costs. Human gates provide a
minimum forcing function for conscious decision-making.

## Development Quality Standards

All code produced in this project MUST meet the following baseline standards before
being considered complete:

- **Immutability**: New objects MUST be created; existing objects MUST NOT be mutated
  in-place. Functional, immutable patterns prevent hidden side effects.
- **File size**: Files MUST remain under 800 lines; the target range is 200–400 lines.
  Large files MUST be split along feature/domain boundaries.
- **Function size**: Individual functions MUST remain under 50 lines. Functions
  exceeding this limit MUST be decomposed.
- **Error handling**: Errors MUST be handled explicitly at every level. Silent swallowing
  of errors is a violation. UI-facing messages MUST be user-friendly; server-side logs
  MUST include full context.
- **No hardcoded values**: Constants and configuration MUST be extracted; magic numbers
  and strings in business logic are prohibited.
- **Code review**: The **code-reviewer** agent MUST be invoked after every non-trivial
  code change. CRITICAL and HIGH issues MUST be resolved before merge.

## Workflow Enforcement

The following workflow MUST be followed for every feature, bug fix, or change:

1. **Spec first** — Create or update the feature spec (`/speckit-specify`) before
   writing any code. No implementation without a spec.
2. **Plan** — Run `/speckit-plan` to produce an architectural plan. The Constitution
   Check section MUST pass before Phase 0 research proceeds.
3. **Tasks** — Generate tasks with `/speckit-tasks`. Each task MUST reference its
   parent spec ID and user story.
4. **TDD** — Write failing tests first (RED), implement to green (GREEN), then refactor
   (IMPROVE). Invoke the **tdd-guide** agent to enforce this sequence.
5. **Code review** — Invoke **code-reviewer** after implementation. Invoke
   **security-reviewer** for any security-sensitive change.
6. **Human gate** — For any irreversible operation (deploy, migration, external action),
   halt and obtain explicit human confirmation as specified in Principle V.
7. **Commit** — Follow conventional commits format. All PRs include full traceability
   to spec IDs in the description.

Deviations from this workflow MUST be documented with justification and reviewed by
the team within 48 hours.

## Governance

This constitution is the highest-level authority for all engineering decisions in this
project. It supersedes personal preference, project management directives, and tooling
defaults unless those directives themselves update this document via the amendment
process below.

**Amendment procedure**:
1. Propose the change in writing, citing the principle affected and the motivation.
2. Obtain review from at least one other contributor (or the project owner if solo).
3. Update this document via a dedicated commit with message type `docs:`.
4. Increment the version following semantic versioning (MAJOR/MINOR/PATCH as defined
   below) and update `LAST_AMENDED_DATE`.
5. Propagate changes to all dependent templates and runtime guidance documents.

**Versioning policy**:
- **MAJOR**: Backward-incompatible removals or redefinitions of existing principles.
- **MINOR**: New principles, sections, or materially expanded guidance added.
- **PATCH**: Clarifications, wording improvements, and non-semantic refinements.

**Compliance review**: All pull request reviewers MUST verify compliance with this
constitution. The `plan-template.md` Constitution Check section is the canonical gate.
Non-compliance MUST be flagged before approval; complexity violations MUST be justified
in the Complexity Tracking table in `plan.md`.

**Precedence**: In case of conflict between this constitution and any other document,
this constitution prevails. For runtime development guidance, refer to `CLAUDE.md`
and the files under `.specify/`.

**Version**: 1.0.0 | **Ratified**: 2026-05-05 | **Last Amended**: 2026-05-05
