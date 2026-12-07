---
type: lemma
title: "Scalar action of powers of a Kummer chart’s Frobenius unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frob_e_unit, grh_ambient]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frobEUnit_pow_smul"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "86-87"
  statement_hash: "e9af1dba08dd"
  proof_hash: "20f364670f81"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$, with chart ring $`S`$, chart element $`E\in S`$, and Frobenius $`\varphi`$ on $`S`$. Let $`O`$ be coefficient data for $`k`$ and $`L`$ a jump lattice over $`O`$ with underlying module $`T`$. Write $`R=W(C^\flat)`$ and let $`\iota\colon A_{\inf}\to R`$ be the canonical algebra map. For $`a\in\mathbb N`$, let $`e_a\in A_{\inf}`$ be the image of $`\varphi^a(E)\in S`$ under the chart inclusion $`S\subseteq A_{\inf}`$, and let $`u_a\in R^\times`$ be $`\varphi^a(E)`$ [regarded as a unit](../definitions/grh_frob_e_unit.md) of $`R`$; we keep the letters $`e_a`$ and $`u_a`$ to distinguish the two. For every $`a\in\mathbb N`$, every $`x`$ in the [ambient module](../definitions/grh_ambient.md) $`R\otimes_{\mathbb Z_p}T`$, and every $`n\in\mathbb N`$,
```math
u_a^n\cdot x=e_a^n\cdot x.
```
On the left, $`R^\times`$ acts through its underlying scalars in $`R`$. On the right, $`A_{\inf}`$ acts on the left tensor factor through $`\iota`$.

## Proof

By definition the underlying element of $`u_a`$ in $`R`$ is $`\iota(e_a)`$, so that of $`u_a^n`$ is $`\iota(e_a)^n=\iota(e_a^n)`$, which acts on $`x`$ exactly as $`e_a^n`$ does through $`\iota`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L86-L87)

```lean
lemma frobEUnit_pow_smul n : k.frobEUnit a ^ n • x =
  (k.frobE a).1 ^ n • x := by simp [Units.smul_def, frobEUnit, ← map_pow]
```
