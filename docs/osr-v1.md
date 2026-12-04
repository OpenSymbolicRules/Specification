# Open Symbolic Rules — Interchange format v1 (draft)

Status: **draft**, format version `1.0.0-alpha.1`.  Reference implementation:
[`OpenSymbolicRules/Lean`](https://github.com/OpenSymbolicRules/Lean).
Reference consumer: `OpenSymbolicRules.OSRv1` in OpenSymbolicRules.jl.

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as in
RFC 2119.

## 1. Scope and principles

OSR v1 distributes symbolic rewrite rules together with machine-checkable
evidence of their correctness.

- **V1-P-001.**  OpenMath content dictionaries give the meaning of every
  operator.  An OSR file MUST NOT invent OpenMath symbols or CDs.  A construct
  without an OpenMath symbol is outside the format.
- **V1-P-002.**  Rule sets are *generated* from Lean 4 sources, where each rule
  is stated and proved against Mathlib.  Hand-written v1 files are not
  conforming unless they reproduce a generated file.
- **V1-P-003.**  The interchange format is independent of any CAS and of Lean.
  A consumer needs Lean only to re-verify a record.
- **V1-P-004.**  Mathematical truth, rewrite soundness and strategy are separate
  properties, reported separately (§6, §7).

v1 is not compatible with v0.1.  The v0.1 specification (`docs/spec.md`) stays
in force for repositories not yet migrated.

## 2. Files

| File | Schema | Content |
|---|---|---|
| `<ruleset>.osr.json` | `schemas/v1/ruleset.schema.json` | Rules, symbols, profiles, verification records |
| `registry.json` | — (subset of the rule-set `symbols` schema) | Every symbol of the semantic registry |
| `<suite>.cases.json` | `schemas/v1/conformance.schema.json` | Engine conformance cases |
| `<ruleset>.report.json`, `<ruleset>.report.md` | — | Verification report: metrics per domain, rules not migrated, termination proofs, strategy runs |

- **V1-F-001.**  A rule-set file MUST validate against
  `schemas/v1/ruleset.schema.json`.
- **V1-F-002.**  Generation MUST be deterministic: the same sources, toolchain
  and dependency revisions produce byte-identical files.  Files MUST NOT
  contain timestamps; they carry a `source_digest` (SHA-256 over the sources)
  instead.

## 3. Expressions

- **V1-E-001.**  Expressions use the OpenMath 2.0 JSON encoding (2019 revision,
  §3.3), with `cdbase` `http://www.openmath.org/cd`.
- **V1-E-002.**  Only `OMS`, `OMV`, `OMI` (JSON integer), `OMA` with an `OMS`
  applicant, `OMBIND` (§3.3.11) with an `OMS` binder and a non-empty list of
  `OMV` variables, and the residual integrals of V1-E-002b are allowed.  Floats, strings, attributions, attributed
  variables and errors are outside the v1 fragment, and consumers MUST reject
  them.
- **V1-E-002b.**  A *residual integral* is an `OMA` whose applicant is
  `OMA(calculus1#int, [OMBIND(fns1#lambda, [x], H)])` and whose only argument
  is `OMV x`, the variable bound by the replacement's lambda: the indefinite
  integral of `λx. H` evaluated at `x`, as in the FMP of `calculus1#int`.  The
  argument may also be an expression `g` of that variable (v0.1
  `Subst[Int[H, x], x, g]`): the indefinite integral of `λx. H` evaluated at
  `g`.  It may only occur in the replacement of an antiderivative rule
  (V1-R-005c).
- **V1-E-002a.**  In a rule, a bound variable of the pattern is a rule
  variable: it matches the bound variable of the input (repeated binders must
  bind the same name), and the replacement reuses it.  Matched subterms are
  placed under the binders they were matched under, so substitution cannot
  capture variables; the Lean statement of such rules quantifies over every
  renaming of the bound variables and interprets pattern variables as
  functions of the whole assignment (`OSR.Logic.BRule.Holds`).
- **V1-E-003.**  Every `OMS` used by a rule MUST be listed in the rule's
  `symbols` and in the file's `symbols` table.
- **V1-E-004.**  Arity is fixed per symbol in the `symbols` table.  An n-ary CD
  symbol used with a fixed arity (for example binary `arith1#plus`) is noted
  in the symbol's `fragment`; longer sums are left-nested.
- **V1-E-005.**  `arith1#power` takes any expression as exponent, but v1
  interprets it only where the exponent is an integer, with a nonzero base if
  the exponent is negative; elsewhere the power is undefined, so
  `defined_pattern` rules say nothing there.  General real or complex powers
  (`exp(a ln x)`) are outside v1.

## 4. Semantic registry

Each symbol entry relates an OpenMath symbol to a Lean constant, per domain
(`real` with carrier `setname1#R`, `complex` with carrier `setname1#C`,
`boolean` with carrier `setname2#Boolean` for the `logic1` connectives).

- **V1-S-001.**  An interpretation records:
  - `lean`: the Lean constant;
  - `assurance`: one of `reviewed`, `formally_related`, `provisional`,
    `unsupported`;
  - `definedness`: where the OpenMath operation is defined, in words;
  - `obligations`: CMPs of the CD, each with the Lean theorem proving it;
  - `unresolved`: open semantic questions.
- **V1-S-002.**  `formally_related` requires at least one proved obligation.
  The generator MUST check that every listed theorem exists and depends only
  on the accepted axioms (§6).
- **V1-S-003.**  The CD of each symbol is identified by version, revision,
  date and SHA-256 of a pinned snapshot (`OpenSymbolicRules/OpenMath`).

## 5. Rules

A rule record has `id`, `legacy_id`, `description`, `variables`, `pattern`,
`replacement`, `conditions`, `orientation`, `applicability`, `profiles`,
`priority`, `symbols`, `provenance`, `verification` and `findings`.

- **V1-R-001.**  `id` is a dotted lower-case identifier, unique in the rule set.
- **V1-R-002.**  Every variable of `pattern`, `replacement` and `conditions` is
  declared in `variables`.  Every variable of `replacement` occurs in
  `pattern`.  `pattern` is not a bare variable.
- **V1-R-003.**  `orientation` is `forward`: the rule rewrites an instance of
  `pattern` into the corresponding instance of `replacement`.
- **V1-R-004.**  `applicability` is `defined_pattern`.  For every assignment of
  the variables that satisfies the conditions, **if every operation in the
  pattern is applied inside its domain of definition** (registry definedness:
  no zero divisor, no `tan` pole, no `arctan` singularity over ℂ, …), then the
  replacement is defined and has the same value.  A rewrite may enlarge the
  domain of definition; it never changes a defined value and never produces an
  undefined expression from a defined one.
- **V1-R-005.**  `conditions` are explicit side conditions (v1:
  `relation1#neq`, `relation1#eq`, `relation1#gt`, `relation1#geq`, and
  `set1#in` with `setname1#Z` for an integer-valued expression), whose
  operands are required to be defined, and binary `logic1#or` of two
  conditions, which holds when one of them holds.  A condition symbol without
  an interpretation in a domain (v1: `relation1#gt` and `relation1#geq` over
  ℂ) makes the rule unsupported there.  Antiderivative and derivative rules may
  have conditions; a conditional derivative rule holds for every assignment
  satisfying them (`OSR.Calculus.DerivHoldsUnder`).  An engine MUST
  NOT apply a rule whose conditions it cannot decide.
- **V1-R-005b.**  `independent` lists matching constraints `{"variable": v,
  "of": x}`, where `x` is the pattern variable of a binder: a match is valid
  only if the subterm matched by `v` does not mention, free, the variable the
  input binds at `x` (v0.1 `FreeQ`).  This is a constraint on matching, like
  V1-E-002a, not a mathematical condition, so it needs no OpenMath symbol; an
  engine checks it syntactically.  In the rule statement, `v` denotes a
  function of the assignment that does not depend on the bound variable
  (`OSR.Logic.BRule.Holds`).
- **V1-R-005d.**  An engine MAY decide a condition whose operands, with the
  match substituted, are closed rational expressions (integers with `+`, `-`,
  `×`, `÷`, unary minus and integer powers), by exact rational arithmetic; an
  operand that is not closed, or whose evaluation divides by zero or raises
  to a non-integer power, leaves the condition undecided, and V1-R-005
  applies.  A `logic1#or` is decided `true` when one side is decided `true`,
  `false` when both are decided `false`, and is undecided otherwise.  A decided `true` implies the condition in the real and complex
  interpretations (`OSR.Cond.decide?_sound`).  The calculus reference
  rewriter (derivative, limit and antiderivative rules) applies a conditional
  rule exactly when all its conditions are decided `true`; the field-rule
  reference rewriter does not apply conditional rules yet.
- **V1-R-005c.**  An antiderivative rule rewrites `int(λx. F)` to `λx. G`.
  Where `F` is defined on a neighbourhood of a point, `G` is defined on a
  neighbourhood of it and has derivative `F` there.  When `G` contains
  residual integrals `int(λx. H_i)(x)` (V1-E-002b), the residual integrands
  are defined on a neighbourhood of the point too, and the statement holds for
  **every** choice of functions with derivative `H_i` at the point in place of
  the residual integrals (`OSR.Calculus.AntiderivRecHolds`): whatever
  antiderivatives a consumer finds later, the result is an antiderivative of
  `F`.  A residual integral evaluated at `g` (V1-E-002b) requires `g` to be
  defined near the point and `H_i` near `g` at the point, and the functions
  replacing it have derivative `H_i` at `g` at the point; the result reads them
  composed with `g` (`OSR.Calculus.AntiderivSubstHolds`).  An engine MUST NOT
  apply a rule with residual integrals unless it can
  continue rewriting inside them; the v1 reference rewriter does not apply
  them.
- **V1-R-005a.**  A rule set migrated from v0.1 SHOULD report the v0.1 rules
  it does not migrate, with the reason, in its verification report; a rule is
  never dropped silently.
- **V1-R-005e.**  A *strengthened* rule (a corrected variant) is a migrated
  rule whose conditions are the converted v0.1 conditions followed by added
  ones, typically the non-degeneracy conditions (`relation1#neq`) that the
  v0.1 rule leaves to rule order or to evaluation.  It has its own `id`
  (conventionally the id of the rule as stated with the suffix
  `_nondegenerate`), the same `legacy_id`, and a finding beginning with
  `strengthened:` that names the added conditions.  Its pattern and
  replacement are those of the converted v0.1 rule.  It does not replace the
  rule as stated: when that rule is refuted, the refuted rule stays in the
  rule set with its counterexample.  A faithfulness check accepts the added
  conditions only with the `strengthened:` finding and reports strengthened
  rules separately.  A strengthened rule MAY be distributed before it is
  proved: its verification records are then `unproved`, and a finding
  beginning with `numerical:` states the evidence (how many assignments and
  points were checked, and how).  Numerical evidence is not a proof; an
  engine SHOULD treat such a rule like any other unproved rule.  A
  strengthened rule MAY itself be strengthened again (a *descendant*): its
  conditions are its parent's followed by further ones, its `id` extends the
  parent's, and a finding beginning with `descendant:` names the parent, whose
  verification records stay as they are.
- **V1-R-005f.**  An independently proved *generalized* derived variant MAY
  replace, rather than preserve, the converted v0.1 conditions. It MUST have
  its own `id`, retain the source `legacy_id`, pattern and replacement, and
  preserve the source matching constraints (documented additions are allowed
  as in V1-R-005b). It MUST carry `provenance.method: derived` plus a
  `generalized:` finding identifying the changed conditions and the source
  rule. It MUST have at least one `proved` verification record and MUST NOT
  replace the converted rule or claim to be a faithful transcription of its
  conditions. The usual proof audit and per-domain symbol-mapping requirements
  apply independently to the generalized variant. A structural faithfulness
  check MUST report such variants separately; it cannot establish their
  mathematical validity merely from their verification metadata.
- **V1-R-005g.**  A *corrected* derived variant MAY change the replacement of
  a migrated or strengthened rule whose statement is refuted (an edited result,
  edited or removed residual integrals, a changed rule shape), for instance to
  fix a sign or to restate a residual so that it is defined wherever the
  integrand is.  It MUST have its own `id` (conventionally the parent `id` with
  a suffix naming the correction), retain the source `legacy_id` and pattern,
  keep the parent's conditions as an ordered prefix (it MAY append conditions),
  carry `provenance.method: derived` and a finding beginning with `corrected:`
  that names the parent rule and states the change.  It MUST have at least one
  `proved` verification record, inherits no status from its parent and does
  not replace it: the parent stays in the rule set with its counterexample.
  A faithfulness check reports corrected variants separately; it checks the
  pattern and the conditions prefix and cannot vouch for the changed
  replacement, whose validity rests on the variant's own proof.
- **V1-R-006.**  `provenance.method` is one of `authored`, `transcribed`,
  `converted` and `derived`; `sources` preserve the original attributions and
  licenses.  A rule migrated from v0.1 carries its v0.1 identity in
  `legacy_id`.
- **V1-R-007.**  `findings` report migration issues (missing hypotheses,
  semantic gaps, strategy problems).  They are informative.

## 6. Verification records and certification

A rule has one verification record per domain in which it is stated.  In the
`boolean` domain every connective is total, and `OSR.Logic.BRule.Holds <rule>`
states that both sides have the same truth value for every assignment.

- **V1-V-001.**  `status` is one of `proved`, `unproved`, `counterexample` and
  `unsupported`.  A `proved` record names the Lean `theorem`, its `statement`
  (`OSR.Rule.Holds <rule> <domain>`), `axioms`, `module`, `lean_toolchain`,
  `mathlib_revision` and `source_digest`.
- **V1-V-002.**  Before export, the generator MUST check, in the elaborated
  Lean environment:
  - that the theorem's type is syntactically the statement for exactly this
    rule and domain;
  - that the rule declaration evaluates to the exported rule;
  - that the theorem's axioms are within `propext`, `Classical.choice` and
    `Quot.sound`.

  `sorryAx`, `Lean.ofReduceBool` and custom axioms MUST make the export fail.
- **V1-V-003.**  `certified` is `true` if and only if:
  - `status` is `proved`;
  - every symbol used by the rule has a `reviewed` or `formally_related`
    interpretation in that domain (`mapping_assurance` reports the weakest).
- **V1-V-004.**  Certification is per domain and MUST NOT be merged across
  domains.
- **V1-V-005.**  A record is a claim.  It is re-checkable by rebuilding the
  sources at `source_digest`, as `OpenSymbolicRules/Verification` does.
- **V1-V-006.**  Imported rules without a proof MAY be distributed with status
  `unproved`.  They MUST NOT carry a `theorem`.

## 7. Profiles and strategy

- **V1-T-001.**  `profiles` maps a profile name to its rule ids, in priority
  order (lower `priority` first).
- **V1-T-002.**  The reference strategy is outermost-leftmost.  At each step it
  tries the root with each unconditional rule of the profile in order, then the
  arguments left to right, applying one rewrite per step.  Matching is
  syntactic: a repeated pattern variable matches equal subterms, and integers
  compare by value.
- **V1-T-003.**  The reference rewriter (`OSR.normalize`) is proved sound in
  Lean: with rules whose records are `proved`, rewriting a defined expression
  yields a defined expression with the same value.
- **V1-T-004.**  The generator MUST run every profile on every rule pattern
  (and further seeds) and fail if a run does not reach a normal form within
  its budget.  This is a test, not a proof of termination.
- **V1-T-004a.**  A generator SHOULD also prove termination of each profile
  under the reference strategy and record the proof in its verification
  report (theorem, statement, axioms).  The Lean generator does so with one
  monotone weight per profile (`OSR.Terminates`); a profile without such a
  record is only known to terminate on the tested seeds.
- **V1-T-005.**  An engine that claims v1 conformance MUST reproduce every case
  of the published conformance suites for the profiles it supports: same
  result, same sequence of rule ids, and a normal form reported exactly when
  the case says `normal`.  Engines MAY implement other strategies outside
  that claim.

## 8. Consumers

- **V1-C-001.**  A consumer MUST reject files with an unsupported
  `osr_format` major version, unknown expression kinds, undeclared symbols,
  or rules violating V1-R-002.
- **V1-C-002.**  By default, a consumer SHOULD apply only rules `certified` in
  the domain of the expression.  Using other rules SHOULD be an explicit
  choice.
- **V1-C-003.**  A consumer SHOULD record, for each applied rewrite, the rule
  id and the theorem of the record used.

## 9. Changes from v0.1

| v0.1 | v1 |
|---|---|
| Hand-written JSON, S-expression-like `["Add", …]` | Generated from Lean, OpenMath 2.0 JSON |
| OpenMath mapping per operator (unsatisfiable for RUBI utilities, OSR-F-003a) | Fragment limited to registry symbols; others are not representable |
| `constraints` strings | Typed `conditions` and `defined_pattern` applicability |
| No proofs; numeric tests | Per-domain Lean proofs, audited, certification policy |
| `meta.json` `load_order` | `profiles` with priorities, termination-checked |
| Integration-specific requirements (taxonomy, 72,000 tests) | Domain-independent contract |
