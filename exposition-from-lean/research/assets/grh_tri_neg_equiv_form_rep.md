---
type: lemma
title: "Triangle negation equivalences intertwine finite adelic right translation"
status: draft
source:
  kind: note
depends_on: [grh_is_form_neg_iff_and_integral_neg]
uses_definitions: [grh_tri_neg_equiv, grh_form_neg_equiv, grh_parameters_2, grh_data_2, grh_grid_index, grh_grid_space, grh_grid_signs, grh_grid_param, grh_type_kernel, grh_g_neg, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.triNegEquiv_formRep"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "71-72"
  statement_hash: "4117794ae8c0"
  proof_hash: "8fd6de726bc0"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`z\in\{\mathrm{false},\mathrm{true}\}`$. Let $`E`$ be the CM field of $`D`$ and let $`N=I_z(0,0)`$ be the [index set of the grid node](../definitions/grh_grid_index.md) $`(z,0,0)`$. For $`i\in\mathbb N`$, write $`V_i=V^{(i)}_z(0,0)`$ for the [Hermitian space at the grid node](../definitions/grh_grid_space.md) with offset $`i`$, $`s_i=\epsilon^{i}_{z,0,0}`$ for its [signs](../definitions/grh_grid_signs.md), and $`\ell_i=l^{i}_{z,0,0}`$ for the [doubled Harish–Chandra parameter](../definitions/grh_grid_param.md). Let $`F_i=\mathcal A(V_i,e_{\ell_i,s_i})`$ be the complex space of forms at this node, with $`e_{\ell_i,s_i}`$ the [type kernel](../definitions/grh_type_kernel.md). Write $`R_i=R_{V_i,e_{\ell_i,s_i}}`$ for its finite adelic right-translation representation and $`y\mapsto y^{(i)}`$, $`F_0\to F_i`$, for the complex-linear [isometric transport of triangle forms](../definitions/grh_tri_neg_equiv.md).

For every $`k\in G_f(E,N)`$, every $`y\in F_0`$, and every $`i\in\mathbb N`$,
```math
\bigl(R_0(k)y\bigr)^{(i)}=R_i(k)\,y^{(i)}.
```
Here $`G_f(E,N)`$ is the group of invertible $`N\times N`$ matrices over the finite adeles of $`E`$ satisfying $`k^*k=1`$.

## Proof

The index set $`N`$ is the same at every stage, since $`i`$ varies the offset of the grid space and the grid coordinates stay at $`(0,0)`$. By the defining recursion of $`y\mapsto y^{(i)}`$, $`y^{(0)}=y`$ and $`y^{(i+1)}=\bigl(y^{(i)}\bigr)^{-}`$, where $`F\mapsto F^{-}`$, $`F_i\to F_{i+1}`$, is the [isometric equivalence of forms on a space and its opposite](../definitions/grh_form_neg_equiv.md) in the successor step. The recursion for the grid spaces gives $`V_{i+1}=V_i^{-}`$ at these coordinates.

Let $`\nu_i\colon g\mapsto g^-`$ be the [identification of the adelic group](../definitions/grh_g_neg.md) for $`s_i`$ with the group for the opposite signs. The definition of $`F\mapsto F^-`$ gives $`F^-(g)=F(\nu_i^{-1}(g))`$ on underlying functions. Indeed, [automorphic forms and quotient integrals under reversal of signs](grh_is_form_neg_iff_and_integral_neg.md) identifies the form subspaces under pullback by $`\nu_i`$, and $`F\mapsto F^-`$ is the inverse of that pullback. By its product definition, $`\nu_i`$ is the identity on the finite factor and sends $`(1,k)`$ to $`(1,k)`$. Thus, for any $`f\in F_i`$ and any $`g`$ in the target adelic group, the right-translation formula $`(R_{V,e}(a)F)(g)=F(g(1,a))`$ gives
```math
\begin{aligned}
\bigl(R_i(k)f\bigr)^{-}(g)
  &= f\bigl(\nu_i^{-1}(g)(1,k)\bigr)\\
  &= f\bigl(\nu_i^{-1}(g(1,k))\bigr)\\
  &= \bigl(R_{i+1}(k)f^{-}\bigr)(g).
\end{aligned}
```
The middle equality uses multiplicativity of $`\nu_i^{-1}`$. Equality of the underlying functions gives equality of forms.

Fix $`k`$ and $`y`$ and induct on $`i`$. At $`i=0`$ the identity follows from $`y^{(0)}=y`$. In the successor step, apply $`F\mapsto F^-`$ to the induction hypothesis and use the single-step identity just proved with $`f=y^{(i)}`$. This yields
```math
\begin{aligned}
\bigl(R_0(k)y\bigr)^{(i+1)}
  &= \Bigl(\bigl(R_0(k)y\bigr)^{(i)}\Bigr)^{-}\\
  &= \bigl(R_i(k)\,y^{(i)}\bigr)^{-}\\
  &= R_{i+1}(k)\,y^{(i+1)}.
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleArrows.lean#L71-L72)

```lean
lemma triNegEquiv_formRep k y : ∀ i, D.triNegEquiv z i (formRep _ _ k y) =
  formRep _ _ k (D.triNegEquiv z i y) := Nat.rec rfl fun _ ↦ congrArg (formNegEquiv ..)
```
