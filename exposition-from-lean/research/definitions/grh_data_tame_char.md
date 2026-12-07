---
type: definition
title: "Weight-zero automorphic characters with prescribed tame support"
status: draft
depends_on: [grh_aut_char, grh_data_e, grh_g_prod, grh_data_n_2, grh_parameters_2, grh_data_2, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.TameChar"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "186-192"
  statement_hash: "613ee206d574"
  proof_hash: "9984a7793b82"
uses_definitions: []
---

## Statement

Fix [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$. Write $`E`$ for the associated [CM cyclotomic field](grh_data_e.md), $`g=g_0g_1`$ for the [product of the two primes](grh_g_prod.md) of $`D`$, and $`N`$ for the [level prime](grh_data_n_2.md) chosen by the data. For a finite place $`w`$ of $`E`$, let $`k_w`$ be the residue field of the completion $`E_w`$, let $`q_w=|k_w|`$ be the absolute norm of the corresponding prime ideal, and let $`\bar w`$ be the conjugate place.

A weight-zero tame character $`\vartheta`$ for $`D`$ consists of the following data, and it is required that the following conditions hold.

- A continuous circle-valued character $`\mu`$ of the norm-one adeles $`U(1)(\mathbb A_E)`$, trivial on the elements of this group in the diagonal image of $`E`$, that is, an element of $`\widehat{[U(1)]}`$ [↗](grh_aut_char.md).
- A finite set $`Q`$ of finite places of $`E`$.
- For every finite place $`w`$, a complex-valued multiplicative character $`\psi_w`$ of $`k_w`$, viewed as a character of $`k_w^\times`$ extended by zero at $`0`$. The trivial character $`1`$ is likewise extended by zero at $`0`$.
- The weight-zero condition: $`\mu`$ has [weight](grh_has_weight.md) $`0`$ and tame part $`\psi`$. The set $`\{w:\psi_w\ne 1\}`$ is finite, and for every $`u=((u_v)_{v\mid\infty},u_f)\in U(1)(\mathbb A_E)`$ whose finite part $`u_f`$ is integral at every finite place,

  $`\displaystyle \mu(u)=\left(\prod_{v\mid\infty}u_v^{\,0}\right)\prod_{w\text{ finite}}^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).`$

  Here $`\mathrm{red}_w`$ is the reduction map from the ring of integral finite adeles to $`k_w`$. The superscript $`\mathrm{fin}`$ denotes the finite-support product, which multiplies the factors that differ from $`1`$ when there are finitely many and has value $`1`$ otherwise.
- For every finite place $`w\notin Q`$, $`\psi_w=1`$.
- For every $`w\in Q`$, $`\bar w\notin Q`$.
- In $`\mathbb N`$,

  $`\displaystyle \gcd\!\left(gN,\prod_{w\in Q}q_w\right)=1,`$

  with the empty product equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L186-L192)

```lean
/-- A character of U(1)(𝔸) of weight 0 with tame part supported on a finite set Q of places of
norm prime to gN, Q disjoint from its conjugate. -/
structure TameChar where
  toAutChar : AutChar D.E
  Q : Finset _
  (ψ) hasWeight : toAutChar.HasWeight 0 ψ
  ψ_eq_one : ∀ w ∉ Q, ψ w = 1
  star_notMem : ∀ w ∈ Q, star w ∉ Q
  coprime : (D.gProd * D.N).Coprime (∏ w ∈ Q, w.q)
```
