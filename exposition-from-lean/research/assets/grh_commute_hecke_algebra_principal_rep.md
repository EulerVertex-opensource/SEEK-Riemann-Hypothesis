---
type: lemma
title: "Hecke operators away from the chosen places commute with the principal-level representation"
status: draft
source:
  kind: note
depends_on: [grh_lift_residue_mem_supported_on, grh_q_eq_g, grh_is_chosen_star_iff]
uses_definitions: [grh_data_hecke_algebra, grh_principal_rep, grh_level_rep, grh_parameters_2, grh_data_2, grh_row_index, grh_chosen_place, grh_data_chosen, grh_data_g, grh_space_2, grh_type_kernel, grh_param_w, grh_principal_forms, grh_lift_residue, grh_supported_on, grh_is_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.commute_heckeAlgebra_principalRep"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "169-173"
  statement_hash: "290c3cd582f5"
  proof_hash: "1676e330b457"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for the CM field of $`D`$, $`I_Y`$ for its [row index set](../definitions/grh_row_index.md), and $`C_D=\bigsqcup_{i\in\{0,1\}}\mathcal P_i`$, where $`\mathcal P_i`$ is the set of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$. For $`c\in C_D`$ let $`w(c)`$ be its [underlying finite place](../definitions/grh_data_chosen.md), write $`\mathbf w=(w(c))_{c\in C_D}`$, and let $`S=\{w(c):c\in C_D\}`$. Let $`\mathsf G=\prod_{c\in C_D}\mathrm{GL}_{I_Y}(k_{w(c)})`$ be the [product of general linear groups at the chosen places](../definitions/grh_data_g.md), where $`k_{w(c)}`$ is the residue field of the completion of $`E`$ at $`w(c)`$. Let $`H=G_f^S\le G_f(E,I_Y)`$ be the subgroup of the finite adelic unitary group trivial at every place in $`S`$.

Let $`s\colon I_Y\to\mathbb Z^\times`$ and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ on $`I_Y`$ with signs $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ indexed by $`I_Y\times I_Y`$ and an invertible adelic matrix $`X`$ with $`X^*J_{\mathbb A}X`$ equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite places. Write $`W_{s,V}=\mathcal A(V,e_{l_W,s})`$ for the complex space of forms of the type given by the [product kernel](../definitions/grh_type_kernel.md) $`e_{l_W,s}`$ of the [doubled row parameter](../definitions/grh_param_w.md) $`l_W`$, with finite right-translation action $`\pi_{s,V}=R_{V,e_{l_W,s}}`$. Let $`\mathcal F_D(V)\subseteq W_{s,V}`$ be the [principal forms](../definitions/grh_principal_forms.md), the subspace fixed by the kernel of reduction $`K_0(E,I_Y)\to\mathsf G`$ at the chosen places. Write $`\rho_{D,V}`$ for the [representation](../definitions/grh_principal_rep.md) of $`\mathsf G`$ on the principal forms $`\mathcal F_D(V)`$, and write $`\widehat\sigma`$ for the complex group-algebra extension of a representation $`\sigma`$.

For every $`p`$ in the [Hecke algebra away from the chosen places](../definitions/grh_data_hecke_algebra.md) $`\mathcal H_D`$ and every $`x\in\mathbb C[\mathsf G]`$, the following equality holds in $`\mathrm{End}_{\mathbb C}(\mathcal F_D(V))`$.

```math
p_{s,V}\circ\widehat\rho_{D,V}(x)=\widehat\rho_{D,V}(x)\circ p_{s,V}.
```

Here $`p_{s,V}`$ is the component of the family $`p`$ at $`(s,V)`$. Membership $`p\in\mathcal H_D`$ means there is one $`a\in\mathbb C[H]`$ such that for every sign function $`s'`$, every Hermitian space $`V'`$ with a chosen adelic point over $`E`$ on $`I_Y`$ with signs $`s'`$, and every $`y\in \mathcal F_D(V')`$, the image of $`p_{s',V'}(y)`$ in $`W_{s',V'}`$ equals $`\widehat{\pi_{s',V'}|_H}(a)y`$, with $`y`$ on the right viewed in $`W_{s',V'}`$.

## Proof

Choose a witness $`a\in\mathbb C[H]`$ for the membership $`p\in\mathcal H_D`$. Fix the given $`s`$ and $`V`$, and abbreviate $`\pi=\pi_{s,V}`$ and $`\rho=\rho_{D,V}`$. Let $`j\colon \mathcal F_D(V)\hookrightarrow W_{s,V}`$ denote the inclusion and set $`A=\widehat{\pi|_H}(a)`$. The witness identity gives $`j\circ p_{s,V}=A\circ j`$.

We first check that $`\mathbf w\colon C_D\to\Sigma_f`$ is injective and satisfies $`\overline{w(c_1)}\neq w(c_2)`$ for all $`c_1,c_2\in C_D`$. If $`c_1=(i_1,w_1)`$ and $`c_2=(i_2,w_2)`$ in $`C_D=\bigsqcup_{i\in\{0,1\}}\mathcal P_i`$ satisfy $`w(c_1)=w(c_2)`$, put $`w=w_1=w_2`$; then the prime ideal $`\mathfrak p_w`$ contains the images of both $`g_{i_1}`$ and $`g_{i_2}`$ in $`\mathcal O_E`$. By [the absolute norm of a finite place above a designated prime](grh_q_eq_g.md), the absolute norm $`q_w`$ equals both $`g_{i_1}`$ and $`g_{i_2}`$, so $`g_{i_1}=g_{i_2}`$; since $`g_0\neq g_1`$, this gives $`i_1=i_2`$ and hence $`c_1=c_2`$. Moreover, for any $`c_1=(i_1,w_1)\in C_D`$, we have $`\overline{\pi_G}\in\mathfrak p_{w_1}`$ and $`g_{i_1}\in\mathfrak p_{w_1}`$, so $`w_1`$ is a [chosen place](../definitions/grh_is_chosen.md) above $`g_{i_1}`$. By [conjugation interchanging chosen and unchosen places above each distinguished prime](grh_is_chosen_star_iff.md), $`\overline{w_1}`$ is not chosen, whereas $`w_2`$ is chosen for every $`c_2=(i_2,w_2)\in C_D`$; therefore $`\overline{w(c_1)}\neq w(c_2)`$.

Hence for each $`g\in\mathsf G`$, the [chosen lift](../definitions/grh_lift_residue.md) $`\widetilde g_{\mathbf w}\in K_0(E,I_Y)\subseteq G_f(E,I_Y)`$ of $`g`$ is defined, and by [the support property of the chosen residue lift](grh_lift_residue_mem_supported_on.md), $`\widetilde g_{\mathbf w}`$ belongs to the [subgroup](../definitions/grh_supported_on.md) $`G_{f,S}`$ of elements supported on $`S`$, meaning that $`(\widetilde g_{\mathbf w})_u=I`$ at every finite place $`u`$ with $`u\notin S`$ and $`\bar u\notin S`$. On the other hand, each $`h\in H=G_f^S`$ satisfies $`h_v=I`$ for all $`v\in S`$. Because $`h\in G_f(E,I_Y)`$ is unitary ($`h^*h=I`$, equivalently $`h=(h^{-1})^*`$), at every finite place $`u`$ the component $`h_{\bar u}`$ at the conjugate place $`\bar u`$ is the transpose of the matrix obtained by applying the conjugation isomorphism $`E_u\to E_{\bar u}`$ entrywise to $`(h_u)^{-1}`$; in particular, $`h_{\bar u}=I`$ if and only if $`h_u=I`$. Thus $`h_u=I`$ whenever $`u\in S`$ or $`\bar u\in S`$. Consequently, at every finite place $`u`$ of $`E`$, at least one of $`(\widetilde g_{\mathbf w})_u`$ and $`h_u`$ is $`I`$, so $`(\widetilde g_{\mathbf w})_u h_u=h_u(\widetilde g_{\mathbf w})_u`$. Since an element of $`G_f(E,I_Y)`$ is determined by its local components at all finite places, this gives $`\widetilde g_{\mathbf w}h=h\widetilde g_{\mathbf w}`$. Applying the representation $`\pi`$ gives $`\pi(\widetilde g_{\mathbf w})\pi(h)=\pi(h)\pi(\widetilde g_{\mathbf w})`$ as endomorphisms of $`W_{s,V}`$. By the expression of the group algebra action as a sum over the coefficient support,

```math
A=\sum_{h\in\mathrm{supp}(a)}a_h\,\pi(h),
```

where $`a_h`$ is the coefficient of $`h`$. Since composition is complex-linear in each factor, $`\pi(\widetilde g_{\mathbf w})`$ commutes with $`A`$.

The definitions of $`\rho_{D,V}`$ and of the [representation on a level space](../definitions/grh_level_rep.md) $`\rho^{\mathrm{lev}}_\phi`$ give $`j\circ\rho(g)=\pi(\widetilde g_{\mathbf w})\circ j`$. Consequently, for each $`y\in \mathcal F_D(V)`$,

```math
\begin{aligned}
j\bigl(p_{s,V}(\rho(g)y)\bigr)
 &= A\pi(\widetilde g_{\mathbf w})j(y)\\
 &= \pi(\widetilde g_{\mathbf w})A j(y)\\
 &= j\bigl(\rho(g)p_{s,V}(y)\bigr).
\end{aligned}
```

Injectivity of $`j`$ proves that $`p_{s,V}`$ commutes with $`\rho(g)`$ for every $`g\in\mathsf G`$. A second application of the same sum expression gives $`\widehat\rho(x)=\sum_{g\in\mathrm{supp}(x)}x_g\rho(g)`$. Distributing composition over this finite sum gives the asserted commutation for every $`x`$, including the empty sum when $`x=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L169-L173)

```lean
lemma Data.commute_heckeAlgebra_principalRep (p : D.heckeAlgebra) x :
  Commute (p.1 V) ((D.principalRep V).asAlgebraHom x) := p.2.elim fun a h ↦ by
  ext; simp [← h, asAlgebraHom_eq_sum_support, principalRep, levelRep]
  simp [← End.mul_apply,
    ((commute_supportedOn_trivialOn (liftResidue_mem_supportedOn _) _).map _).eq]
```
