# Automotive Spare Parts ESOS Constitution

> **Type**: Domain-specific constitution derived from the Generic Plugin
> Constitution v3.1.0. The Generic Plugin Constitution is the foundational
> floor; this document specialises it for the Automotive Spare Parts B2B
> domain.
> **Status**: Authoritative for workspaces that attach to this constitution.
> **Form**: Packaged as a Claude Code plugin source. See [`plugin.json`](plugin.json).
>
> ---
>
> This document is intended for two uses:
>
> 1. **Domain enforcement** — paired with [`VALIDATION.md`](VALIDATION.md) and
>    the five [`rulesets/`](rulesets/), it is the contract every specification
>    under this constitution is validated against.
> 2. **Self-audit** — paired with [`VALIDATION.md`](VALIDATION.md), it is the
>    baseline against which this plugin re-audits itself after any amendment.
>
> **Customization markers**:
>
> - `{{ TOKEN }}` — inline substitution; any token still present in this file
>   is a derivation defect.
> - `<!-- esos:domain-customization -->` — block has been rewritten for the
>   Automotive Spare Parts domain.
> - `<!-- esos:keep -->` — block is part of the inherited floor and is
>   preserved verbatim from the base.

---

## 1. Context and Foundational Stance

<!-- esos:keep -->

This constitution is **foundational** — it is the floor every derived plugin
starts from. It establishes the **ground rules** for the ESOS pipeline:

- The five specialist agent classes and their pipeline ordering (§3 below).
- The minimum mandatory specification section set (§2 below).
- The traceability and audit requirements (§7 below).
- The customization boundaries — what derivations MAY and MUST NOT do (this section
  and the inheritance contract at the bottom of each `<!-- esos:keep -->` block).

A derived plugin **MAY** tighten any rule defined here. It **MUST NOT** weaken
any rule this constitution flags as a `MUST` or `MUST NOT`, and it **MUST NOT**
remove or relax any `<!-- esos:keep -->` block.

<!-- /esos:keep -->

### 1.1 Domain Description

<!-- esos:domain-customization -->

**Automotive Spare Parts** is a B2B platform for ordering, distributing, and
tracking OEM and aftermarket automotive spare parts across a multi-tier supply
chain. Users include OEM parts managers, tier-1 and tier-2 suppliers, central
and regional distribution centres, franchise and independent dealers, and
end-customer repair shops. Errors propagate into vehicle safety (wrong part
fitted), commercial exposure (counterfeit parts, cross-region pricing
collusion), and regulatory exposure (recall traceability, EU right-to-repair
access for independent operators).

Specifications under this constitution typically describe new ordering
capabilities, supplier integrations, pricing models, recall-traceability
features, dealer-portal enhancements, and mobile parts-scan flows. They are
reviewed by product, supply chain, finance, security, legal/compliance, and
operations.

<!-- /esos:domain-customization -->

### 1.2 Ways of Working

- Specifications are produced before implementation; ESOS specialist agents validate
  each specification against this constitution before downstream artefacts are generated.
- Cross-functional review (product, security, compliance, engineering, operations) is
  the norm; specialist agents surface findings as input to that review, not as a
  replacement for it.
- Findings are addressed by editing the specification and re-running validation, not by
  overriding agents.

### 1.3 Governance

- The constitution is the authoritative description of how this domain validates
  specifications. Local team practices that contradict it must be reconciled in writing.
- Amendments follow the process in §10.
- Deviations from a published constitution version on a per-specification basis MUST be
  declared in the specification's `assumptions` section with explicit rationale.

### 1.4 Severity Tier

<!-- esos:keep -->

Every constitution derived from this base declares a **severity tier** that calibrates
how strictly the generic baseline checks (`VALIDATION.md` Sections B–D) gate publication
and how strictly mandatory-section presence is enforced. The tier does **not** relax any
foundational rule — Section A of `VALIDATION.md` (foundational conformance) remains
BLOCKING at every tier.

Three tiers are defined:

