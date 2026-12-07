---
type: lemma
title: "Adjointness for the lift of the trivial character"
status: draft
source:
  kind: note
depends_on: [grh_trivial_lift_eq_std_class_sum_translate, grh_theta_pair_weil_fock_datum, grh_inner_at_eq_std_class_sum, grh_weyl_gram_is_symm, lib_finite_class_number]
uses_definitions: [grh_l_value_data, grh_l_value_data_aux_pair, grh_trivial_lift, grh_aux_pair_theta, grh_form_v, grh_inner_at, grh_l_value_data_chosen_level, grh_std_class_sum, grh_class_sum, grh_kernel_form, grh_level_of_2, grh_aux_pair_level_group, grh_weyl_index, grh_weyl_gram_over, grh_gram_form, grh_pair_theta_kernel, grh_space_theta, grh_fock_datum, grh_conj_kernel, grh_pair_theta, grh_conj_weyl_rep, grh_level_form, grh_aux_level]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "LValueData.inner_trivialLift"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "211-213"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a Weil datum $`\mathcal W_E`$, let $`n`$ be a finite index set, and let $`\mathcal X`$ be a [level, jet, and character datum](../definitions/grh_l_value_data.md) over $`E`$ indexed by $`n`$. Write $`O=O_{\mathcal X}`$ for its [auxiliary pair](../definitions/grh_l_value_data_aux_pair.md), whose source space is the standard definite line $`I_1`$ and whose target space is $`I_n`$. Write $`\Xi`$ for the [class-sum lift of the trivial character](../definitions/grh_trivial_lift.md) and $`\theta_O`$ for the [theta transform](../definitions/grh_aux_pair_theta.md) of $`O`$. Equip the space $`\mathcal F_V`$ of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) with its complex inner product $`\langle\cdot,\cdot\rangle`$, the [index-normalized twisted pairing](../definitions/grh_inner_at.md) $`\langle\cdot,\cdot\rangle_\sigma`$ for $`\sigma`$ the identity of $`\mathbb C`$, conjugate-linear in the first variable.

Let $`G_f=G_f(E,\{*\})`$ be the finite adelic unitary group of the one-point index set, and let $`K_{\mathrm{chosen}}\le G_f`$ be the [principal congruence subgroup at the chosen places](../definitions/grh_l_value_data_chosen_level.md) of $`\mathcal X`$. Then for every $`g\in G_f`$ and every $`y\in\mathcal F_V`$,

```math
\langle\Xi,y\rangle=\sum_{c\in\Gamma_{I_1,f}\backslash G_f/K_{\mathrm{chosen}}}\frac{(\theta_O y)(1,g_cg)}{\#\Gamma_c},
```

the [class sum for the standard definite space](../definitions/grh_std_class_sum.md) at level $`K_{\mathrm{chosen}}`$ of the function $`u\mapsto(\theta_O y)(1,ug)`$. Here $`1`$ is the identity of the archimedean unitary group of $`I_1`$, $`g_c`$ is the fixed representative of the double coset $`c`$, and $`\Gamma_c=\Gamma_{I_1,f}\cap g_cK_{\mathrm{chosen}}g_c^{-1}`$, with the conventions of the class sum.

## Proof

Fix $`g\in G_f`$ and $`y\in\mathcal F_V`$. Write $`\Gamma=\Gamma_{I_1,f}`$, $`K=K_{\mathrm{chosen}}`$, $`C=\Gamma\backslash G_f/K`$, and for $`u\in G_f`$ let $`f(u)=K_{\mathcal X,u}\in\mathcal F_V`$ be the [kernel form](../definitions/grh_kernel_form.md) at $`u`$. For a function $`F\colon G_f\to W`$ with values in a $`\mathbb Q`$-vector space $`W`$, write $`\Sigma(F)`$ for the [class sum](../definitions/grh_std_class_sum.md) at level $`K`$. By [its definition](../definitions/grh_class_sum.md) this is $`\Sigma(F)=\sum^{\mathrm f}_{c\in C}a_c^{-1}\cdot F(g_c)`$, where $`a_c=\#\Gamma_c\in\mathbb N`$, viewed in $`\mathbb Q`$ with $`0^{-1}=0`$.

1. **The double coset space is finite.** By [its definition](../definitions/grh_l_value_data_chosen_level.md), $`K`$ is the [congruence level subgroup](../definitions/grh_level_of_2.md) attached to the finitely many chosen places and the trivial subgroup of the residue groups. So $`K`$ is an open compact subgroup of $`G_f`$, the finite adelic points of the unitary group of $`I_1`$, and $`\Gamma`$ is the image of its rational points. By [the finiteness of class numbers](../library/borel_finiteness_properties/assets/lib_finite_class_number.md), $`C`$ is finite. The same input gives finite type of $`(\Gamma,K)`$ in step 2 of the proof of [the translation lemma for the trivial lift](grh_trivial_lift_eq_std_class_sum_translate.md). Hence, for every $`W`$ and $`F`$, the finite-support sum defining $`\Sigma(F)`$ is the ordinary finite sum $`\sum_{c\in C}a_c^{-1}\cdot F(g_c)`$: a family indexed by a finite set has finite support, and its finite-support sum is the sum of all its terms.

