# Glossary (Automotive Spare Parts)

This glossary defines **cross-domain terminology** plus **Automotive Spare
Parts domain-specific terms** used across all specifications and agent
prompts in this constitution.

Every specification under this constitution SHOULD use terms from this
glossary exactly. Inconsistent or undefined terminology is flagged as
**ADVISORY** by the ANALYST specialist.

---

## General Terms

| Term                  | Abbreviation | Definition                                                                                              |
| --------------------- | ------------ | ------------------------------------------------------------------------------------------------------- |
| Specification         | Spec         | A structured description of a feature or change, written for review before implementation.              |
| Constitution          | —            | The governance document that tells ESOS how to validate specifications under a given workspace.        |
| Workspace             | —            | The unit ESOS attaches a constitution to; typically corresponds to a product or product area.          |
| Functional Requirement| FR           | A numbered, normative, independently testable requirement (FR-001, FR-002, …) in a specification.      |
| Success Criterion     | SC           | A numbered, measurable, technology-agnostic outcome (SC-001, SC-002, …) in a specification.            |
| Acceptance Scenario   | AC           | A Given/When/Then scenario describing expected observable behaviour, owned by a user story.            |
| User Story            | —            | A short statement of user-visible value, scoped to a single actor and outcome.                         |
| Use Case              | UC           | A higher-level description of a recurring user-system interaction; specifications cite UC-xxx.         |
| Definition of Ready   | DOR          | The conditions a specification meets before implementation begins.                                     |
| Definition of Done    | DOD          | The conditions a feature meets before it is considered complete.                                       |
| Stakeholder           | —            | Anyone with an interest in the outcome of the change (business, ops, compliance, security, legal).     |

---

## Architecture & Integration Terms

| Term                          | Abbreviation | Definition                                                                                       |
| ----------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| Application Programming Interface | API      | A service interface exposed for programmatic access.                                              |
| Domain Event                  | —            | An event scoped to a single product domain, used for internal choreography.                      |
| Integration Event             | —            | An event shared across domain boundaries or with external systems.                               |
| Canonical Data Model          | CDM          | An agreed schema for shared business objects.                                                    |
| Service-to-Service            | S2S          | Communication between backend services, typically authenticated via platform identity.           |
| Idempotency Key               | —            | A client-supplied identifier used to safely retry a mutating operation without double-effect.    |
| Optimistic Concurrency        | —            | A concurrency-control pattern using a version field to detect conflicting writes.                |
| Event Envelope                | —            | The common metadata wrapper for events (CloudEvents is a typical default).                       |
| Backwards Compatibility       | BC           | The property that a new version of an interface still works for existing clients.                |
| Backend-for-Frontend          | BFF          | A backend service tailored to a specific frontend (e.g. dealer portal); aggregates and adapts.   |
| Electronic Data Interchange   | EDI          | Standardised B2B document exchange (X12 in NA, EDIFACT in EU); used here for supplier feeds.     |
| Applicability Statement 2     | AS2          | A protocol for transporting EDI documents securely over HTTPS with S/MIME encryption + signing.  |
| Anti-Corruption Layer         | ACL          | A translation layer that prevents an external model from leaking into a domain model.            |

---

## Security & Data Terms

| Term                                | Abbreviation | Definition                                                                                       |
| ----------------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| Personally Identifiable Information | PII          | Data that can identify an individual, directly or in combination with other data.                |
| Protected Health Information        | PHI          | Health-related personal data subject to specialized regulation (e.g. HIPAA). Out of scope here.  |
| Data Subject                        | —            | The individual whose personal data is being processed (GDPR term).                               |
| Data Classification                 | —            | A label indicating data sensitivity (e.g. Public / Internal / Confidential / Restricted).        |
| Audit Log                           | —            | An immutable record of security-relevant events.                                                 |
| Segregation of Duties               | SoD          | Control requiring that a single principal cannot both initiate and approve a sensitive operation.|
| Multi-Tenancy                       | —            | A deployment where multiple distinct tenant organizations share infrastructure with isolation.   |
| Server-Side Request Forgery         | SSRF         | An attack where a server is induced to make outbound requests on the attacker's behalf.          |
| Trust Boundary                      | —            | A perimeter at which data crossing requires authentication, authorization, or validation.        |
| Threat Model                        | —            | A structured description of assets, threats, controls, and residual risk for a feature.          |

---

## Delivery & Operations Terms

| Term                                  | Abbreviation | Definition                                                                                       |
| ------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| Pull Request                          | PR           | A proposed change submitted for review before merging.                                           |
| Continuous Integration                | CI           | Automated build and test on every commit / PR.                                                   |
| Continuous Delivery                   | CD           | Automated deployment to staging or production after CI passes.                                   |
| Static Application Security Testing   | SAST         | Automated scanning of source code for security issues.                                           |
| Dynamic Application Security Testing  | DAST         | Automated scanning of a running application for security issues.                                 |
| Software Composition Analysis         | SCA          | Automated scanning of dependencies for known vulnerabilities.                                    |
| Service Level Objective               | SLO          | A target for a service's reliability or performance metric.                                      |
| Service Level Agreement               | SLA          | A contractual commitment to one or more SLOs.                                                    |
| Recovery Time Objective               | RTO          | The maximum acceptable time to restore service after disruption.                                 |
| Recovery Point Objective              | RPO          | The maximum acceptable amount of data loss measured in time.                                     |
| Dead-Letter Queue                     | DLQ          | A holding queue for messages that cannot be processed after retries.                             |

