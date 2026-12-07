---
type: lemma
title: "Two-sided unipotent stability of the rational Bessel subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filling_is_stable, grh_rat_middle, grh_filling_2, grh_filling_g_2, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.isStable_besselS"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "16-17"
  statement_hash: "1b72bce38ba3"
  proof_hash: "ddf23bd39ed5"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$. Write $`N`$ for the prime of $`S`$ and put $`n=\varrho+1`$. Let $`G_S(E)`$ be the [unitary group of the filling form](../definitions/grh_filling_g_2.md), that is, the unitary group over $`E`$ for the CM involution and the Gram matrix with $`\varrho`$ hyperbolic pairs and middle block $`\mathrm{diag}(I_\kappa,-N)`$ on the middle basis indexed by $`\kappa\sqcup\{z\}`$.

On the two hyperbolic index blocks, indexed by $`0\le a<\varrho`$, let the level $`\ell`$ be $`a`$ on the first block and $`2\varrho-a`$ on the last block. On the middle block let $`\ell=\varrho`$. Let the floor $`d`$ be $`a`$ on both hyperbolic blocks, $`\varrho`$ at $`z`$, and $`n`$ on $`\kappa`$. Let $`\mathsf U(E)\le G_S(E)`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) of matrices $`g`$ with $`g_{ij}=\delta_{ij}`$ whenever $`\ell(j)\le\ell(i)`$. Let $`\mathsf S\le G_S(E)`$ be the Bessel subgroup, whose matrices satisfy $`g_{ij}=\delta_{ij}`$ whenever $`\ell(j)\le\ell(i)`$ and $`\max\{d(j),\ell(j)\}< n`$.

For every $`u\in\mathsf U(E)`$, every $`u'\in\mathsf U(E)`$, and every $`\gamma\in G_S(E)`$,
```math
u^{-1}\gamma u'\in \mathsf S\quad\Longleftrightarrow\quad\gamma\in \mathsf S.
```

## Proof

By definition, the Bessel subgroup $`\mathsf S`$ is the subgroup $`Q_n`$ unitriangular on the first $`n`$ frame vectors. In the defining relation for $`Q_n`$, the alternative $`n< n`$ is false. Thus the relation requires agreement with the identity on exactly the entries specified for $`\mathsf S`$. The entry condition for $`\mathsf U(E)`$, from the definitions of $`\mathsf U`$ and of the block upper unitriangular subgroup, applies whenever $`\ell(j)\le\ell(i)`$. It therefore applies at every entry constrained by $`\mathsf S`$, which proves $`\mathsf U(E)\subseteq \mathsf S`$.

Fix $`u\in\mathsf U(E)`$, $`u'\in\mathsf U(E)`$, and $`\gamma\in G_S(E)`$. Since $`\mathsf S`$ is a subgroup containing $`u`$ and $`u'`$, it also contains $`u^{-1}`$ and $`(u')^{-1}`$. If $`\gamma\in \mathsf S`$, closure under multiplication gives $`u^{-1}\gamma u'\in \mathsf S`$. Conversely, if $`u^{-1}\gamma u'\in \mathsf S`$, closure under multiplication puts $`u(u^{-1}\gamma u')(u')^{-1}`$ in $`\mathsf S`$. Associativity and the inverse laws identify this product with $`\gamma`$. This gives the equivalence, that is, $`\mathsf S`$ is [stable](../definitions/grh_filling_is_stable.md) under $`\mathsf U(E)`$ on both sides.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L16-L17)

```lean
lemma isStable_besselS : S.IsStable (S.ratMiddle E).besselS := by
  simp +contextual [IsStable, mul_mem_cancel_right, mul_mem_cancel_left]
```