2. **Translate the lift.** By [the translation lemma for the trivial lift](grh_trivial_lift_eq_std_class_sum_translate.md), applied to our $`g`$,

   $`\displaystyle \Xi=\Sigma\bigl(u\mapsto f(ug)\bigr)=\sum_{c\in C}a_c^{-1}\cdot f(g_cg).`$

3. **Pull the inner product inside the class sum.** Let $`L\colon\mathcal F_V\to\mathbb C`$, $`L(v)=\langle v,y\rangle`$. The inner product is conjugate-linear in its first variable, so $`L`$ is additive: $`L(v+v')=L(v)+L(v')`$ and $`L(0)=0`$. An additive map between $`\mathbb Q`$-vector spaces is $`\mathbb Q`$-linear. Indeed, it is $`\mathbb Z`$-linear, and for $`q=p/N`$ with $`p\in\mathbb Z`$, $`N\in\mathbb Z_{>0}`$ we get $`N\,L(qv)=L(Nqv)=L(pv)=p\,L(v)`$, so $`L(qv)=q\,L(v)`$. In particular $`L(a_c^{-1}\cdot v)=a_c^{-1}L(v)`$, including when $`a_c^{-1}=0`$. Applying $`L`$ to the finite sum of step 2 and using additivity and $`\mathbb Q`$-linearity term by term gives

   $`\displaystyle \langle\Xi,y\rangle=L(\Xi)=\sum_{c\in C}a_c^{-1}\,L\bigl(f(g_cg)\bigr)=\sum_{c\in C}a_c^{-1}\,\bigl\langle K_{\mathcal X,g_cg},y\bigr\rangle .`$

   Here $`\mathbb Q`$ acts on $`\mathbb C`$ by its usual scalar action, that is, by multiplication.

