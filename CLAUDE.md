# CLAUDE.md — Volvo SO&T ESOS Constitution (v1.0.0)

This repository is the **Volvo SO&T** (Service Operations & Technology / Service Supply
Chain) ESOS constitution, **derived from the Generic Plugin Constitution v4.2.2** on
**2026-06-01**. The directory you are reading is itself a Claude Code plugin source — its
`plugin.json`, `agents/`, `skills/`, `rulesets/`, `domain/`, and `shared/` together form
an installable, fully self-contained plugin payload. It declares the **`relaxed`**
severity tier.

## What you do here

When the user works in this repo, the typical intents are:

1. **Author or refine a specification** under this constitution → write the spec against
   `constitution.md`; the five specialists validate it before implementation.
2. **Re-audit this constitution after edits** → invoke the `esos-validate-constitution`
   skill. Amendments to the constitution trigger a semver bump (`constitution.md` §10).
3. **Repository health check** on an evidence/implementation repo → invoke
   `esos-health-check` (auxiliary agent) or the `esos-repo-health-check` skill. Produces
   JSON scores per specialist dimension — not a sixth pipeline step.
4. **Propose an amendment** to the constitution → edit the relevant file and record the
   contract delta in `CHANGELOG.md` with the appropriate semver bump.

Creating a *new* domain plugin is **not** an intent here — derived plugins do not derive
further plugins, and the `esos-create-constitution` skill is intentionally not shipped.

## Hard rules (the floor)

These are asserted by `constitution.md` and the five `rulesets/*.md`; you MUST NOT
propose changes that violate them.

- **Five specialist classes are fixed** (`constitution.md` §3):
  - ANALYST → `BUSINESS_REQUIREMENTS_VERIFICATION`
  - SECURITY → `SECURITY_REQUIREMENTS_VERIFICATION`
  - COMPLIANCE → `COMPLIANCE_REQUIREMENTS_VERIFICATION`
  - CODING → `IMPLEMENTATION_ARTIFACT_GENERATION` — senior developer / software architect
  - TESTING → `TEST_ARTIFACT_GENERATION` — senior tester / QA architect
- **Pipeline ordering** is `ANALYST → SECURITY → COMPLIANCE → CODING → TESTING →
  VALIDATION`. Analysis MUST precede implementation.
- **Auxiliary health-check agent** (`esos-health-check`, §3.3) is NOT a sixth specialist
  class and does not alter pipeline ordering.
- **Mandatory sections** are the foundational 8 (§2) **plus** the Volvo SO&T sections
  `recall_traceability`, `supplier_integration`, `pricing_controls` (§2.1) — MAY add,
  MUST NOT remove.
- **Severity tier is `relaxed`** (`constitution.md` §8). It calibrates which Section B–D
  baseline checks BLOCK vs ADVISE; it never relaxes Section A or any "Always BLOCKING"
  floor item. Tightening the tier later is a MINOR change; loosening it is MAJOR.
- **No secrets, tokens, API keys, or credentials** anywhere in any artifact — always
  BLOCKING, every tier. Secrets resolve from **HashiCorp Vault**.
- **No VIN (or other personal data) logged, traced, or cached unmasked**, and none in
  URLs or query strings. VIN access is authorised server-side (Keycloak B2B / Auth0
  consumer).
- **Pricing data is isolated by region/tier** — no cross-region price leakage (anti-trust,
  Art. 101 TFEU).
- **Safety-critical part data** (ECU firmware refs, brakes, airbags, restraints) requires
  integrity controls and an immutable change audit.
- **Audit trail integrity** — never propose changes that disable trace events
  (`constitution.md` §7) or permit retroactive trace edits.
- **Self-containment is the law** — this plugin contains every file it needs. No
  cross-plugin runtime dependencies (`plugin.json` → `self_containment.policy: strict`).

## Layout — what lives where

