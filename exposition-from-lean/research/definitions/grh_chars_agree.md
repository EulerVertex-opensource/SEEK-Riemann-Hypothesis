---
type: definition
title: "Agreement of the finite Bessel character under rational conjugation"
status: draft
depends_on: [grh_unipotent_char, grh_rat_to_fin, grh_filling_g_2, grh_fi_level, grh_self_dual_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.CharsAgree"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "115-116"
  statement_hash: "7f27ad1cbb79"
  proof_hash: "c8cb7202062e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Fix a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix filling data $`S`$ over $`E`$ of shape $`\mathfrak{s}`$. Let $`G_S(E)`$ be the [unitary group](grh_filling_g_2.md) over $`E`$, with its CM involution, of the form consisting of $`\varrho`$ hyperbolic pairs and the middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`U_S`$ be the subgroup of $`G_S(E)`$ consisting of block upper triangular matrices with identity diagonal blocks for the [levels of the basis indices](grh_fi_level.md). With the first and last blocks indexed by $`i=0,\ldots,\varrho-1`$, these levels are $`i`$ on the first block, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on the last block.

Write $`\gamma\mapsto\gamma_f`$, from $`G_S(E)`$ to $`G^{\mathrm{lat}}_f`$, for the [rational-to-finite homomorphism](grh_rat_to_fin.md) of $`S`$. It takes the diagonal adelic image, projects to its finite part, and expresses the result in the lattice basis of the finite adelic unitary group $`G^{\mathrm{lat}}_f`$. Write $`\chi_S\colon G^{\mathrm{lat}}_f\to\mathbb C`$ for the [Bessel character of the unipotent group](grh_unipotent_char.md). For $`v\in G^{\mathrm{lat}}_f`$, its value is $`\chi_S(v)=\psi_S(g^{-1}\sigma(v))`$, where $`\psi_S`$ is the [self-dual additive character](grh_self_dual_char.md) $`x\mapsto\psi_f(-\varpi^{-1}x)`$, with $`\psi_f`$ the standard finite adelic additive character and $`\varpi`$ the element $`\varpi`$ of $`S`$. Here $`g`$ is the finite adelic unit given by the product of the two level primes of $`S`$, and $`\sigma(v)`$ sums the entries immediately above the diagonal in the block of $`v`$ on the ordered frame $`(e_1,\ldots,e_\varrho,z)`$ in lattice coordinates.

For $`\gamma\in G_S(E)`$, we say that $`\chi_S`$ is $`\gamma`$-invariant if

```math
\forall u\in U_S,\quad \forall u'\in U_S,\quad
u\gamma=\gamma u'\ \Longrightarrow\ \chi_S(u_f)=\chi_S(u'_f).
```

Equivalently, for every $`u\in U_S\cap\gamma U_S\gamma^{-1}`$, the character takes the same value on $`u_f`$ and $`(\gamma^{-1}u\gamma)_f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L115-L116)

```lean
/-- The finite character `Filling.unipotentChar` takes the same value at u and at γ⁻¹uγ for every
rational u in 𝖴 ∩ γ𝖴γ⁻¹. -/
def Filling.CharsAgree := ∀ u ∈ besselU, ∀ u' ∈ besselU, u * γ = γ * u' →
  S.unipotentChar (S.ratToFin u) = S.unipotentChar (S.ratToFin u')
```
