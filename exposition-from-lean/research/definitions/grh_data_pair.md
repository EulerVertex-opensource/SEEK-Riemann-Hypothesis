---
type: definition
title: "Automorphic character and index pair"
status: draft
depends_on: [grh_aut_char, grh_data_e, grh_data_phi, grh_is_chosen, grh_data_t, grh_data_b, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Pair"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "115-122"
  statement_hash: "31fdce4e84ce"
  proof_hash: "55db8eb3ac49"
uses_definitions: []
---

## Statement

Fix [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$. Let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, let $`\Phi`$ be the set of [infinite places](grh_data_phi.md) of $`E`$, and set $`t=5r`$ (the [parameter](grh_data_t.md) $`t`$, with $`r`$ the row rank) and $`b=\exp(\log b)`$, the [scale](grh_data_b.md) recovered from its stored logarithm. A finite place $`w`$, viewed as a nonzero prime ideal of $`\mathcal O_E`$, is [chosen](grh_is_chosen.md) if it contains the complex conjugate of the image of $`\pi_G`$ in $`\mathcal O_E`$.

We write $`\mathrm{Pair}`$ for the set of automorphic character and index pairs of $`D`$. An element of $`\mathrm{Pair}`$ consists of the following data in order.

- A continuous circle-valued character $`\nu`$ of the norm-one ideles of $`E`$, trivial on elements in the diagonal image of $`E`$, that is, an element of $`\widehat{[U(1)]}`$ [↗](grh_aut_char.md).
- A function $`c:\Phi\to\mathbb N`$.
- A family $`\psi=(\psi_w)_w`$ indexed by all finite places of $`E`$, where $`\psi_w`$ is a complex-valued multiplicative character of the residue field $`k_w`$ of $`E_w`$, extended by zero at zero.
- A natural number $`z`$.

It is required that these data satisfy the following conditions.

- The character $`\nu`$ has weight $`v\mapsto -c(v)`$, with $`c(v)`$ viewed as an integer before negation, and tame part $`\psi`$. This means that $`\{w:\psi_w\ne 1\}`$ is finite and that for every norm-one idele $`u`$ whose finite component $`u_f`$ is integral at every finite place,

  $`\displaystyle \nu(u)=\left(\prod_{v\in\Phi}u_v^{-c(v)}\right)\left(\prod_w^{\mathrm f}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)\right).`$

  Here $`u_v`$ is the complex coordinate for the chosen embedding at $`v`$, $`\mathrm{red}_w`$ reduces an integral finite adele to $`k_w`$, and the circle value $`\nu(u)`$ is viewed in $`\mathbb C`$. The notation $`\prod^{\mathrm f}`$ takes the product over indices whose factors differ from $`1`$ when that set is finite, and has value $`1`$ otherwise.
- For every finite place $`w`$ that is not chosen, $`\psi_w`$ is the trivial multiplicative character, which takes the value $`1`$ on $`k_w^\times`$ and $`0`$ at zero.
- The natural index satisfies $`1\le z\le t`$.
- For every $`v\in\Phi`$, $`z\le c(v)`$.
- For every $`v\in\Phi`$, $`c(v)\le 4b`$, with $`c(v)`$ viewed as a real number in this inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L115-L122)

```lean
/-- A pair: an integer 1 ≤ z ≤ t and a character ν of U(1)(𝔸) of weight −c, z ≤ c(v) ≤ 4b, with
tame part supported on the chosen places. -/
structure Pair where
  ν : AutChar D.E
  c : D.Φ → ℕ
  (ψ z) hasWeight : ν.HasWeight (-c ·) ψ
  ψ_eq_one w : ¬D.IsChosen w → ψ w = 1
  z_mem : z ∈ Set.Icc 1 D.t
  le_c v : z ≤ c v
  c_le v : c v ≤ 4 * D.b
```
