---
type: definition
title: "The chosen weight-zero automorphic character with tame part ω"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_e, grh_aut_char, grh_data_omega, grh_parameters_m_omega, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.χ"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "105-105"
  statement_hash: "f1b8132a9bdc"
  proof_hash: "b564efda047f"
uses_definitions: []
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$, let $`E`$ be the [CM field](grh_data_e.md) of $`D`$ with its designated CM type of embeddings over $`K`$. We write $`\chi`$ for the character selected by choice from [the existence of a character with prescribed weight and tame part](../assets/grh_exists_char_has_weight.md), applied to $`D`$ with the natural-number arguments $`0`$ and $`1`$. It is a continuous group homomorphism from the norm-one adelic group $`U(1)(\mathbb A)`$ of $`E`$ to the complex unit circle, that is, an element of $`\widehat{[U(1)]}`$ [↗](grh_aut_char.md). For every $`u\in U(1)(\mathbb A)`$ whose underlying adele lies in the diagonal image of $`E`$, one has $`\chi(u)=1`$.

The selected character has weight $`0`$ at every infinite place and tame part $`\omega=(\omega_w)_w`$, the family of [residue characters](grh_data_omega.md). For a finite place $`w`$ of $`E`$, let $`k_w`$ be the residue field of the ring of integers of $`E_w`$, and put $`M=M_\omega=(N_0d)^{s+6}`$, the [residue-character order parameter](grh_parameters_m_omega.md). At a chosen place $`w`$, meaning $`\overline{\pi_G}\in w`$ for the [complex conjugate](grh_pi_g_bar.md) $`\overline{\pi_G}`$ of the image of $`\pi_G`$, the character $`\omega_w`$ is the $`M`$-th power of the multiplicative character of $`k_w`$ of order $`M^2`$ selected by choice from the existence of a residue-field character of order $`M_\omega^2`$ at $`w`$. At every other place $`\omega_w`$ is the trivial multiplicative character. These characters are complex-valued and extended by zero at the zero element of $`k_w`$.

The set $`\{w:\omega_w\ne 1\}`$ is finite. For every $`u\in U(1)(\mathbb A)`$ with integral finite part $`u_f`$, the defining weight formula, evaluated in $`\mathbb C`$, is

```math
\chi(u)=\left(\prod_{v\mid\infty}u_v^0\right)\prod_{w\in\{w':\omega_{w'}\ne1\}}\omega_w\bigl(\mathrm{red}_w(u_f)\bigr)=\prod_{w\in\{w':\omega_{w'}\ne1\}}\omega_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

Here $`\mathrm{red}_w`$ is the reduction modulo $`w`$: it takes the $`w`$-component of the integral finite adele and reduces it to $`k_w`$. An integral norm-one finite adele is a unit in the ring of integral finite adeles, so all these reductions are nonzero. Thus factors at places with trivial residue character equal $`1`$, and the displayed finite product agrees with the finite-support product over all finite places.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L105-L105)

```lean
/-- A fixed character of U(1)(𝔸), trivial on rational points, of weight 0 and tame part ω
(`Data.ω`). -/
def χ := (D.exists_char_hasWeight 0 1).choose
```
