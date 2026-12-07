---
type: definition
title: "Weight-zero adelic twists with exact tame support"
status: draft
depends_on: [grh_data_tame_char, grh_parameters_2, grh_data_2, grh_data_e, grh_g_prod, grh_data_n_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Twist"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "199-199"
  statement_hash: "670180cfc504"
  proof_hash: "670180cfc504"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and let $`D`$ be [admissible data](grh_data_2.md) for $`P`$. Write $`E`$ for the associated [CM field](grh_data_e.md), $`g=g_0g_1`$ for the [product of the two primes](grh_g_prod.md) in $`D`$, $`N`$ for the [chosen level prime](grh_data_n_2.md), and $`\Sigma_f`$ for the set of finite places of $`E`$. We write $`\mathrm{Twist}`$ for the set of twists for $`D`$. A twist for $`D`$ consists of the following data, and it is required that the following conditions hold.

- A continuous circle-valued character $`\mu`$ of the norm-one adeles $`U(1)(\mathbb A)`$ of $`E`$, trivial on the diagonally embedded norm-one elements of $`E^\times`$.
- A finite set $`Q`$ of finite places of $`E`$ and a family $`(\psi_w)_{w\in\Sigma_f}`$ of complex-valued multiplicative characters of the residue fields $`k_w`$. Each residue-field character is extended by zero at zero, including the trivial character $`1`$.
- A weight-zero condition on $`\mu`$ with tame part $`\psi`$. The set $`\{w\in\Sigma_f:\psi_w\ne 1\}`$ is finite. For every $`u\in U(1)(\mathbb A)`$ whose finite part $`u_f`$ is integral at every finite place,

  $`\displaystyle \mu(u)=\prod_{w\in\Sigma_f}^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).`$

  Here $`\mathrm{red}_w(u_f)`$ is reduction at $`w`$. The archimedean factor is $`1`$ because the exponent at each infinite place is zero. The finite-product convention multiplies the factors different from $`1`$ when there are finitely many and assigns $`1`$ when there are infinitely many.
- For every finite place $`w\notin Q`$, one has $`\psi_w=1`$, and for every $`w\in Q`$, one has $`\psi_w\ne 1`$. Thus $`Q`$ is exactly the set of places where the tame character is nontrivial.
- For every $`w\in Q`$, the conjugate place $`\overline w`$ lies outside $`Q`$.
- The natural numbers $`gN`$ and $`\prod_{w\in Q}q_w`$ are coprime, where $`q_w=\#k_w`$ is the absolute norm of $`w`$. The product is $`1`$ when $`Q`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L199-L199)

```lean
/-- A twist: a tame character (`Data.TameChar`) whose tame part is non-trivial at every place of
its set Q. -/
structure Twist extends D.TameChar where psi_ne_one : ∀ w ∈ Q, ψ w ≠ 1
```
