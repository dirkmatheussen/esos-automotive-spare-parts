# CLAUDE.md — Automotive Spare Parts ESOS Constitution (v1.0.0)

This repository is the **Automotive Spare Parts** domain plugin for ESOS,
derived from the Generic Plugin Constitution v3.1.0 on 2026-05-17. The
directory you are reading is a Claude Code plugin source — its `plugin.json`,
`agents/`, `skills/`, `rulesets/`, `domain/`, and `shared/` together form an
installable plugin payload.

## What you do here

When the user works in this repo, the typical intents are:

1. **Author or refine a specification** under this constitution (typically in
   a separate workspace). The five specialists run against that specification
   per the pipeline order in `constitution.md` §3.
2. **Re-audit this constitution after edits** → invoke the
   `esos-validate-constitution` skill. The skill defaults its candidate path
   to the current directory.
3. **Propose an amendment to this constitution** → see `constitution.md` §10.
   Any contract change triggers a semver bump and a `CHANGELOG.md` entry.
   Confirm with the user before editing — most users intend to author specs,
   not amend the constitution.

The **create a constitution** intent does NOT apply here. This is a derived
plugin; it does not derive further plugins. Use the generic base
(`esos-generic-plugin-constitution`) for that.

## Hard rules (the floor)

This constitution inherits from the Generic Plugin Constitution v3.1.0.
The rules below are asserted by `constitution.md`, the five `rulesets/*.md`
files, and the domain-specific additions in `rulesets/*.md` §14 / §6 / §10;
you MUST NOT propose changes that violate them.

- **Severity tier: `relaxed`**. Documented in `constitution.md` §1.4 and §8.
  Loosening this tier is impossible (it is the loosest tier); tightening
  (`relaxed` → `normal` or `relaxed` → `strict`) is a MINOR semver bump per
  `constitution.md` §10. The relaxed tier does NOT relax the
  domain-specific BLOCKING items below.
- **Five specialist classes are fixed** (`constitution.md` §3):
  - ANALYST → `BUSINESS_REQUIREMENTS_VERIFICATION`
  - SECURITY → `SECURITY_REQUIREMENTS_VERIFICATION`
  - COMPLIANCE → `COMPLIANCE_REQUIREMENTS_VERIFICATION`
  - CODING → `IMPLEMENTATION_ARTIFACT_GENERATION` — senior developer /
    software architect
  - TESTING → `TEST_ARTIFACT_GENERATION` — senior tester / QA architect
- **Pipeline ordering** is `ANALYST → SECURITY → COMPLIANCE → CODING → TESTING
  → VALIDATION` (`constitution.md` §3). Analysis MUST precede implementation.
- **Mandatory section minimum** is the 8-key set in `constitution.md` §2 plus
  the 3 domain-added keys in §2.1 (`recall_traceability`,
  `supplier_integration`, `pricing_controls`). All 11 keys MUST appear in
  `mandatory_section_keys`.
- **No secrets, tokens, API keys, or credentials** anywhere in any artifact.
  Always BLOCKING — never tier-aware.
- **No VIN may be logged unmasked.** Always BLOCKING. See
  `rulesets/security.md` §10 and `rulesets/coding.md` §14.
- **No counterfeit-part path introduced into ordering or distribution
  without explicit containment.** Always BLOCKING. See `rulesets/coding.md`
  §14.
- **No change touching parts data, supplier feeds, or order flow without
  `recall_traceability` content** beyond a bare "N/A". Always BLOCKING. See
  `rulesets/compliance.md` §6.
- **No cross-region pricing flow introduced without `pricing_controls`
  content.** Always BLOCKING. See `rulesets/compliance.md` §6.
- **Audit trail integrity** — never propose changes that disable trace events
  (`constitution.md` §7) or permit retroactive trace edits.
- **Self-containment is the law** — this plugin contains every file it needs.
  No cross-plugin runtime dependencies. See `plugin.json` →
  `self_containment.policy: strict`.

## Layout — what lives where

| Path | What it is | Touch? |
|---|---|---|
| `plugin.json` | Manifest. `spec_version`, `inherits_from`, provided agents/skills, self-containment policy, severity tier mirror. | Only on plugin version bump. |
| `.claude-plugin/marketplace.json` | Single-plugin marketplace wrapper. Enables `/plugin marketplace add` + `/plugin install`. Keep `metadata.version` and the plugin entry's `version` in sync with `plugin.json.version`. | Only on plugin version bump. |
| `constitution.md` | Root constitution. Severity tier (`relaxed`); 11 mandatory section keys (8 foundational + 3 domain-added); domain BLOCKING items in §6.1. | Only on plugin version bump. |
| `rulesets/<role>.md` | **Authoritative** specialist rulesets — domain-specialised for Automotive Spare Parts. CODING (§14) and TESTING (§14) carry the domain-risk lens. | Only on plugin version bump. |
| `domain/glossary.md` | Cross-domain glossary + 14 automotive terms (`OEM`, `VIN`, `ECU`, `Supersession`, `BoM`, `SKU`, `Tier-1 Supplier`, `Cross-Reference`, `Recall Campaign`, `Warranty Claim`, `Right to Repair`, `Safety-Critical Part`, `Counterfeit Part`, `Aftermarket Part`). | Only on plugin version bump. |
| `domain/governance-policies.md` | Cross-domain principles + Automotive Spare Parts regulation citations (GDPR articles, ISO 26262 Part 8, EU 2018/858 Art. 61, EU 461/2010, TFEU Art. 101, PCI-DSS v4.0, SOX §404). | Only on plugin version bump. |
| `domain/tech-stack.md` | Concrete stack: Java 21 / Spring Boot 3.x / TypeScript+React / React Native / PostgreSQL 16 / Oracle 19c / Redis / Kafka / AS2 EDI / Keycloak / Auth0 / HashiCorp Vault / Terraform / GitLab CI / OpenTelemetry → Datadog. | Only on plugin version bump. |
| `shared/normative-language.md` | RFC 2119 — copied verbatim from the base. | Only on plugin version bump. |
| `shared/security-baseline.md` | Base baseline + automotive items (VIN handling, supplier-feed auth, recall data access controls). | Only on plugin version bump. |
| `shared/acceptance-criteria-format.md` | Given/When/Then + automotive scenario patterns. | Only on plugin version bump. |
| `agents/esos-<role>.md` | Claude Code subagent shells. Description mentions Automotive Spare Parts so auto-delegation routes correctly. | Only on plugin version bump. |
| `skills/esos-finding-emission/` | Common skill — YAML finding format. Byte-identical to the base. | Only on plugin version bump. |
| `skills/esos-ruleset-resolution/` | Common skill — ruleset precedence. Byte-identical to the base. | Only on plugin version bump. |
| `skills/esos-severity-tier/` | Common skill — strict/normal/relaxed resolution. Byte-identical to the base. | Only on plugin version bump. |
| `skills/esos-<role>-review/` | Per-role review skill — body matches the base; optional `## Domain-specific notes — Automotive Spare Parts` section may be appended. | Only on plugin version bump. |
| `skills/esos-validate-constitution/` | Workflow skill — audits this constitution. Description domain-tuned; defaults candidate path to current directory. | Only on plugin version bump. |
| `VALIDATION.md` | Long-form audit prompt with ~40 numbered checks. The `esos-validate-constitution` skill points to it. Copied verbatim from base for self-containment. | Only on plugin version bump. |
| `CHANGELOG.md` | Per-version contract deltas. | Append on every release. |

