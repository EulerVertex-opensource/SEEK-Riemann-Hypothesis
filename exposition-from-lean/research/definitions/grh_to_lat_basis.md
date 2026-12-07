---
type: definition
title: "Change from the standard basis to the lattice basis in the finite adelic unitary group"
status: draft
depends_on: [grh_filling_g_2, grh_filling_g_fin, grh_filling_2, grh_bessel_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.toLatBasis"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "196-197"
  statement_hash: "1e83e8dbf27a"
  proof_hash: "c3f7800a071d"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring with the involution induced by CM conjugation, denoted $`a\mapsto a^\star`$. Let $`\bar\pi\in A^\times`$ be the conjugate generator of $`S`$ and $`N\in\mathbb N`$ its natural number, also writing $`N`$ for its image in $`A`$. The filling datum requires $`\bar\pi\,\bar\pi^\star=N`$, so $`N`$ is a unit in $`A`$.

Index matrices by $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Label the standard basis vectors by $`e_a`$, $`x_i`$ and $`z`$, and $`e_a^*`$, respectively. For a middle block $`T`$ indexed by $`\kappa\sqcup\{z\}`$, set

```math
J(T)=\begin{pmatrix}0&0&I_{\varrho}\\0&T&0\\I_{\varrho}&0&0\end{pmatrix},\qquad
U(J)=\{g\in\mathrm{GL}_I(A):g^{\mathrm H}Jg=J\},
```

where $`g^{\mathrm H}`$ is the conjugate transpose. Set $`J_{\mathrm{std}}=J(\mathrm{diag}(I_\kappa,-N))`$ and $`J_{\mathrm{lat}}=J\!\left(\begin{smallmatrix}D&c\\c^{\mathsf T}&-N\end{smallmatrix}\right)`$, where $`D`$ is diagonal with entry $`0`$ at $`k_0`$ and $`1`$ elsewhere, and $`c_i=-\delta_{i,k_0}`$. Thus the [unitary group of the filling form](grh_filling_g_2.md) is $`G_S(A)=U(J_{\mathrm{std}})`$, and the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md) is $`G^{\mathrm{lat}}_f=U(J_{\mathrm{lat}})`$.

Let $`B^{\mathrm{lat}}=B^{\mathrm{lat}}(\bar\pi)\in\mathrm{GL}_I(A)`$ be the [Bessel lattice basis matrix](grh_bessel_lattice_basis.md). Its columns are the standard basis vectors with the column at $`k_0`$ replaced by $`(\bar\pi^\star)^{-1}x_{k_0}+N^{-1}z`$. The inverses here are inverses of units in $`A`$. Applied to $`\bar\pi\,\bar\pi^\star=N`$, the [Gram matrix identity in the Bessel lattice basis](../assets/grh_gram_bessel_lattice_basis.md) gives $`(B^{\mathrm{lat}})^{\mathrm H}J_{\mathrm{std}}B^{\mathrm{lat}}=J_{\mathrm{lat}}`$.

The change to lattice coordinates is the multiplicative equivalence

```math
G_S(A)=U(J_{\mathrm{std}})\xrightarrow{\;\sim\;}U(J_{\mathrm{lat}})=G^{\mathrm{lat}}_f,\qquad g\longmapsto (B^{\mathrm{lat}})^{-1}gB^{\mathrm{lat}},
```

with inverse $`h\mapsto B^{\mathrm{lat}}h(B^{\mathrm{lat}})^{-1}`$. This inverse is the conjugation isomorphism between unitary groups for the displayed Gram identity, and the change to lattice coordinates is defined as its inverse equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L196-L197)

```lean
/-- The isomorphism from the finite adelic unitary group in the standard basis to that in the
lattice basis, given by conjugation with the change of basis matrix. -/
def toLatBasis : S.G (𝔸f E) ≃* S.GFin :=
  (U.conj _ (gram_besselLatticeBasis _ _ S.piBar_mul_star)).symm
```
