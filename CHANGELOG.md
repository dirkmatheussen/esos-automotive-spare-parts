# Changelog — Automotive Spare Parts ESOS Plugin

All notable changes to the **Automotive Spare Parts ESOS Plugin** are recorded
here. The plugin follows semantic versioning per `constitution.md` §10.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Each entry records a version, ratification date, and the contract changes from
the previous version. The plugin pins to a specific base version via
`plugin.json.inherits_from`; re-derivation against a newer base is always a
deliberate, conscious act.

---

## [1.0.0] — 2026-05-17

Initial derivation from Generic Plugin Constitution v3.1.0.

- **Derived from brief** `/tmp/esos-brief-automotive-spare-parts.md`
  (snapshot retained for replay on a future base MAJOR bump).
- **Severity tier**: `relaxed` (explicitly chosen; see `constitution.md` §1.4
  for rationale).
- **Risk profile**: `medium`.
- **Mandatory sections**: foundational 8 + 3 domain-added —
  `recall_traceability`, `supplier_integration`, `pricing_controls`
  (`constitution.md` §2.1).
- **Confidence threshold**: 0.70 default; per-specification escalation to
  0.80 for cross-region pricing or supplier-onboarding changes, and to 0.85
  for recall-campaign workflows or safety-critical-part changes
  (`constitution.md` §4.1).
- **Inheritance**: `esos-generic-plugin-constitution@3.1.0`. This plugin is
  fully self-contained per `plugin.json.self_containment.policy: strict` and
  carries its own copy of every ruleset, common skill, review skill, subagent
  shell, shared file, and the validate workflow skill.
- **Domain-specific BLOCKING additions** (NOT tier-aware — BLOCKING at every
  tier):
  - VIN values logged unmasked.
  - Counterfeit-part path introduced into ordering or distribution without
    explicit containment.
  - A change touching parts data, supplier feeds, or order flow without
    `recall_traceability` content beyond a bare "N/A".
  - Cross-region pricing flow introduced without `pricing_controls` content.
- **Tech stack** (concrete): Java 21 / Spring Boot 3.x / TypeScript+React /
  React Native / PostgreSQL 16 / Oracle 19c (read-only legacy DMS) / Redis /
  Kafka / AS2 (EDI gateway) / Keycloak (B2B) / Auth0 (consumer-facing) /
  HashiCorp Vault / Terraform / GitLab CI / OpenTelemetry → Datadog.
- **Regulations cited specifically** (`domain/governance-policies.md`): GDPR
  Art. 5(1)(c), Art. 17, Art. 17(3)(b), Art. 32; UK GDPR / DPA 2018; EU
  Regulation 2018/858 Art. 61 (right-to-repair access); EU Block Exemption
  Regulation 461/2010; ISO 26262 Part 8 §6; PCI-DSS v4.0; SOX §404; TFEU
  Art. 101 (anti-trust).
- **Jurisdictions in scope**: EU, UK, US.
- **Glossary** carries 14 automotive domain terms beyond the cross-domain
  set (well above the `relaxed` tier minimum of 1).
- **`skills/esos-create-constitution/` is absent** — derived plugins do not
  derive further plugins.

---

**Maintained by**: ESOS Constitution Administrator.
**Reporting issues**: surface findings during a re-audit via
`esos-validate-constitution`; they will be triaged into the next
MINOR/PATCH release.
