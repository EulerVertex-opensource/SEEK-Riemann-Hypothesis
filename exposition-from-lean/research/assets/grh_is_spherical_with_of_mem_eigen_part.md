---
type: lemma
title: "Spherical Hecke polynomial action on principal-level eigenforms at split places"
status: draft
source:
  kind: note
depends_on: [grh_is_spherical_with_of_hecke_split, grh_max_compact_at_le_level_of]
uses_definitions: [grh_is_split_off_level, grh_is_spherical_with, grh_hecke_poly_eval, grh_row_index, grh_hecke_operator, grh_parameters_2, grh_data_2, grh_space_2, grh_type_kernel, grh_data_chosen, grh_pi_g_bar, grh_principal_forms, grh_hecke_split, grh_hecke_poly_op, grh_eigen_part, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isSphericalWith_of_mem_eigenPart"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "145-148"
  statement_hash: "0220e05d3ae6"
  proof_hash: "91dd9ca6dab5"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for its CM field with the specified CM type, $`I_Y`$ for its finite [row index set](../definitions/grh_row_index.md), and $`N=|I_Y|`$. Let $`s\colon I_Y\to\mathbb Z^\times`$ and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I_Y,s)`$. Thus $`V`$ carries a matrix $`J`$ over $`E`$ and an adelic point $`x\in\mathrm{GL}_{I_Y}(\mathbb A_E)`$ for which the transformed Gram matrix is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. Write $`\pi=R_{V,e}`$ for the right-translation representation of $`G_f(E,I_Y)`$ on the complex forms on $`V`$ of type $`e=e_{l_W,s}`$, the [product kernel](../definitions/grh_type_kernel.md) of the doubled row parameter $`l_W`$.

Let $`S`$ be the set of [underlying places](../definitions/grh_data_chosen.md) of the chosen places: the union, for $`a\in\{0,1\}`$, of the finite places whose prime ideals contain both $`g_a`$ and $`\overline{\pi_G}`$, the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$. Let $`K_0`$ be the stabilizer of the standard integral lattice in $`G_f(E,I_Y)`$, and let $`K_D`$ be the subgroup of $`K_0`$ whose reductions at all places in $`S`$ are the identity. The space $`U=\mathcal F_D(V)`$ of [principal forms](../definitions/grh_principal_forms.md) is the subspace of $`K_D`$-fixed forms. For each finite place $`v`$ of $`E`$ and $`i\in\mathbb N`$, let $`A_{v,i}`$ be the endomorphism of $`U`$ given by evaluating the [Hecke operator](../definitions/grh_hecke_operator.md) $`T_{v,i}`$ of $`D`$ on $`V`$.

Let $`p\colon\Sigma_f(E)\times\mathbb N\to\mathbb C`$, where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, let $`y\in U`$, and let $`w`$ be a finite place of $`E`$. Suppose $`A_{v,i}y=p(v,i)y`$ for every finite place $`v`$ and every $`i\in\mathbb N`$. Suppose also that $`\bar w\ne w`$ and that $`w,\bar w\notin S`$. Write $`\widetilde y`$ for the underlying form. Then $`\widetilde y`$ is fixed by every element of $`K_0`$ whose components outside $`\{w,\bar w\}`$ are the identity. Moreover, writing $`T^\pi_{w,i}`$ for the [split Hecke operator](../definitions/grh_hecke_split.md) on $`\pi`$ through the split-place embedding $`\iota_w`$ and $`q_w`$ for the absolute norm of $`w`$, for every $`X\in\mathbb C`$ one has

```math
\left(\sum_{i=0}^{N}(-X)^i q_w^{\binom{i}{2}}T^\pi_{w,i}\right)\widetilde y
=\left(\sum_{i=0}^{N}(-X)^i q_w^{\binom{i}{2}}p(w,i)\right)\widetilde y.
```

Here $`q_w`$ is viewed as a complex scalar. The form $`y`$ may be zero.

## Proof

Let $`K_w\subseteq K_0`$ be the integral subgroup supported at $`w`$ and its conjugate, the subgroup of $`K_0`$ supported on $`\{w,\bar w\}`$. Since $`w`$ and $`\bar w`$ both lie outside $`S`$, the place $`w`$ lies outside $`S\cup\overline S`$, the conjugation closure of $`S`$. Apply [the inclusion of the local integral subgroup away from the level places and their conjugates](grh_max_compact_at_le_level_of.md) to the family of chosen places and the trivial subgroup of the product of its residue-field general linear groups. This gives $`K_w\subseteq K_D`$. Membership in $`U`$ gives $`\pi(k)\widetilde y=\widetilde y`$ for every $`k\in K_D`$, so the same equality holds on $`K_w`$. This is the fixed-space inclusion of fixed-vector submodules reversing subgroup inclusion and proves the spherical condition.

The common eigenspace $`\mathcal F_D^{\mathrm{eig}}(V,p)`$ is by definition the intersection of the eigenspaces of $`A_{v,i}`$ with scalars $`p(v,i)`$. Its membership condition gives the eigenspace equation at $`(w,i)`$ for each $`i\in\mathbb N`$. The hypotheses on $`w`$ say that $`w`$ [is split and off the level](../definitions/grh_is_split_off_level.md) of $`D`$, so by the definition of $`T_{w,i}`$ for $`D`$ the operator $`A_{w,i}`$ is the restriction of $`T^\pi_{w,i}`$ to $`U`$. This restriction is well-defined by split Hecke operators preserving the level of spherical vectors, using that every vector fixed by $`K_D`$ is fixed by $`K_w`$ and that $`K_D\subseteq K_0`$. Applying the inclusion of $`U`$ into the full form space to the eigenspace equation therefore gives

```math
T^\pi_{w,i}\widetilde y=p(w,i)\widetilde y
\qquad(i\in\mathbb N).
```

By the definitions of the [Hecke polynomial operator](../definitions/grh_hecke_poly_op.md) $`\mathcal H_{\pi,w}`$ and of the [evaluation of the Hecke polynomial](../definitions/grh_hecke_poly_eval.md), evaluating the operator polynomial at any $`X\in\mathbb C`$ gives the finite sum with indices $`0,\ldots,N`$ and coefficients $`(-X)^i q_w^{\binom{i}{2}}`$. Apply the sum to $`\widetilde y`$, substitute the last equation in each summand, and use distributivity of scalar multiplication over addition to factor out $`\widetilde y`$. This proves the displayed identity. Together with the fixed-space condition, this says exactly that $`\widetilde y`$ [is spherical](../definitions/grh_is_spherical_with.md) at $`w`$ with Hecke eigenvalues $`p(w,\cdot)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L145-L148)

```lean
/-- If y has Hecke eigensystem p on V, w ≠ w̄ and neither w nor w̄ is a chosen place, then y is
spherical at w and the Hecke polynomial at X acts on it by ∑_i (−X)^i q^{i(i−1)/2} p(w,i), q
the norm of w. -/
lemma Data.isSphericalWith_of_mem_eigenPart (hy : y ∈ D.eigenPart V p) (h : D.IsSplitOffLevel w) :
  IsSphericalWith (V.formRep _) h.1 (heckePolyEval D.RowIndex w (p ⟨w, ·⟩)) y.1 :=
  isSphericalWith_of_heckeSplit (levelSpace_anti (maxCompactAt_le_levelOf h.2) y.2)
  (by simpa [heckeOperator, h, Subtype.ext_iff] using (mem_iInf _).1 hy ⟨w, ·⟩)
```
