# Volvo SO&T ESOS Plugin

> **Version**: 1.0.0 | **Ratified**: 2026-06-01 | **Last Amended**: 2026-06-01
> **Type**: Domain constitution **packaged as a Claude Code plugin source**.
> **Lineage**: Generic Plugin Constitution v4.2.2 → **Volvo SO&T v1.0.0**.
> **Severity tier**: `relaxed`.

This repository is the ESOS constitution for **Volvo SO&T** — Service Operations &
Technology / Service Supply Chain. It governs specifications for the platforms that
supply service parts to dealers and customers for maintenance and repair across the
Volvo Group and its JVs: prognostics, diagnostics, maintainability, service operations,
parts planning and replenishment, distribution-centre and service-centre fulfilment, and
Reman core renovation.

It is **derived** from the Generic Plugin Constitution v4.2.2 and is **fully
self-contained**: it ships its own copy of the five specialist subagents, the auxiliary
repository health-check agent, the three common skills, the five per-role review skills,
the two health skills, and the validate workflow skill. It has no runtime dependency on
the generic base (`plugin.json` → `self_containment.policy: strict`).

---

## What is ESOS?

**ESOS** — **Enterprise Specification Orchestration System** — is an AI-assisted
pipeline that turns governance into code and applies it before software gets built. Five
specialist agents (analyst, security, compliance, coding, testing) read each
specification, check it against this written constitution, and emit structured findings.
Findings are addressed by editing the specification and re-running validation — not by
overriding agents.

- **Specifications come before implementation.** A spec describes user scenarios,
  requirements, success criteria, security/compliance posture, and key entities of a
  change. ESOS validates it before any downstream artefact is generated.
- **The rules live in this constitution.** A small repository of Markdown files declares
  which sections a spec MUST contain, which regulations apply (GDPR, ISO 26262, SOX,
  PCI-DSS, EU Type-Approval/right-to-repair, Art. 101 TFEU anti-trust, EU AI Act), which
  data sensitivities are in scope (VIN/PII, safety-critical parts, pricing, recall), the
  sanctioned tech stack, and the Volvo SO&T domain risks.
- **Specialist agents enforce it.** The pipeline order —
  `ANALYST → SECURITY → COMPLIANCE → CODING → TESTING → VALIDATION` — means analysis
  precedes implementation review, every time.
- **Every check leaves a trace.** Trace events (`LOW_CONFIDENCE`, `CONSTITUTION_WAIVER`,
  finding emission) are immutable.

---

## Severity tier — `relaxed`

This plugin declares the **`relaxed`** tier in `constitution.md` §8. The derivation brief
sets `RISK_PROFILE: low` and an explicitly lightweight posture, so many Section B–D
baseline checks are emitted as **ADVISORY** to let teams move quickly. The foundational
floor is unaffected: embedded secrets, missing requirements traceability, missing
authorization on a sensitive operation, weakened `<!-- esos:keep -->` blocks, and removal
of the CODING/TESTING role framing remain **BLOCKING** at every tier.

Concretely demoted relative to `strict` (now ADVISORY): generic `tech-stack` concreteness
checks, severity-label consistency, `internationalization`-absent when UI is in scope,
and Section D heuristics (informational). Domain BLOCKING items the plugin keeps despite
the tier include VIN reachable outside an authorised scope, VIN in URL/log, cross-region
pricing leakage, supplier/EDI endpoints without mutual auth, and missing supersession
resolution (see `rulesets/*.md` severity tables).

> **Note on the chosen tier.** The data in scope (safety-critical part identifiers,
> recall/warranty records, VIN/PII, pricing with anti-trust exposure) would ordinarily
> justify `strict`. The brief deliberately chose `relaxed` for a "light" plugin.
> Tightening later (`relaxed` → `normal` → `strict`) is a MINOR change; loosening is a
> MAJOR change (`constitution.md` §10).

---

## Repository structure

