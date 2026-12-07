---
type: definition
title: "Harmonic polynomial map of an auxiliary pair"
status: draft
depends_on: [grh_tensor_poly, grh_mixed_cartan, grh_aux_pair_2, grh_space_2, grh_aut_char, grh_has_weight, grh_weyl_index, grh_to_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.harmonicPoly"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "131-131"
  statement_hash: "bb6a4c16ccc7"
  proof_hash: "88fd2a112ce0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. The auxiliary pair supplies level-place data, signs $`s=\varepsilon_O:r\to\{1,-1\}`$, a [space](grh_space_2.md) $`W`$ for $`(E,r,s)`$, an injection $`r\hookrightarrow n`$, an order-label function $`o=\mathrm{ord}_O:r\to\mathbb N`$, and column multiplicities $`k^+,k^-:V_E^\infty\times\mathbb N\to\mathbb N`$. It also supplies an [automorphic character](grh_aut_char.md) $`\mu\in\widehat{[U(1)]}`$, an integer weight on $`V_E^\infty`$, and a family $`\psi`$ of complex-valued multiplicative residue-field characters at the finite places. It is required that $`\mu`$ have [this weight and tame residue characters](grh_has_weight.md) $`\psi`$, with $`\psi_w=1`$ outside the designated level places, and that $`|r|<|n|`$.

Set $`\ell(\tau,h)=k^+(\tau,h)+k^-(\tau,\max(|n|-h,0))`$, where the maximum expresses truncated natural-number subtraction. For column multiplicities $`\kappa`$, let $`I_{n,\kappa}`$ be the [set of families of chosen standard fillings](grh_weyl_index.md). An element of $`I_{n,\kappa}`$ chooses, at each $`\tau\in V_E^\infty`$, a filling from the fixed standard tableau set with row labels in $`n`$, heights $`h<|n|`$, and $`\kappa(\tau,h)`$ columns of height $`h`$. Let $`M=M_{k^+,k^-}`$ be the integral matrix of the [chosen integral mixed Cartan embedding](grh_mixed_cartan.md) for $`n,k^+,k^-`$, with rows indexed by $`I_{n,k^+}\times I_{n,k^-}`$ and columns indexed by $`I_{n,\ell}`$.

For $`p\in I_{n,\kappa}`$, let $`\delta_p:I_{n,\kappa}\to\mathbb C`$ be $`1`$ at $`p`$ and $`0`$ elsewhere. For $`c\in\{1,-1\}`$, let $`L_{c,\kappa,p}`$ be the polynomial obtained from $`\mathrm{poly}_\kappa(\delta_p)`$, the [polynomial attached to the Weyl coordinates](grh_to_poly.md) $`\delta_p`$, by replacing each variable indexed by $`(\tau,i,h)`$ with

```math
\sum_{\substack{a\in r\\s(a)=c,\ o(a)=h}} X_{(\tau,(i,a))}.
```

An empty substitution sum is zero. We write $`P_O^{\mathrm{harm}}`$ for the harmonic polynomial map of $`O`$, the complex-linear map from the space of functions $`I_{n,\ell}\to\mathbb C`$ to the polynomial ring $`\mathbb C[X_{(\tau,(i,a))}\mid (\tau,(i,a))\in V_E^\infty\times(n\times r)]`$ defined for each such function $`\xi`$ by

```math
P_O^{\mathrm{harm}}(\xi)=
\sum_{(p,q)\in I_{n,k^+}\times I_{n,k^-}}
\left(\sum_{t\in I_{n,\ell}} M_{(p,q),t}\,\xi(t)\right)
L_{1,k^+,p}\,L_{-1,k^-,q},
```

where each integer entry of $`M`$ is viewed in $`\mathbb C`$. Equivalently, $`P_O^{\mathrm{harm}}`$ is the [tensor polynomial map](grh_tensor_poly.md) $`P^{\otimes}_O`$ composed with multiplication by $`M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L131-L131)

```lean
/-- The linear map ξ ↦ P_ξ: apply the matrix `mixedCartan`, read the result as a polynomial
(`toPoly`), and substitute the Fock variables by `fockLetters`. -/
def harmonicPoly := O.tensorPoly ∘ₗ ((mixedCartan ..).1.map (↑)).mulVecLin
```