4. **Identify each term with a theta value.** We prove the following claim.

   **Claim 4.** For every $`g'\in G_f`$,

   $`\displaystyle \bigl\langle K_{\mathcal X,g'},y\bigr\rangle=(\theta_Oy)(1,g'),`$

   where $`1`$ is the identity of $`G_\infty(E,\varepsilon_O)`$.

   *Proof of Claim 4.* Write $`G'_f=G_f(E,n)`$ for the finite adelic unitary group of $`I_n`$, $`\Gamma'=\Gamma_{I_n,f}`$ for the image of its rational points, $`K_O\le G'_f`$ for the [level group](../definitions/grh_aux_pair_level_group.md) of $`O`$, and $`D=\Gamma'\backslash G'_f/K_O`$, with the fixed representatives $`h_d`$ ($`d\in D`$) and the weights $`b_d=\#(\Gamma'\cap h_dK_Oh_d^{-1})`$, inverted in $`\mathbb Q`$ with $`0^{-1}=0`$. Write $`\kappa=\kappa_O`$, $`I=I_{n,\kappa}`$ for the [Weyl index set](../definitions/grh_weyl_index.md), $`G_{n,\kappa}`$ for the [Weyl Gram matrix](../definitions/grh_weyl_gram_over.md) over $`\mathbb C`$, and $`\langle\xi,\zeta\rangle_G=\xi^*G_{n,\kappa}\zeta`$ for the [Gram form](../definitions/grh_gram_form.md) on $`\mathbb C^I`$. Let $`H=\mathrm{Hom}(I_1,I_n)`$, $`\omega`$ the representation of the [theta kernel](../definitions/grh_pair_theta_kernel.md) of $`O`$, $`\theta_H`$ the [theta functional](../definitions/grh_space_theta.md) of $`H`$, and $`\phi_O`$ the [Fock datum](../definitions/grh_fock_datum.md) of $`O`$.

   (a) *Unfold the theta transform.* By [the definition](../definitions/grh_aux_pair_theta.md) of $`\theta_O`$, with the [conjugated theta kernel](../definitions/grh_conj_kernel.md) and the [theta kernel for the pair](../definitions/grh_pair_theta.md) written out, at the point $`(1,g')\in G(E,\varepsilon_O)`$,

   $`\displaystyle (\theta_Oy)(1,g')=\sum^{\mathrm{fin}}_{d\in D}b_d^{-1}\cdot\overline{\theta_H\Bigl(\omega\bigl((1,g'),(1,h_d)\bigr)\,\phi_O\bigl(\overline{y(h_d)}\bigr)\Bigr)} .`$

   (b) *Each theta value is a Gram pairing.* By [the theta values of translated Fock data](grh_theta_pair_weil_fock_datum.md), applied with archimedean source point $`x=1`$, $`\eta=\overline{y(h_d)}`$, archimedean target point the identity of $`G_\infty(E,1_n)`$, finite points $`g'`$ and $`h_d`$,

   $`\displaystyle \theta_H\Bigl(\omega\bigl((1,g'),(1,h_d)\bigr)\,\phi_O\bigl(\overline{y(h_d)}\bigr)\Bigr)=\bigl\langle y(h_d),\ \overline\rho_{\kappa,e_O}(1)\,K_{\mathcal X,g'}(h_d)\bigr\rangle_G=\bigl\langle y(h_d),K_{\mathcal X,g'}(h_d)\bigr\rangle_G .`$

   Here the conjugate of $`\overline{y(h_d)}`$ is $`y(h_d)`$, the inverse of the identity is the identity, and the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e_O}`$ is a monoid homomorphism, so it sends the identity to the identity operator.

   (c) *Conjugate symmetry of the Gram form.* For $`\xi,\zeta\in\mathbb C^I`$ we have $`\overline{\langle\xi,\zeta\rangle_G}=\langle\zeta,\xi\rangle_G`$. Indeed the entries of $`G_{n,\kappa}`$ are images of integers, hence real, and $`G_{n,\kappa}`$ is symmetric by [the symmetry of the Weyl Gram matrix](grh_weyl_gram_is_symm.md); so

   $`\displaystyle \overline{\sum_{i,j\in I}\overline{\xi_i}\,(G_{n,\kappa})_{ij}\,\zeta_j}=\sum_{i,j\in I}\xi_i\,(G_{n,\kappa})_{ij}\,\overline{\zeta_j}=\sum_{i,j\in I}\overline{\zeta_j}\,(G_{n,\kappa})_{ji}\,\xi_i=\langle\zeta,\xi\rangle_G .`$

   Since the rational weight $`b_d^{-1}`$ is real, it commutes with complex conjugation. Combining (a), (b) and (c),

   $`\displaystyle (\theta_Oy)(1,g')=\sum^{\mathrm{fin}}_{d\in D}b_d^{-1}\cdot\bigl\langle K_{\mathcal X,g'}(h_d),\,y(h_d)\bigr\rangle_G .`$

   (d) *Unfold the inner product.* The space $`\mathcal F_V`$ is the space of [level forms](../definitions/grh_level_form.md) for the level places of $`O`$, the [auxiliary level subgroup](../definitions/grh_aux_level.md), the auxiliary level character and the weight $`(\kappa_O,e_O)`$; the associated congruence level subgroup of the standard lattice stabilizer is $`K_O`$, by the definition of the level group. By [the class-sum formula for the twisted pairing](grh_inner_at_eq_std_class_sum.md) with $`\sigma=\mathrm{id}`$, $`\varphi=K_{\mathcal X,g'}`$ and $`\varphi'=y`$,

   $`\displaystyle \bigl\langle K_{\mathcal X,g'},y\bigr\rangle=\sum^{\mathrm{fin}}_{d\in D}b_d^{-1}\cdot\overline{K_{\mathcal X,g'}(h_d)}^{\mathsf T}G_{n,\kappa}\,y(h_d)=\sum^{\mathrm{fin}}_{d\in D}b_d^{-1}\cdot\bigl\langle K_{\mathcal X,g'}(h_d),\,y(h_d)\bigr\rangle_G ,`$

   the [class sum](../definitions/grh_std_class_sum.md) at level $`K_O`$, with the same representatives and weights.

   (e) The finite-support sums in (c) and (d) are over the same index set $`D`$ of families that agree term by term, so they are equal. This proves Claim 4. $`\square`$

   Applying Claim 4 with $`g'=g_cg`$ gives

   $`\displaystyle \bigl\langle K_{\mathcal X,g_cg},y\bigr\rangle=(\theta_Oy)(1,g_cg)\qquad(c\in C).`$

5. **Conclusion.** Substituting step 4 into step 3,

   $`\displaystyle \langle\Xi,y\rangle=\sum_{c\in C}a_c^{-1}\,(\theta_Oy)(1,g_cg).`$

   By step 1, with $`W=\mathbb C`$ and $`F(u)=(\theta_Oy)(1,ug)`$, the right side is $`\Sigma(F)`$. This is the class sum $`\sum_{c\in\Gamma_{I_1,f}\backslash G_f/K_{\mathrm{chosen}}}(\theta_Oy)(1,g_cg)/\#\Gamma_c`$ for the standard definite space at level $`K_{\mathrm{chosen}}`$, written with its conventions. This is the claim.

The step that matters is step 2. The trivial lift is defined as the class sum of $`u\mapsto K_{\mathcal X,u}`$, and the translation lemma lets one sum $`u\mapsto K_{\mathcal X,ug}`$ instead. After that, the inner product commutes with the finite rational-weighted sum, and each term is a theta value.

## Formalization

```lean
/-- Adjointness: for a form Ξ' and a finite point z of U(I₁), the inner product of
`LValueData.trivialLift` with Ξ' is the class sum over U(I₁), at principal level at the places of M,
of u ↦ (θΞ')(1, uz), θ the descent `AuxPair.θ`. -/
lemma LValueData.inner_trivialLift g y : inner ℂ X.trivialLift y = stdClassSum X.chosenLevel
  (X.auxPair.θ y ⟨1, · * g⟩)
```
