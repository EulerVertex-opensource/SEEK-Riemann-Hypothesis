---
type: lemma
title: "Transfer of vanishing of a Hecke eigensystem on good forms"
status: draft
source:
  kind: note
depends_on: [grh_det_hecke_on_good_eq, grh_commute_hecke_algebra_principal_rep, grh_exists_hecke_proj_eigen_part, grh_finite_eigen_part, grh_i_sup_eigen_part, grh_is_cusp_kernel_param_w, grh_is_open_level_of, grh_finite_level_space]
uses_definitions: [grh_good_forms, grh_hecke_on_good, grh_row_index, grh_space_2, grh_to_hc_param, grh_param_w, grh_hc_param_has_gap, grh_has_rigid_labels, grh_principal_forms, grh_principal_rep, grh_data_e0, grh_hecke_operator, grh_is_split_off_level, grh_data_hecke_algebra, grh_eigen_part, grh_type_kernel, grh_is_cusp_kernel, grh_data_h2, grh_level_of_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.goodForms_inf_eigenPart_eq_bot"
  module: "New.Trace.GoodFormTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodFormTransfer.lean"
  lines: "103-110"
  statement_hash: "32b6e6a229a3"
  proof_hash: "af6dae64afb5"
---

## Statement

Let $`P`$ be a parameter object and $`D`$ an admissible datum for $`P`$. Write $`I_{Y_0}`$ for the basis index set of the initial row Hermitian space $`Y_0`$ of $`D`$. Let $`s,s':I_{Y_0}\to\mathbb Z^\times`$, and let the following be Hermitian spaces with chosen adelic points

```math
V\text{ for }(E_D,I_{Y_0},s),\qquad V'\text{ for }(E_D,I_{Y_0},s').
```

Assume that, for every $`v`$, both doubled Harish–Chandra parameters

```math
l_W(v)\text{ for the signs }s,\qquad l_W(v)\text{ for the signs }s'
```

satisfy $`\mathrm{has\,gap}(h_D)`$. Assume also $`\mathrm{has\,rigid\,labels}_D(V)`$ and $`\mathrm{has\,rigid\,labels}_D(V')`$.

For either space $`W`$, write $`M_W=\mathcal F_D(W)`$ and define the complex subspaces

```math
G_W=\mathrm{im}\bigl(\mathrm{ext}_{\mathrm{alg}}(\rho_D^{\mathrm{pr}}(W))({e^{\mathrm{good}}}_0)\bigr),
```

```math
E_W(q)=\{y\in M_W:\ T_{W,x}y=q(x)y\text{ for every }x\in\Sigma_f(E_D)\times\mathbb N\},
```

where $`\bigl((u,i)\mapsto T_{u,i}\bigr)`$ denotes the Hecke-operator map attached to $`D`$, and $`T_{W,x}`$ is the endomorphism of $`M_W`$ given by the action of $`T_{u,i}`$ at $`W`$ for $`x=(u,i)`$. Here $`\mathrm{ext}_{\mathrm{alg}}(\rho_D^{\mathrm{pr}}(W))`$ is the algebra homomorphism obtained by extending $`\rho_D^{\mathrm{pr}}(W)`$ linearly to the group algebra. Thus $`G_W=\mathcal F_D^{\mathrm{good}}(W)`$ and $`E_W(q)=\mathcal F_D^{\mathrm{eig}}(W,q)`$. The indexing includes every finite place and every natural number, with the Hecke operator zero unless the place differs from its conjugate and neither place is chosen in $`D`$.

For every function $`q:\Sigma_f(E_D)\times\mathbb N\to\mathbb C`$, if

```math
G_{V'}\cap E_{V'}(q)=\{0\},
```

then

```math
G_V\cap E_V(q)=\{0\}.
```

## Proof

Fix $`q`$ and assume $`G_{V'}\cap E_{V'}(q)=\{0\}`$. For each $`W\in\{V,V'\}`$, [Lemma A.402](grh_is_cusp_kernel_param_w.md) uses the gap hypothesis for the signs of $`W`$ to show that the type kernel defining $`M_W`$ is a cusp kernel of order $`h_2(D)`$. The principal congruence subgroup at the chosen places is open by [Lemma A.148](grh_is_open_level_of.md). By [finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md), $`M_W`$ is finite-dimensional over $`\mathbb C`$, and hence so is its subspace $`G_W`$.

By [Lemma A.557](grh_finite_eigen_part.md), applied to the whole principal-form space of $`V'`$, the set

```math
F=\{d:\Sigma_f(E_D)\times\mathbb N\to\mathbb C\mid E_{V'}(d)\ne\{0\}\}
```

is finite. Apply [Lemma A.555](grh_exists_hecke_proj_eigen_part.md) to $`q`$ and this finite set. It gives an element $`\pi\in \mathcal{H}_D`$ whose action on every space $`W`$ satisfies, for $`d\in F\cup\{q\}`$ and $`y\in E_W(d)`$,

```math
\pi_Wy=\begin{cases}y,&d=q,\\0,&d\ne q\end{cases}.
```

In particular, the same element acts as the identity on $`E_V(q)`$.

We first show that $`\pi_{V'}(M_{V'})\subseteq E_{V'}(q)`$. For each $`d\in F`$, the action of $`\pi_{V'}`$ on $`E_{V'}(d)`$ has image in $`E_{V'}(q)`$. If $`d=q`$, it acts as the identity on that subspace. If $`d\ne q`$, its image is zero. By [Lemma A.558](grh_i_sup_eigen_part.md), the joint eigenspaces span $`M_{V'}`$. Omitting the zero eigenspaces does not change this span. Consequently, every vector of $`M_{V'}`$ is a finite sum of vectors from eigenspaces indexed by $`F`$. Linearity gives the asserted image inclusion.

Every Hecke-algebra element preserves $`G_{V'}`$ by [Definition A.560](../definitions/grh_hecke_on_good.md), which defines the Hecke action on good forms by restriction. Equivalently, apply the result [Hecke operators away from the chosen places commute with the principal-level representation](grh_commute_hecke_algebra_principal_rep.md) to $`{e^{\mathrm{good}}}_0`$. Thus, for $`z\in G_{V'}`$,

```math
\pi_{V'}z\in G_{V'}\cap E_{V'}(q)=\{0\}.
```

It follows that the action of $`1-\pi`$ on $`G_{V'}`$ is the identity.

Apply Proposition 4.16 of the paper to $`1-\pi`$, using the two rigid-label hypotheses. The resulting determinant equality is

```math
\det\bigl((1-\pi)_V|_{G_V}\bigr)
=\det\bigl((1-\pi)_{V'}|_{G_{V'}}\bigr)
=\det(I_{G_{V'}})=1.
```

Therefore $`(1-\pi)_V|_{G_V}`$ is invertible because its determinant is nonzero, and in particular has zero kernel. This also covers a zero-dimensional good-form space, whose identity has determinant $`1`$.

Finally, let $`y\in G_V\cap E_V(q)`$. The defining property of $`\pi`$ gives $`\pi_Vy=y`$, so

```math
(1-\pi)_Vy=y-\pi_Vy=0.
```

Since $`y\in G_V`$ and the restricted operator has zero kernel, $`y=0`$. This proves the claimed intersection is the zero subspace.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodFormTransfer.lean#L103-L110)

```lean
lemma goodForms_inf_eigenPart_eq_bot {q} (e : D.goodForms V' ⊓ D.eigenPart _ q = ⊥) :
  D.goodForms V ⊓ D.eigenPart V q = ⊥ := (D.exists_hecke_proj_eigenPart q
  (D.finite_eigenPart V' ⊤).toFinset).elim fun π h ↦ bot_unique fun y a ↦ congr($(ker_eq_bot'.1
  (equivOfDetNeZero _ (((D.det_heckeOnGood_eq o o' (1 - π)).trans (congrArg _ (a₂ := 1) (ext fun z ↦
  Subtype.ext (sub_eq_self.2 (e.le ⟨(D.heckeOnGood _ π z).2, mem_comap.1 (((iSup_ne_bot_subtype
  _).trans (iSup_eigenPart ..)).ge.trans (iSup_le fun d v a ↦ by
  simpa [h d, a, top_inf_eq, ite_mem] using (· ▸ a)) ⟨⟩)⟩))))).trans_ne (by simp))).ker ⟨y, a.1⟩
  (Subtype.ext (sub_eq_zero.2 (by simp [h q _ y a.2])))).1)
```
