---
type: definition
title: "Pushforward measure on the Bessel unipotent subgroup"
status: draft
depends_on: [grh_bessel_haar0, grh_unipotent_params, grh_unipotent_of, grh_skew_of_real, grh_lift_unitri]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.besselHaar"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "239-240"
  statement_hash: "50dede7b37d2"
  proof_hash: "55e62c0f7b73"
uses_definitions: []
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic pairs $`(e_i,e_i^*)`$, Gram matrix $`I`$ on $`X_0=\mathbb C^\kappa`$, and Gram entry $`-1`$ on the line spanned by $`z`$. Let $`\mathsf U\subseteq G_1`$ consist of the block upper triangular elements with identity diagonal blocks for the levels $`i`$ on $`e_i`$, $`\varrho`$ on $`X_0`$ and $`z`$, and $`2\varrho-i`$ on $`e_i^*`$, where $`0\le i<\varrho`$. Let $`\mathsf U^0\subseteq\mathsf U`$ be the subgroup fixing each vector of the ordered frame $`(e_0,\ldots,e_{\varrho-1},z)`$.

Set $`n=\varrho+1`$, let $`E=\mathfrak n_n=\mathbb C^{\{(i,j):0\le i< j< n\}}`$ be the space of strictly upper triangular entries, and let $`P=\mathbb C^{\varrho\times\kappa}\times\mathbb R^{\varrho\times\varrho}`$ be the [parameter space](grh_unipotent_params.md). Equip $`E`$ and $`P`$ with their coordinate Lebesgue measures $`\lambda_E`$ and $`\lambda_P`$, using real and imaginary coordinates for each complex entry. Write $`X,W,D`$ for the matrices of basis columns of the first isotropic block, $`X_0`$, and the dual isotropic block, respectively, and write $`Z`$ for the column of $`z`$. Superscript $`*`$ denotes conjugate transpose. The map $`P\to\mathsf U^0`$, $`(a,b)\mapsto u(a,b)`$, is the [unipotent isometry from matrix coordinates](grh_unipotent_of.md), given for $`(a,b)\in P`$ by

```math
u(a,b)=I+XaW^*-Wa^*D^*+X\bigl(\mathrm{sk}(b)-\tfrac12aa^*\bigr)D^*,
```

where $`\mathrm{sk}`$ is the [skew-Hermitian matrix of a real matrix](grh_skew_of_real.md). For $`x\in E`$, form the $`n\times n`$ matrix with entries $`x_{ij}`$ for $`i< j`$, ones on the diagonal, and zeros below it. Let $`A`$ be its leading $`\varrho\times\varrho`$ block and let $`v`$ be the first $`\varrho`$ entries of its last column. Its [lift](grh_lift_unitri.md) $`\mathrm{lift}(x)\in\mathsf U`$ has matrix

```math
\mathrm{lift}(x)=WW^*+ZZ^*+X(AX^*+vZ^*)+\bigl(D+Zv^*+\tfrac12Xvv^*\bigr)\mathrm{adj}(A)^*D^*.
```

Let $`du^0_{\mathfrak s}=u_*\lambda_P`$ be the [pushforward of coordinate volume](grh_bessel_haar0.md) on $`\mathsf U^0`$. We write $`du_{\mathfrak s}`$ for the measure $`F_*(\lambda_E\otimes du^0_{\mathfrak s})`$ on $`\mathsf U`$, where $`F\colon E\times\mathsf U^0\to\mathsf U`$ is $`F(x,y)=y\mathrm{lift}(x)`$, with the product taken in $`G_1`$ in the indicated order. Here $`f_*\mu`$ denotes the pushforward of a measure $`\mu`$ along $`f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L239-L240)

```lean
/-- The measure on 𝖴 that is the image of dx du under (x, u) ↦ u·x̃, with x unitriangular, x̃
its lift, dx Lebesgue measure and du = `Shape.besselHaar₀`. -/
def Shape.besselHaar := (volume.prod 𝔰.besselHaar₀).map (β := besselU) fun q ↦
  ⟨_, mul_mem q.2.2.1 (liftUnitri_mem_besselU q.1)⟩
```
