---
type: lemma
title: "The coordinate retraction on finite sums of localized Kisin module elements"
status: draft
source:
  kind: note
depends_on: [grh_exists_coord_retract]
uses_definitions: [grh_kisin_loc, grh_coord_retract, grh_kisin_loc_ainf, grh_value_field, grh_value_field_points]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.coordRetract_sum"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "227-229"
  statement_hash: "2d8ee8baa521"
  proof_hash: "2189ac776ad7"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Fix coefficient data $`O`$ for $`k`$ and a jump lattice $`L`$ over $`O`$ for this chart. Write $`A_{\inf}=W(\mathcal O_C^\flat)`$ and let $`S\subseteq A_{\inf}`$ be the image of the chart's power series map. In the ambient module $`X=W(C^\flat)\otimes_{\mathbb Z_p}L`$, where the tensor product uses the underlying lattice of $`L`$, write $`M=\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ for the [saturated](../definitions/grh_kisin_loc_ainf.md) $`A_{\inf}`$-submodule and $`N=\mathfrak M^{\mathrm{loc}}(L)`$ for the [localized Kisin module](../definitions/grh_kisin_loc.md), the $`S`$-submodule of those $`x\in M`$ whose values $`\mu(x)`$ lie in the [value field](../definitions/grh_value_field.md) $`\mathcal K_0`$ for every form $`\mu\in\mathcal F_L`$. Let $`r_L:M\to N`$ be the chosen $`S`$-linear [coordinate retraction](../definitions/grh_coord_retract.md), and let $`\lambda_0:A_{\inf}\to S`$ be the chart's chosen coordinate map. Denote the inclusions into $`X`$ by $`\iota_M`$ and $`\iota_N`$.

Let $`I`$ be a finite index set and let $`a:I\to A_{\inf}`$ and $`v:I\to X`$ satisfy $`v_i\in N`$ for every $`i\in I`$. For every $`y\in M`$ satisfying
```math
\sum_{i\in I}a_i\cdot v_i=\iota_M(y),
```
one has, in $`X`$,
```math
\iota_N(r_L(y))=\sum_{i\in I}\lambda_0(a_i)\cdot v_i.
```
The sum on the left of the hypothesis uses the $`A_{\inf}`$-action, and the sum in the conclusion uses the $`S`$-action. Both sums range over all of $`I`$, which may be empty.

## Proof

By the definition of $`N=M_{\mathcal K_0}`$ as the [points](../definitions/grh_value_field_points.md) of $`M`$ with values in $`\mathcal K_0`$, membership in $`N`$ implies membership in $`M`$. Thus each $`v_i`$ lies in $`M`$, and since $`M`$ is an $`A_{\inf}`$-submodule, $`a_i\cdot v_i`$ also lies in $`M`$. Let $`w_i`$ be this element of $`M`$. The inclusion $`\iota_M`$ preserves addition and zero, so $`\iota_M(\sum_{i\in I} w_i)=\sum_{i\in I}a_i\cdot v_i=\iota_M(y)`$. Since $`\iota_M`$ is injective, $`y=\sum_{i\in I}w_i`$ in $`M`$.

The map $`r_L`$ is the one chosen in [the existence of the coordinate retraction](grh_exists_coord_retract.md). Its defining property gives $`\iota_N(r_L(w_i))=\lambda_0(a_i)\cdot v_i`$ for each $`i`$, using $`v_i\in N`$ and the membership $`a_i\cdot v_i\in M`$ just established. The additivity of $`r_L`$ and $`\iota_N`$ now gives
```math
\iota_N(r_L(y))
=\iota_N\!\left(r_L\!\left(\sum_{i\in I}w_i\right)\right)
=\sum_{i\in I}\iota_N(r_L(w_i))
=\sum_{i\in I}\lambda_0(a_i)\cdot v_i.
```
Both maps preserve zero, so the same argument includes the empty sum.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L227-L229)

```lean
lemma coordRetract_sum {ι} [Fintype ι] {a v : ι → _} (hv : ∀ i, v i ∈ L.kisinLoc) {y} (e : ∑ i,
  a i • v i = y.1) : (coordRetract y).1 = ∑ i, k.coord₀ (a i) • v i := by simp [(by aesop : y = ∑ i,
  a i • ⟨_, (hv i).1⟩), coordRetract, exists_coordRetract.choose_spec, hv]
```
