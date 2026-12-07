---
type: lemma
title: "A central idempotent determines a character"
status: draft
source:
  kind: note
depends_on: [grh_as_algebra_hom_eq_sum, grh_irreducible_criteria_of_is_class_function]
uses_definitions: [grh_is_central_proj, grh_is_char_2, grh_class_inner, grh_fin_mean]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsCentralProj.isChar"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "242-246"
  statement_hash: "9c8af322c27b"
  proof_hash: "f86bba3b0be7"
---

## Statement

Let $`G`$ be a finite group and let $`e=\sum_{g\in G}a_g g\in\mathbb C[G]`$. Suppose that $`e^2=e`$ and that
```math
a_{xgx^{-1}}=a_g\qquad\text{for every }g,x\in G.
```
Then there exists a finite-dimensional complex representation $`\rho:G\to\mathrm{GL}(V)`$ such that
```math
\mathrm{tr}_{\mathbb C}(\rho(g))=|G|a_g\qquad\text{for every }g\in G.
```

## Proof

Put $`f(g)=|G|a_g`$. The coefficient hypothesis implies that $`f`$ is a class function. We use part (2) of the [character criterion for class functions](grh_irreducible_criteria_of_is_class_function.md) with coefficient semiring $`\mathbb N`$. It says that $`f`$ belongs to $`\mathrm{vchar}_{\mathbb N}(G)`$, the $`\mathbb N`$-span of the characters of $`G`$, if for every character $`\chi`$ the [conjugate pairing](../definitions/grh_class_inner.md) given by the [average](../definitions/grh_fin_mean.md) over $`G`$
```math
\langle\chi,f\rangle_G=\frac1{|G|}\sum_{g\in G}\overline{\chi(g)}f(g)
```
is a natural number viewed in $`\mathbb C`$.

Fix any character $`\chi`$. Its pointwise complex conjugate is also a character. Explicitly, choose a basis for a representation affording $`\chi`$ and conjugate every entry of its representing matrices. Entrywise conjugation preserves matrix multiplication and the identity, so these matrices define a representation $`\sigma`$ on a finite-dimensional complex vector space $`W`$, with trace $`\mathrm{tr}(\sigma(g))=\overline{\chi(g)}`$.

Extend $`\sigma`$ to the algebra homomorphism $`\widetilde\sigma:\mathbb C[G]\to\mathrm{End}_{\mathbb C}(W)`$ and set $`P=\widetilde\sigma(e)`$. By the [coefficient-weighted sum formula](grh_as_algebra_hom_eq_sum.md) and preservation of multiplication,
```math
P=\sum_{g\in G}a_g\sigma(g),\qquad P^2=\widetilde\sigma(e^2)=P.
```
Consequently $`W=\mathrm{im}P\oplus\ker P`$. Every $`w`$ decomposes as $`Pw+(w-Pw)`$. The second term lies in the kernel, and an element in both subspaces is zero because $`P`$ acts as the identity on its image. In a basis adapted to this decomposition, $`P`$ has an identity block and a zero block. Thus
```math
\mathrm{tr}(P)=\dim_{\mathbb C}(\mathrm{im}P)\in\mathbb N.
```

A group contains its identity, so $`|G|>0`$. By linearity of trace and the formula for $`P`$,
```math
\langle\chi,f\rangle_G
=\frac1{|G|}\sum_{g\in G}\overline{\chi(g)}\,|G|a_g
=\sum_{g\in G}a_g\mathrm{tr}(\sigma(g))
=\mathrm{tr}(P)
=\dim_{\mathbb C}(\mathrm{im}P).
```
The criterion therefore gives $`f\in\mathrm{vchar}_{\mathbb N}(G)`$, so $`f`$ is a finite sum of characters with nonnegative integer multiplicities. Taking the direct sum of the corresponding representations with those multiplicities produces a finite-dimensional representation with character $`f`$. The empty sum is realized by the zero-dimensional representation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L242-L246)

```lean
lemma IsCentralProj.isChar {G} [Group G] [Finite G] {e : ℂ[G]} (h : IsCentralProj e) :
    IsChar (Nat.card G * e.coeff ·) := isChar_of_mem_virtualChars
  ((irreducible_criteria_of_isClassFunction _ (by simp [h.2])).2.1 fun _ ↦ (·.star.imp' _ fun ρ e ↦
  .trans (by simp [classInner, finMean, ← congrFun e, asAlgebraHom_eq_sum, FDRep.character,
  Finset.sum_div, mul_rotate']) (h.1.map (Representation.asAlgebraHom ρ.ρ)).isProj_range.trace))
```
