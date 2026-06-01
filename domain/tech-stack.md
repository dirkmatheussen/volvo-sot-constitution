# Technology Stack — Volvo SO&T

This document lists the **concrete Volvo SO&T stack**. It is what
`esos-repo-health-check` reads to narrow ecosystem-neutral signals, and what the
CODING / SECURITY specialists check artifacts against (§12 stack alignment).

A specification under this constitution MUST align with the derived stack file. Stack
deviations MUST be declared in the specification's `assumptions` section with rationale.

---

## 1. Principles

- Use well-supported, actively maintained libraries.
- Prefer managed services over self-hosted where operationally reasonable.
- Keep secrets out of source control — always resolve from a managed secret store.
- Minimize the number of distinct runtimes the team has to operate.
- Pin versions in production deployment artifacts (digest, not floating tag).
- Prefer interoperable open standards (OpenAPI, OpenTelemetry, CloudEvents, OAuth 2.0,
  OIDC) over proprietary equivalents.

---

## 2. Stack Selection

<!-- esos:domain-customization -->

Concrete Volvo SO&T choices. A specification MUST align to these; deviations go in the
spec's `assumptions` section with rationale (CODING §12, stack drift undeclared =
BLOCKING).

| Layer                          | Choice                                                                                      | Notes                                                                 |
| ------------------------------ | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **Architecture style**         | Event-driven microservices on **Kubernetes**; **BFF** for the dealer portal; **EDI gateway** for legacy tier-1 supplier integration | See ARCHITECTURE_STYLE; analysis-before-implementation pipeline unchanged. |
| **API style**                  | REST + **OpenAPI 3.x**, fronted by **IBM API Connect (APIC)**; **EDI** (EDIFACT / Odette / ANSI X12) via **GEBIS** for legacy suppliers | Machine-readable contract required for every REST API.                |
| **Backend language(s)**        | **Java 21** (primary); **.NET** and **.NET MAUI** (mobile)                                   | Pin to currently-supported LTS.                                        |
| **Backend framework(s)**       | **Spring Boot 3.x** (Java); **ASP.NET** (.NET)                                               |                                                                       |
| **Frontend language**          | **TypeScript**                                                                              |                                                                       |
| **Frontend framework**         | **React** (dealer portal), **React Native** (mobile parts-scan), **Angular**, **Power Apps**; styled with **VGDK** (Volvo Group Design Kit) | Choose one framework per app.                                          |
| **Relational database**        | **PostgreSQL 16** (managed); **SQL Server**                                                  |                                                                       |
| **Data platform / analytics**  | **Databricks Lakehouse** (managed)                                                          | Prognostics / diagnostics analytics.                                  |
| **Cache**                      | **Redis** (managed)                                                                         | Declare invalidation strategy per cache.                              |
| **Messaging**                  | **Kafka** (internal event bus); **IBM MQ** (legacy supplier); **Azure Event Hub**           | Outbox + idempotency on mutating flows; backpressure + DLQ.           |
| **Event envelope**             | **CloudEvents** (default)                                                                   | Not specified in brief — CloudEvents assumed; declare per stream.     |
| **Identity provider**          | **Keycloak** (B2B federation: dealers & suppliers); **Auth0** (consumer-facing portal)       | Both OIDC. No custom password stores.                                 |
| **Service-to-service identity**| **Azure workload / managed identity**                                                       | Preferred over long-lived shared secrets.                             |
| **Secret store**               | **HashiCorp Vault**                                                                         | Never inline secrets in spec, config, or code.                        |
| **IaC**                        | **Terraform**                                                                               |                                                                       |
| **Cloud provider**             | **Azure**                                                                                   |                                                                       |
| **CI/CD**                      | **GitLab CI**; **Azure DevOps Pipelines**                                                    | SAST / SCA / secret-scan / DAST gates required (§4).                  |
| **Source control**             | **GitHub Enterprise**; **Azure DevOps Server Repos**                                         |                                                                       |
| **Observability**              | **OpenTelemetry → Datadog**; **Splunk** (log aggregation); **Grafana** (dashboards)          | Structured logs + correlation IDs; no sensitive values in telemetry.  |
| **Security tooling**           | **SonarQube** (SAST); **Qualys** (vulnerability scanning); **OWASP ZAP** (DAST)              | See §4.                                                                |
| **Migration tool**             | Not named in brief — use the team's standard (**Flyway** / **Liquibase** for Spring Boot; **EF Core migrations** for .NET) | Declare the chosen tool per service in `assumptions`.                 |
| **Container runtime**          | **Kubernetes**                                                                              |                                                                       |

<!-- /esos:domain-customization -->

---

## 3. Identity & Access

- **Dealer & tier-1 supplier (B2B)** access federates through **Keycloak** (OIDC).
- The **consumer-facing portal** authenticates through **Auth0** (OIDC).
- **Service-to-service** calls use **Azure workload / managed identity** over
  long-lived shared secrets.
- Secrets resolve from **HashiCorp Vault**; custom identity / password stores are not
  permitted without an explicit, signed-off exception in `assumptions`.

---

## 4. Security Scanning

The CI pipeline (GitLab CI / Azure DevOps) MUST run, at minimum:

- **Secret detection** in pre-commit and CI (the team's standard secret scanner, e.g.
  gitleaks / trufflehog).
- **SAST** in CI for production code — **SonarQube**.
- **Dependency / SCA scan** in CI with an agreed critical-CVE policy.
- **Vulnerability scanning** of hosts / images — **Qualys**.
- **DAST** for externally exposed APIs — **OWASP ZAP** (scheduled or per-release; need
  not be per-PR).
- **Container image scan** for Kubernetes deployments, before promotion to production.

---

## 5. Data Residency

Jurisdictions in scope: **EU, UK, US, APAC, LATAM**. When personal data (dealer/customer
PII, Volvo staff data, VIN linked to an owner) or regulated data is involved:

- Data residency MUST be declared in the specification's `security_compliance` section.
- Replicate only the data that must be replicated, only to jurisdictions that are allowed.
- Cross-border transfers require a documented legal basis (GDPR Art. 44–49 — SCCs,
  adequacy decision, or a derogation); UK transfers follow UK GDPR / DPA 2018.
- Warranty and recall records are retained under the GDPR Art. 17(3)(b) legal-retention
  exemption even where an erasure request is otherwise honoured.

---

## 6. Deviation Process

If a change requires technology outside the declared stack:

1. Note the deviation and its reason in the specification's `assumptions` section.
2. Confirm the new dependency fits the team's operational model (scanning, patching,
   on-call, license).
3. Record the decision so future specifications can reference it.

There is no formal exception board for routine deviations; the team owns its stack.
For deviations that introduce a new runtime, a new persistence engine, or a new
identity provider, sign-off from the engineering lead AND security lead is required.

---

## 7. Versioning of the Stack File

This file is itself versioned in the constitution repository. Material changes to the
stack (adding or removing a runtime, changing the IDP, changing the migration tool)
trigger a MINOR or MAJOR version bump of the constitution per `constitution.md` §10.
