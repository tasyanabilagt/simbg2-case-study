# SIMBG2: School & Beneficiary Service (Case Study)

> The school and beneficiary service of **SIMBG**, a Spring Boot microservice system for a free nutritious meals program. Built as a group project (APAP course, Faculty of Computer Science, Universitas Indonesia, 2026). This repository documents **my service and the reasoning behind its design**. Source code is not published; it can be shared on request.

**Stack:** Java, Spring Boot, PostgreSQL, JWT, Docker, GitLab CI/CD

## At a glance

| | |
|-|-|
| My role | Built SIMBG2, one of six independent back-end services |
| API | 39 REST endpoints (34 public, 5 internal) |
| Access control | JWT with 5 roles, role-scoped data, API-key-secured internal endpoints |
| Tests | 227 unit tests, 87.3% line coverage (1,128 of 1,292 lines, measured at write-up) |
| Decisions | 20 design decisions with reasons |
| Delivery | GitLab CI/CD builds a Docker image and deploys to a VM |

## 1. Business context and goals

The program needs to know **who receives meals, at which school, and what happens when a meal causes harm**. SIMBG2 owns that part:

- Schools and class groups (*rombel*), each class group with a quota.
- Beneficiary registration, verification and activation, with an auditable history.
- Food-safety incident reports linked to a real delivery.

I designed backwards from three goals: **accurate beneficiary data**, **controlled verification** (the person who verifies is not the person who activates), and **traceable incident reports** that stay readable even when other services are down.

## 2. Where SIMBG2 sits

```mermaid
flowchart LR
    FE[Front end] -->|login| PR[Profil]
    FE -->|Bearer JWT| API
    subgraph MBG2 [SIMBG2]
        API[Public API /api] --> DB[(simbg2_db)]
        INT[Internal API /api/internal] --> DB
    end
    API -->|API key| PR
    API -->|API key| M3[MBG3]
    API -->|API key| M1[MBG1]
    M1 -->|API key| INT
    M3 -->|API key| INT
    M5[MBG5] -->|API key| INT
```

| Direction | Service | Purpose |
|-|-|-|
| SIMBG2 calls | Profil | Validate School Operator accounts, operator names |
| SIMBG2 calls | MBG3 | Reportable deliveries, school-to-kitchen mapping |
| SIMBG2 calls | MBG1 | Menu names on incident reports |
| Called by MBG1, MBG3, MBG5 | SIMBG2 | School data, active-beneficiary counts, incident reports |

Each service has its own database. SIMBG2 never reads another service's tables; it keeps only IDs and fetches the rest through APIs.

## 3. Architecture choices

| Choice | Why |
|-|-|
| **One service, one database; services share IDs only** | Each kind of data has a single owner. No foreign keys across services keeps services independent, so one team's schema change cannot break another's. |
| **Layered design with a rich domain model** (controller, service, domain, repository, clients) | The hardest part of this service is its rules (status flows, quotas). Keeping them in the domain makes them testable without HTTP or a database, with one definition per rule. |
| **Stateless JWT validated locally, API key for internal calls** | Users and services are different callers with different risk. Local validation avoids an account-service call per request and keeps working if it is down. |
| **Failure-aware integration** | Other services will sometimes be down. Each call is critical or supplementary, so one outage does not stop unrelated work. |

## 4. Design decisions

Each decision starts from a business need; the pattern is chosen last.

#### Rules and domain

1. **Status and quota rules live inside entities** (`verifikasi()`, `aktivasikan()`, `pesanSlot()`, `tinjau()`). There are many rules and they belong to the data, so each transition has one definition.
2. **The domain does not know HTTP.** Violations are thrown as business exceptions and mapped to 409 in one handler.
3. **Services orchestrate and own transactions.** Status change, quota change and history row happen in one transaction: all succeed or all roll back.
4. **History is recorded centrally.** Every status change goes through one method, so no transition skips the audit log.
5. **Optimistic locking on class groups.** Two simultaneous registrations cannot both take the last slot; the loser gets a 409.

#### Security and access

6. **JWT is validated locally** with the shared secret. No per-request call to the account service.
7. **Two separate security filter chains.** Internal routes accept only an API key and public routes only a JWT, so neither credential works on the other.
8. **Roles are checked before the body is read.** A wrong role always gets 403, even if the body is invalid.
9. **Data scope is centralised** and applied in the database query, not after loading. It is computed per request, so replacing a school's operator takes effect immediately with no stale cache.
10. **The current actor is read through an interface**, so services are easy to mock. Automatic jobs use a `SISTEM` actor.

