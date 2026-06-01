---
name: esos-health-scoring
description: ESOS discipline for repository health-check scoring and structured reports. Defines the per-dimension signal catalog, weights, score math, grade thresholds, tier-dependent floor gates, determinism rules, and the report_version 1.0 JSON schema (database contract). Used by esos-repo-health-check and esos-health-check. The signal catalog domain-customization block is rewritten per derivation; schema and math are keep blocks.
---

# Skill: ESOS health scoring

This skill is the **authoritative contract** for repository health-check output.
The auxiliary `esos-health-check` agent and `esos-repo-health-check` workflow
both obey it.

---

## 1. Scoring dimensions

Health checks score exactly **five** dimensions, aligned with the five specialist
classes (scoring axes only — not pipeline steps):

| Dimension key | Specialist axis        |
| ------------- | ---------------------- |
| `analyst`     | ANALYST                |
| `security`    | SECURITY               |
| `compliance`  | COMPLIANCE             |
| `coding`      | CODING                 |
| `testing`     | TESTING                |

No other dimension keys are permitted in `scores.dimensions`.

---

## 2. Signal evaluation

<!-- esos:keep -->

Each signal has:

| Field       | Meaning |
| ----------- | ------- |
| `key`       | Stable id: `health.<dimension>.<signal_id>` |
| `weight`    | Positive integer; default `1` |
| `status`    | `pass`, `fail`, or `n/a` |
| `detail`    | One sentence of evidence (path, count, or reason) |

**Per-dimension score** (integer 0–100):

```
applicable = signals where status != "n/a"
score = round(100 * sum(weight where status=="pass") / sum(weight for applicable))
```

If `applicable` is empty, dimension `score = 0`, `grade = "F"`, `status = "fail"`.

**Grades** (from dimension score):

| Grade | Minimum score |
| ----- | ------------- |
| A     | 90            |
| B     | 80            |
| C     | 70            |
| D     | 60            |
| F     | &lt; 60       |

**Dimension status** (from score + tier floor in §4):

- `pass` — score ≥ tier floor for that dimension.
- `warn` — score &lt; tier floor but ≥ `warn_threshold` (tier floor − 10, minimum 0).
- `fail` — score &lt; `warn_threshold`, or tier floor gate forces fail (§4).

### Determinism

- Evaluate signals in catalog order; do not skip catalog entries.
- Use only `Read`, `Grep`, `Glob` — no network, no subprocess side effects unless
  the user explicitly runs git in the workflow skill.
