---
type: lemma
title: "The letter part is the fixed submodule of the letter projector"
status: draft
source:
  kind: note
depends_on: [grh_letter_proj_mem_letter_part]
uses_definitions: [grh_letter_part, grh_letter_proj, grh_letter_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_letterPart_iff_letterProj"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "73-74"
  statement_hash: "f681f556ba43"
  proof_hash: "a4c863ddff9e"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`O`$ be a coefficient ring for $`k`$, with distinguished root of unity $`\zeta`$, and let $`L`$ be a jump lattice over $`O`$ for $`k`$. Write $`T`$ for the underlying module of $`L`$ and $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat`$ is the fraction field of $`\mathcal O^\flat`$ and $`W`$ denotes $`p`$-typical Witt vectors.

For any letter $`i\in\mathbb F_{p^f}^{\times}`$, where $`f`$ is the degree parameter of $`k`$ and the field is the chart's subfield of $`\mathcal O^\flat`$, let $`[i]`$ be its Teichmüller lift, acting on $`M`$ through $`A_{\inf}=W(\mathcal O^\flat)\to W(C^\flat)`$. Let $`[i]^{-1}\zeta`$ [↗](../definitions/grh_letter_op.md) denote $`[i]^{-1}(1\otimes\zeta)`$, where $`\zeta`$ also denotes multiplication by $`\zeta`$ on $`T`$. Put $`q=p^f-1`$ and define the [letter projection](../definitions/grh_letter_proj.md)

```math
\mathrm{pr}_i=q^{-1}\sum_{n=0}^{q-1}([i]^{-1}\zeta)^n,
```

where the powers are composition powers with $`([i]^{-1}\zeta)^0=\mathrm{id}_M`$, and $`q^{-1}`$ is taken in $`\mathbb Z_p`$. Let the [letter part](../definitions/grh_letter_part.md) $`M^{\zeta=[i]}`$ be $`\ker([i]^{-1}\zeta-\mathrm{id}_M)`$ regarded as an $`A_{\inf}`$-submodule by restriction of scalars. Then for every $`x\in M`$,

```math
x\in M^{\zeta=[i]}\quad\Longleftrightarrow\quad \mathrm{pr}_i(x)=x.
```

## Proof

Put $`A=[i]^{-1}\zeta`$; since $`\zeta^q=1`$ and $`[i]^q=[i^q]=1`$, we have $`A^q=\mathrm{id}_M`$, and $`q\equiv-1\pmod p`$ is a unit of $`\mathbb Z_p`$. If $`A(x)=x`$, then $`\mathrm{pr}_i(x)=q^{-1}\cdot qx=x`$. Conversely, $`(A-\mathrm{id}_M)\mathrm{pr}_i=q^{-1}(A^q-\mathrm{id}_M)=0`$, so $`\mathrm{pr}_i(x)=x`$ forces $`x\in\ker(A-\mathrm{id}_M)=M^{\zeta=[i]}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L73-L74)

```lean
lemma mem_letterPart_iff_letterProj : x ∈ letterPart i ↔ L.letterProj i x = x := ⟨by simp_all
  [letterProj, End.pow_apply, letterPart, Function.iterate_fixed], (· ▸ letterProj_mem_letterPart)⟩
```
