# Changelog — Volvo SO&T ESOS Plugin

All notable changes to this derived constitution are recorded here. The plugin
follows the semantic-versioning discipline defined in `constitution.md` §10
(MAJOR = remove/redefine a specialist class, mandatory section, the inheritance
contract, a pipeline rule, or **loosen** the severity tier; MINOR = add a skill,
add a mandatory section, raise a threshold, tighten severity or tier; PATCH =
clarifications and non-semantic edits).

## [1.0.0] — 2026-06-01

Initial derivation from Generic Plugin Constitution v4.2.2.

- Derived from brief `Volvo-SO&T-brief.yml`.
- Severity tier: `relaxed` (see `constitution.md` §1.4 for the chosen tier and the
  recorded tension with the safety/recall/pricing data in scope).
- Mandatory sections: foundational 8 + `recall_traceability`, `supplier_integration`,
  `pricing_controls` (`constitution.md` §2.1).
- Companion document kinds: none (`mandatory_document_kinds: []`, §2.2.4 / §8) — no
  `TEMPLATES_DIR` supplied with the brief.
- Confidence thresholds: default `0.70`; `SECURITY` and `COMPLIANCE` raised to `0.75`
  (`constitution.md` §4.1).
- Health-check dimension weights: `security: 2`, `compliance: 2`, others `1`
  (`constitution.md` §3.3), plus Volvo SO&T domain signals in
  `skills/esos-health-scoring/SKILL.md` §3.
- Domain-specific BLOCKING additions: see the severity tables in `rulesets/*.md`
  (e.g. VIN exposed outside authenticated scope; counterfeit-part admission;
  supersession not routed to successor; cross-region pricing leakage).