## Customization markers

Three markers govern what a future amendment may change:

| Marker | Meaning |
|---|---|
| `{{ TOKEN }}` | Inline placeholder; no residual tokens should remain in this derivation. Any residual = derivation defect. |
| `<!-- esos:domain-customization -->` | The block has already been rewritten for Automotive Spare Parts. |
| `<!-- esos:keep -->` | Inherited floor; MUST be preserved verbatim or tightened (never relaxed). |

## How the pieces fit (the three rings)

```
   ┌────────────────────────────────────────────────────────────────┐
   │ Workflow skill                                                 │
   │ esos-validate-constitution    (no create skill in derivations) │
   └────────────────────────────────┬───────────────────────────────┘
                                    │ composes
                                    ▼
   ┌────────────────────────────────────────────────────────────────┐
   │ Common skills (cross-cutting discipline, byte-identical to base)│
   │ esos-finding-emission    esos-ruleset-resolution                │
   │ esos-severity-tier                                              │
   └────────────────────────────────┬───────────────────────────────┘
                                    │ are used by
                                    ▼
   ┌────────────────────────────────────────────────────────────────┐
   │ Per-role review skills (focus areas + message keys + outputs)  │
   │ esos-analyst-review   esos-security-review   esos-compliance-… │
   │ esos-coding-review    esos-testing-review                      │
   └────────────────────────────────┬───────────────────────────────┘
                                    │ are invoked by
                                    ▼
   ┌────────────────────────────────────────────────────────────────┐
   │ Subagent shells (role identity + pipeline position; SLIM)      │
   │ esos-analyst   esos-security   esos-compliance                 │
   │ esos-coding    esos-testing                                    │
   └────────────────────────────────┬───────────────────────────────┘
                                    │ read
                                    ▼
   ┌────────────────────────────────────────────────────────────────┐
   │ Authoritative rulesets (this plugin's source of truth)         │
   │ rulesets/{analyst,security,compliance,coding,testing}.md       │
   │  +  domain/    +  shared/                                      │
   └────────────────────────────────────────────────────────────────┘
```

## Default behavior

- **Treat `constitution.md` as the source of truth** for this plugin's rules.
  Never invent.
- **Before editing the constitution**, confirm with the user — amendments
  trigger a semver bump per `constitution.md` §10 and a `CHANGELOG.md`
  entry.
- **Use the skills** for audit workflows — don't freelance a checklist.
- **Spawn the matching subagent** when deep-diving on a specialist's
  territory. The subagent will pull in `esos-<role>-review` plus the three
  common skills.

## What you do NOT do here

- Do NOT write production source code in this repo. This is a constitution,
  not an implementation. Source code for the Automotive Spare Parts platform
  itself lives in separate repositories under this constitution.
- Do NOT propose deriving by copying anything other than the generic base
  (`esos-generic-plugin-constitution@3.1.0`).
- Do NOT remove or weaken `<!-- esos:keep -->` blocks.
- Do NOT collapse the 14 focus areas in `rulesets/coding.md` or
  `rulesets/testing.md` — they are protected by `VALIDATION.md` checks
  GEN-103a / GEN-103b.
- Do NOT downgrade the four domain-specific Always-BLOCKING items in §6.1
  (VIN log masking, counterfeit containment, recall-traceability content,
  pricing-controls content) — these are NOT tier-aware.
- Do NOT introduce cross-plugin runtime dependencies. Self-containment is
  the law (`plugin.json` → `self_containment.policy`).

## When asked something the skills don't cover

If the user asks a question outside audit / amendment (e.g. "why does this
constitution require `recall_traceability` content?", "what counts as a
safety-critical part?", "which regulations does this satisfy?"), answer from
`constitution.md`, `rulesets/*.md`, and `domain/governance-policies.md`
directly. Cite section numbers. Don't invent rationale. For version-history
questions, cite `CHANGELOG.md`. For the derivation brief that produced this
plugin, refer to `/tmp/esos-brief-automotive-spare-parts.md` if still present.
