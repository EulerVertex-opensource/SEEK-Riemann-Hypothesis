---
type: lemma
title: "Equality of Hecke determinants on good forms under label rigidity"
status: draft
source:
  kind: note
depends_on: [grh_trace_hecke_on_good_eq, grh_commute_hecke_algebra_principal_rep, grh_finite_level_space, grh_charpoly_eq_mul_of_trace_pow_add, grh_is_cusp_kernel_param_w, grh_is_open_level_of, grh_principal_forms_finite_dim]
uses_definitions: [grh_hecke_on_good, grh_good_forms, grh_row_index, grh_space_2, grh_param_w, grh_has_rigid_labels, grh_principal_forms, grh_type_kernel, grh_data_e0, grh_principal_rep, grh_data_hecke_algebra]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.det_heckeOnGood_eq"
  module: "New.Trace.GoodFormTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodFormTransfer.lean"
  lines: "94-98"
  statement_hash: "f925139fa264"
  proof_hash: "a1c18b181dee"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and write $`E`$ for the CM field of $`D`$, $`I=I_Y`$ for its [row index set](../definitions/grh_row_index.md), and $`h`$ for its parameter $`h`$. Let $`s,s'\colon I\to\mathbb Z^\times=\{1,-1\}`$ and take [spaces](../definitions/grh_space_2.md) $`V`$ for $`(E,I,s)`$ and $`V'`$ for $`(E,I,s')`$. Here a space for signs $`t`$ consists of a matrix $`J`$ over $`E`$ indexed by $`I`$ and a point $`x\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x^*Jx`$, with $`J`$ embedded in the adeles, is $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite places.

For every infinite place $`v`$ of $`E`$, put $`l_v=l_W(v)\colon I\to\mathbb Z`$, the [doubled row parameter](../definitions/grh_param_w.md) at $`v`$. Assume that $`l_v`$ is injective and that $`l_v(i)+|I|-1`$ is even for every $`i\in I`$. For each of the two sign functions $`t=s,s'`$, assume that for every infinite place $`v`$ and all $`i,j\in I`$ with $`t(i)\ne t(j)`$, one has $`|l_v(i)-l_v(j)|\ge 2h`$, with the inequality taken in $`\mathbb R`$.

Assume that both $`V`$ and $`V'`$ have [rigid labels](../definitions/grh_has_rigid_labels.md). For each space this means that for every function $`q\colon\Sigma_f\times\mathbb N\to\mathbb C`$ on the finite places of $`E`$ and every chosen place index above $`g_0`$ or $`g_1`$, at most one primitive label of degree $`|I|`$ has a local idempotent that acts nontrivially on the $`q`$-part $`\mathcal F_D^{\mathrm{eig}}(q)`$ of its principal-level forms.

For a space $`W`$ with signs $`t`$, its [principal-level forms](../definitions/grh_principal_forms.md) $`\mathcal F_D(W)`$ are the complex forms of type $`e_{l_W,t}`$ (the [type kernel](../definitions/grh_type_kernel.md)) fixed by the principal congruence subgroup at the chosen places of $`D`$. Write $`\mathcal F_D^{\mathrm{good}}(W)`$ for the [good forms](../definitions/grh_good_forms.md), the image of the [idempotent](../definitions/grh_data_e0.md) $`e_0`$ acting on these forms via the [representation](../definitions/grh_principal_rep.md) $`\rho_{D,W}`$. Let $`\mathcal H_D`$ be the [Hecke algebra away from the chosen places](../definitions/grh_data_hecke_algebra.md), the algebra of operator families on the principal-level forms of all spaces and sign functions that are realized by a single element of the complex group algebra of the finite adelic unitary elements with identity component at every chosen place. For $`p\in\mathcal H_D`$, write $`T_W(p)`$ for the restriction of its operator on $`W`$ to $`\mathcal F_D^{\mathrm{good}}(W)`$. Then for every $`p\in\mathcal H_D`$,

