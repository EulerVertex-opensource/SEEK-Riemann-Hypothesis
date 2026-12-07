---
type: lemma
title: "Membership in the letter part and the Teichmüller eigenvalue equation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_letter_part, grh_mul_zeta, grh_letter_teich]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_letterPart_iff_mulZeta"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "50-51"
  statement_hash: "9f9f8f462341"
  proof_hash: "7c7b4defc7c7"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`O`$ be a coefficient ring for $`k`$ with its specified root of unity $`\zeta`$, and let $`L`$ be a jump lattice over $`O`$ with underlying module $`T`$. Write $`f`$ for the degree parameter of $`k`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$ for the ambient module, where $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ and $`W`$ denotes $`p`$-typical Witt vectors. For every letter $`i\in\mathbb F_{p^f}^{\times}`$ of $`k`$ and every $`x\in V`$, let $`[i]`$ denote the image of its Teichmüller lift in the chart ring $`S\subseteq A_{\inf}=W(\mathcal O^\flat)`$, acting on $`V`$ through $`W(C^\flat)`$. Then
```math
x\in V^{\zeta=[i]}\quad\Longleftrightarrow\quad (1\otimes\zeta)(x)=[i]\cdot x,
```
where $`V^{\zeta=[i]}`$ is the [letter part](../definitions/grh_letter_part.md), $`\zeta`$ also denotes multiplication by $`\zeta`$ on $`T`$, and $`1\otimes\zeta`$ is its extension to $`V`$.

## Proof

By definition, $`x\in V^{\zeta=[i]}`$ means $`[i^{-1}]\cdot(1\otimes\zeta)(x)=x`$. Since the Teichmüller lift is multiplicative, $`[i][i^{-1}]=1`$, so multiplying by $`[i]`$ or by $`[i^{-1}]`$ turns this into the equivalent condition $`(1\otimes\zeta)(x)=[i]\cdot x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L50-L51)

```lean
lemma mem_letterPart_iff_mulZeta : x ∈ letterPart i ↔ L.mulZeta.wittMap x = k.letterTeich i • x :=
  sub_eq_zero.trans (inv_smul_eq_iff (g := k.letterTeich.toHomUnits i))
```
