---
type: lemma
title: "Local integrality after subtracting a residue lift divided by the split level"
status: draft
source:
  kind: note
depends_on: [grh_reduction_eq_iff_idem_mul_mem]
uses_definitions: [grh_residue_over_n, grh_is_split_level, grh_is_split_level_reduction, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.exists_sub_residueOverN_mem_iff"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "467-472"
  statement_hash: "28761983401c"
  proof_hash: "a4f384d0d17d"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume that $`P`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$, with split-level data $`\Lambda`$: for every $`w\in P`$, the conjugate place $`\bar w`$ lies outside $`P`$, the absolute norm of $`w`$ is $`N`$, and the multiplicative valuation of $`N`$ in $`E_w`$ is the uniformizer value $`\exp(-1)`$ in the multiplicatively written value group. Assume also that for every finite place $`w`$, its prime ideal contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

For $`y\in(\mathbb Z/N\mathbb Z)^P`$, let $`a(y)`$ be the [finite adele](../definitions/grh_residue_over_n.md) whose component at $`w\in P`$ is $`\widetilde y_w/N`$ in $`E_w`$, where $`\widetilde y_w`$ is the representative in $`\{0,\ldots,N-1\}`$, and whose components outside $`P`$ are zero. For every finite adele $`z\in\mathbb A_{E,f}`$, there exists $`b\in(\mathbb Z/N\mathbb Z)^P`$ such that for every $`y\in(\mathbb Z/N\mathbb Z)^P`$,

```math
z-a(y)\text{ is integral at every }w\in P
\quad\Longleftrightarrow\quad
Nz\text{ is integral at every }w\in P\text{ and }b=y.
```

## Proof

Write $`\mathcal O_w`$ for the ring of integers of $`E_w`$ and $`\mathcal O_P=\prod_{w\in P}\mathcal O_w`$ for the integral subring of $`\prod_{w\in P}E_w`$. The components of the idempotent $`e_P`$ are $`1`$ on $`P`$ and $`0`$ elsewhere. Thus, for any finite adele $`u`$, the condition $`e_Pu\in\widehat{\mathcal O}_E`$ is equivalent to $`u_w\in\mathcal O_w`$ for every $`w\in P`$.

Fix $`z`$. For any $`y`$, if $`z-a(y)`$ is integral at every $`w\in P`$, then at each such $`w`$ we have

```math
Nz_w=N\bigl(z_w-a(y)_w\bigr)+\widetilde y_w.
```

Here $`N`$ is nonzero in $`E_w`$ because $`N`$ is prime and $`E_w`$ has characteristic zero. The identity therefore follows by cancelling $`N`$ in the component formula for $`a(y)`$. Both $`N`$ and $`\widetilde y_w`$ belong to $`\mathcal O_w`$ as images of natural numbers. Since $`\mathcal O_w`$ is a subring, the right-hand side belongs to $`\mathcal O_w`$. Hence $`Nz`$ is integral at every place in $`P`$.

If $`Nz`$ fails to be integral at some place in $`P`$, take $`b`$ to be the zero function on $`P`$. The preceding implication rules out the left-hand side for every $`y`$, and the integrality conjunct on the right-hand side is false.

If $`Nz`$ is integral at every place in $`P`$, let $`x\in\mathcal O_P`$ be the tuple $`(Nz_w)_{w\in P}`$. Its image in the product of completions is the restriction $`(Nz)_P`$ by definition. Set $`b=\mathrm{red}_\Lambda(x)`$, where the [componentwise residue reduction](../definitions/grh_is_split_level_reduction.md) $`\mathrm{red}_\Lambda`$ reduces each coordinate to its residue field and applies the identification $`k_w=\mathbb Z/N\mathbb Z`$. With $`u=z`$ and $`c=y`$, the [description of split-level reduction as an adelic integrality condition](grh_reduction_eq_iff_idem_mul_mem.md) gives

```math
b=y\quad\Longleftrightarrow\quad e_P\bigl(z-a(y)\bigr)\in\widehat{\mathcal O}_E,
```

where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. By the component description of $`e_P`$, the membership on the right is exactly integrality of $`z-a(y)`$ at every place in $`P`$. Since $`Nz`$ is integral there in this case, the claimed equivalence follows for every $`y`$ with this single choice of $`b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L467-L472)

```lean
/-- Let P satisfy `IsSplitLevel` for a prime N. For a finite adele z there is b in (ℤ/N)^P such
that, for every y in (ℤ/N)^P, z − y/N is integral at P exactly when Nz is integral at P and
y = b. -/
lemma exists_sub_residueOverN_mem_iff z : ∃ b, ∀ y : P → ZMod N, idem P * (z - residueOverN y) ∈ Ô
  E ↔ idem P * (N * z) ∈ Ô E ∧ b = y := ⟨_, fun y ↦ (iff_and_self.2 fun a ↦ by simpa [mul_sub,
  mul_div_cancel₀] using (add_mem (nsmul_mem (evalPlaces_mem_O _ a) N) (mem_O_locProd.2 fun w ↦
  _root_.natCast_mem (LocInt _) (y w).val))).trans
  (and_congr_right fun H ↦ (reduction_eq_iff_idem_mul_mem
  (@Function.invFun_eq _ _ ⟨0⟩ _ _ (by simp_all))).symm)⟩
```
