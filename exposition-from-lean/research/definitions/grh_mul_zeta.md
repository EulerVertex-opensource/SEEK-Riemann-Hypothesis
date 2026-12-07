---
type: definition
title: "Equivariant multiplication by the coefficient root of unity"
status: draft
depends_on: [grh_jump_lattice_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mulZeta"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "268-268"
  statement_hash: "df1afadd43c6"
  proof_hash: "a27e515b792d"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for this group. Let $`O`$ be a coefficient ring for $`k`$, with its distinguished element $`\zeta\in O`$ satisfying $`\zeta^{p^f-1}=1`$, where $`f`$ is the positive integer parameter of $`k`$. Let $`L`$ be a jump lattice over these coefficients, and write $`\rho_L`$ for its $`O`$-linear representation of $`\Gamma`$.

We write $`\zeta\colon L\to L`$ for multiplication by $`\zeta`$, the [equivariant linear map](grh_jump_lattice_hom.md) from $`L`$ to itself consisting of the $`O`$-linear map on the underlying module of $`L`$ given by

```math
x\longmapsto \zeta\cdot x,
```

together with the equivariance condition that for every $`\gamma\in\Gamma`$ and every $`x\in L`$,

```math
\rho_L(\gamma)(\zeta\cdot x)=\zeta\cdot\rho_L(\gamma)(x).
```

Scalar multiplication is additive by distributivity and commutes with every $`O`$-scalar by commutativity of $`O`$. The equivariance identity follows from the $`O`$-linearity of each $`\rho_L(\gamma)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L268-L268)

```lean
/-- Scalar multiplication on L by the root of unity ζ of the coefficient ring O, as an
equivariant map from L to itself. -/
def mulZeta : L.Hom L := ⟨.lsmul _ _ O.ζ, by aesop⟩
```
