---
type: lemma
title: "Local integrality after scaling an admissible translation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_admissible_translations, grh_is_chosen, grh_integral_after]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mem_integralAfter"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "288-292"
  statement_hash: "1326931336a2"
  proof_hash: "6ae03eb0a257"
---

## Statement

Fix a parameter record $`P`$ and admissible data $`D'`$ for $`P`$. Let $`K`$ be the quadratic field of $`P`$, $`E`$ the CM field of $`D'`$, and $`\pi_G\in\mathcal O_K`$ the level element of $`D'`$. View elements of $`\mathcal O_K`$ in $`\mathcal O_E`$ and in the finite adele ring $`\mathbb A_{E,f}`$ via the natural maps. A finite place is [chosen](../definitions/grh_is_chosen.md) if its prime ideal contains $`\overline{\pi_G}`$, where the bar denotes complex conjugation.

Let $`q\in\mathbb N`$, let $`x=(x_k)_{k\in\mathbb N}`$ be a tuple of finite adelic matrices with entries indexed by $`X_{k+1}\times X_k`$, where $`X_k`$ is the basis index set of $`D'`$ at stage $`k`$, and let $`j\in\mathbb N`$, $`\delta\in\mathcal O_K`$, and $`S\subseteq\Sigma_f`$, the set of finite places of $`E`$. Suppose $`x`$ is admissible away from $`q`$, so every entry of $`\pi_G x_k`$ is integral at every finite place whose prime ideal does not contain the image of $`q`$, for every $`k`$. Suppose further that for every $`w\in S`$, the prime ideal of $`w`$ does not contain the image of $`q`$, and either $`\delta=\pi_G`$ or the conjugate place $`\overline w`$ is not chosen. Then every entry of $`\delta x_j`$ is integral at every $`w\in S`$.

## Proof

Fix an entry $`i\in X_{j+1}\times X_j`$ and a place $`w\in S`$. Write $`a=x_j(i)_w\in E_w`$ for the component at $`w`$, and let $`v_w`$ be the multiplicative valuation on $`E_w`$, with integrality expressed by $`v_w\le 1`$. The weight in the set $`\mathrm{Adm}_{D'}(q)`$ of [admissible translation families](../definitions/grh_admissible_translations.md) is the complex conjugate of $`\overline{\pi_G}`$, which is the image of $`\pi_G`$ because conjugation is involutive and commutes with the diagonal embedding into the finite adeles. Since the prime ideal of $`w`$ does not contain $`q`$, admissibility gives $`v_w(\pi_G a)\le 1`$. Here we use that $`y\mapsto y_w`$ is a ring homomorphism and sends diagonal scalars to their images in $`E_w`$.

If $`\delta=\pi_G`$, this is the required bound. In the other case of the hypothesis, the prime ideal of $`\overline w`$ does not contain $`\overline{\pi_G}`$. By membership in a conjugate finite-place ideal, membership of $`\overline{\pi_G}`$ in that ideal is equivalent to membership of $`\pi_G`$ in the prime ideal of $`w`$. Thus $`v_w(\pi_G)=1`$, since an algebraic integer outside the prime ideal of $`w`$ has valuation $`1`$. Since $`\delta`$ maps to an algebraic integer in $`E`$, $`v_w(\delta)\le 1`$. Multiplicativity now yields

```math
v_w(\delta a)=v_w(\delta)v_w(a)\le v_w(a)=v_w(\pi_G a)\le 1.
```

The entry and place were arbitrary, so these bounds give membership in the [subgroup](../definitions/grh_integral_after.md) $`\mathcal X_{\delta,S}`$ of vectors integral after scaling by $`\delta`$ at $`S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L288-L292)

```lean
/-- Let x be a tuple of translations admissible away from q, and δ an integer of K. Then δx_j is
integral on any set S of places w prime to q where δ = `Data.piG` or the conjugate of w is not
chosen. -/
lemma mem_integralAfter {q x j δ S} (hx : x ∈ admissibleTranslations q) (h : ∀ w, S w → ↑q ∉ w.1 ∧
  (δ = D'.piG ∨ ¬D'.IsChosen
  (star w))) : x j ∈ Parameters.integralAfter δ S := fun i w a ↦ (hx j i w (h w a).1).trans' (by
  cases (h w a).2 <;> simp_all [IsChosen, w.valuation_eq_one_iff_notMem.2]
  rfl; exact mul_le_of_le_one_left' (w.valuation_le_one (algebraMap _ _ δ)))
```
