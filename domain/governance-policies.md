# Governance Policies (Automotive Spare Parts)

This document captures **cross-domain governance principles** that apply to
every specification under this constitution, plus the **Automotive Spare
Parts domain-specific policies** that ground each in concrete regulations,
audit regimes, retention periods, and classification mappings.

---

## 1. Ways of Working

- Specifications are the contract between business intent and engineering
  execution. They are produced before implementation begins and are revised
  as understanding improves.
- Cross-functional review (product, engineering, security, compliance,
  legal, operations, supply chain) is the norm; specialist agents surface
  findings as input to that review, not as a replacement.
- Findings are addressed by revising the specification and re-running
  validation, not by overriding agents.
- Teams own their products end-to-end; constitutions define the boundary of
  "good enough" rather than the path to it.

---

## 2. Specification Responsibilities

- Non-trivial changes MUST have a specification before implementation
  begins. The specification lives in version control alongside the code,
  or in a designated document store with a stable link from the work item.
- Specifications describe **WHAT** and **WHY**; implementation detail
  belongs in technical design documents.
- Each specification cites the parent requirements artifact(s) it
  implements (Use Case, Epic, Feature, or User Story) and lists deltas
  from the current state.
- Each specification carries a version identifier and a last-amended date.
- Each specification under this constitution includes the three
  domain-added sections (`recall_traceability`, `supplier_integration`,
  `pricing_controls`) per `constitution.md` §2.1.

---

## 3. Change Management

- Production changes follow GitLab CI's standard release process with
  canary or blue-green rollout for customer-visible services (dealer
  portal, consumer-facing portal, right-to-repair interface, supplier
  gateway).
- Emergency changes are permitted; the post-change writeup is produced
  within the team's standard window.
- Breaking changes to public interfaces — including the dealer portal,
  consumer portal, and especially the right-to-repair parts-data interface
  consumed by independent operators — require a migration / deprecation
  plan with a named sunset date.
- Right-to-repair-relevant interfaces MUST preserve backwards compatibility
  within the period required by EU Regulation 2018/858 Art. 61.

---

## 4. Security-by-Design

- Security is a normal-design concern. The SECURITY specialist reviews
  every specification; findings flow back to the spec author.
- A lightweight threat model is required for features introducing a new
  trust boundary or new external integration (new supplier feed, new
  tier-1 partner, new dealer-portal SSO federation, new consumer-portal
  payment provider).
- Data sensitivity is identified close to the data — column comments, JPA
  `@Comment`, OpenAPI schema annotations — not buried in prose.

---

## 5. Data Classification

The Automotive Spare Parts platform uses the four-tier classification from
the base, with concrete data-class mappings:

| Classification | Guidance                                                           | Typical data in this domain                                                                  |
| -------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| **Public**     | No harm if disclosed externally.                                   | Published parts catalog (post-recall information), generic dealer-locator data.              |
| **Internal**   | Intended for internal use; limited harm if disclosed.              | Internal cross-references, internal dealer-tier classification, OEM-internal SKU mappings.    |
| **Confidential** | Material harm if disclosed; access limited to authorized roles. | Dealer staff PII, end-customer PII, supplier contract terms, pricing data, warranty data, VIN (standalone). |
| **Restricted** | Severe harm or legal consequences if disclosed; need-to-know only. | VIN linked to identifiable owner, safety-critical part identifiers, OEM-internal engineering BoM, recall-campaign cohorts before public disclosure. |

Label entities at the level matching actual risk — not the worst-case
imaginable.

---

## 6. Privacy

**Personal data categories in scope**:

- Dealer staff: name, business email, login identifier, role assignments.
- End-customer (consumer-facing portal): name, contact, address, payment
  method (tokenised per PCI-DSS).
- VIN — when linked to an identifiable owner (warranty records, recall
  notifications, repair history).

**Retention** (per regulation):

| Record Type                                                | Retention             | Driving Regulation                                                                |
| ---------------------------------------------------------- | --------------------- | --------------------------------------------------------------------------------- |
| Dealer / end-customer account PII                          | Account lifecycle + 6 months grace | GDPR Art. 5(1)(c) data minimisation; GDPR Art. 17 right to erasure.                |
| VIN linked to an owner, in warranty / recall context       | 10 years              | GDPR Art. 17(3)(b) legal-retention exemption for safety records; ISO 26262 Part 8 §6 supporting processes. |
| Financial records (orders, invoices, refunds)              | 7 years               | SOX §404 (listed-company entity scope).                                            |
| Audit logs (security-relevant)                             | 7 years               | SOX §404 + alignment with financial-records retention.                             |
| Audit logs (warranty / recall safety)                      | 10 years              | ISO 26262 Part 8 §6.                                                               |
| Operational records (server logs, application logs)        | 90 days hot + 1 year cold | Operational diagnostics; no statutory minimum.                                     |
| Pricing change history                                     | 7 years               | EU Block Exemption 461/2010, TFEU Art. 101, SOX §404.                              |

