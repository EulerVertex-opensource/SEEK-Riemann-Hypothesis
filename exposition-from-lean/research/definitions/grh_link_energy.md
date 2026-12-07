---
type: definition
title: "Link energy of a set of filling terms"
status: draft
depends_on: [grh_side_2, grh_amplitude_sum, grh_link_2, grh_terms_over, grh_filling_2, grh_bessel_coord, grh_amplitude]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.linkEnergy"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "24-25"
  statement_hash: "c3bba98e57a7"
  proof_hash: "3382efa3afb1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak s`$, with level $`N`$.

Write $`M=\kappa\sqcup\{z\}`$ for the middle basis index set and $`J=\{0,\dots,\varrho-1\}\sqcup(M\sqcup\{0,\dots,\varrho-1\})`$ for the full basis index set. Let $`G_S`$ be the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$. Let $`\mathcal C_S`$ be the double coset set in the finite adelic unitary group of the standard Hermitian form on $`E^\kappa`$, with the rational unitary group on the left and the column level of $`S`$ on the right. Let $`\mathsf G_S`$ be the product of $`\mathrm{GL}_J(k_w)`$ over $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$, the chosen places over the level prime $`g_i`$, where $`k_w`$ is the residue field at $`w`$.

Take arbitrary subsets $`T\subseteq G_S`$ and $`\Omega'\subseteq \mathsf G_S`$. Choose a [side](grh_side_2.md) $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$ for the Bessel amplitudes, and then take an arbitrary set $`R`$ of $`E`$-linear subspaces of $`E^{M\sqcup M}`$. For $`\gamma\in G_S`$, let $`\mathrm{link}(\gamma)`$ be the [link](grh_link_2.md) of $`\gamma`$, the subspace of pairs $`(p(y),p(\gamma^{-1}y))`$ as $`y`$ ranges over vectors orthogonal to both $`X`$ and $`\gamma X`$. Here $`X`$ is spanned by the first $`\varrho`$ hyperbolic basis vectors and $`p`$ is projection onto the middle coordinates.

For $`U\subseteq G_S`$, $`c,c'\in \mathcal C_S`$, and $`s\in \mathsf G_S`$, define the [amplitude block](grh_amplitude_sum.md) by

```math
A_{S,\sigma,U}(c,s,c')=\sum_{\gamma\in U\cap\mathcal T(c,s,c')}A_{S,\sigma}(c,c',\gamma).
```

The set $`\mathcal T(c,s,c')`$ of [terms](grh_terms_over.md) over $`(c,s,c')`$ consists of the $`\gamma\in G_S`$ whose term position belongs to the lattice stabilizer on which the reduction is defined and has reduction $`s`$, and $`A_{S,\sigma}(c,c',\gamma)`$ is the [archimedean Bessel amplitude](grh_amplitude.md). Write $`V_E^\infty`$ for the set of infinite places of $`E`$; for each $`v\in V_E^\infty`$, let $`I_v`$ be the finite nonempty coordinate index set of the local Bessel system $`S_v`$ in the [filling datum](grh_filling_2.md) $`S`$, and let $`I_S=\prod_{v\in V_E^\infty} I_v`$ be the set of [Bessel coordinate tuples](grh_bessel_coord.md). Each amplitude $`A_{S,\sigma}(c,c',\gamma)`$, and hence each amplitude block $`A_{S,\sigma,U}(c,s,c')`$, lies in the complex Euclidean space $`\ell^2(I_S\times I_S;\mathbb C)`$ equipped with its Euclidean norm $`\|x\|_2=\bigl(\sum_{(i,j)\in I_S\times I_S}|x_{(i,j)}|^2\bigr)^{1/2}`$. The vector sum is defined to be zero if the family is nonsummable.

We write $`\mathcal E^{\mathrm{link}}_{S,\sigma}(T,\Omega',R)`$ for the link energy, the extended nonnegative real number

```math
\mathcal E^{\mathrm{link}}_{S,\sigma}(T,\Omega',R)=\sum_{c\in \mathcal C_S}\sum_{c'\in \mathcal C_S}\sum_{s\in\Omega'}\sum_{\Lambda\in R}\left\|A_{S,\sigma,\{\gamma\in T:\,\mathrm{link}(\gamma)=\Lambda\}}(c,s,c')\right\|_e^2.
```

Here $`\|\cdot\|_e`$ is the Euclidean norm on $`\ell^2(I_S\times I_S;\mathbb C)`$ viewed in $`[0,\infty]`$. Each of the four sums is an extended nonnegative sum, defined as the supremum of its finite subsums. An empty sum is zero, and a sum may be infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L24-L25)

```lean
/-- The sum, over c, c', s ∈ Ω and links Λ ∈ R, of the squared norms of the blocks over (c,s,c')
of the elements of T with link Λ. -/
noncomputable def linkEnergy [Side] (R : Set _) := ∑' (c) (c') (s : Ω') (Λ :
  R), ‖S.amplitudeSum (T ∩ link ⁻¹' {Λ.1}) c s.1 c'‖ₑ ^ 2
```
