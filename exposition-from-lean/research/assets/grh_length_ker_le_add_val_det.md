---
type: lemma
title: "The determinant valuation bounds the kernel length over a principal quotient"
status: draft
source:
  kind: note
depends_on: [grh_smith_normal_form]
uses_definitions: [grh_dvr, grh_quot_span, grh_is_valuation_pair]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "length_ker_le_addVal_det"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "136-145"
---

## Statement

Let $`O`$ be a [discrete valuation ring](../definitions/grh_dvr.md), $`I`$ a finite index type, $`M`$ an $`I \times I`$ matrix over $`O`$, and $`p \in O`$. Write $`B`$ for the [quotient ring](../definitions/grh_quot_span.md) $`O/(p)`$ and $`v_O`$ for the normalized additive valuation on $`O`$. The $`O`$-linear action of $`M`$ on $`B^I`$ satisfies

```math
\mathrm{length}_O(\ker(M:B^I\to B^I)) \le v_O(\det M).
```

## Proof

For any $`a,b\in O`$, including zero, the principal ideals $`(a)`$ and $`(b)`$ are comparable because $`O`$ is a discrete valuation ring. Take $`e=0`$ if $`(b)\subseteq(a)`$ and $`e=1`$ otherwise. In either case $`e^2=e`$ and $`a-e(a-b)`$ generates the larger ideal, which is $`(a)+(b)`$. Thus $`O\subseteq O`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md), so [Smith normal form over a valuation pair](../assets/grh_smith_normal_form.md) applies. Write $`M=Q\mathrm{diag}(a_i)_{i\in I}P`$ with $`Q`$ and $`P`$ invertible over $`O`$. For each $`i`$, the submodule $`\ker(a_i:B\to B)`$ is principal because its preimage in $`O`$ is a principal ideal. Choose a generator $`c_i`$ of that submodule. Since $`a_i c_i=0`$, the map $`r\mapsto r c_i`$ factors through $`O/(a_i)`$.

The map from $`\prod_{i\in I} O/(a_i)`$ to $`B^I`$ sending $`(t_i)_i`$ to $`P^{-1}(t_i c_i)_i`$ has image containing $`\ker M`$. Indeed, if $`w\in\ker M`$, then $`a_i(Pw)_i=0`$ for each $`i`$ because $`Q`$ is invertible. Choose $`t_i`$ with $`(Pw)_i=t_i c_i`$, so the map sends $`(t_i)_i`$ to $`w`$. The length of $`\ker M`$ is thus at most the length of the source of this map. Lengths take values in $`\mathbb N\cup\{\infty\}`$, with infinite length for modules without finite length. In particular, if $`\det M=0`$, then $`v_O(\det M)=\infty`$ and the bound holds immediately. The length of $`O/(a_i)`$ is $`v_O(a_i)`$, so the source has length $`\sum_i v_O(a_i)`$. By the product formulas for the determinant and the additive valuation,

```math
\sum_{i\in I} v_O(a_i) \le v_O(\det Q) + \sum_{i\in I} v_O(a_i) + v_O(\det P)
= v_O(\det M).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L136-L145)

```lean
lemma length_ker_le_addVal_det (M : Matrix n n O) (p : O) :
  length O (ker (M • 1 : End O (n → QuotSpan p))) ≤ addVal O M.det := by
  obtain ⟨⟨Q, -, P, -, a, rfl⟩, h⟩ := isValuationPair_top.smith_normal_form M,
    IsPrincipal.of_comap _ (span {p}).mkQ_surjective
  grw [length_le_of_le_map (P⁻¹ • piMap fun i ↦ liftQSpanSingleton _ (toSpanSingleton O ..)
    (h (torsionBy O _ (a i))).generator_mem) ⊤ fun w m ↦ ?_]
  simp [addVal_prod, le_add_right]
  choose t ht using by simpa [mul_smul, funext_iff, diagonal, ← mem_torsionBy_iff,
    IsPrincipal.mem_iff_eq_smul_generator] using m
  use (t ·), ⟨⟩, .symm ((smul_eq_iff_eq_inv_smul P).1 (funext ht))
```
