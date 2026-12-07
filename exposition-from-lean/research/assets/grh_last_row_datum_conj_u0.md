---
type: lemma
title: "Diagonal rescaling exchanges the last-row and last-column indicators"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_last_row_datum, grh_diag_n_inv, grh_last_col_datum, grh_is_split_level_diag_n, grh_is_split_level, grh_is_split_level_lift_fn, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.lastRowDatum_conj_u₀"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "161-165"
  statement_hash: "8cc31b03be39"
  proof_hash: "4aaf401078ea"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`P`$ be a finite set of finite places of $`E`$, and let $`N\in\mathbb N`$ be prime. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md), with split-level data $`\Lambda`$. Thus for every $`w\in P`$, its conjugate $`\bar w`$ lies outside $`P`$, its absolute norm is $`N`$, and the multiplicative valuation of $`N`$ in the completion $`E_w`$ is $`\mathrm{exp}(-1)`$ in the ordered value group. For every finite place $`w`$ of $`E`$, the prime ideal corresponding to $`w`$ contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Let $`n,n'`$ be finite index sets, and write $`I^+=I\sqcup\{\ast\}`$ for a disjoint union with a distinguished singleton. Put $`E_P=\prod_{w\in P}E_w`$ and $`\mathcal O_P=\prod_{w\in P}\mathcal O_{E_w}`$. For an integral entry, reduction modulo $`N`$ means componentwise residue reduction followed by the specified residue-field isomorphisms with $`\mathbb Z/N\mathbb Z`$. For each $`I\in\{n,n'\}`$, let $`U_I`$ be the diagonal matrix on $`I^+`$ with entries $`1`$ on $`I`$ and $`N^{-1}`$ at $`\ast`$, at every place of $`P`$.

Then for every matrix $`S`$ over $`E_P`$ with row indices $`(n')^+`$ and column indices $`n^+`$,

```math
\mathbf 1^{\mathrm{row}}(U_{n'}^{-1} S U_n)
=\mathbf 1^{\mathrm{col}}_{e_\ast}(S).
```

Here $`\mathbf 1^{\mathrm{row}}(T)`$ is the complex-valued [indicator](../definitions/grh_last_row_datum.md) that all entries of $`T`$ lie in $`\mathcal O_P`$ and its distinguished row reduces to the vector with $`1`$ at $`\ast`$ and $`0`$ on $`n`$. The right-hand side is the complex-valued [indicator](../definitions/grh_last_col_datum.md) that all entries of $`S`$ lie in $`\mathcal O_P`$ and its distinguished column reduces to $`e_{\ast}`$, the vector with $`1`$ at $`\ast`$ and $`0`$ on $`n'`$. The reduced vectors have entries in $`(\mathbb Z/N\mathbb Z)^P`$.

## Proof

Write $`S`$ in blocks according to the ordinary and distinguished indices. Diagonal multiplication scales the distinguished column by $`N^{-1}`$ on the right and the distinguished row by $`N`$ on the left. Since $`N`$ is nonzero in each characteristic-zero completion, the factors cancel at the distinguished corner, giving

```math
S=\begin{pmatrix}B&b\\ c&d\end{pmatrix},\qquad
U_{n'}^{-1} S U_n=\begin{pmatrix}B&b/N\\ Nc&d\end{pmatrix}.
```

By the description of membership in $`\mathcal O_P`$, membership in $`\mathcal O_P`$ is componentwise integrality. By the valuation criterion for equality under split-level reduction, an integral entry $`x`$ reduces to $`0`$ exactly when $`x/N\in\mathcal O_P`$, and reduces to $`1`$ exactly when $`(x-1)/N\in\mathcal O_P`$. These tests apply entrywise to a row or column. Also $`N\in\mathcal O_P`$ since each valuation ring contains the image of the integers, so multiplication by $`N`$ preserves integrality.

Suppose the last-row indicator is $`1`$. Then $`B,b/N,Nc,d`$ are integral, and the reduction of the distinguished row gives $`Nc\equiv 0`$ and $`d\equiv 1`$ modulo $`N`$. Applying the zero-reduction test to the entries of $`Nc`$ shows that $`c=(Nc)/N`$ is integral. The integrality of $`b/N`$ gives the integrality of $`b`$ by multiplication by $`N`$. Applying the zero-reduction test to $`b`$ gives $`b\equiv 0`$ modulo $`N`$. Thus $`S`$ is integral and its distinguished column has the required reduction.

Conversely, suppose the last-column indicator is $`1`$. Then $`B,b,c,d`$ are integral, with $`b\equiv 0`$ and $`d\equiv 1`$ modulo $`N`$. The zero-reduction test gives $`b/N`$ integral. The block $`Nc`$ is integral and reduces to zero because $`(Nc)/N=c`$ is integral. The corner $`d`$ is unchanged, so the rescaled matrix is integral with the required distinguished row.

The componentwise and entrywise conditions are vacuous over empty index sets, so both implications cover those cases as well. By the defining formula of the [split-level lift](../definitions/grh_is_split_level_lift_fn.md) $`\mathrm{infl}_\Lambda`$, each indicator is $`1`$ on its defining condition and $`0`$ otherwise. The two implications therefore give the asserted equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L161-L165)

```lean
/-- For u₀ = diag(1, …, 1, N⁻¹): u₀⁻¹Su₀ is integral with last row ≡ e₁ mod N exactly when S is
integral with last column ≡ e₁ mod N; that is, 𝐞(u₀⁻¹Su₀) = 𝐛(S) for the two indicator
functions. -/
lemma lastRowDatum_conj_u₀ (S : Matrix (n' ⊕ _) (n ⊕ _) (LocProd P)) : lastRowDatum
  ((Λ.diagNInv (n := n'))⁻¹.1 * S * Λ.diagNInv (n := n).1) = lastColDatum lastBasisVector S := by
  simp [diagNInv, diagN, ← map_inv, reduction_eq_iff, @funext_iff (_ ⊕ _), ↓mem_O_locProd,
    Λ.v_natCast, field, mul_left_comm, -WithZero.exp_neg]
  grind [mul_le_one', show exp (-1) ≤ 1 by tauto]
```
