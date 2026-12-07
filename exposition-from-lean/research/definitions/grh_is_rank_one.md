---
type: definition
title: "Rank-One Pair at a Lift Index"
status: draft
depends_on: [grh_data_pair, grh_has_lift_rank, grh_rank_one_index, grh_lift_index, grh_data_omega, grh_data_w, grh_data_t]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Pair.IsRankOne"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "245-247"
  statement_hash: "7f30dd8465c0"
  proof_hash: "bd3241416eb6"
---

## Statement

Fix parameters $`P`$ and admissible data $`D`$ for $`P`$. Write $`E`$ for the associated cyclotomic extension of the imaginary quadratic field $`K`$ of $`P`$ and $`\Phi`$ for the set of infinite places of $`E`$. Write $`m`$ for the number of theta lifts, $`r`$ for the row rank, $`t=5r`$ for the [auxiliary rank parameter](grh_data_t.md), and $`b=\exp(\log b)`$ for the scale $`b`$ of $`D`$.

Let $`p=(\nu,c,\psi,z)\in\mathrm{Pair}`$ be an [automorphic character and index pair](grh_data_pair.md) for $`D`$, and let $`j\in\mathbb N`$. The data of the pair are a continuous circle-valued character $`\nu`$ of the norm-one adeles of $`E`$ that is trivial on rational norm-one points, a function $`c\colon\Phi\to\mathbb N`$, a family $`\psi=(\psi_q)_q`$ of complex multiplicative characters of the residue fields at the finite places $`q`$ of $`E`$, and a natural number $`z`$. Each residue character is extended by zero at zero, including the trivial character. The pair carries the conditions $`1\le z\le t`$, $`z\le c(v)`$ and $`c(v)\le 4b`$ for every $`v\in\Phi`$, and $`\psi_q=1`$ at every finite place $`q`$ outside the chosen set. The bound involving $`b`$ is a real inequality. A finite place is chosen when its prime ideal contains the image in $`\mathcal O_E`$ of the complex conjugate $`\overline{\pi_G}`$ of $`\pi_G`$.

The pair also carries the condition that $`\nu`$ has weight $`v\mapsto -c(v)`$ and tame part $`\psi`$. Here the minus sign is taken in $`\mathbb Z`$. The set of places $`q`$ with $`\psi_q\ne 1`$ is finite, and for every norm-one adele $`u`$ with integral finite part $`u_f`$,

```math
\nu(u)=\left(\prod_{v\in\Phi}u_v^{-c(v)}\right)\left(\prod_q^{\mathrm f}\psi_q\bigl(\mathrm{red}_q(u_f)\bigr)\right).
```

Here $`u_v`$ uses the complex embedding specified by the CM type at $`v`$, $`\mathrm{red}_q`$ is reduction to the residue field at $`q`$, and $`\prod^{\mathrm f}`$ is the finite product over factors different from $`1`$, with value $`1`$ if there are infinitely many such factors.

Let $`\mathcal I^{(1)}_z`$ be the [rank-one index set](grh_rank_one_index.md), the disjoint union of blocks

```math
\mathcal I^{(1)}_z=\bigl(\{0,\ldots,11\}\sqcup\{0,\ldots,3\}\sqcup\{0,\ldots,3\}\bigr)\sqcup\{0,\ldots,\max(2z-20,0)-1\},
```

where the last block is empty when $`\max(2z-20,0)=0`$.
Let $`\omega=(\omega_q)_q`$ be the family of [residue characters at the finite places](grh_data_omega.md) attached to $`D`$. At each chosen finite place $`q`$, the character $`\omega_q`$ is the $`M`$th power of a fixed residue character of order $`M^2`$, where $`M=(N_0d)^{s+6}`$, with $`N_0`$ and $`d`$ from $`P`$ and $`s`$ the tower exponent of $`D`$. At every other finite place it is the trivial character. For $`v\in\Phi`$, the natural-number [weight](grh_data_w.md) $`w_j(v)=w(j,v)`$ is

```math
w_j(v)=\begin{cases}
b_1+jh+h_2 & v\in \mathrm{Thick},\\
b_2+jh+h_2 & v\notin \mathrm{Thick},
\end{cases}
\qquad h_2=r^8,\qquad h=2h_2,
```

where $`\mathrm{Thick}`$ is the set of thick infinite places of $`D`$ and $`b_1`$, $`b_2`$ are the rounded weight parameters of $`D`$ at thick and nonthick places.

The pair $`p`$ is **of rank one at $`j`$** if and only if all of the following hold.

- $`|\mathcal I^{(1)}_z|=2z`$ and $`2\le z`$.
- $`m< z\le r`$.
- $`1\le j\le m`$ and $`\psi=\omega^{j}`$, with $`j`$ viewed as an integer, where the power and equality are taken pointwise in the family of residue characters.
- For every $`v\in\Phi`$, both $`c(v)\le w_j(v)`$ and $`w_j(v)+r\le c(v)+t`$ hold in $`\mathbb N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L245-L247)

```lean
/-- The pair p = (ν, z) is of rank one for j: m < z ≤ r, 1 ≤ j ≤ m, ν has tame part ω^j, and w_j
+ r − t ≤ c ≤ w_j, where −c is the weight of ν and w_j = `Data.w` j. -/
def Data.Pair.IsRankOne {D} (p : @Pair P D) j := p.HasLiftRank (RankOneIndex p.z) ∧
  p.z ∈ Set.Ioc D.m D.r ∧
  (j ∈ D.LiftIndex ∧ p.ψ = D.ω ^ (j : ℤ)) ∧ ∀ v, p.c v ≤ D.w j v ∧ D.w j v + D.r ≤ p.c v + D.t
```
