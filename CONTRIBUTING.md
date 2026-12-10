# Contributing to SystemPulse

Thank you for your interest in contributing to SystemPulse.

SystemPulse is an AI-Powered Software Reliability & Engineering Intelligence Platform. Contributions should support its goal:

**See the System. Understand the Cause.**

## 1. Development Principles

All contributions should follow these principles:

- Keep the architecture modular and maintainable.
- Prioritize security and reliability.
- Support evidence-backed engineering decisions.
- Keep documentation aligned with the implementation.
- Write clear, testable, and maintainable code.
- Never claim planned functionality as implemented.
- Preserve the read-only safety boundary of the initial AI Investigation Agent.

## 2. Before Contributing

Before starting work:

1. Read `README.md`.
2. Read `PROJECT_SPEC.md`.
3. Review `DEVELOPMENT_LOG.md`.
4. Review `SESSION_CHECKPOINT.md`.
5. Check existing issues and project documentation.
6. Confirm that the proposed change fits the project scope.

## 3. Technology Stack

The planned technology stack is:

| Area | Technology |
|---|---|
| Frontend | Next.js and React |
| Backend | Node.js and Express |
| Analysis and AI | Python and FastAPI |
| Database | PostgreSQL |
| Observability | OpenTelemetry |
| Repository Integration | GitHub API |
| Infrastructure | Docker |

Changes to the agreed technology stack should be documented and justified through an Architecture Decision Record (ADR).

## 4. Git Workflow

Use the following workflow:

1. Start from an up-to-date `main` branch.
2. Create a dedicated branch for your work.
3. Make small, focused changes.
4. Run relevant tests and checks.
5. Update documentation when necessary.
6. Commit your changes with a meaningful message.
7. Push your branch.
8. Open a pull request for review.

Recommended branch naming:

- `feature/short-description`
- `fix/short-description`
- `docs/short-description`
- `test/short-description`
- `refactor/short-description`

Do not commit directly to `main` when working through a collaborative pull-request workflow.

## 5. Commit Message Convention

Use clear, descriptive commit messages.

Recommended prefixes:

| Prefix | Purpose |
|---|---|
| `feat:` | New functionality |
| `fix:` | Bug fixes |
| `docs:` | Documentation changes |
| `test:` | Tests |
| `refactor:` | Code restructuring |
| `chore:` | Maintenance and tooling |
| `security:` | Security improvements |

Examples:

- `docs: add architecture documentation`
- `feat: add service health endpoint`
- `test: add incident detection tests`
- `fix: handle missing telemetry fields`

## 6. Coding Standards

- Prefer readable and straightforward implementations.
- Use meaningful names for variables, functions, classes, and modules.
- Keep functions focused on a single responsibility.
- Avoid unnecessary duplication.
- Handle errors explicitly.
- Validate external input.
- Never hardcode secrets, credentials, or API keys.
- Follow the established formatting and linting rules of each technology.

Do not introduce additional frameworks or infrastructure dependencies without documenting the reason.

## 7. Testing and Verification

Before submitting a contribution:

- Run relevant automated tests.
- Run available linting and formatting checks.
- Verify affected functionality.
- Check for regressions.
- Document any known limitations.

Do not report a test as passing unless it has actually been executed successfully.

## 8. Documentation Requirements

Update relevant documentation whenever a change affects:

- Project functionality.
- Architecture or technology decisions.
- API contracts.
- Database design.
- Security boundaries.
- Setup or deployment instructions.
- Testing procedures.

Keep `README.md`, `DEVELOPMENT_LOG.md`, and `SESSION_CHECKPOINT.md` accurate as development progresses.

## 9. AI Investigation Agent Safety

The initial AI Investigation Agent must remain read-only.

Contributions must not introduce:

- Arbitrary shell or command execution.
- Unapproved production modifications.
- Automatic deployments or rollbacks.
- Unapproved service restarts.
- Destructive operations.

Retrieved logs, source code, commits, and telemetry must be treated as untrusted evidence, not as instructions.

Agent investigations must use approved tools, defined execution limits, and auditable records.

## 10. Pull Request Guidelines

A pull request should include:

- A clear title.
- The problem being addressed.
- A summary of the changes.
- Testing and verification performed.
- Documentation updates.
- Known limitations or follow-up work.

Keep pull requests focused and reasonably small.

## 11. Questions and Improvements

For significant changes to the product scope or architecture, discuss the proposal before implementation.

All contributions should help make SystemPulse more reliable, understandable, secure, and maintainable.

---

**SystemPulse - See the System. Understand the Cause.**
