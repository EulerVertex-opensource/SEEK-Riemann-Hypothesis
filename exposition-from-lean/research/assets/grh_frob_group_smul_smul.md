---
type: lemma
title: "Semilinearity of the Frobenius–Galois action on the ambient tensor product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frob_group, lib_ainf, grh_ambient]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frobGroup_smul_smul"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "220-221"
  statement_hash: "288974c46622"
  proof_hash: "774a612c49ac"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`O`$. Write $`T`$ for its underlying lattice and $`\rho`$ for its representation regarded as $`\mathbb Z_p`$-linear. Set $`A_{\inf}=W(\mathcal O^\flat)`$ and let $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$ be the [ambient tensor module](../definitions/grh_ambient.md), where $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ and $`W`$ denotes the $`p`$-typical Witt vectors. The $`A_{\inf}`$-action on $`M`$ is through the left tensor factor. For every $`m=(\varphi^n,g)`$ in the [Frobenius group](../definitions/grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$, every $`r\in A_{\inf}`$, and every $`x\in M`$, one has

```math
m\cdot(r\cdot x)=(m\cdot r)\cdot(m\cdot x).
```

Here $`m`$ acts on the Witt rings by $`\varphi^n j(g)`$, with negative powers using the inverse Frobenius, and its diagonal action on $`M`$ sends $`w\otimes t`$ to $`(m\cdot w)\otimes\rho(g)t`$.

## Proof

Both sides are additive in $`x`$, so it suffices to check pure tensors $`x=w\otimes t`$. Let $`\iota\colon A_{\inf}\to W(C^\flat)`$ be the map on Witt vectors induced by the inclusion $`\mathcal O^\flat\hookrightarrow C^\flat`$. On pure tensors the identity reduces to $`m\cdot(\iota(r)w)=\iota(m\cdot r)(m\cdot w)`$ in $`W(C^\flat)`$. The two ring endomorphisms come from the same action on $`\mathcal O^\flat\subseteq C^\flat`$, so they are compatible with $`\iota`$ by functoriality of Witt vectors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L220-L221)

```lean
lemma frobGroup_smul_smul (m : FrobGroup Γ) (r : Ainf) (x : L.Ambient) : m • r • x =
  (m • r) • m • x := smul_distrib_smul ..
```
