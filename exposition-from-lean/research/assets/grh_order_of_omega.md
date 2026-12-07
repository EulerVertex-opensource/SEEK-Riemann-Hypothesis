---
type: lemma
title: "Exact order of the residue character at a chosen place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_chosen, grh_data_omega, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.orderOf_ω"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "79-80"
  statement_hash: "d880fb1d945d"
  proof_hash: "3ef9bcc445c7"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`s`$ be the tower exponent of $`D`$, let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, and set $`M_\omega=(N_0d)^{s+6}`$. Let $`w`$ be a finite place of $`E`$, viewed as a nonzero prime ideal of $`\mathcal O_E`$. Suppose $`w`$ contains the complex conjugate of the image of the level element $`\pi_G`$ of $`D`$ under the map $`\mathcal O_K\to\mathcal O_E`$. Then the [residue character](../definitions/grh_data_omega.md) $`\omega_w`$, a complex-valued multiplicative character of the residue field of the completion $`E_w`$, has exact order $`M_\omega`$ under character multiplication.

## Proof

Write $`M=M_\omega`$. The congruence condition on $`N_0`$ gives $`N_0>0`$, and $`d>0`$ because $`d`$ is prime, so $`M>0`$. The hypothesis says exactly that $`w`$ is [chosen](../definitions/grh_is_chosen.md). For these admissible parameters and data at the chosen place $`w`$, the [residue-character construction](../definitions/grh_data_omega.md) supplies a character $`T`$ of exact order $`M^2`$ and defines $`\omega_w=T^M`$ using that chosen witness.

For any positive integer $`k`$, the equality $`(T^M)^k=1`$ holds exactly when $`M^2\mid Mk`$. Indeed, $`(T^M)^k=T^{Mk}`$, and a power of $`T`$ equals the identity exactly when its exponent is divisible by the order $`M^2`$. To see the latter equivalence, divide the exponent by $`M^2`$ with remainder. Since $`T^{M^2}=1`$, the resulting power is the power with the remainder as exponent. If that remainder is positive, it is strictly smaller than the least positive exponent giving the identity.

Since $`M>0`$, cancellation of $`M`$ gives $`M^2\mid Mk`$ if and only if $`M\mid k`$. Thus the least positive $`k`$ with $`(T^M)^k=1`$ is $`M`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L79-L80)

```lean
/-- At a chosen place w of E, the residue character ω_w has order exactly M_ω = (N₀d)^{s+6}. -/
lemma orderOf_ω (h : D.IsChosen w) : orderOf (D.ω w) = P.Mω D.s := by
  simp [ω, orderOf_pow, (exists_residue_char_of_order ..).choose_spec.trans (sq _), *, ne]
```
