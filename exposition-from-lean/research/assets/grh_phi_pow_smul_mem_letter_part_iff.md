---
type: lemma
title: "Frobenius transports the letter components of a jump lattice"
status: draft
source:
  kind: note
depends_on: [grh_mem_letter_part_iff_letter_proj, grh_phi_pow_smul_letter_teich, grh_smul_letter_proj]
uses_definitions: [grh_letter_part, grh_step_back]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.phi_pow_smul_mem_letterPart_iff"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "80-82"
  statement_hash: "772314c48cdf"
  proof_hash: "83936d700502"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$, with positive integer parameter $`f`$. Fix a coefficient object $`O`$ for $`k`$ and a jump lattice $`L`$ over $`O`$, with underlying module $`T`$ and distinguished coefficient element $`\zeta`$ of $`O`$. Write $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$ for the ambient module. For a letter $`i\in\mathbb F_{p^{f}}^\times`$, using the finite field of the chart inside $`\mathcal O^\flat`$, write $`[i]`$ for its Teichmüller lift. Let the [letter part](../definitions/grh_letter_part.md) $`M^{\zeta=[i]}`$ be the $`A_{\inf}`$-submodule of $`M`$ consisting of the vectors on which multiplication by $`\zeta`$ on the $`T`$ factor agrees with scalar multiplication by $`[i]`$. Let $`\sigma`$ be the permutation $`i\mapsto i^p`$ of the letters, and let $`\varphi`$ act on $`M`$ by Witt-vector Frobenius on the first tensor factor and the identity on the second. Then for every $`a\in\mathbb N`$, every letter $`i`$, and every $`x\in M`$,
```math
\varphi^a\cdot x\in M^{\zeta=[i]}\quad\Longleftrightarrow\quad x\in M^{\zeta=[(\sigma^a)^{-1}(i)]}.
```

## Proof

The action of $`\varphi^a`$ on $`M`$ is bijective, commutes with multiplication by $`\zeta`$ on the $`T`$ factor, and is semilinear along a ring automorphism sending $`[s]`$ to $`[s^{p^a}]=[\sigma^a(s)]`$. Hence $`\zeta x=[s]x`$ holds exactly when $`\zeta\,\varphi^a x=[\sigma^a(s)]\,\varphi^a x`$; take $`s=(\sigma^a)^{-1}(i)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L80-L82)

```lean
lemma phi_pow_smul_mem_letterPart_iff : φ ^ a • x ∈ letterPart i ↔
  x ∈ letterPart (i.stepBack a) := by simp [mem_letterPart_iff_letterProj,
  ← Equiv.apply_symm_apply .. ▸ smul_letterProj phi_pow_smul_letterTeich, smul_left_cancel_iff]
```
