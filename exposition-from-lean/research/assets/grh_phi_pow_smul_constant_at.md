---
type: lemma
title: "Frobenius permutes the letter projections of constant tensors"
status: draft
source:
  kind: note
depends_on: [grh_smul_letter_proj, grh_phi_pow_smul_letter_teich]
uses_definitions: [grh_frob_group_phi, grh_constant_at, grh_letter_frob, grh_triv_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.phi_pow_smul_constantAt"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "84-85"
  statement_hash: "9583cf2aa8ee"
  proof_hash: "361bd4ef314e"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_{\mathbb Q_p}`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`(O,\zeta)`$ be a coefficient datum for $`k`$ and let $`S`$ be a pairing side over it. Write $`C_S`$ for the coefficient lattice of $`S`$, and set $`M=W(C^\flat)\otimes_{\mathbb Z_p} C_S`$, the ambient module of the [trivial-action jump lattice](../definitions/grh_triv_lattice.md) $`L^{\mathrm{triv}}_S`$. The letters are the elements of $`\mathbb F_{p^{f}}^\times`$, where $`f`$ is the residue degree of $`k`$. Write $`i\mapsto i^p`$ for their [Frobenius permutation](../definitions/grh_letter_frob.md), so that its $`l`$-th iterate is $`i\mapsto i^{p^l}`$, and write $`\mathrm{pr}_i(1\otimes c)`$ for the [letter projection of the constant tensor](../definitions/grh_constant_at.md) $`1\otimes c`$, where $`\mathrm{pr}_i`$ is the letter projection of $`L^{\mathrm{triv}}_S`$. Let $`\varphi=(\varphi^1,1_\Gamma)`$ be the [distinguished Frobenius element](../definitions/grh_frob_group_phi.md) of $`\varphi^{\mathbb Z}\times\Gamma`$. For every $`l\in\mathbb N`$, every letter $`i`$, and every $`c\in C_S`$, the following equality holds in $`M`$.

```math
\varphi^l\cdot\mathrm{pr}_i(1\otimes c)=\mathrm{pr}_{i^{p^l}}(1\otimes c).
```

## Proof

Fix $`l`$, $`i`$, and $`c`$, and put $`i'=i^{p^l}`$. Write $`[h]`$ for the Teichmüller lift of a letter $`h`$, viewed in $`W(C^\flat)`$. [Frobenius on Teichmüller lifts of inverse letters](grh_phi_pow_smul_letter_teich.md) gives

```math
\varphi^l\cdot[i^{-1}]=[(i')^{-1}].
```

This is the hypothesis of [the Frobenius–Galois equivariance of the letter projections](grh_smul_letter_proj.md) for the action element $`\varphi^l`$ and the two projections on the ambient module of $`L^{\mathrm{triv}}_S`$. Applying that lemma to $`1\otimes c`$ gives

```math
\varphi^l\cdot \mathrm{pr}_i(1\otimes c)=\mathrm{pr}_{i'}\bigl(\varphi^l\cdot(1\otimes c)\bigr).
```

In the diagonal tensor action, the $`l`$-th power of the distinguished Frobenius element acts on the first tensor factor by the $`l`$-fold Witt Frobenius and on the second by the representation at $`1_\Gamma`$. Witt Frobenius preserves the ring unit, and the representation sends $`1_\Gamma`$ to the identity, so $`\varphi^l\cdot(1\otimes c)=1\otimes c`$. Substituting gives the asserted equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L84-L85)

```lean
lemma phi_pow_smul_constantAt c : FrobGroup.φ ^ l • S.constantAt i c = S.constantAt
  ((letterFrob ^ l) i) c := by simp [constantAt, smul_letterProj phi_pow_smul_letterTeich]
```
