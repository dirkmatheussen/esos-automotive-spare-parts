# Technology Stack (Automotive Spare Parts)

This document declares the **concrete** sanctioned technology stack for
implementations under this constitution. A specification under this
constitution MUST align with the stack file. Stack deviations MUST be
declared in the specification's `assumptions` section with rationale.

---

## 1. Principles

- Use well-supported, actively maintained libraries.
- Prefer managed services over self-hosted where operationally reasonable.
- Keep secrets out of source control — always resolve from **HashiCorp
  Vault**.
- Minimize the number of distinct runtimes the team has to operate.
- Pin versions in production deployment artifacts (digest, not floating tag).
- Prefer interoperable open standards (OpenAPI, OpenTelemetry, CloudEvents,
  OAuth 2.0, OIDC) over proprietary equivalents.

---

## 2. Stack Selection

<!-- esos:domain-customization -->

The Automotive Spare Parts platform standardises on the stack below. Use the
team's currently-supported version when a version is not pinned here.

| Layer                          | Choice                                                                                       | Notes                                                                                                                                       |
| ------------------------------ | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **API style**                  | REST + OpenAPI 3.x (default); Kafka events with JSON Schema or Protobuf for high-volume topics | Machine-readable contracts mandatory for all public APIs.                                                                                    |
| **Backend language**           | **Java 21**                                                                                  | LTS; preferred everywhere except where the team owns a different runtime.                                                                    |
| **Backend framework**          | **Spring Boot 3.x**                                                                          | Spring Web MVC for synchronous REST; Spring WebFlux for high-fan-out outbound (supplier feeds).                                              |
| **Frontend language**          | **TypeScript** (latest stable supported by the team)                                         |                                                                                                                                              |
| **Frontend framework (web)**   | **React** (dealer portal; consumer-facing portal)                                            | One per app; no mixing in a single app.                                                                                                      |
| **Mobile framework**           | **React Native** (mobile parts-scan app)                                                     | iOS Keychain + Android Keystore for secure token storage; tokens revocable from the backend on deprovisioning.                               |
| **Primary relational database**| **PostgreSQL 16** (managed)                                                                  | Liquibase (or Flyway — whichever is standardised) for migrations.                                                                            |
| **Legacy database (read-only)**| **Oracle 19c**                                                                               | Read-only legacy DMS integration via an anti-corruption layer; circuit breaker; never on the liveness probe path.                            |
| **Cache**                      | **Redis** (managed)                                                                          | TLS in transit mandatory; at-rest encryption REQUIRED for any cache slot holding personal data or pricing.                                   |
| **Internal event bus**         | **Kafka**                                                                                    | Outbox pattern on producers; consumer-driven contracts for events with external consumers (e.g. `RecallCampaignPublished`).                  |
| **Supplier EDI gateway**       | **AS2** (over HTTPS, S/MIME with at least AES-256)                                           | Anti-corruption layer translates supplier payloads to canonical Part / Order / Cross-Reference shapes. Certificate rotation MUST be declared. |
| **Event envelope**             | CloudEvents 1.0                                                                              | For Kafka internal events.                                                                                                                   |
| **Identity provider (B2B)**    | **Keycloak**                                                                                 | OIDC for dealers, suppliers, distribution centres; federation with OEM-side identity where applicable.                                       |
| **Identity provider (consumer)**| **Auth0**                                                                                   | OIDC for the consumer-facing portal.                                                                                                          |
| **Service-to-service identity**| Workload identity via **HashiCorp Vault dynamic secrets** (PKI / Kubernetes auth backends)   | No long-lived shared secrets where workload identity is available.                                                                            |
| **Secret store**               | **HashiCorp Vault**                                                                          | All secrets resolved through Vault; never inlined.                                                                                            |
| **Infrastructure-as-code**     | **Terraform**                                                                                | All non-dev environments; environment-as-code.                                                                                                |
| **CI / CD**                    | **GitLab CI**                                                                                | SAST + SCA + secret detection + container scan + license scan all required gates.                                                            |
| **Observability**              | **OpenTelemetry** → **Datadog**                                                              | Traces, logs (JSON, with VIN-masking filter at the logger), metrics.                                                                          |
| **Migration tool**             | **Liquibase** (or Flyway — declare the team's choice in the specification's `assumptions`)   | Expand-and-contract pattern mandatory for zero-downtime.                                                                                      |
| **Container runtime**          | Kubernetes (managed; the team's standard provider)                                            | Deployments via Kubernetes manifests / Helm; cert-manager for TLS.                                                                            |

**Architecture style**: event-driven microservices, with a BFF for the
dealer portal and an EDI gateway for legacy tier-1 supplier integration.

<!-- /esos:domain-customization -->

---

## 3. Identity & Access

- **External-facing APIs**:
  - Dealer portal: OIDC via Keycloak (B2B federation with OEMs, dealer
    networks, suppliers).
  - Consumer-facing portal: OIDC via Auth0.
  - Right-to-repair parts-data interface: dedicated independent-operator
    authorisation scopes via Keycloak.
- **Service-to-service**: Vault dynamic secrets (Kubernetes auth backend
  for in-cluster services; PKI backend for service certificates). Long-
  lived shared secrets are not permitted where workload identity is
  available.
- **Supplier EDI / AS2**: certificate-based mutual authentication;
  certificate rotation policy declared in every `supplier_integration`
  section.
- **Custom identity / password stores are not permitted** without an
  explicit, signed-off exception in `assumptions`.

---

## 4. Security Scanning

The GitLab CI pipeline MUST run, at minimum:

- **Secret detection** in pre-commit and CI (gitleaks; complemented by
  GitLab's built-in secret detection).
- **Dependency / SCA scan** in CI with an agreed critical-CVE policy
  (OWASP Dependency-Check / GitLab dependency scanning).
- **SAST** in CI for production code (SpotBugs / FindSecBugs for Java;
  ESLint security plugins for TS/React).
- **Container image scan** for containerised deployments, before promotion
  to production.
- **DAST** for externally exposed APIs (dealer portal API, consumer portal
  API, right-to-repair parts-data interface) — scheduled or per-release.

---

## 5. Data Residency

Jurisdictions in scope: **EU, UK, US**.

- EU personal data (dealer staff, end-customers in EU regions, EU-
  registered VINs in warranty / recall context) MUST be processed and
  stored in EU-resident infrastructure where regulator expectations apply.
- UK data subjects fall under UK GDPR / DPA 2018; cross-border to EU
  requires UK IDTA or equivalent; cross-border to US requires SCC +
  adequacy or equivalent.
- US data may be processed in US-resident infrastructure where the
  consumer-facing portal serves US customers.

Replicate only the data that must be replicated, only to jurisdictions
that are allowed. Cross-border transfers require a documented legal basis
declared in `security_compliance` of the specification.

---

## 6. Deviation Process

If a change requires technology outside the declared stack:

1. Note the deviation and its reason in the specification's `assumptions`
   section.
2. Confirm the new dependency fits the team's operational model (scanning,
   patching, on-call, license).
3. Record the decision so future specifications can reference it.

For deviations that introduce:
- A new runtime (e.g. adding Go to the Java/TS stack),
- A new persistence engine (e.g. adding a document store),
- A new identity provider (e.g. replacing Keycloak),
- A new event-transport (e.g. replacing Kafka),

sign-off from the engineering lead AND security lead is required, plus an
ADR per `rulesets/coding.md` §13.

---

## 7. Versioning of the Stack File

This file is versioned in the constitution repository. Material changes
(adding or removing a runtime, changing the IDP, changing the migration
tool, changing the EDI gateway approach, changing the observability stack)
trigger a MINOR or MAJOR version bump of the constitution per
`constitution.md` §10.
