---
type: definition
title: "Unipotent isometry from matrix coordinates"
status: draft
depends_on: [grh_u_of, grh_isotropic_cols, grh_definite_cols, grh_skew_of_real]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unipotentOf"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "176-178"
  statement_hash: "bca7cfcc0a35"
  proof_hash: "f4498db6bde1"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb{N}`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is a distinguished index. Write $`F=\{0,\ldots,\varrho-1\}`$. The ambient complex space has basis indexed by $`F\sqcup(\kappa\sqcup\{z\})\sqcup F`$. Write $`e_i`$ and $`e_i^*`$ for the basis vectors of the first and last blocks and $`x_j`$ for the vector indexed by $`j\in\kappa`$ in the middle block. Let $`X=[e_1,\ldots,e_\varrho]`$, $`W=[x_k]_{k\in\kappa}`$, and $`D=[e_1^*,\ldots,e_\varrho^*]`$ be the matrices with columns $`e_i`$, $`x_j`$, and $`e_i^*`$, respectively (see [first block](grh_isotropic_cols.md), [definite summand](grh_definite_cols.md)). With respect to the first, middle, and last blocks, the Hermitian Gram matrix is

```math
J_{T_1}=\begin{pmatrix}0&0&I_F\\0&\mathrm{diag}(I_\kappa,-1)&0\\I_F&0&0\end{pmatrix}.
```

The group $`G_1`$ consists of the invertible complex matrices $`g`$ on this basis satisfying $`g^{\mathrm H}J_{T_1}g=J_{T_1}`$, where $`\mathrm H`$ denotes conjugate transpose.

For each pair $`(a,b)`$ with $`a\in\mathbb{C}^{F\times\kappa}`$ and $`b\in\mathbb{R}^{F\times F}`$, let $`\mathrm{sk}(b)`$ be the [skew-Hermitian matrix](grh_skew_of_real.md) of $`b`$:

```math
\mathrm{sk}(b)_{ij}=\begin{cases}
\mathrm{i}\,b_{ii},&i=j,\\
\dfrac{(1+\mathrm{i})b_{ij}-(1-\mathrm{i})b_{ji}}{\sqrt{2}},&i\ne j.
\end{cases}
```

We write $`u(a,b)`$ for the element of $`G_1`$ with underlying matrix

```math
M=I+XaW^{\mathrm H}-Wa^{\mathrm H}D^{\mathrm H}+X\left(\mathrm{sk}(b)-\tfrac12 aa^{\mathrm H}\right)D^{\mathrm H}.
```

The matrix $`M`$ is an [element of the unitary group](grh_u_of.md) of $`J_{T_1}`$: it is invertible because $`J_{T_1}`$ is invertible and $`M^{\mathrm H}J_{T_1}M=J_{T_1}`$. That same identity is the membership condition for $`G_1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L176-L178)

```lean
/-- For q = (a, b), a complex ϱ×κ, b real ϱ×ϱ: the isometry 1 + XaWᴴ − WaᴴDᴴ + X(sk b − ½aaᴴ)Dᴴ,
where X, W, D have columns e_i, x_i, e*_i and sk = `skewOfReal`. -/
def unipotentOf : 𝔰.G₁ := U.of IsHermUnit.isUnit (1 + 𝔰.isotropicCols * q.1 * 𝔰.definiteColsᴴ -
  𝔰.definiteCols * q.1ᴴ * 𝔰.dualColsᴴ + 𝔰.isotropicCols *
  (skewOfReal q.2 - (2⁻¹ : ℂ) • (q.1 * q.1ᴴ)) * 𝔰.dualColsᴴ) (by simp [-inclMatrix]; module)
```
