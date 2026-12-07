---
type: definition
title: "Saturation of the $A_{\\inf}$-span of a jump lattice"
status: draft
depends_on: [grh_ainf_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.fracSpan"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "292-292"
  statement_hash: "15e165c7164e"
  proof_hash: "8dfd01d2e6b3"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be a coefficient object for $`k`$ and let $`L`$ be a jump lattice over $`O`$. Write $`T`$ for the underlying lattice of $`L`$, regarded as a $`\mathbb Z_p`$-module by restriction of scalars. Let $`\mathcal O^\flat`$ be the tilt of the ring of integers of $`\mathbb C_p`$, set $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$, and write $`W`$ for the $`p`$-typical Witt vectors. Put $`A_{\inf}=W(\mathcal O^\flat)`$ and $`X=W(C^\flat)\otimes_{\mathbb Z_p}T`$. The $`A_{\inf}`$-action on $`X`$ is through the left tensor factor, using the given algebra map $`\iota\colon A_{\inf}\to W(C^\flat)`$, so $`a\cdot(w\otimes t)=(\iota(a)w)\otimes t`$. Write $`A_{\inf}\otimes_{\mathbb Z_p}T=\mathrm{span}_{A_{\inf}}\{1\otimes t:t\in T\}`$ for the $`A_{\inf}`$-span [of the lattice](grh_ainf_lattice.md).

We write $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ for the $`A_{\inf}`$-submodule of $`X`$ defined by

```math
(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}=\left\{x\in X:\ \exists a\in A_{\inf},\ \bigl(\forall b\in A_{\inf},\ ab=0\Rightarrow b=0\bigr)\ \land\ a\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T\right\}.
```

The scalar $`a`$ is thus required to be a non-zero-divisor in $`A_{\inf}`$, so this is the saturation of $`A_{\inf}\otimes_{\mathbb Z_p}T`$ by the non-zero-divisors.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L292-L292)

```lean
/-- The x in W(C^♭) ⊗ L that some non-zero element of A_inf multiplies into the A_inf-span of 1
⊗ L. -/
abbrev fracSpan := saturateBy (nonZeroDivisors _) L.ainfLattice
```