| Tier      | Intent                                                                                  | Audience                                                                                  |
| --------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `strict`  | Maximum enforcement. All baseline defaults are BLOCKING; quality heuristics are ADVISORY. | Regulated, safety-critical, or high-blast-radius domains; the conservative default.        |
| `normal`  | Balanced enforcement. Stylistic and concreteness checks demote to ADVISORY; structural and substantive checks remain BLOCKING. | Mainstream business domains where rigour is expected but pragmatism is rewarded.           |
| `relaxed` | Minimum enforcement above the foundational floor. Many baseline checks are ADVISORY; Section D heuristics are informational. | Internal tooling, prototypes, and low-blast-radius derivations where speed matters.        |

A derived plugin declares its tier in §8 (`severity_tier`). Tier-aware behavior is
defined in two places:

- `VALIDATION.md` — per-check tier matrix (which checks BLOCK at which tier).
- §6.1 below — default severity mapping for finding categories, qualified by tier.

The default tier when a derivation brief omits `SEVERITY_TIER` is **`strict`**. A
derivation MAY at any time tighten its tier (e.g. `normal` → `strict`) without a major
semver bump; loosening its tier (e.g. `strict` → `normal`) is a MAJOR change per §10
because it weakens the published contract.

A derivation MUST NOT mix tiers across files; the tier declared in §8 governs the entire
derived plugin.

<!-- /esos:keep -->

**This derivation's tier is `relaxed`.** Rationale: the Automotive Spare Parts
platform under this constitution is a mainstream B2B supply-chain product with
a `medium` risk profile, where speed of iteration on the dealer-portal and
supplier-integration surface outweighs the cost of treating stylistic and
concreteness checks as ADVISORY. The safety-critical exposures the domain
carries (recall traceability, supersession correctness, VIN handling,
right-to-repair access) are NOT relaxed by the tier — they are surfaced as
BLOCKING items in the rulesets directly (rather than relying on baseline
tier-aware checks), so `relaxed` does not weaken the domain-specific
contract. Specifications touching genuinely safety-critical parts (per the
glossary entry `Safety-Critical Part`) MUST escalate to a stricter local
posture via the specification's `assumptions` section and an
`assumptions`-declared confidence-threshold raise.

Concrete checks demoted at `relaxed` (vs. `strict`) are recorded in §6.1
below and in the `assumptions`-style note in `README.md`.

---

## 2. Mandatory Specification Sections

<!-- esos:keep -->

Every specification under a constitution derived from this base **MUST** contain the
following sections. These form the **foundational floor**: derived plugins MAY add
sections, but MUST NOT remove any of these.

| Section Key                | Label                       | Responsible Agent     | Description                                                                                |
| -------------------------- | --------------------------- | --------------------- | ------------------------------------------------------------------------------------------ |
| `use_case_traceability`    | Requirements Traceability   | ANALYST               | References to parent artifact(s) — Use Case (UC-xxx), Epic (EP-xxx), Feature (FE-xxx), or User Story (US-xxx) — with coverage and deltas. (Section key retained under its legacy name for tooling stability; it accepts traceability to any of the four agile-friendly artifact types.) |
| `user_scenarios`           | User Scenarios              | ANALYST               | Prioritized user stories (P1/P2/P3) with Given/When/Then acceptance scenarios; happy-path AND error-path. Features/epics may reference child stories rather than restate scenarios. |
| `functional_requirements`  | Functional Requirements     | ANALYST               | Numbered FR-xxx, RFC 2119 normative language, independently testable                       |
| `key_entities`             | Key Entities                | ANALYST               | Entities and relationships when data is involved                                           |
| `success_criteria`         | Success Criteria            | ANALYST + TESTING     | Numbered SC-xxx, measurable, technology-agnostic                                           |
| `assumptions`              | Assumptions                 | ANALYST               | Explicit assumptions and scope decisions                                                   |
| `security_compliance`      | Security & Compliance       | SECURITY              | Data classification, authN/Z, encryption, audit (when in scope)                            |
| `internationalization`     | Internationalisation        | COMPLIANCE            | Supported locales, fallback, formatting (when user-visible text is in scope)               |

<!-- /esos:keep -->

### 2.1 Domain-Specific Mandatory Sections

<!-- esos:domain-customization -->

