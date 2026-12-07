---
type: definition
title: "The letter eigensubmodule of a jump lattice"
status: draft
depends_on: [grh_letter_op, lib_ainf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.letterPart"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "276-276"
  statement_hash: "b408fa43358c"
  proof_hash: "538611cdc93d"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$ with residue degree $`f`$. Let $`(O,\zeta)`$ be coefficient data for $`k`$, so $`O`$ is a $`p`$-adic integer ring and $`\zeta\in O`$ satisfies $`\zeta^{p^f-1}=1`$. Let $`L`$ be a jump lattice for these coefficient data, write $`T`$ for its underlying finite free $`O`$-module, and let $`i`$ be a letter of $`k`$, that is, a unit of the field $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$.

Write $`W`$ for the $`p`$-typical Witt vector functor, $`A_{\inf}=W(\mathcal O^\flat)`$ for the Witt vectors of the tilt of the ring of integers of $`\mathbb C_p`$, and $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$. Put $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, using the underlying $`\mathbb Z_p`$-module of $`T`$. The ring $`W(C^\flat)`$ acts on the first tensor factor. Let $`[i]`$ be the Teichmüller lift of $`i`$ in the chart ring $`S\subseteq A_{\inf}`$, viewed in $`W(C^\flat)`$, and write $`\zeta`$ also for the $`W(C^\flat)`$-linear endomorphism of $`M`$ given by $`w\otimes t\mapsto w\otimes(\zeta t)`$. With the [letter endomorphism](grh_letter_op.md) $`[i]^{-1}\zeta`$ of $`M`$, we write $`(W(C^\flat)\otimes_{\mathbb Z_p}T)^{\zeta=[i]}`$ for the letter eigensubmodule

```math
(W(C^\flat)\otimes_{\mathbb Z_p}T)^{\zeta=[i]}
=\left.\ker_{W(C^\flat)}\!\left([i]^{-1}\zeta-\mathrm{id}_M\right)\right|_{A_{\inf}},
```

where the restriction of scalars uses $`A_{\inf}\to W(C^\flat)`$. Since the Teichmüller map is multiplicative on letters, $`[i]`$ is a unit with inverse $`[i^{-1}]`$. Thus the underlying subset is $`\{x\in M:\zeta x=[i]x\}`$, with its inherited $`A_{\inf}`$-module structure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L276-L276)

```lean
/-- The part of W(C^♭) ⊗ L at the letter i: the A_inf-submodule on which ζ acts as the
Teichmüller lift ω(i). -/
def letterPart := (L.letterOp i - 1).ker.restrictScalars Ainf
```
