---
type: lemma
title: "Orthogonality of tensor products of label idempotents"
status: draft
source:
  kind: note
depends_on: [grh_rank_inner_label_char, grh_is_central_proj_pi_tensor_elem, lib_witt_vectors_finite_field, lib_teichmuller_multiplicative, grh_exists_lift_brauer_lift, grh_gap_rank_part_mul_mu_mul_const_one, grh_lift_mul_2, grh_label_char_degree_bounds, grh_irreducible_criteria_of_is_class_function, grh_label_idem_orthogonal, grh_is_central_proj_tuple_idem, grh_pi_tensor_elem_mul_eq_zero]
uses_definitions: [grh_tuple_idem, grh_label_idem, grh_is_irr_char_2, grh_is_central_proj, grh_pi_tensor_elem, grh_faithful_char, grh_formalization_conventions, grh_label_char, grh_green_tau]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "tupleIdem_orthogonal"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "117-119"
  statement_hash: "eeaeca5c241d"
  proof_hash: "085ce998bfef"
---

## Statement

Let $`n`$ and $`\iota`$ be finite types, and let $`k_w`$ be a finite field for each $`w\in\iota`$. Write $`G_w=\mathrm{GL}_n(k_w)`$, where matrices have rows and columns indexed by $`n`$, and let $`G=\prod_{w\in\iota}G_w`$. For $`a\in k_w[X]`$, write $`e_a`$ for the local label idempotent in $`\mathbb C[G_w]`$. For every tuple $`c\in\prod_{w\in\iota}k_w[X]`$, set

```math
E_c=e^{\otimes}(n,c)=\bigotimes_{w\in\iota}e_{c_w}\in\mathbb C[G].
```

Here the tensor product denotes the group-algebra element whose coefficient at $`g=(g_w)\in G`$ is

```math
(E_c)_g=\prod_{w\in\iota}\bigl(e_{c_w}\bigr)_{g_w}.
```

Then this family is a family of orthogonal idempotents: for every $`c\in\prod_w k_w[X]`$,

```math
E_c^2=E_c,
```

and for every $`c,d\in\prod_w k_w[X]`$ with $`c\ne d`$,

```math
E_cE_d=0.
```

The indexing includes all polynomial tuples. There is no hypothesis that their coordinates be labels of degree equal to the matrix size. Empty finite types are allowed, with the empty coefficient product equal to $`1`$.

## Proof

For each $`w\in\iota`$, the local label element $`e_{c_w}`$ is defined for every $`c_w\in k_w[X]`$ by [Definition A.180](../definitions/grh_label_idem.md). By the definition of the tuple idempotent ([Definition A.181](../definitions/grh_tuple_idem.md)) and multiplicativity of the external tensor map ([Definition A.41](../definitions/grh_pi_tensor_elem.md)), for any polynomial tuples $`c,d`$ we have

```math
E_cE_d=\bigotimes_{w\in\iota}(e_{c_w}e_{d_w}).
```

By the coefficient formula in [Definition A.41](../definitions/grh_pi_tensor_elem.md), the coefficient of this product at $`g=(g_w)\in G`$ is

```math
(E_cE_d)_g=\prod_{w\in\iota}(e_{c_w}e_{d_w})_{g_w}.
```

For each $`w\in\iota`$, apply Orthogonality of the label idempotents of $`\mathrm{GL}_n(k)`$ over a finite field $`k`$ [↗](grh_label_idem_orthogonal.md) with finite field $`k_w`$ and finite matrix index type $`n`$. This gives $`e_{c_w}^2=e_{c_w}`$ and gives $`e_{c_w}e_{d_w}=0`$ whenever $`c_w\ne d_w`$. Both identities apply to all polynomials in $`k_w[X]`$. Taking $`d=c`$ in the tensor product identity gives $`E_c^2=E_c`$.

If $`c\ne d`$, choose $`w_0\in\iota`$ with $`c_{w_0}\ne d_{w_0}`$. For every $`g\in G`$, the factor $`(e_{c_{w_0}}e_{d_{w_0}})_{g_{w_0}}`$ is zero by local orthogonality. Thus every coefficient of $`E_cE_d`$ is zero, so $`E_cE_d=0`$.

If $`\iota`$ is empty, there is a unique polynomial tuple, so the orthogonality condition is vacuous. The product group is trivial. By the coefficient formula in the statement of [Lemma A.182](grh_tuple_idem_orthogonal.md), the sole coefficient of $`E_c`$ is the empty product $`1`$. Hence $`E_c`$ is the group-algebra unit and is idempotent.

*Results from the literature on which this result depends:* Witt vectors of a perfect field and of a finite field [Serre, *Local Fields*, Ch. II, §5, Th. 3, p. 36]; Teichmüller representatives in Witt vectors are multiplicative [Serre, *Local Fields*, Ch. II, §6, p. 43].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L117-L119)

```lean
lemma tupleIdem_orthogonal : OrthogonalIdempotents (tupleIdem (k := k) n) :=
  ⟨(isCentralProj_tupleIdem · |>.1),
  fun _ _ e ↦ piTensorElem_mul_eq_zero _ (labelIdem_orthogonal.2 (ne_iff.1 e).choose_spec)⟩
```