The Automotive Spare Parts constitution adds three domain-specific mandatory
sections. Every specification MUST contain these — at `relaxed` tier the
specification MAY scope them out via an `assumptions` declaration referencing
this section, but the section header MUST still be present.

| Section Key             | Label                       | Responsible Agent             | Description                                                                                                                                                                                                                                       |
| ----------------------- | --------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `recall_traceability`   | Recall Traceability         | COMPLIANCE                    | For every change touching parts data, supplier feeds, or order flow: how recall identifiers (campaign ID, affected part numbers, affected VIN cohort) propagate to orders, dealer notifications, and warranty records. References to glossary terms `Recall Campaign`, `Supersession`, `Safety-Critical Part`. |
| `supplier_integration`  | Supplier Integration        | SECURITY + COMPLIANCE         | For every change interacting with a supplier feed: the channel (EDI / AS2 / Kafka), the auth model (tenant identity, certificate-based, OAuth), the data-minimisation posture (which supplier fields enter our domain), and the tier of the supplier (Tier-1 / Tier-2 / aftermarket).                              |
| `pricing_controls`      | Pricing Controls            | COMPLIANCE                    | For every change touching pricing: the segregation-of-duties model (who proposes, who approves), the anti-trust containment posture per EU Block Exemption Regulation 461/2010 and TFEU Art. 101 (no cross-region collusion patterns), and the audit-trail expectation for price changes.                       |

These sections complement the foundational eight; they do not replace any.

<!-- /esos:domain-customization -->

### 2.2 Section Discipline

The 8 foundational section **keys** (§2) plus the 3 domain-added keys (§2.1)
MUST appear in `mandatory_section_keys` (§8). How strictly *presence and
content* are enforced varies by tier:

| Tier      | All sections required present & non-empty                                                       | `security_compliance` / `internationalization` exception                                                                                       |
| --------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `strict`  | Yes. Empty headers do not count. `N/A — {{ reason }}` permitted only when the change has no plausible impact on that section, and the reason is specific. | Same rule — N/A requires a specific reason. ANALYST treats free-form "N/A" as BLOCKING.                                                         |
| `normal`  | Yes for the 6 non-conditional sections. Empty headers do not count.                              | `N/A — {{ reason }}` is freely permitted for `security_compliance` and `internationalization`; ANALYST treats a free-form N/A as ADVISORY.       |
| `relaxed` | Yes for the 6 non-conditional sections. Empty headers do not count.                              | `security_compliance` and `internationalization` MAY be scoped out via an `assumptions` declaration; the section header MAY then be omitted entirely. |

This derivation's tier (`relaxed`) follows the third row.

- The ANALYST specialist treats missing-but-required sections as **BLOCKING** at all tiers
  for the 6 non-conditional foundational sections AND for the 3 domain-added sections
  (the section keys themselves are the foundational floor — the tier only relaxes how
  "present and non-empty" is enforced for the two conditional baseline sections).

---

## 3. Specialist Agent Catalog

<!-- esos:keep -->

This constitution wires the five foundational specialist classes to local agent
prompts. The ordering is fixed:

```
ANALYST → SECURITY → COMPLIANCE → CODING → TESTING → VALIDATION
```

**Analysis steps (ANALYST, SECURITY, COMPLIANCE) MUST execute before implementation
steps (CODING, TESTING).** Derived plugins MAY reorder within those groups but
MUST NOT violate this rule.

<!-- /esos:keep -->

### 3.1 Agent Catalog (esosAgentCatalog)

```json
{
  "esosAgentCatalog": {
    "version": 1,
    "resolvePromptFilesFrom": "CONSTITUTION_REPO",
    "agents": {
      "BUSINESS_REQUIREMENTS_VERIFICATION": {
        "promptFile": "rulesets/analyst.md"
      },
      "SECURITY_REQUIREMENTS_VERIFICATION": {
        "promptFile": "rulesets/security.md"
      },
      "COMPLIANCE_REQUIREMENTS_VERIFICATION": {
        "promptFile": "rulesets/compliance.md"
      },
      "IMPLEMENTATION_ARTIFACT_GENERATION": {
        "promptFile": "rulesets/coding.md"
      },
      "TEST_ARTIFACT_GENERATION": {
        "promptFile": "rulesets/testing.md"
      }
    }
  }
}
```

