---
type: lemma
title: "The letter projector takes values in the corresponding letter submodule"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_letter_proj, grh_letter_part, grh_letter_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.letterProj_mem_letterPart"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "69-71"
  statement_hash: "90a43d2538ef"
  proof_hash: "e612e4ed9bed"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image, and let $`k`$ be a Kummer chart for $`\Gamma`$, with positive integer parameter $`f`$. Let $`(O,\zeta)`$ be coefficient data for $`k`$ and let $`L`$ be a jump lattice over these data, with underlying module $`T`$. Write $`R=W(C^\flat)`$, where $`C^\flat`$ is the fraction field of $`\mathcal O^\flat`$, and put $`M=R\otimes_{\mathbb Z_p}T`$. The letters of $`k`$ form the group $`I=\mathbb F_{p^f}^\times`$, where $`\mathbb F_{p^f}`$ is the field of $`p^f`$ elements in $`\mathcal O^\flat`$; it has order $`q=p^{f}-1`$. For each $`i\in I`$, let $`[i]^{-1}\zeta`$ [↗](../definitions/grh_letter_op.md) be the $`R`$-linear endomorphism of $`M`$ given by extending multiplication by $`\zeta`$ from $`T`$ and scaling it by the Teichmüller lift $`[i^{-1}]`$, viewed in $`R`$. Define the letter projector and letter submodule by

```math
\mathrm{pr}_i=q^{-1}\sum_{n=0}^{q-1}([i]^{-1}\zeta)^n,
\qquad M^{\zeta=[i]}=\ker([i]^{-1}\zeta-\mathrm{id}_M),
```

where $`q^{-1}`$ is the inverse of $`q`$ in $`\mathbb Z_p`$ and $`M^{\zeta=[i]}`$ is regarded as an $`A_{\inf}=W(\mathcal O^\flat)`$-submodule by restriction of scalars. For every $`i\in I`$ and every $`x\in M`$, one has $`\mathrm{pr}_i(x)\in M^{\zeta=[i]}`$.

## Proof

Put $`A=[i]^{-1}\zeta`$. Since $`\zeta^q=1`$ and $`[i^{-1}]^q=[i^{-q}]=1`$, we have $`A^q=\mathrm{id}_M`$, so $`(A-\mathrm{id}_M)\sum_{n=0}^{q-1}A^n=A^q-\mathrm{id}_M=0`$. As $`q`$ is prime to $`p`$ and hence invertible in $`\mathbb Z_p`$, this gives $`(A-\mathrm{id}_M)\mathrm{pr}_i=0`$, that is, $`\mathrm{pr}_i(x)\in M^{\zeta=[i]}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L69-L71)

```lean
lemma letterProj_mem_letterPart : L.letterProj i x ∈ letterPart i :=
  (diagTensor_induction (by simp [letterProj, mul_geom_sum, ← map_pow, by
  simpa using O.ζ.2, map_one]) : ∀ x, ((_ - 1) * L.letterProj i) x = 0) x
```
