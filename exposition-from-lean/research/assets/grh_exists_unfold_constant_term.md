---
type: lemma
title: "Unfolding the constant term of a unitary theta lift along an isotropic line"
status: draft
source:
  kind: note
depends_on: [grh_rat_embed_mul_vec_vec_at_point, grh_vec_at_point_injective, grh_integral_orbit_measure_iwasawa, grh_volume_map_mul_mul_adele, grh_mem_gamma_iff_range, grh_mat_rat_embed, grh_map_j, grh_map_j_inv, grh_const_term_at_smul_k, grh_const_term_at_eq_integral, grh_integral_tsum_orbit, grh_rat_embed_injective, grh_has_sum_const_term_at, grh_space_witt, grh_gap_theta_term_rat_embed_mul, grh_gap_source_term_levi, grh_gap_hom_target_zero_term_pair_weil, grh_levi_conj_radical_elt, grh_splitting_iwasawa, grh_is_valuation_pair_ohat, grh_gap_exists_is_primitive_matrix_mul, grh_exists_eq_radical_elt_mul_levi, grh_exists_has_fund_domain_to_adele, grh_big_cell_measurable_and_conv_sfinite, grh_measure_preserving_haar_u, grh_exists_is_compact_finite_part, grh_is_mul_right_invariant_of_finite_covolume, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_pair_weil, grh_line_term, grh_line_levi, grh_space_quot_measure, grh_const_term_at, grh_space_gamma, grh_to_adele_2, grh_a, grh_std_form_2, grh_splitting_levi, grh_rat_map, grh_rat_embed, grh_weil_data, grh_space_2, grh_subgroup_qms, grh_aut_char, grh_hom_target, grh_theta_term, grh_line_radical, grh_g_mat, grh_radical_measure, grh_upsilon_u1, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_unfold_constant_term"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "77-158"
  statement_hash: "6f48a5c6efef"
  proof_hash: "c29a7349833c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A=\mathbb A_E`$ and write $`\iota`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) $`E\to\mathbb A`$, also applied entrywise to matrices and on units. Let $`n,n',r,r'`$ be finite index sets with sign functions $`s,s',t,t'`$ into $`\mathbb Z^\times`$, respectively. Take [Hermitian spaces with adelic frames](../definitions/grh_space_2.md) $`W,W',V,V'`$ for the corresponding index sets and signs. Each space $`S`$ has a rational Gram matrix $`J_S`$ and an invertible adelic frame $`x_S`$ such that $`x_S^*\iota(J_S)x_S`$ is the standard form for its signs, given by the diagonal sign matrix at every infinite place and the identity at the finite places. Fix one-column splittings $`A`$ of $`W'`$ over $`W`$ and $`X`$ of $`V'`$ over $`V`$. In each splitting the columns $`k,l`$ have Gram norm zero and satisfy $`l^*Jk=1`$. The embedding of the smaller space is isometric and orthogonal to both columns, and the larger dimension exceeds the smaller dimension by two.

Write $`G_S`$ for the adelic unitary group in the standard coordinates of $`S`$, and $`\Gamma_S`$ for the image of its rational unitary group under $`\gamma\mapsto x_S^{-1}\iota(\gamma) x_S`$. For a discrete subgroup $`D`$ and an ambient measure $`\rho`$, let $`\beta_D\rho`$ denote the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md). This is the measure on the ambient group obtained by weighting $`\rho`$ by the chosen cutoff for the left action of $`D`$ with counting measure. Write $`\mu_S`$ for the [quotient measure](../definitions/grh_space_quot_measure.md) of $`S`$, namely $`\beta_{\Gamma_S}\mathrm{vol}_{G_S}`$ for the prescribed group volume. Put $`K=K_\infty K_0\subseteq G_{V'}`$, the maximal compact subgroup, and $`P=E^\times\subseteq\mathbb A^\times`$, the principal ideles. The archimedean factors of $`K`$ are the intersections of the sign-form unitary groups with the ordinary compact unitary groups, and the finite factor stabilizes the standard integral adelic lattice. The subgroup $`P`$ is the image of $`E^\times`$ in $`\mathbb A^\times`$. Set

```math
\nu=\bigl(\beta_P\eta_{\mathbb A^\times}\otimes\mu_V\bigr)\otimes\eta_K
```

on $`(\mathbb A^\times\times G_V)\times K`$, where $`\eta_{\mathbb A^\times}`$ and $`\eta_K`$ are the fixed Haar measures on $`\mathbb A^\times`$ and $`K`$.

There exists a real $`c\ne0`$ such that the following holds for every $`a,b\in\widehat{[U(1)]}`$, $`f\in\mathcal S(\mathrm{Hom}(W',V'))`$, and $`g\in G_{W'}`$. Here $`\widehat{[U(1)]}`$ consists of [continuous circle-valued characters of the norm-one adeles trivial on rational points](../definitions/grh_aut_char.md), and $`\mathcal S`$ is the specified Banach model of the adelic Heisenberg representation. Set

```math
F(h)=\omega_{a,b}(g,h)f\qquad(h\in G_{V'}).
```

