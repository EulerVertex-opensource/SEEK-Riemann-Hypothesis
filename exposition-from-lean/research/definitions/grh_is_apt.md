---
type: definition
title: "Aptness of an auxiliary pair and its polynomial labels relative to a twist"
status: draft
depends_on: [grh_data_twist, grh_rank_diff, grh_data_t, grh_is_primitive_label, grh_twisted_label, grh_data_level_places, grh_data_omega, grh_aux_pair_2, grh_faithful_char, grh_char_name, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsApt"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "92-100"
  statement_hash: "ebfb5c44c36e"
  proof_hash: "a49e2382b8f1"
uses_definitions: []
---

## Statement

Fix project parameters $`P`$, an [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and the associated CM field $`E`$. Write $`m`$ for the number of theta lifts specified by $`D`$, $`r`$ for its rank, and $`s`$ for its exponent. Let $`I_r`$ and $`I_n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,I_r,I_n)`$. Write $`r'=|I_r|`$ and $`n'=|I_n|`$. The auxiliary pair includes $`r'< n'`$, so its natural-number [rank difference](grh_rank_diff.md) $`\Delta_O=\max(n'-r',0)`$ equals $`n'-r'`$. For each $`i\in I_{\mathrm{ch}}`$, the index set of the chosen places of $`O`$, write $`w_i=w^{\mathrm{ch}}_i`$ for the chosen place and let $`\kappa_i`$ be the residue field of the completion $`E_{w_i}`$. Write $`\psi^O_w`$ for the residue character of $`O`$ at a finite place $`w`$. Fix a family of polynomials $`c_i\in\kappa_i[X]`$ and a [twist](grh_data_twist.md) $`\vartheta\in\mathrm{Twist}`$, with tame part $`(\psi^\vartheta_w)_w`$ and modulus set $`Q_\vartheta`$.

We say that $`O`$ and $`c`$ are apt for $`\vartheta`$ if the following seven conditions hold.

1. **Level places.** The level-places datum of $`O`$ equals the [level places](grh_data_level_places.md) $`\mathsf P_\vartheta`$ of $`D`$ and $`\vartheta`$. In the latter datum the chosen indices are pairs $`(k,w)`$ with $`k\in\{0,1\}`$ and $`w`$ a finite place whose prime ideal contains both $`g_k`$ and the image of the complex conjugate of $`\pi_G`$. The chosen-place map sends $`(k,w)`$ to $`w`$, and the twist-place map is the inclusion of $`Q_\vartheta`$.
2. **Tame part.** There exists a natural number $`j`$ with $`1\le j\le m`$ such that $`\psi^O_w=\omega_w^{j}\psi^\vartheta_w`$ for every finite place $`w`$ of $`E`$. The equality is pointwise in the groups of complex-valued multiplicative residue characters, with $`j`$ regarded as an integer exponent. Here $`\omega_w`$ is the [residue character](grh_data_omega.md) of $`D`$ at $`w`$: it is the $`M_\omega`$-th power of the fixed residue character of order $`M_\omega^2`$ when $`w`$ is chosen, and is the trivial character otherwise, where $`M_\omega=(N_0d)^{s+6}`$.
3. **Parity.** Both $`r'`$ and $`\Delta_O`$ are odd.
4. **Rank bounds.** One has $`r'\le r`$ and $`\Delta_O\le t=5r`$.
5. **Labels.** For every $`i\in I_{\mathrm{ch}}`$, the polynomial $`c_i`$ is a label of degree $`r'`$: it is monic and squarefree, has degree $`r'`$, and has nonzero constant coefficient.
6. **Primitive labels.** For every $`k\in\{0,1\}`$ there exists $`i\in I_{\mathrm{ch}}`$ such that the image of $`g_k`$ in the ring of integers of $`E`$ lies in the prime ideal corresponding to $`w_i`$, and either $`r'=r`$ and $`c_i`$ is a [primitive label](grh_is_primitive_label.md) of degree $`r'`$, or $`r'=1`$ and $`c_i=X-1`$ in $`\kappa_i[X]`$. A primitive label satisfies the label conditions in condition 5, is irreducible over $`\kappa_i`$, and has a root in $`\overline{\kappa_i}`$ of multiplicative order $`|\kappa_i|^{r'}-1`$.
7. **Twisted labels.** For every $`i\in I_{\mathrm{ch}}`$, let $`\omega_{\kappa_i}`$ be the [chosen faithful multiplicative character](grh_faithful_char.md) of $`\overline{\kappa_i}`$. Put $`a_i=\mathrm{name}_{\omega_{\kappa_i}}(\psi^O_{w_i})^{-1}\in\kappa_i^\times`$, where $`\mathrm{name}_{\omega_{\kappa_i}}`$ is the specified isomorphism [naming multiplicative characters by units](grh_char_name.md), from the group of complex-valued multiplicative characters of $`\kappa_i`$ to $`\kappa_i^\times`$. The [twisted label](grh_twisted_label.md) is $`\tilde c_i=c_i^{(a_i)}`$, the polynomial obtained by scaling the roots of $`c_i`$ by $`a_i`$, with $`a_i`$ viewed as a scalar in $`\kappa_i`$. For the labels in condition 5 this is the polynomial $`a_i^{r'}c_i(X/a_i)`$. Its value at $`1\in\kappa_i`$ must be nonzero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L92-L100)

```lean
/-- O has the places of ϑ, tame part ω^jϑ (1 ≤ j ≤ m), odd ranks r' ≤ r, n − r' ≤ t; the c_i are
labels of degree r', twisted labels lack the root 1, and over each g_k one label is
primitive with r' = r, or X − 1 with r' = 1. -/
structure IsApt (ϑ : D.Twist) where
  toLevelPlaces_eq : O.toLevelPlaces = D.levelPlaces ϑ
  tame_part_eq : ∃ j ∈ Icc 1 D.m, O.ψ = D.ω ^ (j : ℤ) * ϑ.ψ
  odd : Odd (card r) ∧ Odd O.rankDiff
  rank_le : card r ≤ D.r ∧ O.rankDiff ≤ D.t
  isLabel i : IsLabel (card r) (c i)
  exists_primitive k : ∃ i, ↑(D.g k) ∈ (O.chosenPlace i).1 ∧
    (card r = D.r ∧ IsPrimitiveLabel (card r) (c i) ∨ card r = 1 ∧ c i = X - 1)
  isLabel_twistedLabel i : ¬(twistedLabel O c i).IsRoot 1
```