#### Integration and resilience

11. **Other services are called through interfaces** with timeouts. Failures become a 503, and each service decides whether the failure is fatal (reporting) or only loses an optional extra (operator options).
12. **Local validation first.** School, scope, status and affected count are checked before calling other services, so requests that must fail do not load them.
13. **Reports keep a historical copy** of the delivery, kitchen and menu at report time. A report stays readable with no synchronisation when another service is down.
14. **Cross-service references are IDs only**, since each piece of data has one owning service.
15. **Interfaces for services and narrow ports between services.** No circular dependencies and easy mocking. *Trade-off:* one extra layer compared with concrete classes.

#### API and data

16. **DTOs are separate from entities.** Responses do not leak the table schema, and internal endpoints return no personal beneficiary data.
17. **Third-party region data goes through the back end.** Results are cached, region codes are validated to prevent path injection, and external failures return 502.

#### Operations

18. **Scheduled jobs stay thin.** The auto-reject job only triggers a service and uses fixed delay, so runs never overlap.
19. **Configuration:** lazy loading stays inside the service layer, and the Asia/Jakarta time zone is set for the JVM and the database so dates and timestamps agree.
20. **Constructor injection everywhere**, so dependencies are explicit and classes are easy to test.

## 5. Business rules and lifecycles

### Beneficiary status

```mermaid
stateDiagram-v2
    [*] --> Diajukan : register
    Diajukan --> Terverifikasi : verify (School Operator)
    Terverifikasi --> Aktif : activate (Admin / BGN Coordinator)
    Terverifikasi --> Diajukan : review again
    Aktif --> Diajukan : edit data
    Diajukan --> Ditolak : reject
    Terverifikasi --> Ditolak : reject
    Diajukan --> Ditolak : auto-reject after 14 days
    Aktif --> Nonaktif : deactivate
    Aktif --> Nonaktif : class group closed
```

*Diajukan = submitted, Terverifikasi = verified, Aktif = active, Ditolak = rejected, Nonaktif = inactive.* Ditolak and Nonaktif are final.

### Incident report status

`DILAPORKAN (reported)` → `DITINJAU (reviewed)` → `SELESAI (resolved, follow-up required)`. Report content cannot be edited or deleted, and each transition writes one append-only history row.

### Selected rules

- One student ID (NISN) can have only one in-progress application.
- Quota cannot be lowered below the registered count; a closed class group cannot be reopened.
- Verification must come before activation (no skipping).
- Only the operator of a school can verify its beneficiaries; only Admin or BGN Coordinator can activate.
- An incident must reference a real shipment delivered to that school, and its date cannot precede the delivery.

## 6. Security model

| Role | Scope |
|-|-|
| Admin, BGN Coordinator | All data |
| School Operator | Only schools assigned to them, including class groups, beneficiaries and reports |
| Kitchen Head, Nutritionist | Only schools served by their kitchen |

Access outside scope returns 403.

## 7. Evidence

| | |
|-|-|
| API overview | ![Endpoints](docs/endpoints.png) |
| Test coverage | ![Coverage](docs/coverage.png) |
| CI/CD pipeline | ![Pipeline](docs/pipeline.png) |
| Status diagram | ![Status](docs/status-diagram.png) |

**Endpoints by module:** Beneficiaries 11, Incident reports 7, Schools 6, Class groups 5, Home and region lookup 5, Internal 5.

**Testing.** Clients for other services are interfaces and are mocked, so unit tests run without them. The REST clients are tested separately against a fake HTTP server. Coverage was measured with JaCoCo.

**CI/CD.** The pipeline builds the Docker image, pushes it to a registry, and deploys to a VM over SSH. Tests are run separately, not in the pipeline.

## 8. What I learned

- Start from who owns the data, who may see it, and what happens when a dependency fails; choose patterns after that.
- Business rules belong where they can be tested without HTTP or a database.
- Numbers need dates: coverage and test counts here are a snapshot, not a guarantee.

---
*Built by Tasya Nabila Anggita Saragih. Group A03, APAP, Universitas Indonesia, 2026.*