```
volvo-sot/                                     # the plugin root
├── plugin.json                                # manifest (inherits_from, provides)
├── .claude-plugin/
│   └── marketplace.json                       # single-plugin marketplace wrapper
├── README.md                                  # this file
├── CLAUDE.md                                  # rules orienting Claude in this repo
├── CHANGELOG.md                               # per-version contract deltas
├── VALIDATION.md                              # audit prompt — validation flow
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
│   ├── glossary.md                            # cross-domain + Volvo SO&T terms
│   ├── governance-policies.md                 # retention, regulations, audit regimes
│   └── tech-stack.md                          # concrete Volvo SO&T stack
│
├── shared/
│   ├── normative-language.md                  # RFC 2119
│   ├── security-baseline.md                   # security checklist + Volvo additions
│   └── acceptance-criteria-format.md          # Given/When/Then + Volvo patterns
│
├── agents/                                    # Claude Code subagent shells (SLIM)
│   ├── esos-analyst.md
│   ├── esos-security.md
│   ├── esos-compliance.md
│   ├── esos-coding.md
│   ├── esos-testing.md
│   └── esos-health-check.md                   # auxiliary (repo health scan)
│
└── skills/
    ├── esos-finding-emission/SKILL.md         # COMMON  — finding format & discipline
    ├── esos-ruleset-resolution/SKILL.md       # COMMON  — ruleset precedence
    ├── esos-severity-tier/SKILL.md            # COMMON  — strict/normal/relaxed
    ├── esos-analyst-review/SKILL.md           # REVIEW  — analyst focus walk
    ├── esos-security-review/SKILL.md          # REVIEW  — security focus walk
    ├── esos-compliance-review/SKILL.md        # REVIEW  — compliance focus walk
    ├── esos-coding-review/SKILL.md            # REVIEW  — 14 coding focus areas
    ├── esos-testing-review/SKILL.md           # REVIEW  — 14 testing focus areas
    ├── esos-repo-health-check/SKILL.md        # HEALTH  — scan an evidence repo
    ├── esos-health-scoring/SKILL.md           # HEALTH  — signal rubric + JSON schema
    └── esos-validate-constitution/SKILL.md    # WORKFLOW — audit this plugin
```

The `esos-create-constitution` skill is **intentionally absent** — derived plugins do
not derive further plugins.

---

## Customization markers

| Marker | Meaning |
|---|---|
| `{{ TOKEN }}` | Inline placeholder — every occurrence is replaced in this derivation. |
| `<!-- esos:domain-customization -->` | A block rewritten with Volvo SO&T content. |
| `<!-- esos:keep -->` | Inherited floor — kept verbatim or tightened, never relaxed. |

These markers still apply if the team further customizes this constitution (e.g. a
workspace-level override). Any further edit that weakens a `keep` block is BLOCKING.

---

## Install

This repo ships `plugin.json` plus `.claude-plugin/marketplace.json` and is installable
in Claude Code via the standard `/plugin` flow. Pick one:

```text
# From GitHub (recommended; pin to @<tag> or @<sha> for production):
/plugin marketplace add dirkmatheussen/esos-volvo-sot
/plugin install esos-volvo-sot@esos-volvo-sot

# From a local clone:
/plugin marketplace add /absolute/path/to/volvo-sot
/plugin install esos-volvo-sot@esos-volvo-sot

# Ad-hoc local test, no marketplace registration:
claude --plugin-dir /absolute/path/to/volvo-sot
```

For a declarative team setup, add the marketplace and plugin to your `settings.json`
`plugins` block using the same `esos-volvo-sot@esos-volvo-sot` identifier.

---

## Using this with Claude Code

| To do this | Use this |
|---|---|
| Author or refine a Volvo SO&T specification | Write the spec against `constitution.md`; the specialists validate it |
| Audit this plugin after edits | Skill `esos-validate-constitution` (auto-triggers on "validate the Volvo SO&T plugin") |
| Run a repo health check on an evidence/implementation repo | Agent `esos-health-check` or skill `esos-repo-health-check` |
| Deep-dive on a specialist's territory | Spawn the matching subagent: `esos-analyst`, `esos-security`, `esos-compliance`, `esos-coding`, `esos-testing` |
| Apply a single specialist's review without spawning the subagent | Invoke the matching `esos-<role>-review` skill |
| Understand the rules of this repo | Read [`CLAUDE.md`](CLAUDE.md) |
| Understand version history | Read [`CHANGELOG.md`](CHANGELOG.md) |

**Single source of truth**: subagent shells are thin wrappers — their authoritative
ruleset is the corresponding `rulesets/<role>.md` file, and their focus-area discipline
lives in the matching `esos-<role>-review` skill.

---

## Relationship to the generic base

This plugin **tightens and specializes** the Generic Plugin Constitution v4.2.2. It adds
three domain mandatory sections (`recall_traceability`, `supplier_integration`,
`pricing_controls`), domain-specific BLOCKING items in every ruleset, the Volvo SO&T
glossary, concrete stack and governance, and a domain health rubric. It does **not**
weaken any base `MUST` / `MUST NOT` or any `<!-- esos:keep -->` block, and its
`plugin.json` declares `inherits_from: "esos-generic-plugin-constitution@4.2.2"`.

When the base ships a MAJOR version, this plugin keeps operating against v4.2.2 until the
maintainer re-derives it from the new base against the original brief
(`Volvo-SO&T-brief.yml`) and publishes a new version.

---

## Related resources

- [`constitution.md`](constitution.md) — root document (specialist catalog, mandatory sections, severity tier)
- [`CLAUDE.md`](CLAUDE.md) — rules orienting Claude Code in this repo
- [`VALIDATION.md`](VALIDATION.md) — validation prompt (~40 numbered checks)
- [`CHANGELOG.md`](CHANGELOG.md) — per-version contract deltas
- [`plugin.json`](plugin.json) — plugin manifest