---

## ESOS-Specific Terms

| Term                       | Abbreviation | Definition                                                                                                |
| -------------------------- | ------------ | --------------------------------------------------------------------------------------------------------- |
| Specialist Class           | —            | One of the five ESOS agent classes: BUSINESS / SECURITY / COMPLIANCE / IMPLEMENTATION / TEST verification.|
| Pipeline                   | —            | The ordered sequence of specialist steps a validation run executes (`constitution.md` §3).                 |
| Confidence Threshold       | —            | The minimum specialist confidence below which corrective paths trigger (`constitution.md` §4).             |
| Constitution Waiver        | —            | An explicit declaration that a specialist class is skipped, with recorded rationale (`constitution.md` §3.2 + §7). |
| Specification Binding      | —            | The snapshot of specifications captured at run start; the run validates against this binding.             |
| Trace Event                | —            | An immutable audit-trail entry (`constitution.md` §7).                                                     |
| Channel Parity             | —            | The property that MCP-initiated and UI-initiated runs produce identical outcomes for the same inputs.     |

---

## Domain Terms — Automotive Spare Parts

<!-- esos:domain-customization -->

The 14 terms below are the Automotive Spare Parts domain vocabulary. Every
specification under this constitution uses these terms exactly. The minimum
required at this constitution's tier (`relaxed`) is 1; the brief supplied 14,
all retained.

| Term                              | Abbreviation | Definition                                                                                                                                                                                                                                                                                  |
| --------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Original Equipment Manufacturer   | OEM          | The vehicle manufacturer or its captive parts arm; the authoritative source for OEM part numbers.                                                                                                                                                                                              |
| Aftermarket Part                  | —            | A part manufactured by a third party (not the OEM) for the same fitment; subject to different warranty and liability rules.                                                                                                                                                                    |
| Vehicle Identification Number     | VIN          | 17-character identifier of an individual vehicle (ISO 3779 structure, ISO 3780 check-digit); personal data when linked to an owner. MUST be masked in logs / traces / metrics (last 6 sequential characters redacted) — see `rulesets/security.md` §8 and `rulesets/coding.md` §14.            |
| Electronic Control Unit           | ECU          | Embedded controller in the vehicle; ECU parts are safety-related per ISO 26262 Part 8 §6.                                                                                                                                                                                                       |
| Supersession                      | —            | When one part number is replaced by another; orders for the superseded number MUST route to the successor via the canonical supersession resolver (see `rulesets/coding.md` §14).                                                                                                              |
| Bill of Materials                 | BoM          | Structured parts list for a vehicle assembly or sub-assembly.                                                                                                                                                                                                                                  |
| Stock Keeping Unit                | SKU          | Inventory identifier; a single part number may map to several SKUs across packaging or region.                                                                                                                                                                                                |
| Tier-1 Supplier                   | —            | A direct supplier to the OEM; tier-2 and below sit further upstream. Recorded on the `Supplier` entity for routing, risk-classification, and contract management.                                                                                                                              |
| Cross-Reference                   | —            | Mapping between OEM and aftermarket part numbers for the same fitment.                                                                                                                                                                                                                         |
| Recall Campaign                   | —            | Regulator-driven action to repair or replace a defective part across a population of vehicles. Identified by a campaign ID, an affected-part-number set, and an affected-VIN cohort. Propagation flow is described in the `recall_traceability` section of every change touching parts data. |
| Warranty Claim                    | —            | Claim against the OEM or supplier under the original-equipment warranty regime; retained per `domain/governance-policies.md` for the legal-retention window.                                                                                                                                  |
| Right to Repair                   | —            | EU regulatory right of independent operators to access OEM repair and parts data under Regulation 2018/858 Art. 61. The parts-data interface consumed by independent operators is versioned separately and gates breaking changes (see `rulesets/coding.md` §14 and `rulesets/compliance.md` §6). |
| Safety-Critical Part              | —            | A part whose failure can directly cause injury (brakes, airbags, steering, restraint systems, certain ECUs); requires ISO 26262 Part 8 §6 process evidence. Changes touching safety-critical parts trigger per-specification confidence-threshold escalation to 0.85 (see `constitution.md` §4.1). |
| Counterfeit Part                  | —            | A part falsely presented as OEM or as a certified aftermarket equivalent; a primary brand, safety, and regulatory risk. Counterfeit-containment is enforced at supplier-feed ingestion (signed provenance attestation; see `rulesets/coding.md` §14 and `rulesets/security.md` §10).         |

<!-- /esos:domain-customization -->

---

Add project-specific terms as they emerge; keep definitions concise. Flag
specifications that use undefined or ambiguous terms as
**NEEDS CLARIFICATION**.