The [pair Weil action](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ on $`\mathcal S(\mathrm{Hom}(W',V'))`$ is the action for $`Y\mapsto hYg^{-1}`$ twisted by $`a(\det h)b(\det g)^{-1}`$. Write $`\mathsf m_X`$ for the [Levi homomorphism for the isotropic line](../definitions/grh_line_levi.md) of $`X`$, so $`\mathsf m_X(\tau,u)`$ acts by $`\tau^{-1}`$ on the line of $`k_X`$ and by $`u`$ on the $`V`$ component in standard coordinates. With $`\theta_{W,V}`$ the theta functional on $`\mathcal S(\mathrm{Hom}(W,V))`$, put

```math
\Theta((\tau,u),\kappa)=|\tau|_{\mathbb A}^{\,|r|+1}
\sum_{\xi\in E^\times}'\theta_{W,V}\!\left(L^{\mathrm{true}}_{A,X}(\iota(\xi))\bigl(F(\mathsf m_X(\tau,u)\kappa)\bigr)\right).
```

The branch $`\beta=\mathrm{true}`$ of the [line-term operator](../definitions/grh_line_term.md) $`L^\beta_{A,X}`$ takes the mixed-model source term for $`A`$ at $`\iota(\xi)\tilde k_X`$ and then the zero term for the [induced target splitting](../definitions/grh_hom_target.md) $`\mathrm{Hom}(W,X)`$. Here $`\tilde k_X=x_{V'}^{-1}\iota(k_X)`$. The factor $`|\tau|_{\mathbb A}`$ is the idèle module, the product of the squared complex absolute values at infinity and the finite local norms.

For an $`r'\times1`$ rational column $`y`$ and $`v\in\mathcal S(\mathrm{Hom}(W',V'))`$, let $`\mathrm{CT}_A(y,v)`$ be the [constant-term contribution](../definitions/grh_const_term_at.md). If $`y^*J_{V'}y=0`$, this is the normalized average of the [theta kernel term](../definitions/grh_theta_term.md) $`\theta^A_{1,1}(y;\mathsf n_A(z,0),1)`$, for the target $`V'`$, trivial characters and datum $`v`$, in the adelic $`n\times1`$ matrix variable $`z`$, with the counting-cutoff measure for the diagonally embedded rational matrices. Here $`\mathsf n_A`$ is the [radical element](../definitions/grh_line_radical.md). If $`y^*J_{V'}y\ne0`$, it is zero. For $`x\in E^{r'}`$, write $`[x]`$ for its one-column matrix. If $`\mathrm{CT}_A(0,F(h))=0`$ for every $`h\in G_{V'}`$ and $`\Theta`$ is Bochner integrable with respect to $`\nu`$, then

```math
\int_{G_{V'}}\sum_{x\in E^{r'}}' \mathrm{CT}_A([x],F(h))\,d\mu_{V'}(h)
=c\int_{(\mathbb A^\times\times G_V)\times K}\Theta(p)\,d\nu(p),
```

where $`c`$ acts as a complex scalar. The Bochner integrals and primed unconditional sums use items 16 and 17, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Put $`G=G_{V'}`$, $`M=\mathbb A^\times\times G_V`$, $`d=|r|`$, and $`\mathsf m=\mathsf m_X`$. Let $`k_0=k_X`$ be the rational isotropic column of $`X`$ and put $`L_0=Ek_0`$. The identity $`l_X^*J_{V'}k_X=1`$ implies $`k_0\ne0`$. Let $`S`$ be the image in $`G`$ of the stabilizer of $`L_0`$ in the rational unitary group of $`V'`$. For a rational unitary element $`\gamma`$, write $`\underline\gamma=x_{V'}^{-1}\iota(\gamma)x_{V'}`$ for its image under the [rational unitary embedding](../definitions/grh_rat_embed.md). By [equivariance of adelic vector coordinates](grh_rat_embed_mul_vec_vec_at_point.md), the action of $`\underline\gamma`$ on the adelic image of a rational vector is the adelic image of the action of $`\gamma`$. The embedding of vectors is [injective](grh_vec_at_point_injective.md). Since a rational automorphism preserves $`L_0`$ exactly when it sends $`k_0`$ to a nonzero rational multiple of itself, an element of $`\Gamma_{V'}`$ lies in $`S`$ exactly when it acts on $`\tilde k_X`$ by $`\iota(\xi)`$ for some $`\xi\in E^\times`$. In $`\mathbb A=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the nonempty finite set of infinite places of $`E`$ with chosen complex embeddings $`\Phi_w`$ and $`\widehat{\mathcal O}_E=\prod_{v\nmid\infty}\mathcal O_{E,v}\subseteq\mathbb A_{E,f}`$ is the open compact subring of integral finite adeles, the open neighborhood $`\{z\in\mathbb C^{V_E^\infty}:\max_{w\in V_E^\infty}|z_w|<1\}\times\widehat{\mathcal O}_E`$ of $`0`$ meets $`\iota(E)`$ only at $`0`$: if $`\iota(a)`$ lies in this set, then $`a\in E\cap\widehat{\mathcal O}_E=\mathcal O_E`$ is an algebraic integer whose norm $`N_{E/\mathbb Q}(a)=\prod_{w\in V_E^\infty}|\Phi_w(a)|^2`$ is a rational integer strictly less than $`1`$, forcing $`a=0`$. Thus $`\iota(E)`$ is a discrete additive subgroup of the Hausdorff group $`\mathbb A`$, hence also closed (if $`U_0`$ is a symmetric open neighborhood of $`0`$ with $`(U_0+U_0)\cap\iota(E)=\{0\}`$, then every translate $`x+U_0`$ contains at most one element of $`\iota(E)`$). For every finite index set $`m`$, the product $`\iota(\mathrm{Mat}_{m\times m}(E))=\iota(E)^{m\times m}`$ is therefore closed and discrete in $`\mathrm{Mat}_{m\times m}(\mathbb A)`$. For any Hermitian space $`U`$ of index set $`m`$ with adelic frame $`x_U`$, viewing $`g\in G_U`$ via its [adelic matrix](../definitions/grh_g_mat.md), the map $`g\mapsto x_U g x_U^{-1}`$ from $`G_U`$ into $`\mathrm{Mat}_{m\times m}(\mathbb A)`$ is continuous and injective, and by [the entrywise rationality criterion](grh_mem_gamma_iff_range.md) its preimage of $`\iota(\mathrm{Mat}_{m\times m}(E))`$ is $`\Gamma_U`$. Hence $`\Gamma_U`$ is closed and discrete in $`G_U`$, and every subgroup of $`\Gamma_U`$—in particular $`S`$—is discrete.

Write $`\tilde k,\tilde\ell,\tilde\iota`$ for the adelic frames of $`X`$ in standard coordinates and $`\tilde k^\vee,\tilde\ell^\vee,\tilde\iota^\vee`$ for its coordinate maps. The coordinate maps extract their respective components. An element of $`G`$ is identified with its [adelic matrix](../definitions/grh_g_mat.md). Let $`\epsilon`$ be the standard form of $`V`$, let $`B=\mathrm{Mat}_{r\times1}(\mathbb A)`$, and let $`H`$ be the additive group of self-adjoint $`1\times1`$ adelic matrices. Write $`\pi(b)=(b+b^*)/2`$ and let $`R(v,b)`$ be the radical element of $`X`$ at the standard coordinates $`(v,b)`$. In the adelic formulas, $`j`$ denotes the image of the Weil datum $`j\in E`$. It is nonzero by its positive imaginary part at the chosen infinite embeddings and satisfies $`j^*=-j`$. Applying the defining matrix of $`R`$ to the three frames gives

```math
\begin{aligned}
R(v,b)\tilde k&=\tilde k,\\
R(v,b)\tilde\iota&=\tilde\iota+\tilde k v^*\epsilon,\\
R(v,b)\tilde\ell&=\tilde\ell-\tilde\iota v-\tilde k\bigl(j^{-1}\pi(b)+\tfrac12v^*\epsilon v\bigr).
\end{aligned}
```

The formula for the radical element gives $`R(v,b)=R(v,\pi(b))`$. On $`B\times H`$, the continuous map $`e(v,b)=R(v,b)`$ has the continuous left inverse on $`G`$

```math
y\longmapsto\bigl(-\tilde\iota^\vee y\tilde\ell,\ \pi(-j \tilde k^\vee y\tilde\ell)\bigr).
```

The first entry extracts $`v`$. The second projects $`b+\tfrac12jv^*\epsilon v`$ to $`b`$ because $`v^*\epsilon v`$ is self-adjoint and $`j^*=-j`$. The image $`N`$ of $`e`$ is closed, since it is the fixed-point set in the Hausdorff group $`G`$ of the continuous map obtained by composing the left inverse with $`e`$. Thus $`e`$ is a homeomorphism onto $`N`$. The identity is $`R(0,0)`$, and the multiplication and inversion formulas for radical elements give the group law and inverse in these coordinates:

```math
(v,b)(v',b')=\bigl(v+v',b+\pi(jv^*\epsilon v')+b'\bigr),\qquad (v,b)^{-1}=(-v,-b).
```

In particular, $`N`$ is a subgroup. The additive subgroup $`H`$ is closed as the fixed-point set of the continuous adjoint on the Hausdorff adelic scalar space, so it is locally compact. Choose an additive Haar measure $`\eta_H`$ on $`H`$ and give $`N`$ the measure $`\lambda=e_*(\mathrm{vol}_B\otimes\eta_H)`$, where $`\mathrm{vol}_B`$ is the product measure on $`B`$ with the designated additive Haar measure on $`\mathbb A`$ in each entry, as in the [adelic column pushforward formula](grh_volume_map_mul_mul_adele.md). The product measure is finite on compact sets and positive on nonempty open sets, since the projections of a compact set are compact and each nonempty open set contains a nonempty open rectangle. The homeomorphism transfers these properties to $`\lambda`$. In the group law above, left translation by $`(v,b)`$ translates $`b'`$ by $`b+\pi(jv^*\epsilon v')`$ at fixed $`v'`$, and translates $`v'`$ by $`v`$. Tonelli and translation invariance in each additive variable show that the product measure is invariant under this change of variables. Hence $`\lambda`$ is Haar measure on $`N`$.

For $`m=(\tau,u)\in M`$, let $`a_0`$ denote the one-by-one matrix with entry $`\tau^{-1}`$. The [formula for Levi conjugation of radical elements](grh_levi_conj_radical_elt.md) expresses conjugation by $`\mathsf m(m)`$ on $`N`$ in product coordinates as

```math
(v,b)\longmapsto\bigl(u\,v a_0^*,\ a_0 b a_0^*\bigr).
```

The pushforward of $`\mathrm{vol}_B`$ under the first map scales it by $`(|\det u|_{\mathbb A}|\det(a_0^*)|_{\mathbb A}^{d})^{-1}`$ by the [pushforward formula for two-sided multiplication on adelic columns](grh_volume_map_mul_mul_adele.md). The determinant of $`u`$ is unitary, so its idelic module is one. Also $`\det(a_0^*)=(\det a_0)^*`$ and the idelic module is invariant under the involution, so $`|\det(a_0^*)|_{\mathbb A}=|\tau|_{\mathbb A}^{-1}`$. For the second map, the self-adjoint congruence formula gives $`C_*\eta_H=|\det a_0|_{\mathbb A}^{-1}\eta_H`$ for $`C(b)=a_0 b a_0^*`$. To see this, let $`s>0`$ satisfy $`C_*\eta_H=s\eta_H`$. Such an $`s`$ exists by uniqueness of additive Haar measure, since $`C`$ is a continuous additive automorphism of $`H`$. On $`H\times H`$, the map $`C\times C`$ therefore scales the product measure by $`s^2`$. The additive homeomorphism

```math
(p,q)\longmapsto \tfrac12(p+j^{-1}q),\qquad z\longmapsto (z+z^*,jz+(jz)^*)\quad\text{in the inverse direction},
```

identifies $`H\times H`$ with the full adelic scalar space and intertwines $`C\times C`$ with $`z\mapsto a_0 z a_0^*`$. It carries $`\eta_H\otimes\eta_H`$ to a positive multiple of the full additive Haar measure, so the pushforward factor there is also $`s^2`$. The [adelic column formula](grh_volume_map_mul_mul_adele.md) with one row and invertible multipliers $`a_0,a_0^*`$ gives $`s^2=|\det a_0|_{\mathbb A}^{-1}|\det(a_0^*)|_{\mathbb A}^{-1}=|\det a_0|_{\mathbb A}^{-2}`$. Taking the positive square root gives $`s=|\det a_0|_{\mathbb A}^{-1}=|\tau|_{\mathbb A}`$. Taking the product gives, for every nonnegative measurable $`\varphi`$ on $`G`$,

```math
\int_N\varphi(\mathsf m(m)n\mathsf m(m)^{-1})\,d\lambda(n)
= w(m)\int_N\varphi(n)\,d\lambda(n),\qquad w(\tau,u)=|\tau|_{\mathbb A}^{d+1}.
```

The weight is positive and continuous. The map $`\mathsf m`$ is a homomorphism by definition and continuous by the Levi matrix formula and continuity via matrix entries. Apply the [Iwasawa decomposition along a splitting](grh_splitting_iwasawa.md) to $`X`$, with its single frame column and weight zero. Its compact subgroup is precisely $`K`$: it preserves the ordinary Hermitian norm at infinity and the standard integral lattice at the finite places. Indeed, for $`y\in G`$ the two columns $`\tilde k`$ and $`y^{-1}\tilde k`$ are isotropic and have left inverses $`\tilde k^\vee`$ and $`\tilde k^\vee y`$. At each infinite place, after normalization to unit length, their positive and negative components have equal respective norms, so a unitary transformation on each sign subspace carries the first normalized column to the second. At the finite adeles, the [valuation-pair property of the integral adeles](grh_is_valuation_pair_ohat.md) and the [primitive-frame lemma](grh_gap_exists_is_primitive_matrix_mul.md) let us rescale each column by a finite idele so that both the column and a left inverse are integral. Both rescaled columns have Gram matrix zero for the identity form. The integral Witt theorem used in the splitting decomposition therefore carries one to the other by a unitary lattice automorphism. Its field hypothesis holds because the Weil datum supplies a primitive $`5040`$th root of unity. Combining the finite and infinite transformations gives $`\kappa_0\in K`$ with $`y\kappa_0\tilde k=\tilde k a_0`$ for an invertible one-by-one adelic matrix $`a_0`$. The [factorization of a frame stabilizer](grh_exists_eq_radical_elt_mul_levi.md) applied to this frame identity gives $`y\kappa_0=R(v,b)\,m_X(a_0,u)`$ for some $`\kappa_0\in K`$, where $`m_X`$ is the [Levi homomorphism of the splitting](../definitions/grh_splitting_levi.md). Every invertible one-by-one matrix is a scalar, so $`m_X(a_0,u)=\mathsf m((\det a_0)^{-1},u)`$. Multiplying by $`\kappa_0^{-1}`$ gives $`G=N\mathsf m(M)K`$. If $`\mathsf m(\tau,u)\in N`$, its action on $`\tilde k`$ gives $`\tau^{-1}=1`$ after applying $`\tilde k^\vee`$. Applying $`\tilde\iota^\vee`$ to its action on $`\tilde\iota`$ gives $`u=1`$, since every element of $`N`$ has $`\tilde\iota^\vee n\tilde\iota=1`$. This proves $`\mathsf m(m)\in N\Rightarrow m=1`$.

Use the inclusion $`D=P\times\Gamma_V\hookrightarrow M`$ as the rational Levi parameters, and put

```math
\rho_M=\eta_{\mathbb A^\times}\otimes\mathrm{vol}_{G_V},\qquad
\alpha=\beta_P\eta_{\mathbb A^\times}\otimes\mu_V.
```

The inclusion is injective. The subgroup $`P=\iota(E^\times)`$ is discrete in $`\mathbb A^\times`$ because the continuous injection $`\mathbb A^\times\to\mathbb A`$ sends $`P`$ into the discrete subset $`\iota(E)`$, and $`\Gamma_V`$ is discrete in $`G_V`$ by the general discreteness established above; both are also countable, as images of units and matrices over the countable field $`E`$. The ambient Haar measures are sigma-finite on the second-countable locally compact Hausdorff groups $`\mathbb A^\times`$ and $`G_V`$, so by part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) the chosen counting cutoffs for $`P\le\mathbb A^\times`$ and $`\Gamma_V\le G_V`$ satisfy the unit-sum identity along every orbit. Each counting cutoff has value at most one because its translates sum to one and include the identity translate. Thus the cutoff measures and their product $`\alpha`$ are sigma-finite. For each nonnegative measurable $`\varphi`$ on $`M`$, apply the unfolding of a nonnegative integral against the orbit measure in the two factors with the corresponding counting measures and Haar measures. The orbit integrals for counting measure are sums, and Tonelli for nonnegative functions combines the two sums and the two integrals to give

```math
\int_M\varphi(m)\,d\rho_M(m)
=\int_M\sum_{\delta\in D}\varphi(\delta m)\,d\alpha(m).
```

For $`\delta=(\iota(\xi),\underline\gamma)\in D`$, the Levi matrix in the rational splitting basis $`(k_X,i_X,\ell_X)`$ has diagonal blocks $`\xi^{-1}`$, $`\gamma`$, and $`\xi^*`$. Thus $`\mathsf m(\delta)`$ is the image of a rational unitary transformation preserving $`L_0`$, so it lies in $`S`$. Conversely, take $`y=\underline\gamma\in S`$, with action $`\iota(\xi)`$ on $`\tilde k`$ for $`\xi\in E^\times`$. The same [frame-stabilizer factorization](grh_exists_eq_radical_elt_mul_levi.md) now applies with line block $`\iota(\xi)`$ and gives

```math
y=n\mathsf m(\iota(\xi)^{-1},u),\qquad n\in N,\qquad u=\tilde\iota^\vee y\tilde\iota.
```

Write $`i=i_X`$. The definitions of $`\tilde\iota`$ and $`\tilde\iota^\vee`$ and the frame Gram relations give

```math
\tilde\iota=x_{V'}^{-1}\iota(i) x_V,\qquad \tilde\iota^\vee=x_V^{-1}\iota(J_V^{-1}i^*J_{V'})x_{V'}.
```

For the second identity, substitute $`\tilde\iota`$ into $`\tilde\iota^\vee=\epsilon \tilde\iota^*J_{t',\mathbb A}`$, with $`J_{t',\mathbb A}`$ the [standard form](../definitions/grh_std_form_2.md), and use the Gram relations for $`x_V`$ and $`x_{V'}`$, with $`\epsilon^{-1}=\epsilon`$. Since $`y=x_{V'}^{-1}\iota(\gamma) x_{V'}`$, substitution now gives

```math
x_V u x_V^{-1}=\iota(J_V^{-1}i^*J_{V'}\gamma i).
```

The [entrywise rationality criterion for membership](grh_mem_gamma_iff_range.md) in $`\Gamma_V`$ implies $`u\in\Gamma_V`$. Hence $`y\mathsf m(\iota(\xi),u^{-1})=n\in N`$, with $`(\iota(\xi),u^{-1})\in D`$. To prove cocompactness, take the compact set $`C\subset\mathbb A`$ from the [additive adelic fundamental-domain lemma](grh_exists_has_fund_domain_to_adele.md), applicable since $`E`$ is totally complex with the chosen embeddings. Its rational translates cover $`\mathbb A`$. Write $`E^+=\{h\in E:h^*=h\}`$. Since $`\pi`$ fixes $`H`$ and $`\pi(\iota(z))=\iota((z+z^*)/2)`$, we have $`H=\iota(E^+)+\pi(C)`$.

For $`a\in E^r`$ put $`v_a=x_V^{-1}\iota(a)`$. For $`h\in E^+`$, the element $`e(v_a,\iota(h))`$ has rational entries in the rational splitting basis $`(k_X,i_X,\ell_X)`$. Indeed, in the displayed radical action the complementary column is $`a`$ in this basis, and the Gram relation gives $`v_a^*\epsilon x_V^{-1}=\iota(a^*J_V)`$ and $`v_a^*\epsilon v_a=\iota(a^*J_Va)`$. The remaining central coefficient is $`\iota(j^{-1}h+\tfrac12 a^*J_Va)`$. The [entrywise rationality criterion](grh_mem_gamma_iff_range.md) therefore puts this element in $`\Gamma_{V'}`$. It fixes $`\tilde k`$, so it belongs to $`S\cap N`$.

Given $`e(v,b)\in N`$, choose $`a`$ entrywise so that $`\iota(a)+x_Vv\in C^r`$. Left multiplication by $`e(v_a,0)`$ moves the first coordinate into $`x_V^{-1}C^r`$ and changes the second to $`b_1=b+\pi(jv_a^*\epsilon v)\in H`$. Choose $`h\in E^+`$ so that $`\iota(h)+b_1\in\pi(C)`$. Left multiplication by $`e(0,\iota(h))`$ adds $`\iota(h)`$ to the second coordinate and fixes the first. Both multipliers lie in $`S\cap N`$. Thus every orbit meets $`e(x_V^{-1}C^r\times\pi(C))`$, a compact subset of $`N`$ by continuity of $`e`$, $`\pi`$, and multiplication by $`x_V^{-1}`$.

Apply [integration against the orbit measure in Iwasawa coordinates](grh_integral_orbit_measure_iwasawa.md) with discrete subgroup $`S`$, radical $`N`$, Levi map $`\mathsf m`$, weight $`w`$, and measure $`\alpha`$. The adelic groups and the ideles are locally compact Polish groups with their Borel structures. For the unitary groups one can use their closed matrix realization. For the ideles one uses the closed realization by pairs $`(x,y)`$ of adeles with $`xy=1`$, where the topology records both the idele and its inverse. The subgroup $`K`$ is compact. The Haar measures for this application are $`\mathrm{vol}_G`$, $`\rho_M`$, $`\eta_K`$, and $`\lambda`$. At each infinite place the sign matrix is a Hermitian involution, so [preservation of Haar measure under two-sided multiplication](grh_measure_preserving_haar_u.md) applies to right translation with left multiplier and scale both one. The finite adelic group has identity form for every choice of signs, so for each index set $`m\in\{r,r'\}`$ it is $`G_f(E,m)=U_{\mathbb A_{E,f}}(I_m)`$. To prove right invariance of its Haar measure $`\mu_f`$, consider the standard definite Hermitian space $`U_{\mathrm{def}}=(I_m,I_m)`$ of index set $`m`$ (with all signs equal to $`1`$), whose full adelic unitary group is $`G_{\mathrm{def}}=G_{\infty,\mathrm{def}}\times G_f(E,m)`$ with $`G_{\infty,\mathrm{def}}=\prod_{w\in V_E^\infty}U(I_m;\mathbb C)`$, full rational image $`\Gamma_{\mathrm{def}}\le G_{\mathrm{def}}`$, and finite-adelic projection $`\Gamma_{\mathrm{def},f}=\mathrm{pr}_2(\Gamma_{\mathrm{def}})\le G_f(E,m)`$. By the diagonal adelic discreteness argument above (where conjugation by the adelic frame preserves closedness and discreteness of the rational matrix image), $`\Gamma_{\mathrm{def}}`$ is closed and discrete in $`G_{\mathrm{def}}`$. Each archimedean factor $`U(I_m;\mathbb C)`$ is closed and bounded in $`\mathrm{Mat}_{m\times m}(\mathbb C)`$ (every column has Euclidean norm $`1`$, and when $`m=\emptyset`$ it is a singleton), hence compact, so the finite product $`G_{\infty,\mathrm{def}}`$ is compact. Choose a compact neighborhood $`C_0\subseteq G_f(E,m)`$ of the identity in the locally compact group $`G_f(E,m)`$. Then $`G_{\infty,\mathrm{def}}\times C_0`$ is compact in $`G_{\mathrm{def}}`$, so $`\Gamma_{\mathrm{def}}\cap(G_{\infty,\mathrm{def}}\times C_0)`$ is a closed subset of a compact set and also discrete, hence finite. Its projection under $`\mathrm{pr}_2\colon G_{\infty,\mathrm{def}}\times G_f(E,m)\to G_f(E,m)`$ is precisely $`\Gamma_{\mathrm{def},f}\cap C_0`$, since every element of $`\Gamma_{\mathrm{def},f}\cap C_0`$ lifts to some $`(\gamma_\infty,\gamma_f)\in\Gamma_{\mathrm{def}}`$ with $`\gamma_\infty\in G_{\infty,\mathrm{def}}`$ and $`\gamma_f\in C_0`$. Hence $`\Gamma_{\mathrm{def},f}\cap C_0`$ is finite. Because $`G_f(E,m)`$ is Hausdorff and $`C_0`$ is a neighborhood of $`1`$, removing the finitely many non-identity elements of $`\Gamma_{\mathrm{def},f}\cap C_0`$ from the interior of $`C_0`$ gives an open neighborhood of $`1`$ meeting $`\Gamma_{\mathrm{def},f}`$ only at $`\{1\}`$. Thus $`1`$ is isolated in $`\Gamma_{\mathrm{def},f}`$, and by left translation $`\Gamma_{\mathrm{def},f}`$ is discrete in $`G_f(E,m)`$ (and countable, since $`G_f(E,m)`$ is second countable). Because $`G_f(E,m)`$ is locally compact, second countable, and Hausdorff, part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) yields a measurable counting cutoff $`\beta_f\colon G_f(E,m)\to[0,\infty]`$ satisfying $`\sum_{\gamma\in\Gamma_{\mathrm{def},f}}\beta_f(\gamma g)=1`$ for all $`g\in G_f(E,m)`$. By [cocompactness of the finite adelic image for a definite unitary space](grh_exists_is_compact_finite_part.md), there is a compact set $`C_{\mathrm{rep}}\subseteq G_f(E,m)`$ meeting every left $`\Gamma_{\mathrm{def},f}`$-orbit. Since $`G_f(E,m)`$ is Hausdorff, $`C_{\mathrm{rep}}`$ is closed and hence Borel measurable, and $`\sum_{\gamma\in\Gamma_{\mathrm{def},f}}\mathbf 1_{C_{\mathrm{rep}}}(\gamma g)\ge1`$ for every $`g\in G_f(E,m)`$. Unfolding $`\mathbf 1_{C_{\mathrm{rep}}}`$ via Tonelli's theorem for the countable sum, left invariance of $`\mu_f`$, and $`\sum_{\gamma\in\Gamma_{\mathrm{def},f}}\beta_f(\gamma^{-1}x)=\sum_{\gamma\in\Gamma_{\mathrm{def},f}}\beta_f(\gamma x)=1`$ bounds the total mass of $`\beta_{\Gamma_{\mathrm{def},f}}\mu_f`$ by $`\int_{G_f(E,m)}\mathbf 1_{C_{\mathrm{rep}}}(x)\,d\mu_f(x)=\mu_f(C_{\mathrm{rep}})<\infty`$, as $`\mu_f`$ is finite on compact sets. Thus [unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md) gives right invariance at the finite adeles as well. Taking products gives right invariance of both unitary volumes, and the idele group is abelian. The preceding calculations verify the Iwasawa decomposition, conjugation measure identity, trivial intersection with the Levi, packing identity, and rational cocompactness required by the lemma. It yields a single $`c\in\mathbb R\setminus\{0\}`$. For every measurable $`\Phi:G\to\mathbb C`$ that is left invariant under $`N`$ and under $`S`$, integrability of $`(m,\kappa)\mapsto w(m)\Phi(\mathsf m(m)\kappa)`$ for $`\nu=\alpha\otimes\eta_K`$ implies integrability of $`\Phi`$ for $`\beta_S\mathrm{vol}_G`$ and

```math
\int_G\Phi(h)\,d(\beta_S\mathrm{vol}_G)(h)
=c\int_{M\times K} w(m)\Phi(\mathsf m(m)\kappa)\,d\nu(m,\kappa).
```

Now fix $`a,b,f,g`$ and assume the two hypotheses of the statement. Let $`Y`$ be the set of $`E`$-linear subspaces of $`E^{r'}`$, with the natural rational unitary action. It is countable because each subspace has a finite generating list over the countable field $`E`$. For $`L\in Y`$ set

```math
Q_L(h)=\sum_{\{x\in E^{r'}:Ex=L\}}' \mathrm{CT}_A([x],F(h)).
```

By [the sum of the rational-vector contributions](grh_has_sum_const_term_at.md), for each $`h`$ the family over all $`x`$ is summable, hence so is its restriction to each fiber. By [the integral formula for the constant-term contribution](grh_const_term_at_eq_integral.md), each summand is the integral against the fixed [radical measure](../definitions/grh_radical_measure.md) of the theta term at $`(\mathsf n_A(q),1)`$ with datum $`F(h)`$. For fixed $`x`$, this integrand is jointly continuous in $`q,h`$. Indeed the representation evaluated on a varying group element and datum is jointly continuous, the radical map is continuous, and the source-term map at the fixed adelic image of $`[x]`$ and the theta functional are continuous linear maps. The integrand is jointly measurable by continuity, and the radical measure is finite as the product of the two rational-matrix quotient probability measures. Hence [measurability of parameter integrals, part 1](grh_big_cell_measurable_and_conv_sfinite.md), applies with values in $`\mathbb C`$. The countable sum defining $`Q_L`$ is measurable.

For rational $`\gamma`$ we have

```math
\mathrm{CT}_A([\gamma x],F(\underline\gamma h))=\mathrm{CT}_A([x],F(h)).
```

To verify this, apply the integral formula to both sides with the same characters $`a,b`$. Write $`R_A(q)=\mathsf n_A(q)`$ and $`\omega'=\omega_{a,b}`$ on $`\mathcal S(\mathrm{Hom}(W',V'))`$. At fixed $`q`$, the datum entering the source-term operator on the left is

```math
\omega'(R_A(q),1)\,\omega'(g,\underline\gamma h)f
=\omega'(R_A(q)g,\underline\gamma h)f
```

by the composition law for a representation. On the right it is $`\omega'(R_A(q)g,h)f`$. The two rationals entering the source terms are $`[\gamma x]=\gamma[x]`$ and $`[x]`$, respectively. Apply [the covariance of the theta term under rational unitary elements](grh_gap_theta_term_rat_embed_mul.md) with first group coordinate $`R_A(q)g`$ on both sides. It gives equality of the theta integrands at every $`q`$, and integration proves the asserted covariance. The bijection $`x\mapsto\gamma x`$ between the corresponding fibers yields $`Q_{\gamma L}(\underline\gamma h)=Q_L(h)`$. Taking $`L=L_0`$ and $`\gamma`$ in its stabilizer gives left $`S`$-invariance of $`Q_{L_0}`$.

The map $`\xi\mapsto\xi k_0`$ is a bijection from $`E^\times`$ to the vectors spanning $`L_0`$. Reindexing and applying [the constant-term contribution of a nonzero multiple of the target isotropic frame](grh_const_term_at_smul_k.md) gives

```math
Q_{L_0}(h)=\sum_{\xi\in E^\times}'\theta_{W,V}\!\left(L^{\mathrm{true}}_{A,X}(\iota(\xi))(F(h))\right).
```

Each summand on the right is left $`N`$-invariant. To see this, fix $`n\in N`$, write $`\upsilon_{U(1)}`$ for the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md), and set $`x_\xi=\iota(\xi)\tilde k`$. The representation law gives $`F(nh)=\omega'(1,n)F(h)`$. In [the Levi equivariance of the source term](grh_gap_source_term_levi.md) for $`A`$, use the identity for both source Levi variables, $`n`$ for the target group variable, and the character pair $`(a/\upsilon_{U(1)},b)`$. The source splitting has one column, so the input character in that identity is $`(a/\upsilon_{U(1)})\upsilon_{U(1)}=a`$. The scalar factor at the identity is one, and the transformed source-term argument is $`n^{-1}x_\xi=x_\xi`$ since $`n`$ fixes the frame. Thus applying the source term to $`F(nh)`$ gives the action of $`\omega_{a/\upsilon_{U(1)},b}(1,n)`$ on $`\mathcal S(\mathrm{Hom}(W,V'))`$ on the source term of $`F(h)`$ at $`x_\xi`$. Next apply [the equivariance of the target zero term under the pair Weil action](grh_gap_hom_target_zero_term_pair_weil.md) for $`X`$ with complementary target group element and line matrix both identity, and character pair $`(a/\upsilon_{U(1)},b/\upsilon_{U(1)})`$. Its frame condition holds because $`n`$ fixes $`\tilde k`$. Its complementary condition follows from the action of radical elements on $`\tilde\iota`$ and the coordinate identities, which give $`\tilde\iota^\vee n\tilde\iota=1`$. The input second character is $`(b/\upsilon_{U(1)})\upsilon_{U(1)}=b`$, the scalar factor at the identity is one, and the remaining pair Weil action is at $`(1,1)`$, hence is the identity. These two operations compose to the branch $`\beta=\mathrm{true}`$ of the line term. Applying the theta functional proves the summand equality and therefore left $`N`$-invariance of $`Q_{L_0}`$.

