---
type: lemma
title: "Integral bound for the orthonormal coordinates under a fibre bound"
status: draft
source:
  kind: note
depends_on: [grh_set_l_integral_le_of_has_fibre_bound, grh_gram_floor_basis, grh_measurable_set_vecs_of_size]
uses_definitions: [grh_has_fibre_bound, grh_orthonormal_part, grh_floor_basis, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.setLIntegral_orthonormalPart_le"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "175-181"
  statement_hash: "b91fdf99756b"
  proof_hash: "0add7ca12040"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite and $`k_0\in\kappa`$. Write $`I=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\})`$ for its Bessel index set. Let $`K,M\in[0,\infty]`$, let $`m,j\in\mathbb N`$, and let $`q`$ be a measure on $`A^I`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$, and assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`\Gamma`$ be a gauge for $`F`$, and let $`b\in\{0,\ldots,\varrho\}`$. Write $`\mathsf O`$ for the [orthonormal part](../definitions/grh_orthonormal_part.md) of $`F`$, the matrix of the orthonormal columns of $`F`$ in the ambient coordinates. For an index set $`E`$, put $`B_\ell^E=\{v\in A^E:\ v_e\in B_\ell\text{ for all }e\in E\}`$, where $`B_\ell`$ are the size sets of $`\Gamma`$.

Let $`\phi\colon A^\iota\to[0,\infty]`$. Assume that $`q`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`M`$ at floor $`b`$ and size $`j`$ for $`\Gamma`$. Assume also that

```math
\int_{B_{j+4}^\iota}\phi(w)\,d\mathrm{vol}(w)\le K,
```

where $`\mathrm{vol}`$ is the canonical volume on $`A^\iota`$, and that $`\phi`$ is measurable. Then, with $`\mathsf O^*`$ denoting the conjugate transpose,

```math
\int_{B_j^I}\phi\bigl(\mathsf O^*(J_Tx)\bigr)\,dq(x)\le M K.
```

Both integrals are nonnegative Lebesgue integrals. The product is in the extended nonnegative reals, with $`0\cdot\infty=\infty\cdot 0=0`$.

## Proof

Set $`P=\{0,\ldots,m-1\}\sqcup\{a\in\{0,\ldots,\varrho-1\}:b\le a\}`$. Let $`D=\{0,1\}\sqcup(P\sqcup(\iota\sqcup P))`$ be the floor coordinate index set and $`B_{F,b}`$ the [floor-basis matrix](../definitions/grh_floor_basis.md) from $`A^D`$ to $`A^I`$. For $`y\in A^D`$, write $`(y_0,y_+,y_\iota,y_-)`$ for its four coordinate blocks in the displayed order.

Apply [the bound for the lower integral from a fibre mass bound](grh_set_l_integral_le_of_has_fibre_bound.md) with the given fibre bound and with

```math
\Phi(x)=\phi\bigl(\mathsf O^*(J_Tx)\bigr),\qquad
G(p,w)=\mathbf 1_{B_{j+4}^\iota}(w)\,\phi(w)
\quad\text{for }p\in A\times A^P,\ w\in A^\iota.
```

For every $`p`$, the function $`G(p,\cdot)`$ is measurable by measurability of $`\phi`$ and [the measurability of vectors of a given gauge size](grh_measurable_set_vecs_of_size.md). The lower integral of this indicator function against volume equals the lower integral of $`\phi`$ over $`B_{j+4}^\iota`$, so it is bounded by $`K`$.

The comparison required by the fibre-bound lemma is $`\Phi(B_{F,b}y)\le G((y_0(1),y_+),y_\iota)`$ for every $`y\in B_{j+4}^D`$. To see this, first restrict $`B_{F,b}`$ to its $`\iota`$ columns. In the definition of the floor-basis matrix, the right inclusion matrix selects, for each $`i\in\iota`$, the column of the basis matrix $`B_F`$ indexed by $`i`$ in its orthonormal block. The left inclusion matrix embeds this column in the ambient middle block and puts zeros in the two outer blocks. This is exactly the column specified by the orthonormal part, so the $`\iota`$ columns of $`B_{F,b}`$ form $`\mathsf O`$.

By [the Gram matrix of the floor basis](grh_gram_floor_basis.md), the matrix $`B_{F,b}^*J_TB_{F,b}`$ is block diagonal between the initial two coordinates and the remaining coordinates. On the latter it pairs the two $`P`$ blocks by identity matrices and acts by the identity on the $`\iota`$ block, with zero entries between $`\iota`$ and the other blocks. Restricting the rows to $`\iota`$ therefore gives

```math
\mathsf O^*(J_T(B_{F,b}y))=(B_{F,b}^*J_TB_{F,b}y)_\iota=y_\iota.
```

If $`y\in B_{j+4}^D`$, each coordinate of $`y_\iota`$ belongs to $`B_{j+4}`$. Thus $`y_\iota\in B_{j+4}^\iota`$ and $`\Phi(B_{F,b}y)=\phi(y_\iota)=G((y_0(1),y_+),y_\iota)`$. The comparison and the uniform integral bound for $`G`$ verify the two remaining hypotheses of the fibre-bound lemma, yielding the bound for the lower integral of $`\Phi`$ over $`B_j^I`$. Finally, the fixed matrix map $`x\mapsto\mathsf O^*(J_Tx)`$ is continuous in the finite product topology on $`A^I\to A^\iota`$ and therefore measurable for the product Borel structures, so its composition $`\Phi`$ with the measurable function $`\phi`$ is measurable. By [the measurability of vectors of a given gauge size](grh_measurable_set_vecs_of_size.md), the set $`B_j^I`$ is measurable as well, so the lower integral of $`\Phi`$ against $`q`$ restricted to $`B_j^I`$ equals the stated nonnegative Lebesgue integral, completing the proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L175-L181)

```lean
lemma setLIntegral_orthonormalPart_le {φ} (h : Γ.HasFibreBound b q j M) (k : ∫⁻ w in Γ.vecsOfSize
  (j + 4), φ w ≤ K) (m : Measurable φ := by fun_prop) : ∫⁻ x in Γ.vecsOfSize j,
  φ (F.orthonormalPartᴴ *ᵥ T.splitGram *ᵥ x) ∂q ≤ M * K := setLIntegral_le_of_hasFibreBound h
  (fun _ ↦ ⟨m.indicator measurableSet_vecsOfSize, by grw [lintegral_indicator_le, k]⟩) fun x e ↦ by
  simpa [← mulVec_mulVec, comp_def, e _, show F.orthonormalPart =
    (F.floorBasis b).toCols₂.toCols₂.toCols₁ by simp [entrywise, floorBasis]] using! congr(φ
    (($(gram_floorBasis ..) *ᵥ x) ∘ inr ∘ inr ∘ inl)).le
```
