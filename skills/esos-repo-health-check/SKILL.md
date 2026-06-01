---
name: esos-repo-health-check
description: ESOS workflow for scanning an evidence or implementation repository against the domain-derived constitution using a lightweight health-signal rubric. Produces a structured JSON report (report_version 1.0) with per-dimension scores for Analyst, Security, Compliance, Coding, and Testing. Use for manual runs or scheduled CI/automation invocations of esos-health-check. Read-only — does not modify the target repo. High-level only; does not replace esos-<role>-review deep walks.
---

# Skill: Repository health check

You execute a **shallow, read-only** health scan of an evidence repository and
emit a **JSON report** suitable for database storage. This workflow is invoked
by the `esos-health-check` auxiliary agent or directly when the user asks for a
repo health check.

---

## Step 1 — Resolve inputs

Ask or infer:

| Input | Required | Default |
| ----- | -------- | ------- |
| Evidence repo path | yes | — |
| Constitution plugin root | yes | This plugin's directory (where `plugin.json` lives) |
| `run_id` | no | Generate UUID v4 |
| `trigger` | no | `manual` |
| `commit_sha`, `branch` | no | Run `git -C <repo> rev-parse HEAD` and `git branch --show-current` when git is available; else `"unknown"` |
| Output path | no | stdout only unless user requests a file |

Verify the evidence repo exists and is readable. If not, emit the minimal JSON
from `esos-health-scoring` §6 with `scores.overall.status_detail`:
`health.target_unreachable` and stop.

Read `plugin.json` and `constitution.md` §8 from the constitution plugin root.

---

## Step 2 — Resolve severity tier

Follow `skills/esos-severity-tier/SKILL.md`:

1. Read `constitution.md` §8 `severity_tier`.
2. If absent or invalid → default `strict`, record in report.
3. Apply tier floor gates from `esos-health-scoring` §4 when computing overall
   `status`.

---

## Step 3 — Load the rubric

Read `skills/esos-health-scoring/SKILL.md` in full:

- Brief-driven derivation table (§2.1) — how the domain plugin was built.
- Signal catalog (§3) — **must** already reflect the derivation brief (customized
  at create time; not generic-only for derived plugins).
- Score math, grades, floors (§2, §4).
- Report schema (§5).

Read `domain/tech-stack.md` from the constitution plugin — populated from the brief's
`TECH_STACK_PREFERENCES` at derivation. Use it with §2 ecosystem tables when scoring.

Do **not** invoke `esos-analyst-review`, `esos-security-review`, or other deep
review skills. Do **not** re-read the scratch brief file at scan time unless the user
explicitly supplies a brief path for comparison; the derived plugin is authoritative.

---

## Step 4 — Walk each dimension

For each dimension in order: `analyst`, `security`, `compliance`, `coding`,
`testing`:

1. Evaluate every signal in the catalog for that dimension against the evidence
   repo using `Read`, `Grep`, `Glob` only. Apply **ecosystem-neutral** interpretation
   (`esos-health-scoring` §2 — reference tables for manifests, source roots, test
   layouts, auth patterns, CI test phrases, coverage, lint). Do not assume Java/Maven
   or a `src/` layout unless `domain/tech-stack.md` declares that stack.
2. Set each signal's `status` to `pass`, `fail`, or `n/a` with a one-sentence
   `detail`.
3. Compute dimension `score`, `grade`, and `status` per `esos-health-scoring` §2–§4.

Optional context (not scored separately):

- Skim `rulesets/<role>.md` from the constitution plugin only to align signal
  interpretation with domain expectations — do not emit specialist findings.

For `health.compliance.companion_doc_kinds_declared`: read this plugin's
`constitution.md` §2.2.4 `mandatory_document_kinds`. If empty, mark signal
`n/a`. If kinds exist, grep the evidence repo for plausible filenames or
`companion_documents` references in markdown specs.

---

## Step 5 — Compute overall and assemble report

1. Weighted mean of five dimension scores (equal weights unless §3.3 in
   constitution specifies otherwise).
2. Overall grade from score.
3. Apply tier floor gate (`esos-health-scoring` §4) → `pass` / `warn` / `fail`.
4. Fill `signals_summary` counts.
5. Set `run.timestamp` to current UTC ISO-8601.
6. Populate `run.constitution` from `plugin.json` + §8 `logical_id` when present.

Validate against `esos-health-scoring` §7 self-check before delivering.

---

## Step 6 — Deliver

- **Manual**: print JSON to the user; optionally write to
  `<repo>/.esos/health-reports/<run_id>.json` if the user approves creating
  `.esos/` (never write without confirmation).
- **Scheduled**: consumer (CI job, cron, automation) captures stdout and inserts
  into the database using the normalized tables in `esos-health-scoring` §5.

Include a one-line human summary after the JSON block:

```text
ESOS health check: overall <score>/100 (<grade>) — <status> | analyst=<score> security=<score> compliance=<score> coding=<score> testing=<score>
```

---

## Execution modes

| Mode | How to invoke |
| ---- | ------------- |
| Manual | User invokes `esos-health-check` agent or this skill with repo path |
| Scheduled | External scheduler runs the same agent/skill headless; `trigger: scheduled` |

Scheduling infrastructure is **outside** this plugin (GitHub Actions, GitLab CI,
Cursor automation, cron). The plugin defines the scan contract only.

---

## Boundaries

- Read-only on the evidence repo.
- No secrets in `detail` fields — redact tokens if grep hits a likely secret
  (report `fail` without echoing the secret value).
- Self-contained: use only files under the constitution plugin root and the
  evidence repo — no cross-plugin runtime paths.
