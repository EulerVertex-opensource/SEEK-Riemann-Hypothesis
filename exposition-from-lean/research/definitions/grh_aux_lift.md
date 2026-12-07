---
type: definition
title: "Adjoint auxiliary theta lift"
status: draft
depends_on: [grh_principal_forms, grh_space_w, grh_aux_pair, grh_data_tame_char, grh_form_v, grh_aux_pair_theta, grh_space_form, grh_weyl_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.auxLift"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "226-227"
  statement_hash: "b2d2d80c983a"
  proof_hash: "c96502e52cdf"
uses_definitions: [grh_space_petersson, grh_inner_at]
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$, and any $`j\in\mathbb N`$, we write $`\theta_{\vartheta,j}^{*}`$ for the auxiliary lift: the complex-linear adjoint of the map selected by the [realization of the auxiliary theta lift in the space of principal-level forms](../assets/grh_exists_theta_to_principal_forms.md).

Let $`W_j`$ be the [signed diagonal space](grh_space_w.md) at stage $`j`$, let $`H_j=\mathcal F_D(W_j)`$ be its space of [forms fixed by the principal level at the chosen places](grh_principal_forms.md), let $`O=O_{\vartheta,j}`$ be the [auxiliary pair attached](grh_aux_pair.md) to $`\vartheta`$ and $`j`$, and let $`A_{\vartheta,j}=\mathcal F_V`$ be the space of [algebraic forms at auxiliary level](grh_form_v.md) of $`O`$. Equip $`H_j`$ with the restriction of the [Petersson product](grh_space_petersson.md) for $`W_j`$. Equip $`A_{\vartheta,j}`$ with the [level-form pairing](grh_inner_at.md) at the identity automorphism of $`\mathbb C`$, equivalently the class sum at the auxiliary level of the pointwise Weyl Gram pairing. Let $`L_{\vartheta,j}:A_{\vartheta,j}\to_{\mathbb C}H_j`$ be the selected witness of
```math
\exists L:A_{\vartheta,j}\to_{\mathbb C}H_j,\quad
(1\le j\le m)\Longrightarrow
\forall\Xi\in A_{\vartheta,j},\quad
L\Xi=\theta_O(\Xi)\ \text{as functions},
```
where $`m`$ is the number of theta lifts of $`D`$, $`\theta_O`$ is the [auxiliary theta map](grh_aux_pair_theta.md) of $`O`$, and the equality compares the underlying functions, forgetting the two membership conditions that define $`H_j`$. Define
```math
\theta_{\vartheta,j}^{*}
:=L_{\vartheta,j}^{*}:H_j\longrightarrow_{\mathbb C}A_{\vartheta,j}.
```
Here $`L_{\vartheta,j}^{*}`$ is the adjoint of $`L_{\vartheta,j}`$, characterized by
```math
\langle L_{\vartheta,j}\Xi,f\rangle_{H_j}
=\langle\Xi,L_{\vartheta,j}^{*}f\rangle_{A_{\vartheta,j}}
\qquad(\Xi\in A_{\vartheta,j},\ f\in H_j),
```
with inner products conjugate-linear in the first argument and complex-linear in the second. The definition applies to every natural number $`j`$; outside $`1\le j\le m`$, the witness condition imposes no theta-lift identity.

Existence, uniqueness, and complex linearity of $`L_{\vartheta,j}^{*}`$ hold for every $`j\in\mathbb N`$ for the following reasons.

1. *Finite-dimensionality of $`A_{\vartheta,j}`$.* Let $`E`$ be the CM number field of $`D`$, let $`n_V`$ be the finite basis index set of the standard definite Hermitian space $`V_j=I_{n_V}`$ of $`O`$ (namely $`I_Y\sqcup\{0,\dots,t-1\}`$ in the notation of $`O`$ [↗](grh_aux_pair.md)), let $`G_f=U(I_{n_V})(\mathbb A_{E,f})`$, let $`\Gamma_f\le G_f`$ be the finite adelic image of $`\Gamma=U(I_{n_V})(E)`$, and let $`K_0\le G_f`$ be the stabilizer of the standard integral lattice. By the definitions of $`O`$ [↗](grh_aux_pair.md) and $`A_{\vartheta,j}`$ [↗](grh_form_v.md), the level-places datum of $`O`$ has finite chosen and twist index sets $`M`$ and $`Q`$, assigning an injective conjugate-apart family of finite places $`(w_i)_{i\in M\sqcup Q}`$, and the auxiliary congruence level $`K=\{k\in K_0:\mathrm{red}(k)\in H\}`$ is cut out by the auxiliary reduction subgroup $`H\le\prod_{i\in M\sqcup Q}\mathrm{GL}_{n_V}(k_{w_i})`$. Since $`n_V`$ and $`M\sqcup Q`$ are finite, part 7 of [cutoffs, finite quotient volume, and adelic level subgroups](../assets/grh_adelic_cutoff_finite_volume_level.md) shows that $`K`$ is a level subgroup of $`G_f`$. Because all signs of $`V_j=I_{n_V}`$ are $`+1`$, part 6 of the same lemma shows that $`(\Gamma_f,K)`$ has finite type: the double-coset set $`\Gamma_f\backslash G_f/K`$ is finite, and every stabilizer $`\Gamma_f\cap gKg^{-1}`$ ($`g\in G_f`$) is finite and nonempty (as it contains $`1`$), hence of positive integer order. Choose a representative $`g_c\in G_f`$ for each $`c\in\Gamma_f\backslash G_f/K`$. The coefficient space $`C_{\kappa_O}=\mathbb C^{I_{n_V,\kappa_O}}`$ is finite-dimensional over $`\mathbb C`$, because by the definition of the [Weyl index set](grh_weyl_index.md), $`I_{n_V,\kappa_O}=\prod_{\tau\in V_E^\infty}\mathcal T^{\mathrm{std}}(n_V,|n_V|,\kappa_O(\tau))`$ is a finite product (over the finite set $`V_E^\infty`$ of infinite places of the number field $`E`$) of finite sets of chosen standard fillings. Consider the complex-linear evaluation map

   $`\displaystyle \mathrm{ev}\colon A_{\vartheta,j}\longrightarrow\prod_{c\in\Gamma_f\backslash G_f/K}C_{\kappa_O}, \qquad \Xi\longmapsto\bigl(\Xi(g_c)\bigr)_c.`$

   If $`\mathrm{ev}(\Xi)=0`$, then every $`g\in G_f`$ lies in some double coset $`c=\Gamma_f g_c K`$, so $`g=\gamma_f g_c k`$ for some $`\gamma\in\Gamma`$ and $`k\in K`$, and the right and left transformation laws defining $`A_{\vartheta,j}`$ [↗](grh_form_v.md) give

   $`\displaystyle \Xi(g)=\Xi(\gamma_f g_c k)=\bar\chi_O(\mathrm{red}(k))\,\rho^{I_{n_V}}_{\kappa_O,e_O}(\gamma)\bigl(\Xi(g_c)\bigr)=0,`$

   since $`\rho^{I_{n_V}}_{\kappa_O,e_O}(\gamma)`$ is linear on $`C_{\kappa_O}`$. Thus $`\mathrm{ev}`$ is injective into a finite-dimensional complex vector space, so $`A_{\vartheta,j}`$ is finite-dimensional over $`\mathbb C`$.

2. *Inner-product structure on $`A_{\vartheta,j}`$ and sesquilinearity on $`H_j`$.* Applying the [class-sum formula for the automorphism-twisted pairing of level forms](../assets/grh_inner_at_eq_std_class_sum.md) at the identity automorphism of $`\mathbb C`$ yields, for all $`\Xi,\Xi'\in A_{\vartheta,j}`$,

   $`\displaystyle \langle\Xi,\Xi'\rangle_{A_{\vartheta,j}} =\sum_{c\in\Gamma_f\backslash G_f/K} \frac{\overline{\Xi(g_c)}^{\mathsf T}G_{n_V,\kappa_O}\,\Xi'(g_c)} {|\Gamma_f\cap g_cKg_c^{-1}|},`$

   where $`G_{n_V,\kappa_O}`$ is the integer Weyl Gram matrix for $`(n_V,\kappa_O)`$ viewed over $`\mathbb C`$. By [positive definiteness of the complex Weyl Gram matrix](../assets/grh_weyl_gram_pos_def.md) (applied with the finite set $`V_E^\infty`$ and constant family of finite row sets $`\tau\mapsto n_V`$), $`G_{n_V,\kappa_O}`$ is Hermitian and $`\overline{\xi}^{\mathsf T}G_{n_V,\kappa_O}\xi`$ is real and strictly positive for every nonzero $`\xi\in C_{\kappa_O}`$. Since the sum is finite and every weight $`|\Gamma_f\cap g_cKg_c^{-1}|^{-1}`$ is a strictly positive real number, $`\langle\cdot,\cdot\rangle_{A_{\vartheta,j}}`$ is conjugate-linear in the first argument, complex-linear in the second, Hermitian ($`\overline{\langle\Xi',\Xi\rangle_{A_{\vartheta,j}}}=\langle\Xi,\Xi'\rangle_{A_{\vartheta,j}}`$), and nonnegative ($`\langle\Xi,\Xi\rangle_{A_{\vartheta,j}}\in[0,\infty)`$). If $`\langle\Xi,\Xi\rangle_{A_{\vartheta,j}}=0`$, then every nonnegative summand vanishes, so positive definiteness of $`G_{n_V,\kappa_O}`$ and positivity of the weights force $`\Xi(g_c)=0`$ for all $`c\in\Gamma_f\backslash G_f/K`$, whence $`\Xi=0`$ by injectivity of $`\mathrm{ev}`$. Thus $`\langle\cdot,\cdot\rangle_{A_{\vartheta,j}}`$ is a positive-definite Hermitian inner product on the finite-dimensional space $`A_{\vartheta,j}`$. On the codomain side, $`H_j=\mathcal F_D(W_j)`$ is a complex linear subspace of the [space of forms of type](grh_space_form.md) $`e`$ on $`W_j`$ (where $`e`$ is the product discrete-series kernel defining $`H_j`$ [↗](grh_principal_forms.md)), whose Petersson pairing is a complex inner product (conjugate-linear in the first argument and complex-linear in the second); hence its restriction $`\langle\cdot,\cdot\rangle_{H_j}`$ is a complex inner product, and in particular is sesquilinear.

3. *Finite-dimensional Riesz representation and complex linearity.* Since $`A_{\vartheta,j}`$ is a finite-dimensional complex inner product space, Gram–Schmidt orthogonalization yields an orthonormal basis $`(e_1,\dots,e_d)`$ of $`A_{\vartheta,j}`$ (empty if $`d=0`$), so every $`\Xi\in A_{\vartheta,j}`$ expands as $`\Xi=\sum_{i=1}^d\langle e_i,\Xi\rangle_{A_{\vartheta,j}}\,e_i`$. Fix $`f\in H_j`$ and set

   $`\displaystyle v_f:=\sum_{i=1}^d\langle L_{\vartheta,j}e_i,f\rangle_{H_j}\,e_i\in A_{\vartheta,j}.`$

   By complex linearity of $`L_{\vartheta,j}`$, sesquilinearity of both pairings, and orthonormality of $`(e_i)`$, every $`\Xi\in A_{\vartheta,j}`$ satisfies

   $`\displaystyle \langle\Xi,v_f\rangle_{A_{\vartheta,j}} =\sum_{i=1}^d\overline{\langle e_i,\Xi\rangle_{A_{\vartheta,j}}}\,\langle e_i,v_f\rangle_{A_{\vartheta,j}} =\sum_{i=1}^d\overline{\langle e_i,\Xi\rangle_{A_{\vartheta,j}}}\,\langle L_{\vartheta,j}e_i,f\rangle_{H_j} =\left\langle L_{\vartheta,j}\!\left(\sum_{i=1}^d\langle e_i,\Xi\rangle_{A_{\vartheta,j}}\,e_i\right),f\right\rangle_{H_j} =\langle L_{\vartheta,j}\Xi,f\rangle_{H_j}.`$

   If $`v,v'\in A_{\vartheta,j}`$ both satisfy $`\langle\Xi,v\rangle_{A_{\vartheta,j}}=\langle L_{\vartheta,j}\Xi,f\rangle_{H_j}=\langle\Xi,v'\rangle_{A_{\vartheta,j}}`$ for all $`\Xi\in A_{\vartheta,j}`$, then taking $`\Xi=v-v'`$ gives $`\langle v-v',v-v'\rangle_{A_{\vartheta,j}}=0`$, whence $`v=v'`$ by positive definiteness. Thus $`L_{\vartheta,j}^{*}f:=v_f`$ is the unique element of $`A_{\vartheta,j}`$ representing the conjugate-linear functional $`\Xi\mapsto\langle L_{\vartheta,j}\Xi,f\rangle_{H_j}`$. Finally, for any $`f_1,f_2\in H_j`$ and $`c\in\mathbb C`$, complex linearity of both pairings in the second argument gives

   $`\displaystyle \langle\Xi,L_{\vartheta,j}^{*}(cf_1+f_2)\rangle_{A_{\vartheta,j}} =\langle L_{\vartheta,j}\Xi,cf_1+f_2\rangle_{H_j} =c\,\langle L_{\vartheta,j}\Xi,f_1\rangle_{H_j}+\langle L_{\vartheta,j}\Xi,f_2\rangle_{H_j} =\langle\Xi,c\,L_{\vartheta,j}^{*}f_1+L_{\vartheta,j}^{*}f_2\rangle_{A_{\vartheta,j}}`$

   for all $`\Xi\in A_{\vartheta,j}`$, so uniqueness yields $`L_{\vartheta,j}^{*}(cf_1+f_2)=c\,L_{\vartheta,j}^{*}f_1+L_{\vartheta,j}^{*}f_2`$. Hence $`L_{\vartheta,j}^{*}\colon H_j\to_{\mathbb C}A_{\vartheta,j}`$ is a well-defined, uniquely determined complex-linear map (equivalently characterized by $`\langle L_{\vartheta,j}^{*}f,\Xi\rangle_{A_{\vartheta,j}}=\langle f,L_{\vartheta,j}\Xi\rangle_{H_j}`$ via Hermitian symmetry).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L226-L227)

```lean
noncomputable def Data.auxLift : D.principalForms (D.spaceW j) →ₗ[ℂ] (D.auxPair ϑ j).FormV :=
  (exists_theta_to_principalForms ..).choose.adjoint
```
