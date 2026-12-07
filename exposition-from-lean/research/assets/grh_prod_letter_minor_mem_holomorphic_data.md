---
type: lemma
title: "Nonvanishing and holomorphic weight of a product of positive-column minors"
status: draft
source:
  kind: note
depends_on: [grh_prod_mem_holomorphic_data, grh_swap_osc_rows_e]
uses_definitions: [grh_cm_type_2, grh_is_pos_first_order, grh_letter_minor, grh_poly_vector, grh_holomorphic_data, grh_is_layering, grh_is_joint_highest, grh_fock_dual_pair_std]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "prod_letterMinor_mem_holomorphicData"
  module: "Lib.Weil.Fock.ReproducingFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/ReproducingFormula.lean"
  lines: "57-62"
---

## Statement

Let $`E`$ be a CM field equipped with a [CM type](../definitions/grh_cm_type_2.md), with one chosen complex embedding inducing each infinite place $`w`$ of $`E`$. Let $`p, q, n'`$ be finite index sets, let $`O`$ be a [positive-first order](../definitions/grh_is_pos_first_order.md) on $`p \oplus q`$ for the signature $`1 \oplus (-1)`$, let $`i : p \hookrightarrow n'`$ be an injection, let $`d \in \mathbb{N}`$, and let $`\gamma`$ be a tuple of integers indexed by the infinite places of $`E`$. With $`\mathrm{inl}:p\hookrightarrow p\oplus q`$ the left inclusion and $`X_{w,r,c}`$ the indeterminate indexed by $`(w,r,c)`$ for $`r\in n'`$ and $`c\in p\oplus q`$, define $`Q`$ as the product of the [minors](../definitions/grh_letter_minor.md) in the positive columns,

```math
Q = \prod_w \prod_{0 \le k < d} \mathrm{letterMinor}(w, i, \mathrm{inl})
  = \prod_w \prod_{0 \le k < d} \det\!\left(X_{w,i(a),\mathrm{inl}(b)}\right)_{a,b\in p}.
```

Then $`Q \ne 0`$, and its [Fock polynomial vector](../definitions/grh_poly_vector.md) $`\mathrm{polyVector}(Q)`$ belongs to the [holomorphic data](../definitions/grh_holomorphic_data.md) for signatures $`(1 \oplus (-1),1)`$, order $`O`$, and parameters $`(\gamma,0)`$, with weight $`-d`$ on $`p`$ and $`|n'|`$ on $`q`$ at every infinite place.

## Proof

For each infinite place $`w`$, consider the local polynomial

```math
P_w=\prod_{k\in\mathrm{Fin} d}\det\!\left(X_{i(a),\mathrm{inl}(b)}\right)_{a,b\in p},
```

in the variables $`X_{r,c}`$ for $`r\in n'`$ and $`c\in p\oplus q`$. Use the [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) with parameters $`(\gamma(w),0)`$. In each layer the row map $`i`$ and the column inclusion are injective, and all selected rows and columns have positive sign. For the two [layerings](../definitions/grh_is_layering.md), row closure is vacuous at parameter $`0`$, and column closure at parameter $`-O`$ holds because every positive column is selected. Setting the selected submatrix equal to the identity gives $`P_w=1`$ at that specialization, including when $`p`$ is empty or $`d=0`$.

Each determinant is homogeneous of degree one in each selected row and each positive column. Thus $`P_w`$ has degree $`d`$ in each such row or column and degree zero in every other row or column. The diagonal row operator adds the selected row degree to the vacuum weight $`\gamma(w)-|q|`$, so its eigenvalue is $`\gamma(w)-|q|+d`$ on the image of $`i`$ and $`\gamma(w)-|q|`$ elsewhere. On a positive column the diagonal operator subtracts its degree from the vacuum weight $`0`$, giving $`-d`$. On a negative column the degree is zero and the vacuum weight is $`|n'|`$.

The constant row parameter $`0`$ has no strictly ordered pair of rows, and all row signs agree, so row primitivity and row harmonicity are vacuous. For distinct positive columns $`a,b`$, the [column oscillator formula](grh_swap_osc_rows_e.md) gives the operator $`-\sum_r X_{rb}\,\partial/\partial X_{ra}`$. By the product rule and multilinearity, each term replaces column $`a`$ by column $`b`$ in one determinant, which then vanishes by alternation. For distinct negative columns the operator differentiates in a negative-column variable, as does every mixed-sign harmonic derivative. All vanish because $`P_w`$ is independent of those variables. Hence $`P_w`$ is [joint highest](../definitions/grh_is_joint_highest.md) for row parameter $`0`$ and column parameter $`-O`$ with the stated weights.

Apply [the holomorphic-data lemma for products of local highest-weight vectors](../assets/grh_prod_mem_holomorphic_data.md) with $`l_w=O`$. Its strict-order hypothesis follows directly from $`O(a)< O(b)`$, and the column parameter $`-l_w`$ is $`-O`$. Renaming $`X_{r,c}`$ to $`X_{w,r,c}`$ sends $`P_w`$ to the $`w`$-factor in the displayed formula for $`Q`$. The product of the renamed polynomials is therefore $`Q`$, and the lemma gives both conclusions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/ReproducingFormula.lean#L57-L62)

```lean
lemma prod_letterMinor_mem_holomorphicData {O} (ho : @IsPosFirstOrder (p ⊕ q) (1 ⊕ᵥ -1) O) (i :
  p ↪ n') d γ : let Q := ∏ w, ∏ _ : Fin d, letterMinor w i inl
  Q ≠ 0 ∧ polyVector _ Q ∈ holomorphicData (E := E) (1 ⊕ᵥ -1) 1 O (fun _ ↦ -d ⊕ᵥ card n') γ 0 := by
  apply prod_mem_holomorphicData ho (by tauto) fun w ↦
    IsLayering.joint_highest_prod_det (l := 0) ⟨const _ i.2, ?_, ?_, by tauto⟩
    ⟨const (Fin d) inl_injective, ?_, ?_, ?_⟩ rfl <;> simp [filter_eq']
```
