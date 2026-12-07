---
type: definition
title: "Additive subgroup of finite adelic vectors integral after scaling"
status: draft
depends_on: []
uses_definitions: [grh_af, grh_fin_place, grh_parameters_e, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.integralAfter"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "53-55"
  statement_hash: "4f3ee20f0ad2"
  proof_hash: "4b4cfcb123b2"
---

## Statement

Let $`P`$ be a parameter record with natural numbers $`N_0,d`$ satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and let $`n`$ be any index set. Write $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=E(P,s)`$ be the [cyclotomic splitting field](grh_parameters_e.md) over $`K`$ of the cyclotomic polynomial of order $`N_1(P,s)`$ [↗](grh_parameters_n1.md). Let $`\delta\in\mathcal O_K`$ and let $`S`$ be a predicate on the finite places of $`E`$, which correspond to the nonzero prime ideals of $`\mathcal O_E`$.

Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$. Let $`a\in\mathbb A_{E,f}`$ be the diagonal image of $`\delta`$ under $`\mathcal O_K\hookrightarrow K\to E\to\mathbb A_{E,f}`$. For each finite place $`w`$, let $`y\mapsto y_w`$ be the projection $`\mathbb A_{E,f}\to E_w`$ to the completion and let $`v_w`$ be the multiplicative valuation of $`E_w`$, with integrality expressed by $`v_w(y)\le 1`$. We write $`\mathcal X_{\delta,S}`$ for the additive subgroup of $`(\mathbb A_{E,f})^n`$ with carrier

```math
\left\{x\in(\mathbb A_{E,f})^n : \forall i\in n,\ \forall w\in\Sigma_f,\ S(w)\Longrightarrow v_w\bigl((a x_i)_w\bigr)\le 1\right\},
```

where $`\Sigma_f`$ is the set of finite places of $`E`$.

The subgroup uses pointwise addition and negation. That it contains $`0`$ follows from $`v_w(0)=0`$. Closure under addition follows from distributivity, additivity of $`y\mapsto y_w`$, and $`v_w(y+z)\le\max\{v_w(y),v_w(z)\}`$. Closure under negation follows from $`v_w(-y)=v_w(y)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L53-L55)

```lean
/-- The additive subgroup of finite adelic vectors x over E with δx_i integral at every finite
place w satisfying S, for all coordinates i. -/
def Parameters.integralAfter (δ : 𝓞 P.K) (S : FinPlace (P.E s) → Prop) : AddSubgroup (n → 𝔸f (P.E
  s)) := by use! {x | ∀ i w, S w → Valued.v (evalAt w (algebraMap P.K (P.E s) δ * x i)) ≤ 1} <;>
  simp_all [-map_mul, mul_add, Valued.v.map_add_le]
```