**Data Subject Rights**:

- Access, rectification, portability — standard GDPR / UK GDPR handling.
- **Erasure** — honoured for dealer / end-customer PII per Art. 17. **Refused
  for warranty / recall records under Art. 17(3)(b)** with a documented
  retention-justification audit entry, until the 10-year window expires.
- Cross-border transfers (EU ↔ UK ↔ US) — declared per-specification with
  the legal basis (SCC, UK IDTA, adequacy decision).

---

## 7. Financial Controls

Applicable when specifications affect pricing, invoicing, refunds, warranty
claims, or revenue flows.

- **Segregation of duties** on:
  - Price proposal vs. price approval.
  - Warranty claim submission vs. claim approval.
  - High-value refund initiation vs. refund approval.
  - Cross-region pricing publication.
- **Audit-trail immutability** on every financial action; corrections create
  new audit records, never overwrite.
- **Currency** — every monetary value carries ISO 4217 currency code and
  explicit precision. The platform supports multi-currency for cross-region
  pricing.
- **SOX §404** — for the listed-company entity scope, internal financial
  controls over pricing publication and revenue recognition apply. Changes
  touching these surfaces declare SOX scope in `assumptions`.
- **PCI-DSS v4.0** — applies on the consumer-facing portal payment surface.
  Changes touching the payment surface MUST declare PCI scope.

---

## 8. Architecture Principles

| Principle                                        | Implication                                                                                |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| **API-first**                                    | Business capabilities are exposed as APIs (OpenAPI 3.x) before the UI is built.            |
| **Domain-owned data**                            | Bounded contexts (`parts-catalog`, `ordering`, `pricing`, `recall`, `warranty`, `supplier-integration`, `dealer-network`, `consumer-portal`) own their data; no cross-context database sharing. |
| **Event-driven across contexts**                 | Kafka for cross-context integration; synchronous coupling within a context.                |
| **Zero-trust-ish**                               | Workload identity (Vault dynamic secrets) for S2S; no network-position trust assumptions. |
| **Observability-by-design**                      | OpenTelemetry traces, structured logs to Datadog, custom domain metrics from day one.      |
| **Idempotency for retry-prone operations**       | Mandatory on order placement, warranty claim submission, recall-campaign assignment, pricing publication, supplier-feed inbound. |
| **Migration-safe data changes**                  | Liquibase / Flyway expand-and-contract for zero-downtime; never lock hot tables.           |
| **Anti-corruption layer at every external boundary** | AS2 gateway, Oracle 19c legacy DMS, payment providers all translate to canonical domain shapes. |

---

## 9. Quality Gates

### 9.1 Definition of Ready

A specification is ready for development when:

- [ ] Stakeholders have reviewed and agreed.
- [ ] Every mandatory section is present and non-empty (8 foundational + 3
      domain-added per `constitution.md` §2 / §2.1).
- [ ] All ESOS specialist findings flagged BLOCKING are resolved.
- [ ] Dependencies and assumptions are captured.
- [ ] Open questions are resolved or explicitly parked with an owner and a
      date.
- [ ] Where applicable: `recall_traceability` content describes propagation;
      `supplier_integration` content describes channel + auth + data
      minimisation; `pricing_controls` content describes SoD + anti-trust
      containment + audit-trail expectation.

### 9.2 Definition of Done

A feature is done when:

- [ ] Acceptance scenarios pass in GitLab CI (unit + integration + contract +
      relevant E2E).
- [ ] Coverage of new code meets the configured threshold (JaCoCo /
      Jest); critical modules (supersession resolver, VIN formatter,
      pricing scope) meet 90%+.
- [ ] SAST, dependency / SCA scan, secret detection, container image scan
      pass with no critical findings.
- [ ] Deployed via canary or blue-green to production with a documented
      rollback path.
- [ ] Datadog monitors / alerts in place for new user journeys.
- [ ] Audit records exist for security-relevant operations introduced
      (pricing publication, warranty approval, recall-campaign actions,
      supplier-feed onboarding).
- [ ] For safety-critical-part changes: ISO 26262 Part 8 §6 evidence
      linked.
- [ ] For changes touching the right-to-repair parts-data interface:
      independent-operator contract tests pass.

---

## 10. Audit & Traceability

Audit records MUST capture:

- **Who** — authenticated identity (Keycloak / Auth0 principal) or service
  principal (Vault-issued workload identity).
