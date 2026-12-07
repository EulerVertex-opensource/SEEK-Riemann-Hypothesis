---
type: lemma
title: "Containment of the good-lift image from Hecke eigenspaces and good tuple components"
status: draft
source:
  kind: note
depends_on: [grh_range_tuple_idem_le, grh_principal_rep_mem_eigen_part, grh_group_alg_action_aux_lift, grh_i_sup_eigen_part, grh_has_gap_param_w, grh_is_cusp_kernel_param_w, grh_is_open_level_of, grh_finite_level_space, grh_card_row_index, grh_class_number_le, grh_exists_common_hecke_rallis, grh_good_forms_mem_rapid_of_level, grh_inner_form_rep]
uses_definitions: [grh_lift_index, grh_good_forms, grh_good_tuple_families, grh_aux_lift, grh_good_lift, grh_data_e0, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_principal_forms, grh_space_w, grh_form_v, grh_aux_pair, grh_principal_rep, grh_row_index, grh_hecke_operator, grh_eigen_part, grh_group_alg_action, grh_tuple_idem, grh_param_w, grh_hc_param_has_gap, grh_data_h, grh_signs_w, grh_type_kernel, grh_is_cusp_kernel, grh_data_h2, grh_level_of_2, grh_cm_type_2, grh_data_e, grh_form_rep, grh_g_inf_2, grh_has_large_gap, grh_space_2, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.range_goodLift_le"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "75-82"
  statement_hash: "da468b6c0a29"
  proof_hash: "fbc66c3f98e6"
---

## Statement

Let $`P`$ be the parameter datum and $`D`$ an admissible datum for $`P`$ ([Definition A.373](../definitions/grh_data_2.md)). Fix $`\vartheta\in \mathrm{Tame}(D)`$ and $`j\in\mathbb N`$ with $`1\le j\le m_D`$. Write

```math
H=\mathcal F_D(W^{(D)}(j)),\qquad K=\mathcal F_V(O_D(\vartheta,j)),
```

and let $`L=\theta_D^{*}(\vartheta,j):H\to K`$ be the specified complex-linear auxiliary lift. Let $`\rho=\mathrm{ext}_{\mathrm{alg}}(\rho_D^{\mathrm{pr}}(W^{(D)}(j)))`$ denote the principal group-algebra action on $`H`$, and let $`\sigma`$ denote the group-algebra action on $`K`$ given by the auxiliary pair. Put

```math
C=\mathcal T^{\mathrm{good}},\qquad e_c=e^{\otimes}(I_{Y_0},c),\qquad e_0={e^{\mathrm{good}}}_0=\sum_{c\in C}e_c.
```

Here $`I_{Y_0}`$ is the finite basis index set of the initial row Hermitian space of $`D`$. Put

```math
G=\mathcal F_D^{\mathrm{good}}(W^{(D)}(j))=\mathrm{im}\rho(e_0).
```

For every function $`p:\Sigma_f(E_D)\times\mathbb N\to\mathbb C`$, define

```math
E_p=\mathcal F_D^{\mathrm{eig}}(W^{(D)}(j),p)
=\{y\in H:\ T_x y=p(x)y\text{ for every }x\in\Sigma_f(E_D)\times\mathbb N\},
```

where $`T_x`$ is the component on $`W^{(D)}(j)`$ of $`\bigl((u,i)\mapsto T_{u,i}\bigr)(x)`$. These operators include the zero operators prescribed by the definition outside the split places off the level. The index set is not restricted to those places.

Let $`N`$ be a complex-linear subspace of $`K`$. Suppose that, for every such function $`p`$, every $`y\in G\cap E_p`$, and every $`c\in C`$, one has

```math
Ly\in\mathrm{im}\sigma(e_c)\quad\Longrightarrow\quad Ly\in N.
```

Then

```math
\mathrm{im}(\theta_D^{*,\mathrm{good}}(\vartheta,j))=L(G)\subseteq N.
```

## Proof

Let $`F=L\circ\rho(e_0)\colon H\to K`$. Since $`G=\mathrm{im}\rho(e_0)`$ and the good lift is $`L`$ restricted to $`G`$ ([Definition A.562](../definitions/grh_good_lift.md)), its image is $`\mathrm{im}F`$. It suffices to show that the linear subspace $`F^{-1}(N)`$ is all of $`H`$.

Put $`E=E_D`$, $`n=I_{Y_0}`$, $`r=|n|=r_D`$, and $`\mathcal O=\mathcal O_E`$ ([Definitions A.351](../definitions/grh_data_e.md) and [A.311](../definitions/grh_row_index.md) and [Lemma A.312](grh_card_row_index.md)). For $`i\in\{0,1\}`$, let $`g_i`$ be the $`i`$-th level prime of $`D`$ and $`\mathcal P_i`$ its family of chosen places. By [Definition A.373](../definitions/grh_data_2.md), $`g_i`$ is a positive rational prime. The integral basis used in the proof of [Lemma A.21](grh_class_number_le.md) gives an isomorphism of additive groups

```math
\mathcal O/g_i\mathcal O\cong(\mathbb Z/g_i\mathbb Z)^{[E:\mathbb Q]}.
```

By the description of the chosen places in [Definition A.432](../definitions/grh_principal_forms.md), each $`v\in\mathcal P_i`$ corresponds to a prime ideal $`\mathfrak p_v`$ containing $`g_i\mathcal O`$. The map $`v\mapsto\mathfrak p_v/g_i\mathcal O`$ is injective, since taking the inverse image recovers $`\mathfrak p_v`$. The quotient ring is finite, so each $`\mathcal P_i`$ is finite, as is $`\mathcal I=\bigsqcup_{i\in\{0,1\}}\mathcal P_i`$.

Let $`w\colon\mathcal I\to\Sigma_f(E)`$ be the projection $`(i,v)\mapsto v`$ of [Definition A.432](../definitions/grh_principal_forms.md). The principal level defining $`H`$ is $`Q=K^{\mathrm{cong}}(w,\{1\})`$ ([Definitions A.432](../definitions/grh_principal_forms.md) and [A.146](../definitions/grh_level_of_2.md)), where $`\{1\}`$ is the trivial subgroup of $`\prod_{a\in\mathcal I}\mathrm{GL}_n(k_{w(a)})`$ and $`k_{w(a)}`$ is the residue field at $`w(a)`$. Since $`\mathcal I`$ and $`n`$ are finite, $`Q`$ is open in $`G_f(E,n)`$ by [Lemma A.148](grh_is_open_level_of.md).

Write $`V=W^{(D)}(j)=(J_V,x_V)`$, let $`s`$ be its sign function, and set $`S=\mathrm{diag}(s)`$. The Gram condition gives $`S`$ at each infinite place and the identity at the finite adeles ([Definitions A.430](../definitions/grh_space_w.md) and [A.120](../definitions/grh_space_2.md)). Use the chosen CM type of $`E`$ and write $`\Phi`$ for its infinite places and $`G_\infty=\prod_{\tau\in\Phi}U(S)`$ ([Definitions A.96](../definitions/grh_cm_type_2.md) and [A.150](../definitions/grh_g_inf_2.md)). The kernel defining $`H`$ is the product type kernel $`e`$ of the doubled row parameter $`l_W`$ for these signs ([Definitions A.432](../definitions/grh_principal_forms.md) and [A.152](../definitions/grh_type_kernel.md)). The weight-gap result for the lift-space signs, used in the proof of [Lemma A.431](grh_good_forms_mem_rapid_of_level.md), gives gap $`h_D`$ at every $`\tau\in\Phi`$. Here $`h_D=2h_2(D)`$ and $`h_2(D)=r^8\in\mathbb N`$ (Definition 2.13 of the paper and [Definition A.355](../definitions/grh_data_h2.md)). The admissible datum in the weight-gap result has the fields and conditions of [Definition A.373](../definitions/grh_data_2.md).

Write $`L_X`$ for the first logarithmic scale of $`D`$ and $`s_D`$ for its exponent. From $`s_D\le32L_X`$ and the power condition $`s_D=22(b+1)`$ for some $`b\in\mathbb N`$, we get $`L_X\ge11/16`$. The rank window in [Definition A.373](../definitions/grh_data_2.md) gives $`r\ge\exp(5L_X)\ge1+5L_X\ge71/16>4`$. In particular, $`n`$ is nonempty and $`r^5>4^5=1024>500`$. Thus $`500r^3\le r^8=h_2(D)`$ and

```math
500|n|^3+h_2(D)\le 2h_2(D)=h_D.
```

At every $`\tau\in\Phi`$, lowering the gap threshold preserves the injectivity of $`l_W(\tau)`$ and the parity condition that $`l_W(\tau)(a)+r-1`$ is even for every $`a\in n`$. For any $`a,b\in n`$ with $`s(a)\ne s(b)`$,

```math
|l_W(\tau)(a)-l_W(\tau)(b)|\ge 2h_D\ge 2(500|n|^3+h_2(D)).
```

These are the large-gap conditions relative to $`h_2(D)`$ ([Definitions A.577](../definitions/grh_hc_param_has_gap.md) and [A.578](../definitions/grh_has_large_gap.md)).

Let $`\mu_{\mathrm{cusp}}`$ and $`\mu_{\mathrm{conv}}`$ be the product measures on $`G_\infty`$ used for cusp kernels and form convolution, respectively ([Definition A.151](../definitions/grh_is_cusp_kernel.md) and the bounded automorphic form definition cited in the proof of [Lemma A.431](grh_good_forms_mem_rapid_of_level.md)). The product-kernel theorem cited in the proof of [Lemma A.402](grh_is_cusp_kernel_param_w.md) also uses the product of its Cayley-chart measures. The local formula for the compact-dual Haar measure is given in the proof of Theorem 8.29 of the paper. At each $`\tau`$, both local constructions use product Lebesgue measure $`dX`$ on the real matrix coordinates, with the same skew-Hermitian matrix $`\mathrm{sk}(X)`$ and the same denominator $`B(X)=I-\tfrac12 S^{-1}\mathrm{sk}(X)`$. On $`\Omega=\{X:\det B(X)\ne 0\}`$, both divide the Cayley density by the compact unitary volume given in Definition 8.37 of the paper and take the maximum with zero. The density relative to $`dX`$ is

```math
\max\!\left\{0,\frac{\bigl(|\det S|\,|\det B(X)|^2\bigr)^{-r}}
{\displaystyle\prod_{k=0}^{r-1}(2\pi^{k+1}/k!)}\right\}.
```

Both then push the restricted measure forward by $`X\mapsto 2B(X)^{-1}-I`$. The singular locus contributes zero to each pushforward. Thus the measures in the theorem, the cusp-kernel definition, and the form convolution agree on every local factor, and $`\mu_{\mathrm{cusp}}=\mu_{\mathrm{conv}}`$.

For $`l_\tau=l_W(\tau)`$ and $`\lambda_\tau=l_\tau/2`$, the theorem's local kernel and the factor defining $`e`$ both use the normalized Flensted–Jensen coefficient for $`\lambda_\tau`$ and the reciprocal of the integral of its squared modulus with respect to the same local measure. Hence their products agree by [Definition A.152](../definitions/grh_type_kernel.md) and the discrete-series kernel and formal degree formulas in the proof of Theorem 8.29 of the paper. Apply the product-kernel theorem with order $`h_2(D)`$ to this kernel using the large-gap conditions above. The theorem uses the product of the local matrix operator norms, as in [Definition A.151](../definitions/grh_is_cusp_kernel.md). Thus $`e`$ is a cusp kernel of order $`h_2(D)`$ for $`\mu_{\mathrm{cusp}}`$.

Take $`f\in H`$. In the ambient form space $`\mathcal A(V,e)`$ of [Definition A.158](../definitions/grh_form_rep.md), the function $`f`$ is bounded and continuous on $`G_\infty\times G_f(E,n)`$ and left invariant under the image of $`U(J_V)(E)`$ by $`\gamma\mapsto x_V^{-1}\iota(\gamma)x_V`$, with the adelic embedding $`\iota`$ applied entrywise, as in [Definition A.155](../definitions/grh_space_quot_measure.md). This is the rational subgroup in the fixed-level finiteness theorem used in the proof of [Lemma A.433](grh_exists_common_hecke_rallis.md). Also, $`f(g(1,q))=f(g)`$ for each $`q\in Q`$ by principal-level fixedness under finite right translation ([Definitions A.432](../definitions/grh_principal_forms.md) and [A.158](../definitions/grh_form_rep.md)). Since $`e`$ is integrable for $`\mu_{\mathrm{cusp}}`$, it is integrable for $`\mu_{\mathrm{conv}}`$. Hence the reproduction condition for $`f`$ gives, for every $`g\in G_\infty\times G_f(E,n)`$,

```math
\begin{aligned}
f(g)
&=\int_{G_\infty}e(u)f(g(u,1))\,d\mu_{\mathrm{conv}}(u)\\
&=\int_{G_\infty}e(u)f(g(u,1))\,d\mu_{\mathrm{cusp}}(u).
\end{aligned}
```

The integrand is integrable by boundedness of $`f`$ and integrability of $`e`$. Thus $`H`$ is a linear subspace of the space in the fixed-level finiteness theorem for $`V`$, $`e`$, and the open level $`Q`$, so $`\dim_{\mathbb C}H<\infty`$.

[Lemma A.558](grh_i_sup_eigen_part.md), applied to $`V`$, gives

```math
\bigvee_{p:\Sigma_f(E_D)\times\mathbb N\to\mathbb C}E_p=H.
```

Fix $`p`$ and $`y\in E_p`$. For each $`c\in C`$, put $`y_c=\rho(e_c)y`$. The principal representation extends to an algebra homomorphism on $`H`$, which carries the Petersson inner product inherited from the ambient forms ([Definitions A.434](../definitions/grh_principal_rep.md) and [A.435](../definitions/grh_good_forms.md) and the statement of [Lemma A.159](grh_inner_form_rep.md)). By [Lemma A.406](grh_range_tuple_idem_le.md), we have $`y_c\in\mathrm{im}\rho(e_c)\subseteq G`$. By [Lemma A.556](grh_principal_rep_mem_eigen_part.md), the principal group-algebra action preserves $`E_p`$, so $`y_c\in E_p`$. By the intertwining result for the auxiliary lift cited below,

```math
Ly_c=L(\rho(e_c)y)=\sigma(e_c)(Ly).
```

Hence $`Ly_c\in\mathrm{im}\sigma(e_c)`$, and the hypothesis at $`(p,y_c,c)`$ yields $`Ly_c\in N`$.

The good tuple set $`C`$ is finite by [Definition A.322](../definitions/grh_good_tuple_families.md). The defining sum for $`e_0`$ and linearity give

```math
F(y)=L(\rho(e_0)y)=\sum_{c\in C}Ly_c\in N.
```

The inclusion also holds for the empty sum, since $`0\in N`$. Therefore $`E_p\subseteq F^{-1}(N)`$ for all $`p`$, and their supremum gives $`F^{-1}(N)=H`$. It follows that $`\mathrm{im}(\theta_D^{*,\mathrm{good}}(\vartheta,j))=L(G)=\mathrm{im}F\subseteq N`$.

The proof in the formalization also uses the following results.

- [The auxiliary lift intertwines the group algebra actions](grh_group_alg_action_aux_lift.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L75-L82)

```lean
lemma Data.range_goodLift_le {ϑ} {j : D.LiftIndex} {N} (h : ∀ p, ∀ y ∈ D.goodForms _ ⊓ D.eigenPart _
  p, ∀ c ∈ D.goodTupleFamilies, D.auxLift ϑ j y ∈ (AuxPair.groupAlgAction _ (tupleIdem _ c)).range →
  D.auxLift ϑ j y ∈ N) : (D.goodLift ϑ j).range ≤ N := by
  erw [range_domRestrict, ← range_comp, range_le_iff_comap, eq_top_iff, ← iSup_eigenPart,
    iSup_le_iff]
  simp_intro p y a [e₀]
  exact sum_mem fun c k ↦ h p _ ⟨D.range_tupleIdem_le k ⟨y, rfl⟩,
    principalRep_mem_eigenPart _ _ a _⟩ c k ⟨_, (D.groupAlgAction_auxLift y).symm⟩
```
