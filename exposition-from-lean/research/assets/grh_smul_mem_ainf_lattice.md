---
type: lemma
title: "Stability of the $A_{\\inf}$-lattice under Frobenius and Galois action"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ainf_lattice, grh_semilinear_act]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.smul_mem_ainfLattice"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "122-123"
  statement_hash: "92d4a0eb01cf"
  proof_hash: "a7ddcb9cb5e3"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, a coefficient datum $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying module of $`L`$ and $`\rho`$ for its $`\Gamma`$-representation. Let $`\mathcal O^\flat=\varprojlim_{u\mapsto u^p}(\mathcal O_{\mathbb C_p}/p)`$, $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$, and $`A_{\inf}=W(\mathcal O^\flat)`$, where $`W`$ denotes the $`p`$-typical Witt vectors. In the ambient module $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, with $`A_{\inf}`$ acting on the first factor through its algebra map to $`W(C^\flat)`$, let

```math
A_{\inf}\otimes_{\mathbb Z_p}T=\mathrm{span}_{A_{\inf}}\{1\otimes y\mid y\in T\}
```

be the $`A_{\inf}`$-lattice [↗](../definitions/grh_ainf_lattice.md) of $`L`$. The group $`\varphi^{\mathbb Z}\times\Gamma`$ acts diagonally on $`M`$, with $`(\varphi^n,g)`$ sending $`w\otimes y`$ to $`\varphi^n(j(g)\cdot w)\otimes\rho(g)y`$, where $`\varphi`$ is the bijective Witt-vector Frobenius and negative powers use its inverse. For every $`x\in M`$ and every $`m\in\varphi^{\mathbb Z}\times\Gamma`$, if $`x\in A_{\inf}\otimes_{\mathbb Z_p}T`$, then $`m\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T`$.

## Proof

The element $`m=(\varphi^n,g)`$ fixes $`1`$ in the Witt ring, so it sends each generator $`1\otimes y`$ to the generator $`1\otimes\rho(g)y`$. Since its action is additive and semilinear along a ring automorphism of $`A_{\inf}`$, it maps the $`A_{\inf}`$-span of the generators into itself.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L122-L123)

```lean
lemma smul_mem_ainfLattice : x ∈ ainfLattice → m • x ∈ ainfLattice :=
  (mapsTo_span (f := semilinearAct m) (by simp) ·)
```
