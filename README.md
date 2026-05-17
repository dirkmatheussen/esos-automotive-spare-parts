# Automotive Spare Parts ESOS Plugin

> **Version**: 1.0.0 | **Ratified**: 2026-05-17 | **Last Amended**: 2026-05-17
> **Type**: Domain-specific ESOS constitution **packaged as a Claude Code
> plugin source**.
> **Inherits from**: [`esos-generic-plugin-constitution@3.1.0`](https://github.com/dirkmatheussen/esos-generic-plugin-constitution).

This repository is the **Automotive Spare Parts** domain plugin for ESOS — a
governance-as-code contract for a B2B platform that orders, distributes, and
tracks OEM and aftermarket automotive spare parts across a multi-tier supply
chain.

The directory itself is the plugin: `plugin.json` is the manifest,
`constitution.md` is the root document, and `rulesets/`, `domain/`, `shared/`,
`agents/`, and `skills/` together form the installable plugin payload.

---

## Derivation lineage

```
Generic Plugin Constitution v3.1.0       ← floor (ground rules)
        │ derive
        ▼
Automotive Spare Parts Constitution v1.0.0    ← this plugin (concrete contract)
```

Every ruleset, every common skill, every per-role review skill, every subagent
shell, every shared doc, and the validate workflow skill are **inlined here**.
This plugin has zero runtime dependencies on the generic base or any other
ESOS plugin (`plugin.json → self_containment.policy: strict`).

---

## What this domain covers

The Automotive Spare Parts platform under this constitution is used by:

- OEM parts managers — authoritative source for OEM part numbers, supersession
  chains, recall campaign data.
- Tier-1 and tier-2 suppliers — feed parts data and inventory via EDI / AS2 /
  Kafka.
- Central and regional distribution centres — fulfilment, inventory.
- Franchise and independent dealers — order placement, warranty claims, the
  dealer portal.
- End-customer repair shops — order parts under right-to-repair access (EU
  Regulation 2018/858 Art. 61) and via the consumer-facing portal.

Errors propagate into:

- **Vehicle safety** — wrong part fitted (supersession errors, counterfeit
  parts, safety-critical-part mis-routing).
- **Commercial exposure** — counterfeit parts, cross-region pricing collusion,
  anti-trust under TFEU Art. 101 and EU Block Exemption Regulation 461/2010.
- **Regulatory exposure** — recall traceability, EU right-to-repair access
  for independent operators, GDPR for VIN-linked data, SOX §404 for pricing
  and revenue controls (listed-company scope), PCI-DSS for the
  consumer-facing portal.

---

## Severity tier

This constitution declares **`severity_tier: relaxed`** (in
[`constitution.md`](constitution.md) §8). At `relaxed`, the following
baseline checks are **demoted to ADVISORY** relative to `strict`:

- GEN-103 — Given/When/Then mandated for acceptance scenarios.
- GEN-106 — Domain-term minimum (we ship 14; well above the `relaxed` minimum
  of 1).
- GEN-107 — Tech-stack file is concrete.
- GEN-108 — Governance policies cite specific regulations.
- GEN-109 — Domain risks surface somewhere.
- GEN-114 — Internationalisation declared when UI is in scope.
- GEN-115 — Consistent severity language.
- GEN-116 / GEN-117 / GEN-118 — `CLAUDE.md` / subagent / validate-skill
  content checks (file *presence* remains BLOCKING).
- GEN-205 — Tech-stack alignment across rulesets.
- GEN-301..306 — Section D heuristics, emitted as **informational** at
  `relaxed`.

The foundational floor (Section A `GEN-001..020`, plus GEN-101, GEN-102,
GEN-103a, GEN-103b, GEN-110, GEN-111, GEN-201, GEN-206, and the
embedded-secrets rule) remains BLOCKING at every tier. The four
domain-specific BLOCKING items added by this constitution (see §6.1 —
VIN log masking, counterfeit containment, recall-traceability content,
pricing-controls content) are NOT tier-aware and remain BLOCKING regardless
of the resolved tier.

Loosening this tier further (`relaxed` → not allowed; this is already the
loosest tier) is impossible; tightening (`relaxed` → `normal` or
`relaxed` → `strict`) is a MINOR semver bump per `constitution.md` §10.

---

## Repository structure

```
automotive-spare-parts/
├── plugin.json                                # manifest
├── .claude-plugin/marketplace.json            # single-plugin marketplace
├── README.md                                  # this file
├── CLAUDE.md                                  # Claude Code rules for this repo
├── CHANGELOG.md                               # per-version contract deltas
├── VALIDATION.md                              # audit prompt
├── constitution.md                            # root + esosAgentCatalog wiring
│
├── rulesets/                                  # authoritative specialist rulesets
│   ├── analyst.md
│   ├── security.md
│   ├── compliance.md
│   ├── coding.md                              # senior dev / software architect
│   └── testing.md                             # senior tester / QA architect
│
├── domain/
│   ├── glossary.md                            # cross-domain + 14 automotive terms
│   ├── governance-policies.md                 # regulations cited specifically
│   └── tech-stack.md                          # Java 21 / Spring Boot 3 / Postgres 16 / Kafka / …
│
├── shared/
│   ├── normative-language.md                  # RFC 2119 (copied from base)
│   ├── security-baseline.md                   # cross-cutting + VIN / supplier additions
│   └── acceptance-criteria-format.md          # Given/When/Then + automotive patterns
│
├── agents/                                    # Claude Code subagent shells (SLIM)
│   ├── esos-analyst.md
│   ├── esos-security.md
│   ├── esos-compliance.md
│   ├── esos-coding.md
│   └── esos-testing.md
│
└── skills/
    ├── esos-finding-emission/SKILL.md         # COMMON  — finding format
    ├── esos-ruleset-resolution/SKILL.md       # COMMON  — ruleset precedence
    ├── esos-severity-tier/SKILL.md            # COMMON  — strict/normal/relaxed
    ├── esos-analyst-review/SKILL.md           # REVIEW
    ├── esos-security-review/SKILL.md          # REVIEW
    ├── esos-compliance-review/SKILL.md        # REVIEW
    ├── esos-coding-review/SKILL.md            # REVIEW
    ├── esos-testing-review/SKILL.md           # REVIEW
    └── esos-validate-constitution/SKILL.md    # WORKFLOW — audit this plugin
```

`skills/esos-create-constitution/` is **intentionally absent** — derived
plugins do not derive further plugins.

---

## Agent pipeline

```
ANALYST → SECURITY → COMPLIANCE → CODING → TESTING → VALIDATION
```

Analysis (ANALYST, SECURITY, COMPLIANCE) precedes implementation review
(CODING, TESTING). The order is fixed by `constitution.md` §3 and cannot
be re-ordered across the analysis / implementation boundary.

---

## Install

The repo ships `plugin.json` plus `.claude-plugin/marketplace.json` and is
installable in Claude Code via the standard `/plugin` flow. Pick one:

```text
# From a local clone (recommended during early adoption):
/plugin marketplace add /Users/Dirk/Documents/Cursur-Projects/esos/automotive-spare-parts
/plugin install esos-automotive-spare-parts@esos-automotive-spare-parts

# From GitHub (once the plugin is published; pin to @<tag> or @<sha> for production):
/plugin marketplace add <org>/esos-automotive-spare-parts
/plugin install esos-automotive-spare-parts@esos-automotive-spare-parts

# Ad-hoc local test, no marketplace registration:
claude --plugin-dir /Users/Dirk/Documents/Cursur-Projects/esos/automotive-spare-parts
```

For a declarative team setup via `settings.json`, add an `enabledPlugins`
entry pointing at this directory and pin the version.

---

## Using this with Claude Code

| To do this                                                       | Use this                                                             |
|---|---|
| Audit this plugin against the generic base                       | Skill `esos-validate-constitution` (auto-triggers on "audit our automotive-spare-parts plugin") |
| Deep-dive on a specialist's territory                            | Spawn the matching subagent: `esos-analyst`, `esos-security`, `esos-compliance`, `esos-coding`, `esos-testing` |
| Apply a single specialist's review without spawning the subagent | Invoke the matching skill: `esos-analyst-review`, `esos-security-review`, `esos-compliance-review`, `esos-coding-review`, `esos-testing-review` |
| Understand the rules of this repo                                | Read [`CLAUDE.md`](CLAUDE.md)                                        |
| Understand version history                                       | Read [`CHANGELOG.md`](CHANGELOG.md)                                  |

The subagent shells in `agents/` are thin wrappers — their authoritative
ruleset is the corresponding `rulesets/<role>.md`. Updates to the ruleset flow
to the subagent automatically; no duplication.

---

## Customization markers

| Marker | Meaning |
|---|---|
| `{{ TOKEN }}` | Inline placeholder — none should remain in this derivation; any residual token is a derivation defect. |
| `<!-- esos:domain-customization -->` | The block that follows has been rewritten for the Automotive Spare Parts domain. |
| `<!-- esos:keep -->` | The block is part of the inherited floor — preserved verbatim from the generic base. |

A future amendment to this constitution MUST NOT remove or weaken any
`<!-- esos:keep -->` block.

---

## Relationship to the generic base

- The generic base defines **what every plugin must satisfy** and provides a
  sensible starting point. It lives separately as
  `esos-generic-plugin-constitution@3.1.0`.
- This plugin describes **the Automotive Spare Parts domain's rules within
  that starting point**.

This plugin may tighten anything in the base. It may extend with additional
sections (and does — see `constitution.md` §2.1), agents, glossary entries,
policies, or stack rules. It may **not** weaken any rule the base flags as a
`MUST` or `MUST NOT`. Its `plugin.json.inherits_from` is
`esos-generic-plugin-constitution@3.1.0`.

This plugin MUST NOT introduce a runtime dependency on another plugin (see
`plugin.json` → `self_containment.policy: strict`).

---

## Related resources

- [`constitution.md`](constitution.md) — root document
- [`CLAUDE.md`](CLAUDE.md) — rules orienting Claude Code in this repo
- [`VALIDATION.md`](VALIDATION.md) — audit prompt (drives the validate skill)
- [`CHANGELOG.md`](CHANGELOG.md) — per-version contract deltas
- [`plugin.json`](plugin.json) — plugin manifest
- [`/tmp/esos-brief-automotive-spare-parts.md`](file:///tmp/esos-brief-automotive-spare-parts.md) — the derivation brief that produced this plugin (replayable on a future base MAJOR bump)
