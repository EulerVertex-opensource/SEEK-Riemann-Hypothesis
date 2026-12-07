---
type: lemma
title: "Fubini’s theorem for a measure-preserving skew product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, kb-fill-promoted]
formal:
  system: lean4
  decl: "integral_skew_product"
  module: "Lib.DiscreteSeries.CuspKernel.CircleMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/CircleMean.lean"
  lines: "63-68"
  statement_hash: "431310a76863"
  proof_hash: "4ac34fe7876a"
---

## Statement

Let $`Z`$ and $`W`$ be measurable spaces, let $`\mu`$ on $`Z`$ and $`\nu`$ on $`W`$ be s-finite measures, and let $`X`$ be a real normed vector space. Fix a family $`T\colon W\to(Z\to Z)`$ such that $`(T_k)_*\mu=\mu`$ for every $`k\in W`$. Let $`f\colon W\times Z\to X`$ be integrable for $`\nu\otimes\mu`$, and assume that $`(k,g)\mapsto T_k(g)`$ is measurable. Then the function
```math
A(g)=\int_W f(k,T_k(g))\,d\nu(k)
```
is $`\mu`$-integrable and satisfies
```math
\int_Z A(g)\,d\mu(g)=\int_W\left(\int_Z f(k,g)\,d\mu(g)\right)d\nu(k).
```
The integrals use Mathlib’s totalized Bochner convention, with value zero for nonintegrable integrands or when the target space is incomplete.

## Proof

For each $`k\in W`$, the map $`g\mapsto(k,g)`$ is measurable. Composing it with the jointly measurable map $`(k',g)\mapsto T_{k'}(g)`$ shows that $`T_k`$ is measurable. Together with $`(T_k)_*\mu=\mu`$, this makes each $`T_k`$ measure preserving from $`(Z,\mu)`$ to itself. Apply the measure-preservation theorem for skew products to the measure-preserving identity on $`(W,\nu)`$, the joint measurability hypothesis, and these fiberwise measure-preservation statements. It gives that $`S(k,g)=(k,T_k(g))`$ preserves $`\nu\otimes\mu`$.

By symmetry of s-finite product measures, the swap $`(g,k)\mapsto(k,g)`$ is measure preserving from $`(Z\times W,\mu\otimes\nu)`$ to $`(W\times Z,\nu\otimes\mu)`$. Its composition with $`S`$ is thus a measure-preserving map $`U(g,k)=(k,T_k(g))`$ between these same measured spaces. By change of variables for the measure-preserving map $`U`$, the pullback $`f\circ U`$ is integrable for $`\mu\otimes\nu`$ and its integral equals that of $`f`$ for $`\nu\otimes\mu`$. Fubini's theorem applied to $`f\circ U`$ gives
```math
\int_Z\left(\int_W f(U(g,k))\,d\nu(k)\right)d\mu(g)
=\int_{W\times Z} f\,d(\nu\otimes\mu).
```
By the integrability conclusion of Fubini's theorem, the integral of the $`W`$-sections of $`f\circ U`$ is a $`\mu`$-integrable function of $`g`$. This function is exactly $`A`$. Finally, Fubini's theorem applied to $`f`$ and its integrability for $`\nu\otimes\mu`$ gives
```math
\int_{W\times Z} f\,d(\nu\otimes\mu)
=\int_W\left(\int_Z f(k,g)\,d\mu(g)\right)d\nu(k).
```
Substituting this equality proves the claimed formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/CircleMean.lean#L63-L68)

```lean
/-- Let μ, ν be s-finite, T jointly measurable with each T_k preserving μ, and f integrable for
ν × μ. Then g ↦ ∫ f(k, T_k g) dν(k) is μ-integrable, and its integral is ∫∫ f(k, g) dμ(g)
dν(k). -/
lemma integral_skew_product [NormedSpace ℝ X] {T : W → _} (h : ∀ k, μ.map (T k) = μ) {f} (hf :
  Integrable f
  (ν.prod μ)) (t : Measurable T.uncurry := by fun_prop) : zeta% let A g : X := ∫ k, f (k, T k g) ∂ν
  Integrable A μ ∧ integral μ A = ∫ k, ∫ g, f (k, g) ∂μ ∂ν :=
  integral_prod _ hf ▸ ((((MeasurePreserving.id ν).skew_product t (by aesop)).comp
    μ.measurePreserving_swap).fubini hf).imp_left (·.integral_prod_left)
```
