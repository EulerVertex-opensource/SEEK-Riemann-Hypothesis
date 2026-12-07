---
type: definition
title: "Row type of a family of jump multisets"
status: draft
depends_on: [grh_data_t, grh_data_h2, grh_cm_sign, grh_data_w, grh_data_k, grh_place_embedding]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRowType"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "64-70"
  statement_hash: "fe60f3782a65"
  proof_hash: "32169d8d1737"
uses_definitions: [grh_parameters_k, grh_gal_of_place]
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be an admissible data record for $`P`$, and let $`E`$ be its CM field. Let $`\varrho,t_0\in\mathbb N`$, and let $`J`$ assign a finite multiset of integers to each complex embedding $`\sigma:E\hookrightarrow\mathbb C`$. Write $`v_\sigma`$ for the infinite place induced by $`\sigma`$ and $`\bar\sigma`$ for the embedding $`x\mapsto\overline{\sigma(x)}`$. Let $`K`$ be the [imaginary quadratic field attached](grh_parameters_k.md) to $`P`$. For each infinite place $`v`$ of $`E`$, the [chosen embedding](grh_place_embedding.md) $`\Phi(v)`$ is the unique embedding $`E\hookrightarrow\mathbb C`$ inducing $`v`$ that [restricts to the given inclusion](../assets/grh_phi_algebra_map.md) $`K\hookrightarrow\mathbb C`$. Indeed, the [place-to-Galois isomorphism](grh_gal_of_place.md) sends $`v`$ to the unique $`K`$-automorphism whose composition with the fixed $`K`$-embedding into $`\mathbb C`$ induces $`v`$. The conjugate embedding induces the same place and restricts to the conjugate inclusion of $`K`$. Thus $`\mathrm{sgn}_\Phi(\sigma)`$ is the [sign](grh_cm_sign.md) of $`\sigma`$: it is $`1`$ if $`\sigma=\Phi(v_\sigma)`$ and $`-1`$ otherwise.

Let $`r`$ and $`m`$ be the parameters of $`D`$, and put $`h_2=r^8`$ ([the quantity](grh_data_h2.md) $`h_2`$), $`t=5r`$ ([the parameter](grh_data_t.md) $`t`$), and $`k=\max(r+1-m,0)`$ ([the rank](grh_data_k.md) $`k`$), where the difference inside the maximum is taken in the integers. For an infinite place $`v`$ and $`j\in\mathbb N`$, the [weight](grh_data_w.md) $`w(j,v)`$ is

```math
w(j,v)=\begin{cases}
b_1+2jh_2+h_2 & \text{if }v\in \mathrm{Thick},\\
b_2+2jh_2+h_2 & \text{otherwise}.
\end{cases}
```

Here $`b_1`$ and $`b_2`$ are the natural-number base weights of $`D`$ and $`\mathrm{Thick}`$ is its finite set of thick places. Write $`\#\{u\in J(\sigma):Q(u)\}`$ for the number of entries satisfying $`Q`$, counted with multiplicity.

We say that $`J`$ has row type $`(\varrho,t_0)`$ if the following five conditions hold.

1. $`1\le \varrho\le r`$.
2. $`t_0\le t`$.
3. There exists a single $`j\in\mathbb N`$ with $`j\le m`$ such that for every complex embedding $`\sigma`$ and every $`u\in J(\sigma)`$,

   $`\displaystyle \bigl(h_2\le 2|u|\ \land\ |u|\le h_2^2\bigr) \quad\lor\quad \bigl|\mathrm{sgn}_\Phi(\sigma)u+w(j,v_\sigma)\bigr|\le t.`$

   The index $`j`$ may be zero. The expression inside the signed-weight absolute value is evaluated in $`\mathbb Z`$.
4. For every complex embedding $`\sigma`$,

   $`\displaystyle \#\{u\in J(\sigma):|u|\le 2h_2^2\}\,k\le \varrho\, m.`$

5. For every complex embedding $`\sigma`$,

```math
\#\{u\in J(\sigma):u<0\}+\#\{u\in J(\bar\sigma):u<0\}\le \varrho.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L64-L70)

```lean
/-- Jumps of a row, 1 ≤ r ≤ D.r, t ≤ D.t: each low (h₂/2 ≤ |u| ≤ h₂²) or within D.t of ∓w_j, one
j ≤ m; at most rm/k per embedding with |u| ≤ 2h₂²; at most r negative at σ, σ̄ together. -/
structure IsRowType (r t) (J : _ → Multiset ℤ) where
  rank_mem : r ∈ Set.Icc 1 D.r
  t_le : t ≤ D.t
  low_or_high : ∃ j ≤ D.m, ∀ σ, ∀ u ∈ J σ,
    D.h₂ ≤ 2 * u.natAbs ∧ u.natAbs ≤ D.h₂ ^ 2 ∨ |cmSign σ * u + D.w j (.mk σ)| ≤ D.t
  card_low_le σ : (J σ).countP (·.natAbs ≤ 2 * D.h₂ ^ 2) * D.k ≤ r * D.m
  card_neg_le σ : (J σ).countP (· < 0) + (J (star σ)).countP (· < 0) ≤ r
```