- **What** — the action performed and the entity affected.
- **When** — UTC timestamp, ISO 8601.
- **From which channel** — API, dealer portal UI, consumer portal UI, mobile
  parts-scan app, batch, Kafka consumer, EDI inbound, AS2 inbound, MCP.
- **Outcome** — success / failure, with a stable error / event identifier.

Audit records MUST be immutable from the application's perspective.
Corrections themselves generate new audit records.

---

## 11. Domain-Specific Regulations and Audit Regimes

<!-- esos:domain-customization -->

Every regulation listed below is referenced concretely — vague "GDPR-
compliant" or "ISO 26262-compliant" claims are insufficient.

### 11.1 GDPR (EU) and UK GDPR / DPA 2018

| Provision                             | Scope                                                                  | Controls implemented                                                                                                                                | Evidence expectations                                                                       |
| ------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Art. 5(1)(c) — Data minimisation** | All personal data, especially VIN-linked records.                      | Authorization scoping; VIN masking in logs; per-principal field allow-lists at the API boundary; supplier-side data-minimisation in EDI / AS2 maps. | Audit log of VIN access; VIN-log-leak test assertions; periodic VIN-scope authz spot-checks. |
| **Art. 17 — Right to erasure**        | Dealer / end-customer PII.                                             | Erasure workflow; per-bounded-context fan-out via Kafka `DataSubjectErasureRequested` event.                                                        | Erasure-test results; audit trail of erasure executions.                                    |
| **Art. 17(3)(b) — Legal-retention exemption** | Warranty and recall safety records.                              | Retention-justification audit entry; refusal-reason returned to data subject.                                                                       | Audit entries; retention-test results.                                                       |
| **Art. 32 — Security of processing**  | All personal data processing.                                          | TLS in transit; encryption at rest; Vault-managed secrets; Keycloak / Auth0 authentication; access control per role.                                | SAST / SCA / secret-scan reports from GitLab CI; access-review records.                       |

### 11.2 EU Regulation 2018/858 (Type-Approval) Art. 61 — Right to Repair

| Scope                                                              | Controls implemented                                                                                                                                                                                          | Evidence expectations                                                                                              |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Independent operator access to repair and parts data.              | Versioned parts-data interface; dedicated independent-operator authorisation scopes; contractually-fair access pricing; long-lead deprecation plan for any breaking change to the parts-data interface.       | Contract tests; access-review records; change-log of the parts-data interface; deprecation timelines for v1 → v2.   |

### 11.3 EU Block Exemption Regulation 461/2010 + TFEU Art. 101 — Anti-Trust

| Scope                                                                                  | Controls implemented                                                                                                                                                                                                                                 | Evidence expectations                                                       |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Pricing data across regions and dealer tiers; aftermarket competition rules.           | Pricing-scope authorisation at the query layer (region predicate mandatory); segregation of duties on price publication; legal-counsel-gated cross-region pricing review; audit trail with proposer + approver + scope on every price change.       | Pricing-publication audit trail; legal sign-off records on cross-region.    |

### 11.4 ISO 26262 — Functional Safety, Part 8 §6 (Supporting Processes for Safety-Related Parts)

| Scope                                                                                  | Controls implemented                                                                                                                                                                          | Evidence expectations                                                                                                            |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Changes touching safety-critical parts (per glossary).                                 | Per-specification confidence-threshold escalation to 0.85; safety-case reference in the specification; traceability matrix linking FR / SC / AC → tests → safety-case items.                  | Test traceability matrix; safety-case linkage in CHANGELOG of the affected service; ADR signed off by safety engineering.        |

### 11.5 PCI-DSS v4.0

| Scope                                                                                  | Controls implemented                                                                                                                                | Evidence expectations                                                                |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Consumer-facing portal payment surface.                                                | Tokenisation by the payment provider; PAN never stored in clear; PCI scope declared per change; payment-surface tests assert no PAN log leak.       | PCI scope declaration in `assumptions`; payment-surface test results.                |

### 11.6 SOX §404 (Listed-Company Scope)

| Scope                                                                                  | Controls implemented                                                                                                                                                       | Evidence expectations                                                                                              |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Internal financial controls over pricing publication, warranty payouts, refunds.       | Segregation of duties; immutable audit trail with proposer + approver; 7-year retention.                                                                                   | Pricing / warranty / refund audit trails; access-review records; change-management evidence on financial-record-affecting services. |

<!-- /esos:domain-customization -->

---

## 12. Constitution Maintenance

- The constitution itself follows semantic versioning (`constitution.md`
  §10).
- Amendments require sign-off appropriate to the change scope
  (MAJOR > MINOR > PATCH).
- Workspaces re-attach to a new constitution version explicitly; they are
  not auto-migrated.
- The constitution maintainer keeps `CHANGELOG.md` current; the Git log of
  this repository is the secondary record.
