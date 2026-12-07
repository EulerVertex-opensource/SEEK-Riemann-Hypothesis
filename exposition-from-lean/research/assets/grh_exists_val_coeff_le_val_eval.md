---
type: lemma
title: "Existence of an integral point where each polynomial attains the norm of its largest coefficient"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_val_coeff_le_val_eval"
  module: "Lib.CM.LocalHeight.IsogenyIntegrality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IsogenyIntegrality.lean"
  lines: "67-80"
---

## Statement

Let $`K`$ be an algebraically closed field, let $`v \colon K \to \mathbb{R}_{\ge 0}`$ be a multiplicative valuation with valuation subring $`\mathcal{O}_v`$. Let $`\sigma`$ be an index set and let $`f_1, \dots, f_n \in K[X_s : s \in \sigma]`$ be finitely many multivariate polynomials over $`K`$. Then there exists a point $`y \colon \sigma \to \mathcal{O}_v`$ such that for every $`i`$ and every monomial $`m`$,

```math
v\!\left(\mathrm{coeff}_m(f_i)\right) \le v\!\left(f_i(y)\right).
```

## Proof

For each $`i`$, pick a monomial $`k_i`$ in the support of $`f_i`$ maximizing $`v(\mathrm{coeff}_{k_i}(f_i))`$ (or $`k_i = 0`$ if $`f_i = 0`$). Set $`c_i = \mathrm{coeff}_{k_i}(f_i)`$. If $`f_i = 0`$, take $`g_i = 1`$, so $`f_i = 0\cdot g_i`$ and $`\bar{g}_i = 1`$ in the residue field $`k_v`$. If $`f_i \ne 0`$, then $`c_i \ne 0`$. Take $`g_i = c_i^{-1} f_i`$. Each coefficient of $`g_i`$ has valuation at most $`1`$ by maximality of $`v(c_i)`$, so $`g_i`$ is defined over $`\mathcal{O}_v`$. Its $`k_i`$-coefficient is $`1`$, so its reduction $`\bar{g}_i`$ is nonzero. In both cases $`f_i = c_i g_i`$. Because $`K`$ is algebraically closed and $`\mathcal{O}_v`$ is integrally closed in $`K`$, the residue field $`k_v`$ is algebraically closed (hence infinite), so the nonzero product $`\prod_i \bar{g}_i`$ does not vanish identically on $`k_v^\sigma`$. Lifting a non-root from $`k_v^\sigma`$ along the surjective residue map $`\mathcal{O}_v \to k_v`$ gives $`y \colon \sigma \to \mathcal{O}_v`$ such that $`\bar{g}_i(\bar{y}) \neq 0`$, hence $`g_i(y) \in \mathcal{O}_v^\times`$ and $`v(g_i(y)) = 1`$ for every $`i`$. Therefore $`v(\mathrm{coeff}_m(f_i)) \le v(c_i) = v(c_i) v(g_i(y)) = v(f_i(y))`$ for all $`i`$ and $`m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IsogenyIntegrality.lean#L67-L80)

```lean
lemma exists_val_coeff_le_val_eval {K σ n} [Field K] [IsAlgClosed K] (v : Valuation K NNReal) (f :
  Fin n → _) : ∃ y : σ → v.valuationSubring, ∀ i m, v ((f i).coeff m) ≤ v
  (eval (algebraMap .. ∘ y) (f i)) := by
  choose c g hg h using (f · |> fun f ↦ show ∃ c g,
    MvPolynomial.map (residue v.valuationSubring) g ≠ 0 ∧ f = c • g.map (algebraMap ..) by
    choose! k w _ using Set.exists_upper_bound_image f.support
      (v.valuationSubring.valuation ∘ f.coeff) (by simp)
    use f.coeff k, MvPolynomial.monomial k 1 + ∑ n ∈ f.support \ {k}, MvPolynomial.monomial n (w n)
    simp_all [coeff_sum, MvPolynomial.ext_iff]; use ⟨k, by simp⟩, by grind)
  have := ((of_isIntegrallyClosedIn K).of_surjective
    (@residue_surjective v.valuationSubring _ _)).isAlgClosed
  peel residue_surjective.comp_left.exists.1 (not_forall.1 (finprod_ne_zero hg ∘ funext))
  intros; simp_all [← eval₂_comp, prod_eq_zero_iff, finprod_eq_prod_of_fintype]
  gcongr; use (Valuation.integer.integers _).le_of_dvd (this _).dvd
```
