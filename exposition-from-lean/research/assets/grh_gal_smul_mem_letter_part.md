---
type: lemma
title: "Galois action preserves and reflects membership in a letter part"
status: draft
source:
  kind: note
depends_on: [grh_gal_smul_letter_proj, grh_mem_letter_part_iff_letter_proj]
uses_definitions: [grh_letter_part, grh_gal_monoid, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.gal_smul_mem_letterPart"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "76-78"
  statement_hash: "896ad048b843"
  proof_hash: "489e69c84704"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`f`$ for the positive integer parameter of $`k`$ and let $`\Gamma'`$ be the subgroup supplied by $`k`$. Let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$, with distinguished element $`\zeta`$ satisfying $`\zeta^{p^f-1}=1`$, and let $`L`$ be a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$ with underlying module $`T`$. Write $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$ for the ambient module, using the underlying $`\mathbb Z_p`$-module of $`T`$. For a letter $`i`$ in the multiplicative group $`\mathbb F_{p^f}^\times`$ of the chart’s field of $`p^f`$ elements in $`\mathcal O^\flat`$, let $`M^{\zeta=[i]}`$ be the $`A_{\inf}`$-submodule of $`M`$ on which multiplication by $`\zeta`$ through the lattice factor equals scalar multiplication by the Teichmüller lift $`[i]`$ of $`i`$. For every such $`i`$, every $`x\in M`$, and every $`g`$ in the [submonoid](../definitions/grh_gal_monoid.md) $`\Gamma'=\{(\varphi^0,\gamma):\gamma\in\Gamma'\}\subseteq\varphi^{\mathbb Z}\times\Gamma`$, one has

```math
g\cdot x\in M^{\zeta=[i]}\quad\Longleftrightarrow\quad x\in M^{\zeta=[i]},
```

where $`g`$ acts through the restriction of the diagonal action of $`\varphi^{\mathbb Z}\times\Gamma`$ on $`M`$.

## Proof

An element $`y\in M`$ lies in $`M^{\zeta=[i]}`$ exactly when $`\mathrm{pr}_i(y)=y`$, where $`\mathrm{pr}_i`$ is the [letter projection](../definitions/grh_letter_proj.md), and $`g`$ commutes with $`\mathrm{pr}_i`$ because it fixes $`[i^{-1}]`$ and commutes with multiplication by $`\zeta`$. As $`g`$ acts bijectively, $`\mathrm{pr}_i(g\cdot x)=g\cdot x`$ is equivalent to $`g\cdot\mathrm{pr}_i(x)=g\cdot x`$, that is, to $`\mathrm{pr}_i(x)=x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L76-L78)

```lean
lemma gal_smul_mem_letterPart : g • x ∈ letterPart i ↔ x ∈ letterPart i := by
  simp [mem_letterPart_iff_letterProj, k.galMonoid.smul_def, ← gal_smul_letterProj,
    smul_left_cancel_iff]
```
