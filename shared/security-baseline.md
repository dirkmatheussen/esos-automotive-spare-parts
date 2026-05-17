# Security Baseline

A security checklist included by the SECURITY and CODING specialists,
applied to every specification under this constitution. Each item applies
when its trigger condition is met — not every item applies to every
specification.

---

## Identity & Access

- [ ] User authentication uses a recognized mechanism. The Automotive Spare
      Parts platform standards are **Keycloak** (OIDC) for B2B and **Auth0**
      (OIDC) for the consumer-facing portal, per `domain/tech-stack.md`.
- [ ] Service-to-service calls use platform-provided identity (HashiCorp
      Vault dynamic secrets via Kubernetes or PKI backends); long-lived
      shared secrets are not used where workload identity is available.
- [ ] Authorization rules are declared for every sensitive operation: who
      may do what.
- [ ] Multi-tenant / multi-user isolation is enforced server-side; UI-only
      filtering is not used as a security control.
- [ ] **Right-to-repair access scoping**: independent operators (per EU
      Regulation 2018/858 Art. 61) access parts data via dedicated
      authorisation scopes; their scope is declared whenever a parts-data
      interface is modified.
- [ ] Privileged operations use just-in-time access where it is available.
- [ ] Default-deny: a request without a known role is denied, not granted
      a default role.
- [ ] Token lifetimes are bounded; refresh-token rotation is in place where
      applicable.

## Data Protection

- [ ] Every data entity in scope is classified (Public / Internal /
      Confidential / Restricted, per `domain/governance-policies.md` §5).
- [ ] Data in transit over untrusted networks uses TLS (1.2+; prefer 1.3).
      **AS2 supplier feeds** use AS2-mandatory encryption (S/MIME with at
      least AES-256).
- [ ] Data at rest in PostgreSQL 16, Oracle 19c, and Redis uses the
      platform's standard encryption. Redis cache slots holding personal
      data or pricing have at-rest encryption enabled.
- [ ] Secrets, tokens, signing keys, AS2 partner credentials, EDI VAN
      credentials, and connection strings live in **HashiCorp Vault** —
      never plaintext in code, config, repos, or specifications.
- [ ] Personal data fields and **VIN columns** carry sensitivity /
      retention metadata at the data definition (column comment, JPA
      `@Comment`).
- [ ] Backup data inherits the same classification and protection as the
      primary store.

## Audit & Non-Repudiation

- [ ] Security-relevant events are audited:
  - Authentication failures and successes (configurable verbosity).
  - Authorization denials.
  - Pricing publication (proposer + approver per `pricing_controls`).
  - Warranty claim approvals / rejections.
  - Recall-campaign creation and propagation.
  - Supplier-feed onboarding and credential rotation.
  - High-impact approvals (cross-region pricing publication, safety-
    critical-part substitution).
- [ ] Each audit record captures: who, what, when (UTC ISO 8601), on which
      entity, from which channel (API / dealer portal UI / consumer portal
      UI / mobile parts-scan / batch / Kafka consumer / EDI inbound / AS2
      inbound / MCP).
- [ ] Audit records are immutable from the application's perspective;
      corrections generate new audit records, never overwrite.
- [ ] Audit trail retention matches the applicable audit regime per
      `domain/governance-policies.md` §6 — typically 7 years for SOX
      §404-relevant; 10 years for ISO 26262 Part 8 §6 safety records and
      GDPR Art. 17(3)(b) legal-retention warranty / recall records.

## Input Safety

- [ ] External URL inputs are protected against SSRF: allowlist +
      controlled egress + private-IP-range denial + cloud-metadata-endpoint
      denial.
- [ ] Database queries against PostgreSQL 16 and Oracle 19c use
      parameterized statements; no string concatenation, no dynamic-SQL
      composition from user input.
- [ ] External / user input is validated at trust boundaries (Spring
      `@Valid` / Jakarta Bean Validation; schema validation; size limits;
      content-type checks).
- [ ] **VIN inputs** are validated against the 17-character ISO 3779
      pattern AND ISO 3780 check-digit at the trust boundary, via the
      shared `VinValidator`. Rejection does NOT leak whether a VIN exists
      in the system (no enumeration disclosure — 404 / 403 responses are
      byte-identical and timing-identical within the budget).
- [ ] **Supplier feed payloads** (EDI X12, EDIFACT, AS2) are validated
      against the agreed schema before processing; oversized or
      unexpected payloads are rejected at the AS2 gateway.
- [ ] File uploads (parts catalog imports, recall-campaign attachments)
      declare type / size limits and content-type validation; uploaded
      files are scanned before processing where applicable.
- [ ] Sensitive values (VIN, dealer-staff PII, end-customer PII, supplier
      credentials, pricing, warranty / recall identifiers, AS2 partner
      keys) do not appear in logs, trace attributes, or metrics. **Logger
      configuration enforces a VIN-masking filter** (last 6 sequential
      characters redacted); developer discipline alone is insufficient.

## API Surface Hygiene

- [ ] Error responses do not leak internal exception messages, stack
      traces, or configuration values.
- [ ] Pagination is declared for list operations that can grow (parts
      catalog browse, order history, recall-campaign vehicle cohorts).
