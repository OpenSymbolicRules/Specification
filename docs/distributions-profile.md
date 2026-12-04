# Distributions profile (draft proposal)

**Status: draft proposal, not part of OSR v1.** No schema, content dictionary or export
format is changed by this document; rules stated here are unproved. Distributions are
represented as functionals on test functions (not δ as a measure only), so that the
derivatives δ^(k) are covered. Head names are **provisional** until the content dictionary
review; consumers that adopt them (for instance Certicas) mark them as provisional.

## 1. Objects and semantics

- **Test functions.** 𝒟(ℝ): smooth functions with compact support. Each rule states its
  test-function space explicitly. For Laplace rules, the space is that of distributions supported
  in [0, ∞), together with a profile field `lower_limit = "0-"`.
- **Distribution.** A linear functional T on 𝒟, continuous in the usual sense. Pairing ⟨T, φ⟩.
- **Dirac and its derivatives.** δ^(k)_a for k ∈ ℕ and a ∈ ℝ:
  ⟨δ^(k)_a, φ⟩ = (−1)^k φ^(k)(a). δ_a = δ^(0)_a.
- **Heaviside.** H_a(t) = H(t − a), a locally integrable function. As a distribution,
  ⟨H_a, φ⟩ = ∫_a^∞ φ. The value at the jump point is a profile field `heaviside_at_zero`, with
  proposed default `1` (right-continuous, matching the 0⁻ Laplace convention). Rules that do not
  depend on this value declare that independence.
- **Regular distributions.** A locally integrable f defines T_f with ⟨T_f, φ⟩ = ∫ f φ.
  Products f·T are allowed only for smooth f.
- **Distributional derivative.** ⟨T′, φ⟩ = −⟨T, φ′⟩.

## 2. Proposed heads (provisional)

| Notion | OpenMath (proposed CD `osr_distrib1`, local label until reviewed) | MathJSON (provisional) |
|---|---|---|
| δ^(k)_a | `osr_distrib1#dirac` applied to (k, a) | `["Dirac", k, a]` |
| H_a | `osr_distrib1#heaviside` applied to (a) | `["Heaviside", a]` |
| ⟨T, φ⟩ | `osr_distrib1#pairing` applied to (T, λt. φ) | `["Pairing", T, φ]` |
| T′ | `osr_distrib1#diff` applied to (T) | `["DistributionDerivative", T]` |
| regular T_f | `osr_distrib1#regular` applied to (λt. f) | `["Regular", f]` |
| f·T | `arith1#times` with a declared distribution sort | — |

Function-valued variables (φ, f) need the typed declarations and function application of
typed declarations and function application (not yet specified; see the analytic-hypotheses work in the roadmap). OSR v1 rejects an OMV
applicant, so a profile change is needed before these rules can be exported.

## 3. Rules (statements, unproved)

1. Sifting: ⟨δ_a, φ⟩ = φ(a); and ∫ f δ(t − a) dt = f(a) for continuous f.
2. Derivatives: (H_a)′ = δ_a; (δ^(k)_a)′ = δ^(k+1)_a; f·δ_a = f(a)·δ_a for smooth f.
3. Laplace transform of distributions supported in [0, ∞), with lower limit 0⁻:
   L{δ^(k)_a} = s^k e^(−as) for a ≥ 0; L{H_a · f(· − a)} = e^(−as) L{f}(s) for a ≥ 0.
4. Fourier, with normalisation `fourier_convention = "F{f}(ω) = ∫ f(t) e^(−iωt) dt"`:
   F{1} = 2π δ_0; F{e^(iω₀t)} = 2π δ_{ω₀}.

Status: all **unproved**. Mathlib has `MeasureTheory.Measure.dirac`, but no Schwartz
distributions. The Lean profile would start with its own definitions of 𝒟 and the functional.
Lean proofs are future work in OpenSymbolicRules/Lean.
