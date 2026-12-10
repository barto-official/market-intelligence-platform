# ADR 0004: Initial Application, Data, and Integration Architecture

| Metadata          | Value                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Date**          | 2026-12-10                                                                                               |
| **Author**        | @barto-official (draft prepared for review)                                                              |
| **Status**        | `Accepted`                                                                                               |
| **Tags**          | architecture, modular-monolith, hexagonal, data, postgresql, duckdb, parquet, rest, fastapi, integration |
| **Related**       | `docs/architecture/adr/0003-architecture-stack.md`                                                       |
| **Supersedes**    | N/A                                                                                                      |
| **Superseded by** | N/A                                                                                                      |

## 1) Context & Problem Statement

ADR-0002 defines the target system context. ADR-0003 proposes a modular monolith, hexagonal modules, and batch-first ingestion. This record consolidates the *subsequently agreed technology and communication choices*, without treating still-open tooling or delivery choices as approved.

**Problem statement:** Choose a small, coherent application and data architecture with explicit responsibilities and replaceable external dependencies, while preserving a path toward advanced analytics and higher-scale delivery.

## 2) Decision & Design

### Decision Statement

- Backend: **Python 3.12+ and FastAPI** organized as a **modular monolith with pragmatic Hexagonal Architecture (Ports & Adapters)**
- API: REST
- Inter-modules communication: **synchronous in-process interfaces**, while long-running ingestion and analytical work will execute as **background jobs** .
- Background Job technology: To-be-decided
- Persistence:
  - Relational database (PostgreSQL) using Scalways. ALternatives: Neon, Scaleway
  - DuckDB over Object storage: Cloudflare R2. Alternative: OVHcloud Object Storage
- Analytical Data Architecture: medallion architecture using **DuckDB**
- External data sources will be integrated through **capability-specific provider adapters** behind application-facing ports.
- Frontend: To-be-decided
- Background worker(s): separate execution paths/processes for ingestion, normalization, analytical preparation, and expensive calculations. They may share the same codebase and domain modules as the API; no microservices..

### Data responsibilities

| Data/concern                                                 | Initial technology                   |
| ------------------------------------------------------------ | ------------------------------------ |
| Users, portfolios, settings, application transactions        | PostgreSQL                           |
| Data ingestion metadata, source references, processing state | PostgreSQL                           |
| Original source responses and artifacts                      | Object/blob storage                  |
| Canonical historical analytical datasets                     | Parquet files in object/blob storage |
| Analytical SQL and derived calculations                      | DuckDB                               |
| Materialized dashboard aggregates and caches                 | TBD                                  |

### API and analytical data access

- **Primary client API:** REST with JSON payloads, implemented in FastAPI.
- **Dashboard access:** TBD
- **Streaming:** TBD

### Internal communication and background processing

- Modules interact synchronously through explicit application-facing interfaces as the default.
- Ingestion, normalization, large calculations, and other long-running workloads run outside ordinary HTTP request lifecycles as background jobs.
- A **durable mechanism** is intended for critical jobs so work can be retried after process failure; no queue or scheduler library has been selected.
- Background workers may be separately executed while sharing the modular monolith's code and business logic.
- Event-driven module communication, an external broker, and streaming-first ingestion are not initial architecture commitments.

### External provider integration

- Use **Ports & Adapters (Option B)**, with purpose-specific contracts such as historical-price retrieval rather than one universal provider interface.
- Each provider has a dedicated adapter for credentials, transport, pagination, response shapes, and provider-specific error translation.
- Provider selection, fallback, cross-provider reconciliation, and quality policies are application concerns, **not automatically supplied by adapters**.
- Preserve source payloads before canonical publication where retention is permitted.
- Do not leak vendor-specific fields, identifiers, or SDK types into the domain model.
- Detailed timeout/retry/rate-limit/circuit-breaker behavior is to be designed when the corresponding integration is implemented.

## 3) Revisit Triggers

Reassess this ADR if new technology-stack decision are made.
