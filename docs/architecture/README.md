# SystemPulse Architecture

## 1. Overview

SystemPulse is an AI-Powered Software Reliability & Engineering Intelligence Platform.

Its goal is to help engineering teams move beyond detecting software failures and understand why those failures happen.

**Tagline:** See the System. Understand the Cause.

This document describes the planned high-level architecture. It does not represent implemented functionality.

## 2. Architectural Components

SystemPulse is organized into the following major components:

### Frontend

- Technology: Next.js and React.
- Responsibility: User interface, dashboards, investigation views, and platform navigation.

### Backend

- Technology: Node.js and Express.
- Responsibility: Application APIs, business logic, authentication, authorization, and integration coordination.

### Analysis and AI Engine

- Technology: Python and FastAPI.
- Responsibility: Telemetry analysis, correlation, evidence evaluation, root-cause investigation, and AI orchestration.

### Database

- Technology: PostgreSQL.
- Responsibility: Persistent application data, investigation records, findings, and audit information.

### Observability

- Technology: OpenTelemetry.
- Responsibility: Collection and propagation of logs, metrics, and distributed traces.

### Repository Integration

- Technology: GitHub API.
- Responsibility: Repository access, commit information, and code-change investigation.

### Infrastructure

- Technology: Docker.
- Responsibility: Consistent development and deployment environments.

## 3. Core Product Modules

The architecture supports four product modules:

1. Production Intelligence.
2. API Intelligence.
3. Codebase Intelligence.
4. AI Root Cause Investigation.

The AI Investigation Agent is part of the fourth module. It is not a separate fifth product module.

## 4. High-Level Architecture

```text
                    SystemPulse
                         |
             +-----------+-----------+
             |                       |
       Next.js Frontend         API Gateway
                                     |
                              Node.js Backend
                                     |
                 +-------------------+-------------------+
                 |                   |                   |
             Production             API               Codebase
            Intelligence        Intelligence        Intelligence
                 |                   |                   |
                 +-------------------+-------------------+
                                     |
                            Python Analysis Engine
                                     |
                         AI Root Cause Investigation
                                     |
                          AI Investigation Agent
                                     |
                            Evidence and Findings
                                     |
                           Investigation Reports
                                     |
                                PostgreSQL
```

This is a logical overview. Detailed service boundaries and communication contracts will be documented as the architecture evolves.

## 5. AI Investigation Architecture

The AI Investigation Agent operates within AI Root Cause Investigation.

Its planned workflow:

1. Receive an incident.
2. Build investigation context.
3. Plan investigation steps.
4. Select approved read-only tools.
5. Retrieve telemetry, API, and codebase evidence.
6. Correlate findings and evaluate hypotheses.
7. Investigate evidence gaps within defined limits.
8. Produce an evidence-backed investigation report.

### Safety Boundaries

The initial agent must:

- Operate in read-only mode.
- Use explicitly approved tools.
- Avoid arbitrary command execution.
- Never independently modify production systems.
- Maintain auditable investigation records.
- Enforce investigation and resource limits.
- Treat retrieved content as untrusted evidence.

## 6. Architecture Principles

- Modular design.
- Clear separation of responsibilities.
- Evidence-based analysis.
- Security-first engineering.
- Observable and testable components.
- Explicit API contracts.
- Controlled AI agent capabilities.
- Documented architecture decisions.

## 7. Planned Repository Components

| Directory | Responsibility |
|---|---|
| frontend/ | Next.js frontend |
| backend/ | Node.js and Express backend |
| analysis-engine/ | Python analysis and AI engine |
| demo-services/ | Demonstration services |
| infrastructure/ | Docker and infrastructure configuration |
| docs/ | Project and engineering documentation |

These directories describe the planned structure and are not claims of implementation.

## 8. Architecture Status

Status: Initial architecture documentation.

Application services, APIs, database schemas, and AI agent functionality have not yet been implemented.

Architecture details will be refined through documented Architecture Decision Records.