- `n/a` requires a one-line justification in `detail` (e.g. "No UI in repo —
  i18n signal not applicable").

### Ecosystem neutrality (mandatory interpretation)

Signals MUST be evaluated as **stack-agnostic** unless the derivation's
`domain/tech-stack.md` narrows the expected ecosystem. Do not assume Java, Maven,
or a `src/` layout. Use the reference lists below; **pass** when **any** row in
the relevant list matches unless the signal says otherwise.

**Dependency / build manifests** (any one = pass for manifest signals):

| Ecosystem | Indicators |
| --------- | ---------- |
| Node / JS | `package.json`, `pnpm-lock.yaml`, `yarn.lock` |
| JVM | `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle` |
| Go | `go.mod`, `go.sum` |
| Python | `pyproject.toml`, `setup.py`, `setup.cfg`, `requirements.txt`, `Pipfile` |
| Rust | `Cargo.toml`, `Cargo.lock` |
| .NET | `*.csproj`, `*.sln`, `Directory.Build.props` |
| Ruby | `Gemfile` |
| PHP | `composer.json` |
| Generic | `Makefile`, `Dockerfile`, `CMakeLists.txt`, `meson.build`, `flake.nix` |

**Source roots** (search for TODO density and route heuristics — try in order,
use the first tree with substantive code; not only `src/`):

`src/`, `lib/`, `app/`, `pkg/`, `internal/`, `cmd/`, `sources/`, `include/`,
project root when monorepo has no single folder (document which root in `detail`).

**Test layout** (any one = contributes to test-tree / pyramid signals):

| Style | Indicators |
| ----- | ---------- |
| Directory | `test/`, `tests/`, `__tests__/`, `spec/`, `testing/`, `e2e/`, `integration/`, `it/` |
| File suffix | `*_test.go`, `*_test.py`, `*.test.js`, `*.test.ts`, `*.spec.ts`, `Test_*.py`, `*Test.java`, `*Tests.java`, `*Spec.java` |
| .NET | `*Tests.cs`, `*.Tests.csproj` |

**Authorization / route heuristics** (any one when API surface exists):

`authorize`, `authorization`, `authz`, `RequireAuth`, `IsAuthorized`, `[Authorize`,
`@PreAuthorize`, `canActivate`, `permission`, `scope`, `middleware.*auth`,
`@login_required`, `withAuth`, route guards in framework docs.

**CI runs tests** (grep CI config files — pass if any test-runner phrase appears):

`test`, `pytest`, `unittest`, `npm test`, `yarn test`, `pnpm test`, `go test`,
`cargo test`, `mvn test`, `gradle test`, `dotnet test`, `rake test`, `phpunit`,
`ctest`, `make test`, `bats`, `rspec`.

**Coverage tooling** (any one = pass; else `n/a` with detail):

`codecov.yml`, `.codecov.yml`, `coverage.xml`, `lcov.info`, `.coveragerc`,
`coverage/`, `jest.config` with coverage, `nyc`, `c8`, `pytest-cov`, `jacoco`,
`sonar-project.properties` with coverage, `go test -cover`, `llvm-cov`, Cobertura
references in CI.

**Lint / format** (any one = pass):

`.editorconfig`, `prettier`, `.prettierrc`, `eslint`, `.eslintrc`, `ruff.toml`,
`pyproject.toml` `[tool.ruff]`, `golangci-lint`, `rustfmt`, `clippy`, `checkstyle`,
`detekt`, `rubocop`, `phpcs`, `flake8`, `black`, `shellcheck`, lint job in CI
without a named config file.

### Brief-driven derivation (create skill — mandatory for domain plugins)

Repository health checks run against the **derived plugin**, not the scratch brief
file. `esos-create-constitution` MUST therefore **materialize** brief content into
`domain/tech-stack.md`, `constitution.md` §2.2.4 / §3.3, and this skill's §3 signal
catalog before any health scan is meaningful. See `MANUAL.md` §5.14.1 and
`skills/esos-create-constitution/SKILL.md` Step 2.6.

| Brief field | Derived artifact | Health rubric action |
| ----------- | ---------------- | -------------------- |
| `TECH_STACK_PREFERENCES` | `domain/tech-stack.md` | Name primary language, build tool, CI, test runner, coverage, and identity provider in §3 `pass when` / `detail`; narrow §2 tables only when a single stack is declared |
| `TEMPLATES_DIR` | `constitution.md` §2.2.4 | `health.compliance.companion_doc_kinds_declared` uses composed `kind` values and `applies_when` predicates |
| `DOMAIN_SPECIFIC_RISKS` | §3 domain signals | Add **≥1** `health.*` signal per listed risk (or one combined signal with explicit sub-checks) |
| `DATA_SENSITIVITIES` | §3 + `domain/tech-stack.md` | Add security/compliance grep or path signals (e.g. VIN field names, PHI paths, card-data handlers) — never echo real secrets in `detail` |
| `APPLICABLE_REGULATIONS` | §3 compliance signals | Tighten privacy/retention/audit signals to regulations cited in the brief (article names in `detail`) |
| `EXTRA_MANDATORY_SECTIONS` | §3 analyst/compliance | Grep specs for section keys or governance headings matching each extra section |
| `RISK_PROFILE` | `constitution.md` §3.3 `health_check.dimension_weights` | `safety-critical` or `high` → raise `security` and `compliance` weights (e.g. 2); `low` → equal weights |
| `ARCHITECTURE_STYLE` | §3 coding signals | Add presence checks for named patterns (message bus, BFF, API gateway, EDI) when the brief names them |
| `SEVERITY_TIER` | `constitution.md` §8 | Tier floor gates (§4) — not a signal change |
| `DOMAIN_SUMMARY` | `agents/esos-health-check.md` `description` | Domain context for operators; not a scored signal |

**GEN-125 minimum** (validation): at least **three** domain-specific signals sourced
from the brief **or** three base-signal `pass when` cells tightened with concrete
tooling/paths/regulations from `TECH_STACK_PREFERENCES`, `DOMAIN_SPECIFIC_RISKS`, or
`EXTRA_MANDATORY_SECTIONS`. The generic base §3 table alone is insufficient for a
derived plugin.

Record in the derivation summary which brief fields produced which `health.*` keys.

<!-- /esos:keep -->

---

## 3. Signal catalog

<!-- esos:domain-customization -->

Volvo SO&T signal catalog. The base ecosystem-neutral signals are **retained** (none
removed); selected `pass when` cells are **tightened** to the Volvo SO&T stack
(`domain/tech-stack.md`) — they still **pass** on any §2 equivalent — and a block of
**domain signals** is added per dimension, sourced from `DOMAIN_SPECIFIC_RISKS`,
`DATA_SENSITIVITIES`, `APPLICABLE_REGULATIONS`, and `EXTRA_MANDATORY_SECTIONS`. Never
echo a live secret or a full VIN in `detail` (report counts/paths only).

### analyst

| key | weight | pass when |
| --- | ------ | --------- |
| `health.analyst.traceability_refs` | 2 | At least one file under `docs/`, `specs/`, or repo root references agile ids (UC-, EP-, FE-, US-) OR requirements/traceability/ADR index exists. |
| `health.analyst.acceptance_criteria_refs` | 1 | Grep finds Given/When/Then, `acceptance`, `scenario`, or BDD feature files (`*.feature`) in markdown or spec trees. |
| `health.analyst.changelog_or_adr` | 1 | `CHANGELOG.md`, `CHANGES`, `docs/adr/`, `docs/architecture/`, or `doc/architecture/` exists. |
| `health.analyst.counterfeit_or_supersession_doc` | 1 | **(Volvo SO&T — `DOMAIN_SPECIFIC_RISKS`)** README/`docs/`/specs mention counterfeit / provenance / serialization OR supersession / superseded part handling — else `fail` with detail naming the gap. |

### security

| key | weight | pass when |
| --- | ------ | --------- |
| `health.security.no_obvious_secrets` | 3 | Grep in source trees (§2 source roots) for `password=`, `api_key=`, `secret=`, `AKIA`, `BEGIN PRIVATE KEY` finds no live secrets (`.env.example` with placeholders only is OK). **(Volvo SO&T: secrets SHOULD reference HashiCorp Vault, not inline.)** |
| `health.security.dependency_manifest` | 2 | At least one **dependency / build manifest** from §2 table exists at repo root or in a declared module subdirectory **(Volvo SO&T: prefer `pom.xml` / `build.gradle` for Java 21+Spring Boot, `*.csproj` / `*.sln` for .NET; still pass on any §2 manifest)**. |
| `health.security.security_policy_doc` | 1 | `SECURITY.md`, `docs/security/`, or dedicated security section in README exists. |
| `health.security.authz_heuristic` | 1 | If HTTP/API/RPC surface exists (routes, controllers, handlers, resolvers), grep finds at least one **authorization pattern** from §2 — else `n/a` with detail "No API surface detected". |
| `health.security.vin_masking_heuristic` | 2 | **(Volvo SO&T — `DATA_SENSITIVITIES`/VIN-exposure risk)** Where source references `vin`/`VIN`, no logging/trace/URL pattern emits it unmasked (grep `log.*vin`, `vin=` in URL/query); masking/redaction utility is referenced. `n/a` (with detail) if no VIN handling detected. Report path **counts** only, never the value. |
| `health.security.identity_provider_configured` | 1 | **(Volvo SO&T — `TECH_STACK_PREFERENCES`)** Config/source references **Keycloak** (B2B) and/or **Auth0** (consumer) or OIDC client config — else `n/a` if no auth surface. |

### compliance

| key | weight | pass when |
| --- | ------ | --------- |
| `health.compliance.license_file` | 2 | `LICENSE`, `LICENSE.md`, `COPYING`, or `LICENSE.txt` at repo root. |
| `health.compliance.privacy_or_retention_doc` | 1 | `docs/privacy/`, `PRIVACY.md`, or governance doc mentioning retention **(Volvo SO&T: warranty/recall retention under GDPR Art. 17(3)(b); PII minimisation under Art. 5(1)(c))** — else `n/a` if repo is a non-user-facing library with detail. |
| `health.compliance.i18n_when_ui` | 1 | If UI detected (web/mobile/desktop asset trees, `locales/`, `i18n/`, `messages/`, `translations/`, `*.po`, `*.resx`), i18n resources exist — else `n/a`. |
| `health.compliance.companion_doc_kinds_declared` | 1 | This plugin's `constitution.md` §2.2.4 is empty (`mandatory_document_kinds: []`), so this signal is `n/a` with detail "No companion document kinds declared" unless a future amendment adds kinds. |
| `health.compliance.recall_traceability_section` | 2 | **(Volvo SO&T — `EXTRA_MANDATORY_SECTIONS`/`APPLICABLE_REGULATIONS`)** Specs/`docs/` mention `recall_traceability` / recall campaign / affected-VIN population / field action when parts-identity or warranty surfaces exist — else `fail` (or `n/a` with detail if the repo has no parts/recall surface). |
| `health.compliance.pricing_controls_section` | 1 | **(Volvo SO&T — `EXTRA_MANDATORY_SECTIONS`/SOX §404, Art. 101 TFEU)** Specs/`docs/` mention `pricing_controls` / segregation of duties / pricing audit / region-or-tier isolation when pricing surfaces exist — else `n/a` with detail. |
| `health.compliance.right_to_repair_doc` | 1 | **(Volvo SO&T — EU Reg 2018/858 Art. 61)** `docs/`/specs mention right-to-repair / independent-operator data access when repair/parts-data surfaces exist — else `n/a` with detail. |

### coding

| key | weight | pass when |
| --- | ------ | --------- |
| `health.coding.build_manifest` | 2 | Same as `health.security.dependency_manifest` **or** root/generic build file from §2 (Makefile, Dockerfile with build stage, etc.). |
| `health.coding.ci_config` | 2 | CI config exists **(Volvo SO&T: prefer `.gitlab-ci.yml` or `azure-pipelines.yml`)** — still pass on `.github/workflows/`, `Jenkinsfile`, `bitbucket-pipelines.yml`, `.circleci/config.yml`, `buildkite`, or equivalent. |
| `health.coding.lint_or_format_config` | 1 | At least one **lint/format** indicator from §2 exists, or CI runs a named lint/format job **(Volvo SO&T: SonarQube `sonar-project.properties` counts)**. |
| `health.coding.architecture_doc` | 1 | `docs/architecture/`, `ARCHITECTURE.md`, `doc/arch/`, `docs/c4/`, or diagram folder under `docs/`. |
| `health.coding.todo_density` | 1 | Count `TODO`/`FIXME` under discovered **source roots** (§2) ≤ 50 per 10k LOC heuristic; if LOC unknown, pass when count ≤ 100 in primary source tree (name tree in `detail`). |
| `health.coding.event_bus_present` | 1 | **(Volvo SO&T — `ARCHITECTURE_STYLE` event-driven)** Source/config references **Kafka**, **IBM MQ**, **Azure Event Hub**, or an outbox/consumer pattern — else `n/a` with detail for a non-event-driven module. |
| `health.coding.supplier_integration_pattern` | 1 | **(Volvo SO&T — `EXTRA_MANDATORY_SECTIONS`/EDI)** Where supplier/EDI surfaces exist, source/specs reference `supplier_integration` / EDI / GEBIS / idempotency / outbox — else `n/a` with detail. |

### testing

| key | weight | pass when |
| --- | ------ | --------- |
| `health.testing.test_tree_present` | 3 | At least one **test layout** indicator from §2 (directory or file-suffix pattern). |
| `health.testing.ci_runs_tests` | 2 | CI config contains at least one **CI test-runner phrase** from §2 **(Volvo SO&T: prefer `mvn test` / `gradle test` for Java, `dotnet test` for .NET, `npm test` / `jest` for React, within `.gitlab-ci.yml` or `azure-pipelines.yml`)** — still pass on any §2 phrase. |
| `health.testing.coverage_config` | 1 | At least one **coverage tooling** indicator from §2 (Volvo SO&T: `jacoco` for JVM, coverlet for .NET, `nyc`/`c8` for JS) — else `n/a` with detail. |
| `health.testing.pyramid_signal` | 1 | Evidence of both (a) unit/narrow tests — e.g. `test/unit`, `*_test.go` not under integration paths, `*.test.ts`, `*Test.java` outside `e2e`/`integration` — and (b) broader tests — `integration/`, `e2e/`, `acceptance/`, `contract/`, `api.test`, or CI jobs named accordingly; else `fail` with detail "Pyramid incomplete". |
| `health.testing.domain_negative_tests` | 1 | **(Volvo SO&T — `DOMAIN_SPECIFIC_RISKS`)** Test trees reference at least one domain negative/security scenario — VIN access denial, cross-region pricing isolation, supersession resolution, recall propagation, or EDI idempotency replay — else `fail` with detail naming the missing scenario class. |

<!-- /esos:domain-customization -->

---

## 4. Overall score and tier floor gate

<!-- esos:keep -->

**Overall score** (integer 0–100): weighted mean of the five dimension scores.
Default weights: `1` each (equal). Derived plugins MAY declare unequal weights in
`constitution.md` §3.3; default is equal.

**Overall grade**: same A–F table as per-dimension (§2).

**Tier-dependent dimension floors** (minimum score or dimension status fails overall):

| Tier     | Per-dimension floor | Overall if any dimension below floor |
| -------- | ------------------- | ------------------------------------ |
| `strict` | 70                  | `status: fail`                       |
| `normal` | 60                  | `status: fail`                       |
| `relaxed`| 50                  | `status: warn` (not fail)            |

If **all** dimensions meet their floor and overall score ≥ 80 → overall `status: pass`.
If overall score ≥ 60 but any dimension in `warn` band or overall &lt; 80 → `warn`.
Otherwise → `fail`.

When tier floor forces `fail`, set `scores.overall.status_detail` to
`tier_floor_breached:<dimension_keys>`.

<!-- /esos:keep -->

---

## 5. Report JSON schema (`report_version: "1.0"`)

<!-- esos:keep -->

Canonical document (emit as JSON, UTF-8):

```json
{
  "report_version": "1.0",
  "run": {
    "run_id": "<uuid>",
    "trigger": "manual|scheduled",
    "timestamp": "<ISO-8601 UTC>",
    "constitution": {
      "name": "<plugin name from plugin.json>",
      "version": "<semver from plugin.json>",
      "logical_id": "<from constitution §8 if present>",
      "severity_tier": "strict|normal|relaxed"
    },
    "target": {
      "repo": "<absolute or relative path>",
      "commit_sha": "<sha or unknown>",
      "branch": "<branch or unknown>"
    }
  },
  "scores": {
    "overall": {
      "score": 0,
      "grade": "A|B|C|D|F",
      "status": "pass|warn|fail",
      "status_detail": "<optional; e.g. tier_floor_breached or health.target_unreachable>"
    },
    "dimensions": {
      "analyst": {
        "score": 0,
        "grade": "A|B|C|D|F",
        "status": "pass|warn|fail",
        "signals": [
          {
            "key": "health.analyst.traceability_refs",
            "status": "pass|fail|n/a",
            "weight": 1,
            "detail": "<one sentence>"
          }
        ]
      },
      "security": { },
      "compliance": { },
      "coding": { },
      "testing": { }
    }
  },
  "signals_summary": {
    "total": 0,
    "passed": 0,
    "failed": 0,
    "not_applicable": 0
  }
}
```

`signals_summary` MUST equal counts aggregated across all dimension `signals` arrays.

### Normalized relational mapping (for databases)

| Table | Primary key | Foreign key | Columns |
| ----- | ----------- | ----------- | ------- |
| `health_run` | `run_id` | — | `trigger`, `timestamp`, `constitution_name`, `constitution_version`, `logical_id`, `severity_tier`, `target_repo`, `commit_sha`, `branch`, `overall_score`, `overall_grade`, `overall_status`, `status_detail`, `report_version` |
| `health_dimension` | `(run_id, dimension)` | `run_id` → `health_run` | `score`, `grade`, `status` |
| `health_signal` | `(run_id, signal_key)` | `run_id` → `health_run` | `dimension`, `status`, `weight`, `detail` |

Consumers SHOULD store the full JSON blob on `health_run` as `report_json` for
audit replay; normalized tables enable dashboards and trend queries.

<!-- /esos:keep -->

---

## 6. Message keys

Health checks use the `health.*` prefix (not BLOCKING/ADVISORY findings):

| Key | When |
| --- | ---- |
| `health.target_unreachable` | Evidence repo missing or unreadable |
| `health.<dimension>.<signal_id>` | Per signal in catalog (same as `key` field) |

Do not emit `esos-finding-emission` YAML for successful health runs — JSON only.

---

## 7. Self-check before delivering

- [ ] All five dimension keys present in `scores.dimensions`.
- [ ] Every catalog signal appears exactly once in its dimension (or documented `n/a`).
- [ ] `signals_summary` counts match the signal arrays.
- [ ] `report_version` is `"1.0"`.
- [ ] Scores are integers 0–100; grades match §2 table.
- [ ] `severity_tier` in `run.constitution` matches resolved tier from §8.
