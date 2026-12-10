# ADR 0001: Initial Architecture and Technology Baseline

## Status

Accepted

## Date

2026-12-11

## Context

SystemPulse is an AI-Powered Software Reliability & Engineering Intelligence Platform.

The platform combines production observability, API intelligence, codebase analysis, and AI-powered root-cause investigation.

A documented technology baseline is needed before application implementation begins.

## Decision

The initial architecture will use the following technology stack:

| Layer | Selected Technology |
|---|---|
| Frontend | Next.js and React |
| Backend | Node.js and Express |
| Analysis and AI Engine | Python and FastAPI |
| Database | PostgreSQL |
| Observability | OpenTelemetry |
| Repository Integration | GitHub API |
| Infrastructure | Docker |

The product will be organized into four core modules:

1. Production Intelligence.
2. API Intelligence.
3. Codebase Intelligence.
4. AI Root Cause Investigation.

The AI Investigation Agent will be implemented within the fourth module.

## Rationale

- Next.js and React provide the frontend foundation.
- Node.js and Express provide the application backend.
- Python and FastAPI provide the analysis and AI service foundation.
- PostgreSQL provides relational data persistence.
- OpenTelemetry provides a standard observability foundation.
- GitHub API provides repository integration.
- Docker provides consistent containerized environments.

The separation between application backend and analysis engine supports modular responsibilities.

## AI Agent Safety Decision

The initial AI Investigation Agent will operate in read-only mode.

It will use approved tools to retrieve and analyze evidence.

Arbitrary command execution, production modifications, automatic deployments, and automatic remediation are outside the initial agent permissions.

## Consequences

### Positive

- Establishes a consistent technology baseline.
- Separates frontend, backend, and analysis responsibilities.
- Supports independent development of product modules.
- Provides a documented foundation for future architectural decisions.

### Trade-offs

- Multiple technology stacks require coordinated development and testing.
- Service communication contracts must be defined.
- Operational complexity will increase as components are introduced.

## Alternatives Considered

Alternative technologies and detailed infrastructure choices have not yet been evaluated.

The selected baseline follows the existing SystemPulse project specification.

## Future Decisions

The following topics may require separate ADRs:

- Database migration strategy.
- Authentication and authorization.
- Backend-to-analysis-engine communication.
- Event processing and background jobs.
- Telemetry ingestion architecture.
- AI model provider and orchestration.
- Retrieval-Augmented Generation storage.
- Deployment and CI/CD strategy.