### 3.2 Specialist Waivers

A derived plugin **MAY** declare a specialist class as waived, but each waiver:

- MUST emit a `CONSTITUTION_WAIVER` trace event with rationale (§7 below).
- MUST be justified in writing in this section.
- MUST NOT waive ANALYST or VALIDATION (the structural backbone).

This constitution declares no specialist waivers. All five classes (ANALYST,
SECURITY, COMPLIANCE, CODING, TESTING) run for every specification under this
constitution.

---

## 4. Confidence Thresholds

<!-- esos:keep -->

Default confidence threshold for every specialist step: **0.70** (confidence-based
routing). When a step's confidence falls below the threshold:

1. A `LOW_CONFIDENCE` trace event is emitted with score and threshold.
2. Allowed corrective paths execute (rework by same specialist, escalation, additional
   review) — but only as permitted by this constitution.
3. The run is not marked successful until thresholds are met or the run is explicitly
   stopped.

<!-- /esos:keep -->

### 4.1 Per-Domain Threshold Adjustments

<!-- esos:domain-customization -->

The Automotive Spare Parts domain carries a `medium` risk profile overall.
Specifications touching genuinely safety-critical parts (per the glossary
entry `Safety-Critical Part`) or recall-campaign workflows SHOULD raise the
threshold via the specification's `assumptions` section to `0.85`, matching
the safety-critical guidance below.

| Risk Profile (applied per-specification)                  | Threshold |
| --------------------------------------------------------- | --------- |
| Routine ordering, distribution, or dealer-portal changes  | 0.70      |
| Cross-region pricing changes; supplier-integration onboarding | 0.80      |
| Recall-campaign workflows; safety-critical-part changes; warranty-affecting changes | 0.85   |

The default thresholds enforced for every run:

```yaml
confidence_thresholds:
  default: 0.70
  per_step:
    SECURITY: 0.70
    COMPLIANCE: 0.70
```

Per-specification escalation to `0.80` or `0.85` is captured in the
specification's `assumptions` section with an explicit reason ("touches
safety-critical part SC-12345", "introduces cross-region pricing flow").

<!-- /esos:domain-customization -->

### 4.2 Allowed Corrective Paths

A specialist whose output is below threshold MAY:

- **Rework** — re-execute with a refined prompt, up to 3 total attempts.
- **Escalate** — pass to another specialist with a hand-off note.
- **Request additional review** — pause the run and request human review.

A specialist MAY NOT bypass its own findings, mark BLOCKING findings as ADVISORY, or
suppress trace events.

---

## 5. External Link Policy

<!-- esos:keep -->

Constitution Markdown and specifications MAY contain hyperlinks to external resources.
Derived plugins MUST enforce the following at publish time:

- Schemes, hosts, and folder path patterns are validated against the organization's
  allowlist.
- Disallowed targets BLOCK constitution publication with actionable diagnostics.
- ESOS MUST NOT blindly fetch external links; participants follow links with their own
  credentials.
- Any preflight check (e.g., reachability) MUST use controlled egress, MUST deny private
  IP ranges, and MUST deny cloud metadata endpoints (SSRF).
- Non-TLS (`http://`) URLs are rejected by default; the derived plugin MAY allow
  specific intranet exceptions.

<!-- /esos:keep -->

### 5.1 Domain Link Allowlist

<!-- esos:domain-customization -->

