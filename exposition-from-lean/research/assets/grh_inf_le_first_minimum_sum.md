---
type: lemma
title: "Lower bound for the capped first minimum of a moved direct sum"
status: draft
source:
  kind: note
depends_on: [grh_le_first_minimum_iff, grh_move_vec_at_point]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_space_move, grh_space_sum, grh_arch_coords, grh_base_lattice, grh_vec_at_point, grh_first_minimum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inf_le_firstMinimum_sum"
  module: "Lib.Adelic.CuspForms.Definite"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Definite.lean"
  lines: "13-19"
  statement_hash: "347c051e6eb1"
  proof_hash: "05b0fab4393b"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`I`$ and $`I'`$ be finite index sets, possibly empty, with sign functions $`s:I\to\mathbb Z^\times`$ and $`s':I'\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$. Take $`g\in G(E,s)`$ and $`h\in G(E,s')`$, where $`G(E,s)`$ is the adelic unitary group of the standard form with matrix $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix on the finite adeles. Let $`V`$ and $`W`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,I,s)`$ and $`(E,I',s')`$. Such a space is a pair $`(J,x)`$ with $`J`$ an $`I\times I`$ matrix over $`E`$ and $`x`$ an invertible $`I\times I`$ adelic matrix whose Gram matrix $`x^*Jx`$, with $`J`$ embedded entrywise in the adeles, is the standard form for $`s`$.

For such a space $`T=(J,x_T)`$, write $`\iota`$ for the diagonal adelic embedding and $`(x_T^{-1}y)_\infty`$ for the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`x_T^{-1}\iota(y)`$. The [base lattice](../definitions/grh_base_lattice.md) $`L_T`$ consists of the rational vectors $`y`$ whose coordinates in $`x_T^{-1}\iota(y)`$ are integral at every finite place. Its [capped first minimum](../definitions/grh_first_minimum.md) is

```math
\lambda_T=\inf\bigl(\{1\}\cup\{\|(x_T^{-1}y)_\infty\|_2:y\in L_T,\ y\ne 0\}\bigr).
```

In particular, $`\lambda_T=1`$ if $`L_T`$ has no nonzero vector. Write $`V\cdot g`$ for the [translate](../definitions/grh_space_move.md) obtained by right multiplying the point of $`V`$ by the adelic matrix of $`g`$. The [direct sum](../definitions/grh_space_sum.md) $`V\oplus W`$ uses the disjoint union $`I\sqcup I'`$ with the concatenated signs, and takes the block diagonal sums of the form matrices and of the points. Write $`\mathrm{diag}(g,h)`$ for the corresponding block diagonal group element. Then

```math
\min\{\lambda_{V\cdot g},\lambda_{W\cdot h}\}\le \lambda_{(V\oplus W)\cdot\mathrm{diag}(g,h)}.
```

## Proof

Put $`S=(V\oplus W)\cdot\mathrm{diag}(g,h)`$. Its point is $`\mathrm{diag}(x_{V\cdot g},x_{W\cdot h})`$, so $`y=(u,v)`$ lies in $`L_S`$ if and only if $`u\in L_{V\cdot g}`$ and $`v\in L_{W\cdot h}`$, and the archimedean length of $`y`$ is at least that of each block. A nonzero $`y\in L_S`$ has a nonzero block, whose length is at least $`\lambda_{V\cdot g}`$ or $`\lambda_{W\cdot h}`$; since also $`\min\{\lambda_{V\cdot g},\lambda_{W\cdot h}\}\le1`$, the minimum is a lower bound for the capped infimum $`\lambda_S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Definite.lean#L13-L19)

```lean
/-- The shortest vector length, cut off at 1 (`Space.firstMinimum`), of the lattice of V ⊕ W at (g,
h) is at least the minimum of those of V at g and W at h. -/
lemma inf_le_firstMinimum_sum {E n n'} [Field E] [CMType E] [Fintype n] [Fintype n'] {s s' g h} {V :
  Space E n s} {W : Space E n' s'} : (V.move g).firstMinimum ⊓ (W.move h).firstMinimum ≤
  ((V.sum W).move (.sum (g, h))).firstMinimum := by
  simp [↓le_firstMinimum_iff, ne_iff]
  use fun y a ↦ .imp ?_ ?_ <;> intro <;> grw [firstMinimum_le _ (ne_iff.2 ‹_›)] <;> simp_all
    [norm_eq, archCoords, baseLattice, ↓move_vecAtPoint, vecAtPoint, sum, comp_def, ← map_inv,
    Fintype.sum_prod_type, Matrix.fromBlocks_mulVec] <;> gcongr <;> simp <;> positivity
```