| Path | What it is | Touch? |
|---|---|---|
| `plugin.json` | Manifest. `inherits_from`, provided agents/skills, self-containment policy. | Only on a version bump. |
| `.claude-plugin/marketplace.json` | Single-plugin marketplace wrapper. Keep `version` fields in sync with `plugin.json.version`. | Only on a version bump. |
| `constitution.md` | Root constitution. Specialist classes, mandatory sections (incl. §2.1 domain sections), pipeline, audit, tier. | Amendment → semver bump. |
| `rulesets/<role>.md` | **Authoritative** specialist rulesets — source of truth for each of the five specialists. Read by the ESOS runtime AND the review skills. | Amendment → semver bump. |
| `domain/glossary.md` | Cross-domain + Volvo SO&T terms. | Amendment → semver bump. |
| `domain/governance-policies.md` | Retention periods, regulations, audit regimes. | Amendment → semver bump. |
| `domain/tech-stack.md` | Concrete Volvo SO&T stack (Azure / Java 21 + Spring Boot / Databricks / Kafka+IBM MQ / Keycloak+Auth0 / GitLab CI + Azure DevOps). | Amendment → semver bump. |
| `shared/` | RFC 2119, security baseline (+ Volvo additions), Given/When/Then (+ Volvo patterns). | Amendment → semver bump. |
| `agents/esos-<role>.md` | Claude Code subagent shells. Slim — role identity + pipeline position + pointers to skills. | Amendment → semver bump. |
| `agents/esos-health-check.md` | Auxiliary agent — shallow repo health scan + JSON report. | Amendment → semver bump. |
| `skills/esos-finding-emission/` | Common skill — YAML finding format and discipline. | Amendment → semver bump. |
| `skills/esos-ruleset-resolution/` | Common skill — how to find and apply the right ruleset. | Amendment → semver bump. |
| `skills/esos-severity-tier/` | Common skill — strict / normal / relaxed resolution. | Amendment → semver bump. |
| `skills/esos-<role>-review/` | Per-role review skill — focus-area walk, message-key catalog, deliverables. | Amendment → semver bump. |
| `skills/esos-repo-health-check/` | Workflow — execute health scan against an evidence repo. | Amendment → semver bump. |
| `skills/esos-health-scoring/` | Signal rubric (Volvo SO&T §3 catalog), score math, `report_version` 1.0 schema. | Amendment → semver bump. |
| `skills/esos-validate-constitution/` | Workflow skill — audit this plugin. | Amendment → semver bump. |
| `VALIDATION.md` | Long-form audit prompt with ~40 numbered checks. The validate skill points to it. | Amendment → semver bump. |
| `CHANGELOG.md` | Per-version contract deltas. | Append on every release. |

## Customization markers

| Marker | Meaning |
|---|---|
| `{{ TOKEN }}` | Inline placeholder; replaced in this derivation. |
| `<!-- esos:domain-customization -->` | A block rewritten with Volvo SO&T content. |
| `<!-- esos:keep -->` | Inherited floor; kept verbatim or tightened (never relaxed). |

A candidate that still contains any unreplaced `{{ }}` token or unmodified
`<!-- esos:domain-customization -->` block has not finished derivation.

## How the pieces fit (the rings)

```
   Workflow skill            esos-validate-constitution
                                      │ composes
                                      ▼
   Common skills             esos-finding-emission   esos-ruleset-resolution
                             esos-severity-tier
                                      │ used by
                                      ▼
   Per-role review skills    esos-analyst-review   esos-security-review
                             esos-compliance-review   esos-coding-review
                             esos-testing-review
                                      │ invoked by
                                      ▼
   Subagent shells           esos-{analyst,security,compliance,coding,testing} (SLIM)
                                      │ read
                                      ▼
   Authoritative rulesets    rulesets/{analyst,security,compliance,coding,testing}.md
                             + domain/ + shared/
```

## Default behavior

- **Treat `constitution.md` as the source of truth** for ESOS rules. Never invent.
- **Before editing the constitution**, confirm with the user that this is an amendment
  (which triggers a semver bump and a `CHANGELOG.md` entry).
- **Use the skills** for the validate and health-check workflows — don't freelance an
  audit checklist.
- **Spawn the matching subagent** when deep-diving on a specialist's territory. The
  subagent pulls in `esos-<role>-review` plus the three common skills.

## What you do NOT do here

- Do NOT write production source code in this repo. This is a constitution, not an
  implementation.
- Do NOT derive a further plugin from this one — derivations do not derive further.
- Do NOT remove or weaken `<!-- esos:keep -->` blocks.
- Do NOT collapse the 14 focus areas in `rulesets/coding.md` or `rulesets/testing.md` —
  those role framings are protected by `VALIDATION.md` GEN-103a / GEN-103b.
- Do NOT introduce cross-plugin runtime dependencies. Self-containment is the law.
- Do NOT loosen the `relaxed` tier toward more-permissive behavior without recording it
  as a MAJOR change.

## When asked something the skills don't cover

Answer from `constitution.md` directly and cite section numbers. For version-history
questions, cite `CHANGELOG.md`. Don't invent rationale.