```yaml
external_links:
  allowed_schemes: ["https"]
  allowed_hosts:
    - "confluence.example-auto.com"          # internal docs (specs, ADRs, runbooks)
    - "sharepoint.example-tenant.com"        # tenant-shared documents (legal, contracts)
    - "supplier-portal.example-tier1.com"    # tier-1 supplier portal (catalog, EDI status)
  blocked_hosts: []
  notes: >
    Supplier portals beyond `supplier-portal.example-tier1.com` MUST be added
    here via a constitution amendment (MINOR semver bump) before being
    referenced from any specification. Public OEM portals (manufacturer parts
    catalogs, recall registries) are out of scope for this allowlist — those
    are accessed by participants with their own credentials and are not
    embedded as links in specifications.

<!-- /esos:domain-customization -->

---

## 6. Validation Rules for Repository Content

<!-- esos:keep -->

When a specification is validated:

- Validation runs against **Git-held content at a recorded commit SHA** — not a database
  copy, not a UI draft, not "the latest". For queued runs, the revision is resolved at
  promotion to executing, not at enqueue time.
- Findings reference the specific Git revision validated.
- MCP-initiated and UI-initiated validation MUST produce identical outcomes for the same
  content + constitution (channel parity).
- Findings carry: severity (BLOCKING / ADVISORY), location (file + section), message
  (human-readable), message key (stable identifier for tooling), specialist class, and
  remediation guidance.

<!-- /esos:keep -->

### 6.1 Default Severity Mapping

The categories below have a **base severity** that applies at the `strict` tier and a
**tier-aware floor** that defines how the category may be demoted at looser tiers. This
derivation runs at **`relaxed`** — the right-most column applies to its routine runs.

**Always BLOCKING — at every tier (foundational floor, untouchable):**

- A mandatory section *key* is missing from `mandatory_section_keys` (§8).
- A requirement is untestable, vague, or contains no RFC 2119 normative keyword.
- Embedded secrets, tokens, or credentials of any kind.
- Missing requirements traceability — no parent artifact (Use Case, Epic, Feature, or User Story) cited for a change that has one.
- An external link target fails the allowlist policy.
- An authorization rule is missing on a sensitive operation.
- A breaking API change is proposed without a migration / deprecation plan.
- A `<!-- esos:keep -->` block is removed or weakened.
- The CODING or TESTING specialist role framing or 14 focus areas are removed or demoted.
- **VIN values logged unmasked** (domain-specific BLOCKING; see `rulesets/security.md` and `rulesets/coding.md`).
- **Counterfeit-part path introduced into ordering or distribution without explicit
  containment** (domain-specific BLOCKING; see `rulesets/coding.md` §14).
- **A change touching parts data, supplier feeds, or order flow without
  `recall_traceability` content** beyond a bare "N/A" (domain-specific BLOCKING;
  see `rulesets/compliance.md` §6).
- **Cross-region pricing flow introduced without `pricing_controls` content**
  (domain-specific BLOCKING; see `rulesets/compliance.md` §6).

**BLOCKING by default; tier-aware demotion permitted:**

| Finding category                                              | `strict`  | `normal`  | `relaxed` |
| ------------------------------------------------------------- | --------- | --------- | --------- |
| `internationalization` declaration absent when user-facing UI is in scope | BLOCKING  | ADVISORY  | ADVISORY  |
| `tech-stack.md` content is generic rather than concrete       | BLOCKING  | ADVISORY  | ADVISORY  |
| Severity-table labels inconsistent (`MAJOR` / `MINOR` / etc.) | BLOCKING  | ADVISORY  | ADVISORY  |
| Applicable regulations cited without specific articles        | BLOCKING  | BLOCKING  | ADVISORY  |
| A `DOMAIN_SPECIFIC_RISKS` entry surfaces nowhere              | BLOCKING  | BLOCKING  | ADVISORY  |
| Acceptance scenarios not in Given/When/Then form              | BLOCKING  | BLOCKING  | ADVISORY  |
| Tech-stack mechanisms named in agents inconsistent with `tech-stack.md` | BLOCKING  | BLOCKING  | ADVISORY  |
| Claude Code subagent or skill file absent                     | BLOCKING  | BLOCKING  | ADVISORY (file presence still BLOCKING under §9) |

**ADVISORY by default at every tier:**

- Style and clarity suggestions.
- Coverage gaps that don't prevent submission.
- Inconsistent or undefined terminology where the meaning is otherwise clear.
- Missing audit declaration on a low-impact, non-security-relevant operation.
- Section D heuristic findings (`VALIDATION.md` GEN-301..306). At `relaxed`, Section D
  findings are emitted as informational only; they do not appear in the BLOCKING /
  ADVISORY counts.

This constitution **does not downgrade** any "Always BLOCKING" item from the
base, and adds four domain-specific items to it (VIN log masking, counterfeit
containment, recall traceability content, pricing controls content). The
tier-aware table is preserved verbatim; the `relaxed` column is the active
contract.

---

## 7. Traceability and Audit

<!-- esos:keep -->

Every orchestration and validation run produces an immutable audit trail. The trail
MUST be sufficient to answer: who ran what, when, against which content, using which
constitution, with what outcomes.

The following trace events MUST be emitted by ESOS and MUST NOT be disabled by any
derived plugin:

- `RUN_STARTED`, `RUN_COMPLETED`, `RUN_FAILED` — orchestration lifecycle.
- `SPECIALIST_INVOKED`, `SPECIALIST_COMPLETED` — per-step lifecycle, with confidence.
- `LOW_CONFIDENCE` — emitted when a specialist's confidence is below the configured
  threshold (§4).
- `FINDING_EMITTED` — every BLOCKING / ADVISORY finding with its location and message
  key.
- `CONSTITUTION_WAIVER` — recorded when a specialist class is waived (§3.2) or a
  default-BLOCKING finding is downgraded by written justification.
- `VALIDATION_RESULT` — terminal outcome of the validation run.

A derived plugin MUST NOT:

- Disable trace event emission for any of the events listed above.
- Permit traces to contain secrets, tokens, or full sensitive payloads.
- Permit retroactive editing of trace records by non-administrative principals.

<!-- /esos:keep -->

---

## 8. Catalog Metadata

<!-- esos:domain-customization -->

```yaml
constitution_catalog_row:
  logical_id: "f4541aaf-e811-4b47-8aed-c7b41c6ee243"   # stable across versions
  version: 1                                            # integer; increment on every published change
  name: "Automotive Spare Parts Constitution"
  inherits_from: "Generic Plugin Constitution v3.1.0"   # foundational base
  severity_tier: "relaxed"                              # strict | normal | relaxed (see §1.4)
  mandatory_section_keys:
    - use_case_traceability
    - user_scenarios
    - functional_requirements
    - key_entities
    - success_criteria
    - assumptions
    - security_compliance
    - internationalization
    - recall_traceability       # domain-added (§2.1)
    - supplier_integration      # domain-added (§2.1)
    - pricing_controls          # domain-added (§2.1)
  domain_tags:
    - "automotive"
    - "spare-parts"
    - "supply-chain"
    - "b2b"
    - "oem"
    - "aftermarket"