- [ ] Rate limiting is declared for unauthenticated and tenant-scoped
      endpoints — including the consumer-facing portal and the
      right-to-repair parts-data interface.
- [ ] CORS policy is explicit; no wildcard for credentialed endpoints.
- [ ] Security headers (HSTS, CSP, X-Content-Type-Options, X-Frame-Options
      where applicable) are configured per platform standard.

## DevSecOps Gates

- [ ] **GitLab CI** runs SAST (SpotBugs / FindSecBugs for Java; ESLint
      security plugins for TS/React).
- [ ] GitLab CI runs dependency / SCA scanning (OWASP Dependency-Check /
      GitLab dependency scanning) with an agreed critical-CVE policy.
- [ ] GitLab CI runs secret detection (gitleaks; complemented by GitLab's
      built-in secret detection) at pre-commit and in CI.
- [ ] Container or artifact builds are scanned before deployment.
- [ ] No specification proposes bypassing or disabling security gates
      without a clear, signed-off reason in `assumptions`.
- [ ] Production deployment artifacts are pinned by digest, not floating
      tag.

---

## Common Threats and Default Controls

| Threat                       | Typical Control                                                                  |
| ---------------------------- | -------------------------------------------------------------------------------- |
| Unauthorized data access     | Server-side authorization enforcement; token scope validation.                   |
| PII exposure                 | Data classification; filtered logging; response-field allow-listing.             |
| VIN exposure                 | Authorization-scoped queries; **VIN-masking filter in logs / traces / metrics**; enumeration-disclosure prevention. |
| Counterfeit parts in supply chain | Provenance-attestation check at AS2 gateway; tier-1 supplier onboarding workflow with legal sign-off. |
| Recall data over-exposure    | Authorization scoping for regulator-facing and dealer-facing roles only; audit on every recall-campaign read. |
| Cross-region pricing leak    | Region predicate mandatory on pricing queries; separate cross-region pricing port with audit. |
| Anti-trust collusion         | Segregation-of-duties on price publication; legal-counsel-gated cross-region pricing review. |
| Right-to-repair non-compliance | Versioned parts-data interface with dedicated independent-operator scopes; breaking changes deprecated long-lead. |
| Supply chain attack          | Dependency scanning; pinned versions; trusted registries; SBOM generation.       |
| Credential leakage           | Pre-commit secret detection; HashiCorp Vault; rotation policy.                   |
| Stolen AS2 partner credential | Certificate-based mTLS with mandatory rotation; AS2 inbound audit; replay detection.       |
| SSRF                         | URL allowlist; egress firewall; private-IP-range denial; metadata-endpoint deny. |
| Privilege escalation         | Tightly-scoped role definitions; just-in-time privileged access; review of role assignments. |
| Injection (SQL / NoSQL / OS) | Parameterized queries; input validation at trust boundaries; principle of least query privilege. |
| Cross-site scripting         | Output encoding by default in the React UI; CSP enforcement.                     |
| Cross-site request forgery   | Same-site cookies + anti-CSRF tokens for state-changing requests.                |
| Insecure deserialization     | Deny untrusted-source deserialization; allow-list types.                         |

---

## Domain-Specific Additions

<!-- esos:domain-customization -->

Automotive Spare Parts adds the following checklist items beyond the base:

- [ ] **VIN handling** — every VIN-bearing path uses the shared
      `VinFormatter` (masks for output) and `VinValidator` (ISO 3779 +
      3780 check-digit). Raw `String` manipulation of VINs in production
      paths = BLOCKING (`coding.security.vin_raw_handling`).
- [ ] **VIN enumeration disclosure prevention** — VIN-not-found and
      VIN-unauthorised responses are byte-identical and timing-identical
      within the budget. Tested per `rulesets/testing.md` §14.
- [ ] **AS2 supplier feeds** — certificate-based mutual authentication
      with mandatory rotation; rotation cadence declared in
      `supplier_integration`.
- [ ] **Recall data access controls** — recall-campaign payloads
      (affected VIN cohort, affected part numbers) scoped to regulator-
      facing and dealer-facing roles; widened scope requires a
      `CONSTITUTION_WAIVER` trace event with rationale.
- [ ] **Pricing scope** — pricing repository queries always include a
      region predicate derived from the authenticated principal's scope;
      cross-region reads go through a separate `CrossRegionPricingPort`
      with audit emission.
- [ ] **OEM identity boundaries** — OEM-only catalog data (engineering
      BoM, unpublished supersession candidates) is scoped to OEM-internal
      principals only; surface to dealer / supplier principals requires
      an explicit authorisation rule.
- [ ] **Counterfeit-containment at supplier-feed ingestion** —
      supplier-feed onboarding requires a signed parts-catalog provenance
      attestation at the AS2 gateway boundary before the payload reaches
      our domain. Unsigned / invalidly-signed payloads are rejected.
- [ ] **Mobile token storage** — React Native parts-scan app stores
      tokens in the platform secure store (iOS Keychain / Android
      Keystore); tokens revocable from the backend on dealer / device
      deprovisioning.
- [ ] **Right-to-repair access preservation** — narrowing or removing
      independent-operator access to the parts-data interface requires
      legal sign-off; breaking changes go through a long-lead deprecation
      plan per EU Regulation 2018/858 Art. 61.

<!-- /esos:domain-customization -->