The weighted Iwasawa integrand for $`\Phi=Q_{L_0}`$ equals $`\Theta`$ by the reindexing formula. The assumed integrability of $`\Theta`$ now gives the Iwasawa identity for $`Q_{L_0}`$ and its integrability with respect to $`\beta_S\mathrm{vol}_G`$. Let $`\mathcal O`$ be the rational unitary orbit of $`L_0`$ in $`Y`$. Apply [the unfolding of an orbit sum over the image of a stabilizer](grh_integral_tsum_orbit.md) with representative $`L_0`$ and the rational unitary embedding $`\gamma\mapsto\underline\gamma`$. The map is [injective](grh_rat_embed_injective.md) with image $`\Gamma_{V'}`$, its stabilizer image is $`S`$, and the condition on the orbit set follows because $`L_0`$ belongs to the orbit of $`L`$ exactly when $`L`$ belongs to the orbit of $`L_0`$. Measurability and covariance of $`Q_L`$ were proved above. The integrability just obtained for $`Q_{L_0}`$ supplies the stabilizer-integrability alternative of the lemma. Its integral identity is

```math
\int_G\sum_{L\in\mathcal O}'Q_L(h)\,d\mu_{V'}(h)
=\int_G Q_{L_0}(h)\,d(\beta_S\mathrm{vol}_G)(h).
```