```

<!-- /esos:domain-customization -->

---

## 9. Repository Layout

A plugin derived from this base MUST keep the following layout. The directory IS the
plugin — `plugin.json` at the root is the manifest, and the whole tree is the plugin
payload. Files marked `required` MUST exist; files marked `optional` MAY be added.

```
automotive-spare-parts/                        # the plugin root
├── plugin.json                                # required — manifest
├── .claude-plugin/
│   └── marketplace.json                       # required — marketplace wrapper
├── constitution.md                            # required — this document
├── README.md                                  # required — onboarding & overview
├── CLAUDE.md                                  # required — Claude Code rules
├── CHANGELOG.md                               # required — per-version contract deltas
├── VALIDATION.md                              # required — audit prompt
│
├── rulesets/                                  # required — authoritative specialist rulesets
│   ├── analyst.md                             # required
│   ├── security.md                            # required
│   ├── compliance.md                          # required
│   ├── coding.md                              # required — senior dev / software architect
│   └── testing.md                             # required — senior tester / QA architect
│
├── domain/                                    # required
│   ├── glossary.md                            # required
│   ├── governance-policies.md                 # required
│   └── tech-stack.md                          # required
│
├── shared/                                    # required
│   ├── normative-language.md                  # required
│   ├── security-baseline.md                   # required
│   └── acceptance-criteria-format.md          # required
│
├── agents/                                    # required — Claude Code subagent shells
│   ├── esos-analyst.md                        # required
│   ├── esos-security.md                       # required
│   ├── esos-compliance.md                     # required
│   ├── esos-coding.md                         # required
│   └── esos-testing.md                        # required
│
└── skills/                                    # required — Claude Code skills
    ├── esos-finding-emission/SKILL.md         # required — common
    ├── esos-ruleset-resolution/SKILL.md       # required — common
    ├── esos-severity-tier/SKILL.md            # required — common
    ├── esos-analyst-review/SKILL.md           # required — per-role
    ├── esos-security-review/SKILL.md          # required
    ├── esos-compliance-review/SKILL.md        # required
    ├── esos-coding-review/SKILL.md            # required
    ├── esos-testing-review/SKILL.md           # required
    └── esos-validate-constitution/SKILL.md    # required — workflow
