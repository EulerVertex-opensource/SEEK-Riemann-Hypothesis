---
type: definition
title: "Canonical pure tensor map for the diagonal tensor module"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.DiagTensor.mk"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "52-52"
  statement_hash: "91ba51540e8b"
  proof_hash: "d8e474de68b0"
---

## Statement

Let $`p`$ be a prime natural number. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and let $`\rho`$ be a $`\mathbb Z_p`$-linear representation of $`\Gamma`$ on a module $`T`$. Write $`A=W(C^\flat)`$ for the ring of $`p`$-typical Witt vectors of $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$, where $`\mathcal O^\flat`$ is the tilt of the ring of integers of $`C_p`$. Use the given $`\mathbb Z_p`$-algebra structure on $`A`$, and let $`D=A\otimes_{\mathbb Z_p}T`$ be the Witt vector tensor product of $`\rho`$. The $`A`$-module structure on $`D`$ acts through the left tensor factor, so $`c\cdot(a\otimes t)=(ca)\otimes t`$.

The canonical pure tensor map is the $`A`$-linear map
```math
A\longrightarrow\mathrm{Hom}_{\mathbb Z_p}(T,D),\qquad a\longmapsto a\otimes(-)=(t\longmapsto a\otimes t),
```
and we write $`a\otimes(-)`$ for its value at $`a`$.
Here $`\mathrm{Hom}_{\mathbb Z_p}(T,D)`$ carries the pointwise $`A`$-action induced by the action on $`D`$. Thus for each $`a\in A`$ the inner map is $`\mathbb Z_p`$-linear in $`t`$, and the outer map is $`A`$-linear in $`a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L52-L52)

```lean
/-- The canonical map (a, t) ↦ a ⊗ t into W(C^♭) ⊗ T, linear over W(C^♭) in a and over Z_p in t. -/
def mk : WittCFlat →ₗ[WittCFlat] ρ →ₗ[ℤ_[p]] DiagTensor ρ := AlgebraTensorModule.mk ..
```
