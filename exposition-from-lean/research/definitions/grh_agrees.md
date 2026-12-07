---
type: definition
title: "Agreement of unipotent character values under reduction"
status: draft
depends_on: [grh_unipotent_char, grh_filling_g_fin, grh_lat_middle, grh_self_dual_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.Agrees"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "395-396"
  statement_hash: "99a1cf5b32af"
  proof_hash: "09fd1df308d8"
uses_definitions: [grh_filling_reduction]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Fix a shape $`\mathfrak s=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$. Write $`\mathcal P_i`$ for the chosen places of $`S`$ over the level prime $`g_i`$, for $`i\in\{0,1\}`$, and let $`k_w`$ be the residue field at $`w`$. Put $`I=\{0,\ldots,\rho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\}`$. Fix an element

```math
s\in G_q:=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_I(k_w).
```

Let $`G^{\mathrm{lat}}_f`$ be the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md), the unitary group over the finite adeles $`\mathbb A_{E,f}`$ for the lattice-basis Gram matrix with $`\rho`$ hyperbolic pairs and middle block $`T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$ (the [middle Gram matrix in the lattice basis](grh_lat_middle.md)). Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer, the subgroup of $`G^{\mathrm{lat}}_f`$ whose matrices and inverse matrices have entries integral at every finite place. For $`u\in K^{\mathrm{lat}}`$, write $`\bar u=\mathrm{red}(u)\in G_q`$ for its reduction, the tuple obtained by reducing its matrix entries at each chosen place.

Let $`\mathcal U`$ be the subgroup of $`G^{\mathrm{lat}}_f`$ consisting of block upper triangular matrices with identity diagonal blocks, with blocks ordered by increasing level. The level of index $`j`$ in the first frame block is $`j`$, every middle index has level $`\rho`$, and index $`j`$ in the last frame block has level $`2\rho-j`$. For $`u\in G^{\mathrm{lat}}_f`$, write $`\sigma(u)`$ for the sum of the consecutive superdiagonal entries in the submatrix indexed by the ordered frame $`(e_1,\ldots,e_\rho,z)`$. Set $`g=g_0g_1`$, the product of the level primes, and view $`g`$ as a finite idele. The complex-valued [unipotent character](grh_unipotent_char.md) $`\chi_S`$ is

```math
\chi_S(u)=\psi_S\bigl(g^{-1}\sigma(u)\bigr)=\psi_f\!\left(-\frac{\sigma(u)}{g\varpi}\right),
```

where $`\psi_S`$ is the [self-dual additive character](grh_self_dual_char.md), $`\varpi`$ is the different generator of $`S`$, and $`\psi_f`$ is the project's finite-adelic additive character, with its values viewed in $`\mathbb C`$.

We say that $`s`$ agrees with $`\chi_S`$ if, for every $`u,u'\in K^{\mathrm{lat}}`$ whose underlying elements of $`G^{\mathrm{lat}}_f`$ both lie in $`\mathcal U`$, one has

```math
\bar u\,s=s\,\bar u' \quad\Longrightarrow\quad \chi_S(u)=\chi_S(u').
```

The equality in the antecedent is in $`G_q`$, with multiplication componentwise in the indicated order.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L395-L396)

```lean
/-- The element s of Gq agrees: integral u, u' ∈ 𝖴 with ū s = s ū' have the same value of
`Filling.unipotentChar`. -/
def Agrees := ∀ u u', u.1 ∈ besselU → u'.1 ∈ besselU → S.reduction u * s = s * S.reduction u' →
  S.unipotentChar u = S.unipotentChar u'
```
