---
type: lemma
title: "The self-pairing of a cut Bessel function is a pairing kernel at every floor"
status: draft
source:
  kind: note
depends_on: [grh_is_pairing_kernel_translate_pairing]
uses_definitions: [grh_is_pairing_kernel, grh_translate_pairing, grh_weyl_ratio, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_is_bessel, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.isPairingKernel_self"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "255-256"
  statement_hash: "03f92e350225"
  proof_hash: "1ec187453ebc"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ and $`I`$ be finite index types and let $`m\in\mathbb N`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\kappa`$ finite and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$ and suppose its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for the corresponding unitary group.

Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with unit $`g_F`$ and box $`B_{\mathrm{box}}`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) of $`F`$. Suppose $`W:G\to\mathbb C^I`$, with the standard inner product, is cut for $`F`$. This means that $`W`$ is a [Bessel function](../definitions/grh_is_bessel.md) of frequency $`g_F^{-1}`$ and that whenever $`W(x)\ne 0`$, there is some $`u`$ in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$. Then for every $`j\in\mathbb N`$, the kernel $`k:G\times G\to\mathbb C`$ given by $`k(x,y)=\langle W(x),W(y)\rangle`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,1_G)`$, where the complex inner product is conjugate-linear in its first argument.

## Proof

Fix $`j\in\mathbb N`$. By the definition of being cut, $`W`$ is Bessel of frequency $`g_F^{-1}`$ for $`P`$. Thus $`W`$ meets both input hypotheses of the result that [a Weyl-translated Bessel pairing is a pairing kernel](grh_is_pairing_kernel_translate_pairing.md): its first function must be cut for $`F`$, and its second function must be Bessel of frequency $`g_F^{-1}`$.

Apply that theorem with both functions equal to $`W`$ and with $`p,q:\mathbb N\to A^\times`$ both equal to the constant function with value $`1`$. It shows that the [translate pairing](../definitions/grh_translate_pairing.md) $`\langle W,W\rangle_d`$ is a pairing kernel for $`(j,d)`$, where $`d=w_q^{-1}w_p`$ is the [ratio of the two Weyl elements](../definitions/grh_weyl_ratio.md). Since $`p=q`$, the two Weyl elements coincide. By definition of the ratio,

```math
d=w_{T,j}(q)^{-1}w_{T,j}(p)=1_G.
```

Substituting this identity into both the kernel and the twist gives the required statement. Indeed, by the definition of the translate pairing, its kernel has value $`\langle W(x),W(1_Gy)\rangle=\langle W(x),W(y)\rangle`$ at every $`(x,y)\in G\times G`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L255-L256)

```lean
/-- For a level F with a gauge and a cut Bessel function W, the function (x, y) ↦ ⟨W(x), W(y)⟩
is a kernel in the sense of `Level.IsPairingKernel` at floor j, with twisting element w = 1. -/
lemma Gauge.isPairingKernel_self j : F.IsPairingKernel j (translatePairing W
  W 1) 1 := by simpa [weylRatio] using Γ.isPairingKernel_translatePairing hk hk.1 j 1 1
```
