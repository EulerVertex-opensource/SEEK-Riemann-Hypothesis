---
type: definition
title: "Heisenberg measures on the split unitary group"
status: draft
depends_on: [grh_heisenberg_elem, grh_place_2, grh_shape_2, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.heisenbergMeasure"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "302-303"
  statement_hash: "53a5c671d9a2"
  proof_hash: "504f8e28d972"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Write $`\mu_A`$ for the given additive Haar measure on $`A`$, and $`\mathrm{vol}_{A^-}`$ for the specified additive Haar measure on $`A^-=\{\beta\in A:\bar\beta=-\beta\}`$. Let $`\tau`$ be the element supplied by $`P`$ with $`\tau+\bar\tau=1`$.

Fix a [shape](grh_shape_2.md) $`(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`I`$ for the disjoint union of the indices of $`e_1,\ldots,e_\varrho`$, the middle indices $`\kappa\sqcup\{z\}`$, and the indices of $`e_1^*,\ldots,e_\varrho^*`$. The [split Gram matrix](grh_split_gram.md) $`J_T`$ on $`I`$ has middle block $`T`$, identity blocks pairing the first and last blocks in both directions, and zero in all other blocks. Assume that $`J_T`$ is Hermitian and invertible. Set $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ is conjugate transpose, and write $`h(y,w)=\bar y^{\mathsf T}J_Tw`$.

For $`l\in\mathbb N`$ with $`l<\varrho`$, put $`I_l=\{i\in I:l+1\leq\mathrm{fl}(i)\}`$, where $`\mathrm{fl}`$ is the [floor](grh_floor_of.md): the floor of the index of either $`e_{a+1}`$ or $`e_{a+1}^*`$ is $`a`$ for $`0\leq a<\varrho`$, and the floor is $`\varrho+1`$ on $`\kappa`$ and $`\varrho`$ on the index of $`z`$. Equip $`A^{I_l}`$ with its coordinate product measure $`\mu_l=\bigotimes_{i\in I_l}\mu_A`$. For $`(v,\beta)\in A^{I_l}\times A^-`$, let $`\widetilde v\in A^I`$ be the extension of $`v`$ by zero. With $`x=e_{l+1}`$, $`u=-\widetilde v`$, and $`s=\tau h(\widetilde v,\widetilde v)-\beta`$, the [Heisenberg element](grh_heisenberg_elem.md) $`\nu_l(v,\beta)\in U(J_T)`$ is given by its action on $`w\in A^I`$.
```math
\nu_l(v,\beta)w=w+h(u,w)x-h(x,w)(u+sx).
```

For every $`l\in\mathbb N`$, we write $`\eta_l`$ for the Heisenberg measure on $`U(J_T)`$:
```math
\eta_l=\begin{cases}
(\nu_l)_*(\mu_l\otimes\mathrm{vol}_{A^-}), & l<\varrho,\\
\delta_1, & l\geq\varrho.
\end{cases}
```
Here $`(\nu_l)_*`$ is the pushforward, taken to be the zero measure if $`\nu_l`$ is not almost everywhere measurable, and $`\delta_1`$ is the unit point mass at the identity of $`U(J_T)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L302-L303)

```lean
/-- The measure η_l on the unitary group: for l < ϱ the image of dv dβ on V_{l+1} × A⁻ under (v,
β) ↦ ν(v, β), otherwise the unit mass at 1. -/
def Place.heisenbergMeasure [H : IsHermUnit T.splitGram] l := if h :
  l < 𝔰.ϱ then (volume.prod P.skewMeasure).map (heisenbergElem (T := T) ⟨l, h⟩) else dirac 1
```
