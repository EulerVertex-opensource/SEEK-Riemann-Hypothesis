---
type: lemma
title: "Letter projections of pure tensors lie in the integral lattice"
status: draft
source:
  kind: note
depends_on: [grh_mk_one_mem_ainf_lattice]
uses_definitions: [grh_letter_proj, grh_ainf_lattice, grh_letter_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.letterProj_mk_mem_ainfLattice"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "134-135"
  statement_hash: "9d124d7265ef"
  proof_hash: "d7f2e2a7dd25"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$, with positive integer parameter $`f`$. Let $`(O,\zeta)`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over it. Write $`T`$ for the underlying $`O`$-module of $`L`$, viewed over $`\mathbb Z_p`$. Put $`A_{\inf}=W(\mathcal O^\flat)`$ and $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ and $`W`$ denotes the $`p`$-typical Witt vectors. Let $`A_{\inf}\otimes_{\mathbb Z_p}T\subseteq M`$ [↗](../definitions/grh_ainf_lattice.md) be the $`A_{\inf}`$-span of the tensors $`1\otimes u`$ with $`u\in T`$.

For a letter $`i\in\mathbb F_{p^f}^\times`$, where $`\mathbb F_{p^f}`$ is the field of $`p^f`$ elements in $`\mathcal O^\flat`$, let $`[i]`$ be its Teichmüller lift in the chart ring $`S\subseteq A_{\inf}`$. Write $`q=p^{f}-1`$ for the number of letters and let $`[i]^{-1}\zeta`$ [↗](../definitions/grh_letter_op.md) be the $`W(C^\flat)`$-linear endomorphism given by the scalar $`[i^{-1}]`$ times the scalar extension of multiplication by $`\zeta`$ on $`T`$. Define the letter projection by
```math
\mathrm{pr}_i=q^{-1}\sum_{n=0}^{q-1}([i]^{-1}\zeta)^n,
```
where $`q^{-1}`$ is taken in $`\mathbb Z_p`$. Then for every such letter $`i`$ and every $`t\in T`$, one has $`\mathrm{pr}_i(1\otimes t)\in A_{\inf}\otimes_{\mathbb Z_p}T`$.

## Proof

Each term $`([i]^{-1}\zeta)^n(1\otimes t)=[i^{-1}]^n\cdot(1\otimes\zeta^nt)`$ lies in $`A_{\inf}\otimes_{\mathbb Z_p}T`$, because $`\zeta^nt\in T`$ and $`[i^{-1}]\in S\subseteq A_{\inf}`$. The submodule is closed under sums and under the scalar $`q^{-1}\in\mathbb Z_p`$, which acts through $`A_{\inf}`$, since $`q=p^f-1`$ is prime to $`p`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L134-L135)

```lean
lemma letterProj_mk_mem_ainfLattice t : L.letterProj i (.mk 1 t) ∈ ainfLattice := by
  simp (maxDischargeDepth := 4) [letterProj, sum_mem, smul_of_tower_mem, mk_one_mem_ainfLattice]
```