For each $`h`$, if $`\mathrm{CT}_A([x],F(h))\ne0`$, then $`x\ne0`$ by the zero-term hypothesis and $`[x]^*J_{V'}[x]=0`$ by the defining conditional of $`\mathrm{CT}_A`$. The nonzero column $`[x]`$ has a left inverse, and $`k_X`$ has left inverse $`l_X^*J_{V'}`$. Their Gram matrices are both zero, so [Witt's extension theorem](grh_space_witt.md) gives a rational unitary element carrying $`[x]`$ to $`k_X`$. Hence $`Ex\in\mathcal O`$. Every fiber outside $`\mathcal O`$ therefore sums to zero. Regrouping the summable family of rational-vector contributions fiberwise along the map $`x\mapsto Ex`$, and restricting the resulting sum to $`\mathcal O`$, gives pointwise

```math
\sum_{x\in E^{r'}}'\mathrm{CT}_A([x],F(h))=\sum_{L\in\mathcal O}'Q_L(h).
```

Substituting this into the orbit integral identity and then using the Iwasawa identity proves the asserted formula. The Iwasawa constant was chosen before fixing $`a,b,f,g`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L77-L158)

```lean
/-- Unfolding: for some real c ≠ 0, if the term x = 0 vanishes, ∫_{[U(V′)]} Σ_x `constTermAt`
x (ω(g,h)f) dh is c times the integral of |t|^(rk V+1) Σ_{ξ∈E^×} θ(`lineTerm`) over
ideles mod E^×, [U(V)] and the maximal compact subgroup, when this integrand is integrable.

Known result: Tower property: constant term of a theta lift along an isotropic line. -/
lemma exists_unfold_constant_term : ∃ c ≠ (0 : ℝ), ∀ a b f g, let F h := pairWeil _ V' a b (g, h) f
  let T β ξ (p : _ × maxCompact E t') := θ _ (lineTerm A X β ξ (F (lineLevi X p.1 * p.2)))
  let Θ p := (ideleAbs p.1.1 ^ (Fintype.card r + 1) : ℝ) * ∑' ξ : Eˣ, T true ↑ξ p
  let ν := (((principalAdeleUnits E).qms haar).prod V.quotMeasure).prod haar
  (∀ h, constTermAt A 0 (F h) = 0) → Integrable Θ ν →
    ∫ h, ∑' x, constTermAt A (replicateCol _ x) (F h) ∂V'.quotMeasure = c * integral ν Θ := by
  have m : ∀ g, (g ∈ V'.Γ ∧ ∃ ξ : Eˣ, X.ActsOnFrame g (scalar _ ↑ξ)) ↔
    g ∈ (stabilizer _ (E ∙ X.k.col ())).map
    V'.ratEmbed := by simpa [Units.smul_def, -Prod.forall, ← ext_iff, smul_span, funext_iff,
    ← ratEmbed_mulVec_vecAtPoint, -Subtype.exists, comm.trans span_singleton_eq_span_singleton,
    Unique.forall_iff, mul_comm (toAdele _), ← comm.trans V'.vecAtPoint_injective.eq_iff,
    Subgroup.smul_def] using! Set.ext_iff.1 Set.image_preimage_eq_range_inter.symm
  let P b : selfAdjoint (Matrix Unit Unit (𝔸 E)) := ⟨_, .add_star_self (toAdele (2⁻¹ : E) • b)⟩
  let η (p : _ × selfAdjoint _) := X.radicalElt p.1 p.2.1
  have ρ c b : X.radicalElt c b ∈ Set.range η := ⟨(c, P b), G.ext_mat (by
    simp [η, P, radicalElt]; match_scalars <;> grind)⟩
  obtain ⟨_, h, _, κ, K⟩ := Surjective.countable (inferInstance : IsNoetherian E (r' → E)).1,
    LeftInverse.isClosedEmbedding (f := fun g ↦
    (-X.iCoord * g.mat * X.lAdelic, P (-toAdele (j : E) • X.kCoord * g.mat * X.lAdelic))) (g :=
    η) (by rintro ⟨_, _, b⟩; simp [η, P, radicalElt, IsHermitian.eq b]; match_scalars
    <;> grind) (by fun_prop) (by fun_prop), exists_isCompact_rat_mul_radicalElt_mem X
   -- the radical and its Haar measure
  let N := Subgroup.ofDiv (.range η) .of_subtype (by
    rintro _ ⟨_, rfl⟩ _ ⟨_, rfl⟩; erw [radicalElt_inv, radicalElt_mul]; apply ρ)
  let e : _ ≃ₜ N := h.toHomeomorph
  have : IsHaarMeasure ((volume.prod addHaar).map e) := by
    refine' { IsFiniteMeasureOnCompacts.map _ e, e.2.isOpenPosMeasure_map e.surjective with .. }
    refine fun ⟨_, x, rfl⟩ ↦ ((e.measurable.measurePreserving _).of_semiconj
      ((measurePreserving_add_left _ x.1).skew_product (g := fun c b ↦
      x.2 + P (toAdele (j : E) • x.1ᴴ * stdForm E t * c) + b) (Continuous.measurable ?_) ?_) (by
      intro; ext1; show η _ = _ * η _; apply G.ext_mat; simp [η, P, radicalElt]; clear * -
      match_scalars <;> grind) ?_).2 <;> first | fun_prop | simp [map_add_left_eq_self]
  refine (integral_orbitMeasure_iwasawa (ideleAbs ·.1 ^ (Fintype.card r + 1)) volume
    (haar.prod volume) haar (lineLevi X) h.2 (by fun_prop) (by simp)
    (by simp [G.continuous_iff, Splitting.levi]; fun_prop) (X.iwasawa · |>.elim fun _ ⟨hk, a, _, _,
    _, _, p, h⟩ ↦ ⟨⟨_, ρ ..⟩, (a.det⁻¹, p), ⟨_, hk⟩⁻¹, eq_mul_inv_of_mul_eq (h.trans congr(_ *
    X.levi $(by ext <;> simp)))⟩) (fun p f o ↦ (e.measurableEmbedding |>.lintegral_map _).trans
    (congr(∫⁻ _, f $(mul_inv_eq_of_eq_mul (levi_conj_radicalElt ..)) ∂_).trans
    (((MeasurePreserving.prod ⟨Continuous.measurable (by fun_prop), volume_map_mul_mul_adele _
    (star _)⟩ ⟨by fun_prop, map_conjugate_selfAdjoint addHaar⟩).lintegral_comp
    (o.comp h.measurable)).trans ?_))) (fun (a, g) ⟨_, e⟩ ↦ by simpa [Splitting.levi, η, radicalElt,
    ← G.isClosedEmbedding_mat.1.2.eq_iff, ← ext_iff] using congr((X.kCoord * ($e).mat * X.kAdelic,
    X.iCoord * ($e).mat * X.iAdelic)).symm) ((principalAdeleUnits E).subtype_injective.prodMap
    Subtype.val_injective) (((principalAdeleUnits E).qms haar).prod V.quotMeasure) (fun f h ↦ ?_)
    (fun ⟨⟨_, ξ, rfl⟩, _, h⟩ ↦ (m _).1 ⟨congr(X.levi ($(by ext : 2; simp), _) ∈ _).mp (X.levi_mem_Γ
    (.scalar _ ξ⁻¹) h), ξ⁻¹, by exact levi_mul_kAdelic ..⟩) (m · |>.2 · |>.elim fun ⟨M, e⟩ ⟨ξ, h⟩ ↦
    (X.exists_eq_radicalElt_mul_levi h).elim fun c ⟨b, t, p, o, u, v⟩ ↦ ⟨(⟨_, ξ, rfl⟩,
    ⟨p, V.mem_Γ_iff_range.2 (mem_ratMatrices.1 ⟨V.J⁻¹ * X.iᴴ * V'.J * M.1.1 * X.i, by simp [← e,
    iCoord, v, iAdelic, mat_ratEmbed, V'.map_J, map_J_inv, Space.ratMap]⟩)⟩⁻¹), by
    simp [← Prod.inv_mk, (ext u : t = .scalar _ (ξ.map _)), o]; apply ρ⟩) ⟨_, κ.preimage_val h.2,
    fun ⟨_, _, rfl⟩ ↦ (K ..).elim fun _ ⟨_, a, b⟩ ↦ ⟨⟨_, ρ ..⟩,
    (m (radicalElt ..)).1 ⟨a, 1, by simp⟩, b⟩⟩).imp fun c ↦ .imp_right fun H a b f g o i ↦ ?_
  · simp [ideleAbs_eq_one_of_mem_unitary (x := p.2.toUnitary.1.det) p.2.det.2, pow_succ',
      prod_smul_left, prod_smul_right, mul_assoc, e.measurableEmbedding.lintegral_map]; rfl
  · rw [lintegral_prod, ← lintegral_orbitMeasure_lintegral (ν := @count (principalAdeleUnits E) _),
      lintegral_prod]
    congr!; simp (disch := fun_prop) [↓lintegral_count, lintegral_tsum,
      ← lintegral_orbitMeasure_lintegral (ν := @count V.Γ _)]; rfl; repeat fun_prop
  let k y h := ∑' x : (E ∙ ·) ⁻¹' {y}, constTermAt A (replicateCol _ x.1) (pairWeil _ _ a b (g,
    h) f)
  have ek : k (E ∙ X.k.col ()) = _ := funext fun h ↦ (((ofInjective _ ((smul_left_injective _ (mt
    (congrArg (_ * replicateCol _ ·)) (X.gram_lk.trans_ne (by simp)))).comp val_injective)).trans
    (subtypeEquivRight fun _ ↦ span_singleton_eq_span_singleton.symm.trans comm)).tsum_eq
    _).symm.trans (tsum_congr (constTermAt_smul_k A X ·.ne_zero))
  have hk γ y h : k (γ • y) (V'.ratEmbed γ * h) = k y h := (((toPerm γ).subtypeEquiv fun x ↦ .trans
    (smul_left_cancel_iff γ).symm (by erw [smul_span]; simp)).tsum_eq _).symm.trans (tsum_congr fun
    x ↦ by simpa [constTermAt_eq_integral A a b,
    rep_apply_apply] using! congr(integral _ fun _ ↦ $(thetaTerm_ratEmbed_mul ..)))
  have km y : Measurable (k y) :=
    .tsum fun _ ↦ by simpa [constTermAt_eq_integral A a b, -sourceTerm_radicalElt] using
    (Continuous.stronglyMeasurable (by fun_prop)).integral_prod_left.measurable
  refine (integral_tsum_orbit V'.ratEmbed_injective (by rfl) km hk rfl fun _ ↦ .rfl).elim
    fun f O ↦ (H _ (km _) (fun n e h ↦ ?_) f (ek ▸ i)).elim fun p q ↦ .trans (congrArg _ (funext fun
    h ↦ ((hasSum_subtype_iff_of_support_subset fun y hy ↦ ?_).2 ((hasSum_constTermAt A a
    b).summable.hasSum.tsum_fiberwise _)).tsum_eq.symm)) (ek ▸ q ▸ (O (.inr p)).2.1)
  obtain ⟨⟨⟨⟩, rfl⟩, p, q, r⟩ := e, A.sourceTerm_levi V' (a / upsilonU1) b 1 1 n,
    (X.homTarget_zeroTerm_pairWeil W · (b / upsilonU1) n 1 1 · · 1),
    map_mul (pairWeil W' V' a b) (1, n) (g, h)
  clear * - p q r ek; simp_all [lineTerm, radicalElt_mul_iAdelic, η]
  obtain ⟨⟨x, rfl⟩, hx⟩ := not_forall.1 (hy <| tsum_congr · |>.trans tsum_zero)
  exact (V'.witt (.of_ne_zero (x := x) (hx <| · ▸ o _)) ⟨_, X.gram_lk⟩ (X.gram_kk ▸ by_contra
    (hx <| ite_eq_right ·))).imp fun _ e ↦ (map_span ..).trans (by simp [← e]; rfl)
```