```math
\det_{\mathbb C} T_V(p)=\det_{\mathbb C} T_{V'}(p).
```

## Proof

For each sign function $`t=s,s'`$, the assumed injectivity, parity and gap at every infinite place give a [cusp kernel](grh_is_cusp_kernel_param_w.md) $`e_{l_W,t}`$ of order $`h_2=r^8`$, where $`r=|I|`$ and $`h=2h_2`$. The principal subgroup is cut out on the integral unitary subgroup by reduction to the identity at the chosen places. The family of chosen places is finite, so the [openness lemma](grh_is_open_level_of.md) applied with the trivial residue subgroup makes this an open subgroup of the finite adelic unitary group. Thus [fixed-level finite-dimensionality](grh_finite_level_space.md) applies to the forms of each of these kernel types fixed by this subgroup, giving finite-dimensional spaces $`\mathcal F_D(V)`$ and $`\mathcal F_D(V')`$ as in [part 3 of the principal-forms result](grh_principal_forms_finite_dim.md). The good-form spaces are subspaces of these spaces and hence are finite-dimensional. Since [Hecke operators away from the chosen places commute with the principal-level representation](grh_commute_hecke_algebra_principal_rep.md), each Hecke operator commutes with the action of $`e_0`$, so it preserves the image of that idempotent. For each of $`W=V,V'`$, the [restriction map](../definitions/grh_hecke_on_good.md) $`p\mapsto T_W(p)`$ is a monoid homomorphism, with multiplication of endomorphisms given by composition.

Fix $`p\in\mathcal H_D`$. Choose bases of the two good-form spaces and let $`A`$ and $`B`$ be the matrices of $`T_V(p)`$ and $`T_{V'}(p)`$ in these bases. For every $`m\in\mathbb N`$, the element $`p^m`$ belongs to $`\mathcal H_D`$, and its restrictions are the $`m`$th powers of the restrictions of $`p`$. Both spaces satisfy the gap and label-rigidity hypotheses of [the equality of Hecke traces on good forms for two unitary spaces](grh_trace_hecke_on_good_eq.md), so applying it to $`p^m`$ gives equal traces for the two restricted operators. Taking matrices preserves powers and identifies the trace of an endomorphism with the trace of its matrix, so

```math
\mathrm{tr}(A^m)=\mathrm{tr}(B^m)\qquad(m\in\mathbb N).
```

This includes $`m=0`$, for which the two powers are identity matrices. Since $`\mathbb C`$ is algebraically closed and has characteristic zero, the [result deriving characteristic polynomials from power-trace identities](grh_charpoly_eq_mul_of_trace_pow_add.md) applies with the auxiliary finite set empty. Its extra trace sum is then zero and its extra polynomial product is one. Thus $`A`$ and $`B`$ have the same characteristic polynomial. The determinant of each matrix is the product of the roots of its characteristic polynomial counted with multiplicity, with empty product $`1`$. The two determinants therefore agree, and they are the determinants of the original endomorphisms.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodFormTransfer.lean#L94-L98)

```lean
/-- For spaces V, V' satisfying `Data.HasRigidLabels`, with finite-dimensional spaces of forms of
principal level g (by `HasGap`), each p in `Data.heckeAlgebra` has the same determinant on the good
forms of V and of V'. -/
lemma det_heckeOnGood_eq p : (D.heckeOnGood V p).det = (D.heckeOnGood V' p).det := by
  simp [← det_toMatrix (finBasis ℂ (D.goodForms V)),
    ← det_toMatrix (finBasis ℂ (D.goodForms V')), det_eq_prod_roots_charpoly]
  congr 2; apply (charpoly_eq_mul_of_trace_pow_add _ ∅ id _).trans (by simp; rfl)
  simp [toMatrix_pow, ← trace_eq_matrix_trace, ← map_pow, D.trace_heckeOnGood_eq o o']
```
