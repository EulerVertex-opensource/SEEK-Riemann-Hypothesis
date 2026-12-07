---
type: definition
title: "Congruence subgroup attached to an auxiliary pair"
status: draft
depends_on: [grh_level_of_2, grh_aux_level, grh_aux_pair_2, grh_is_conj_apart, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.levelGroup"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "76-76"
  statement_hash: "775799aaaba6"
  proof_hash: "b49d2e6c2735"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Write $`u_O\colon r\hookrightarrow n`$ for its injection. The level places of $`O`$ consist of finite index sets $`I`$ and $`J`$ and families of finite places $`(M_i)_{i\in I}`$ and $`(Q_j)_{j\in J}`$, and it is required that the combined place family on $`I\sqcup J`$ be [injective and conjugate-disjoint](grh_is_conj_apart.md): the places are distinct and pairwise non-conjugate.

The remaining data of $`O`$ are a sign function $`\varepsilon_O\colon r\to\{\pm1\}`$, a space $`W`$ given by a matrix over $`E`$ and an invertible adelic change of basis taking its Gram matrix to the sign diagonal at infinity and the identity at finite places, the embedding $`u_O`$, a function $`r\to\mathbb N`$ (the orders), and the column multiplicities $`k^+_O,k^-_O\colon V_E^\infty\times\mathbb N\to\mathbb N`$. They also include a continuous circle-valued character $`\mu`$ of the norm-one adeles of $`E`$, trivial on rational norm-one elements, an integer weight $`\mathrm{wt}_O`$ at each infinite place, and a family of multiplicative characters $`\psi_w\colon k_w\to\mathbb C`$ at the finite places. It is required that $`\mu`$ have [weight](grh_has_weight.md) $`\mathrm{wt}_O`$ and tame residue characters $`\psi=(\psi_w)_w`$, that $`\psi_w`$ be trivial outside the two place families, and that $`|r|<|n|`$.

Let $`\mathbb A_{E,f}`$ be the finite adele ring, let $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=1\}`$, where $`g^*`$ is conjugate transpose for the CM involution, and put $`K_0=G_f(E,n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. For each finite place $`w`$, let $`k_w`$ be the residue field of the completion $`E_w`$, and write $`\rho_w\colon K_0\to\mathrm{GL}_n(k_w)`$ for reduction at $`w`$. With $`e_b`$ denoting the standard coordinate vector indexed by $`b\in n`$, set $`V_w=\mathrm{span}_{k_w}\{e_b\mid b\in n\setminus u_O(r)\}`$.

We write $`K_O`$ for the level group of $`O`$: the [congruence level subgroup](grh_level_of_2.md) of $`G_f(E,n)`$ cut out by the [auxiliary level subgroup at chosen and twist places](grh_aux_level.md), that is,
```math
K_O=\bigl\{g\in K_0\mid (\forall i\in I\;\forall a\in r,\ \rho_{M_i}(g)e_{u_O(a)}=e_{u_O(a)})\ \land\ (\forall j\in J,\ \rho_{Q_j}(g)V_{Q_j}=V_{Q_j})\bigr\}.
```
At a chosen place the reduction fixes each indicated basis vector individually. At a twist place the span condition is equivalent to requiring zero entries in every row indexed by $`u_O(r)`$ and every column indexed by $`n\setminus u_O(r)`$ of the reduced matrix. These entries vanish exactly when the matrix maps the complementary coordinate span into itself, and invertibility in finite dimension gives equality with its image. Conditions over empty index sets are vacuous. The group operations are inherited from $`G_f(E,n)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L76-L76)

```lean
/-- The subgroup of K₀ of elements fixing the basis vectors indexed by `O.incl` modulo places of M
and preserving the span of the others modulo places of Q. -/
abbrev levelGroup := levelOf _ (auxLevel O.1 O.incl)
```