```

The `skills/esos-create-constitution/` skill is **intentionally absent** —
derived plugins do not derive further plugins. That skill lives only in the
generic base.

**Self-containment** (`plugin.json` → `self_containment.policy: strict`): this
plugin contains every file it needs at runtime. It does NOT introduce a
runtime dependency on the generic base or any other ESOS plugin.

---

## 10. Governance and Amendment

<!-- esos:keep -->

Both this foundational constitution and every derived plugin follow
**semantic versioning**:

- **MAJOR** — removes or incompatibly redefines a specialist class, mandatory section,
  the inheritance contract, or a pipeline rule. Requires sign-off from the
  organization's constitution administrator.
- **MINOR** — adds a specialist skill, adds a mandatory section, raises a threshold,
  tightens severity. May be approved by the domain governance group.
- **PATCH** — clarifications and non-semantic edits. May be approved by the constitution
  maintainer.

Every published version is **immutable**. Changes create new versions. Workspaces
re-attach to the new version explicitly; they are not auto-migrated.

**Re-derivation on MAJOR base bumps.** Because each derived plugin is fully
self-contained (`plugin.json` → `self_containment.policy: strict`), a base MAJOR
bump never silently changes a derived plugin. When the base ships a MAJOR version,
derived plugins continue to operate against the version recorded in their
`plugin.json.inherits_from`. To adopt the new contract, the maintainer re-runs
`esos-create-constitution` from the new base against the original derivation
brief and publishes a new derived plugin version. The ESOS catalog tracks which
base version each plugin inherits from.

Each plugin (the base and every derivation) maintains its own `CHANGELOG.md`
recording the contract delta for every published version.

<!-- /esos:keep -->

---

## 11. How This Constitution Relates to the Generic Base

| Aspect                       | Generic Base v3.1.0                       | Automotive Spare Parts (this constitution)                 |
| ---------------------------- | ----------------------------------------- | ---------------------------------------------------------- |
| Mandatory sections           | Foundational minimum (8 keys)             | Foundational 8 + 3 domain-added (recall_traceability, supplier_integration, pricing_controls) |
| Confidence threshold         | 0.70 default                              | 0.70 default; per-spec escalation to 0.80 / 0.85 for cross-region pricing or safety-critical-part changes |
| Pipeline                     | Fixed order                               | Same order; no reorder                                     |
| Specialist waivers           | None                                      | None                                                       |
| Tech stack guidance          | Generic principles only                   | Concrete: Java 21 / Spring Boot 3 / React / PostgreSQL 16 / Kafka / AS2 / Keycloak / Auth0 / Vault / Terraform / GitLab CI / OpenTelemetry → Datadog |
| Glossary                     | Cross-domain terms only                   | 14 automotive domain terms added                           |
| Governance policies          | Cross-domain principles                   | Domain regulations cited specifically (GDPR articles, ISO 26262 part 8, EU Regulation 2018/858 Art. 61, EU 461/2010, TFEU Art. 101, PCI-DSS v4.0, SOX §404) |
| Severity overrides           | Defaults from §6.1                        | 4 domain-specific items added to "Always BLOCKING" (VIN log masking, counterfeit containment, recall traceability content, pricing controls content) |
| Severity tier (§1.4)         | Defines three tiers; no tier of its own   | `relaxed` (chosen by user; rationale in §1.4)               |

---

**Version**: 1.0.0 | **Ratified**: 2026-05-17 | **Last Amended**: 2026-05-17
**Inherits from**: `esos-generic-plugin-constitution@3.1.0` | **Manifest**: [`plugin.json`](plugin.json) | **Changes**: [`CHANGELOG.md`](CHANGELOG.md)
