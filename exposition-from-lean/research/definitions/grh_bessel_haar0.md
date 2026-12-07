---
type: definition
title: "Pushforward of coordinate volume to the Bessel unipotent subgroup"
status: draft
depends_on: [grh_fi_level, grh_unipotent_params, grh_skew_of_real, grh_unipotent_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.besselHaar₀"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "235-235"
  statement_hash: "6559952c4c59"
  proof_hash: "6ec3340f527c"
uses_definitions: []
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is distinguished. Put $`I=\{i\in\mathbb N:i<\varrho\}`$. The ambient complex Hermitian space has hyperbolic pairs $`(e_i,e_i^*)`$ indexed by $`I`$, a summand $`X_0`$ with orthonormal basis indexed by $`\kappa`$, and a line spanned by $`z`$ with Gram entry $`-1`$. Let $`\mathsf U^0`$ be the subgroup of its unitary group whose matrices are block upper triangular with identity diagonal blocks for the [levels of the indices](grh_fi_level.md) and fix $`z`$ and every $`e_i`$.

The [parameter space](grh_unipotent_params.md) is
```math
P=\mathbb C^{\varrho\times\kappa}\times\mathbb R^{\varrho\times\varrho},
```
the complex matrices with rows indexed by $`I`$ and columns indexed by $`\kappa`$, times the real matrices with rows and columns indexed by $`I`$. Let $`\lambda`$ be the product Lebesgue measure on $`P`$. Let $`X`$, $`W`$, and $`D`$ have columns $`e_i`$, the standard basis vectors of $`X_0`$, and $`e_i^*`$, respectively. For a real matrix $`b`$ in the second factor of $`P`$, define the [skew-Hermitian matrix](grh_skew_of_real.md) $`\mathrm{sk}(b)`$ by
```math
\mathrm{sk}(b)_{ij}=\begin{cases}
\mathrm i\,b_{ii},&i=j,\\
\displaystyle\frac{(1+\mathrm i)b_{ij}-(1-\mathrm i)b_{ji}}{\sqrt{2}},&i\ne j.
\end{cases}
```
Writing $`H`$ for conjugate transpose and $`\mathbf 1`$ for the ambient identity matrix, define $`u:P\to\mathsf U^0`$ by the matrix formula
```math
u(a,b)=\mathbf 1+XaW^H-Wa^HD^H+X\bigl(\mathrm{sk}(b)-\tfrac12 aa^H\bigr)D^H.
```
This is the [unipotent isometry](grh_unipotent_of.md) $`u(a,b)`$, which lies in $`\mathsf U^0`$ by [membership of the parameterized unipotent isometry in the frame stabilizer](../assets/grh_unipotent_of_mem_bessel_u0.md). We write $`du^0_{\mathfrak s}`$ for the measure on $`\mathsf U^0`$ defined by
```math
du^0_{\mathfrak s}=u_*\lambda,
```
the pushforward of $`\lambda`$ along $`u`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L235-L235)

```lean
/-- The measure on 𝖴⁰ that is the image of Lebesgue measure on the parameter space
`Shape.UnipotentParams` under the parametrisation `unipotentOf`. -/
def Shape.besselHaar₀ := volume.map (β := besselU0) (⟨_, @unipotentOf_mem_besselU0 𝔰 ·⟩)
```
