---
type: lemma
title: "The normalized algebraic part is a fixed multiple of the twisted partial L-value"
status: draft
source:
  kind: note
depends_on: [grh_level_indicator_support_and_norm_sq, grh_inner_product_formula, grh_real_pair_weil_poly_vector, grh_mem_rapid_functions, grh_is_hc_param_param_v, grh_is_sharp_mod_datum, grh_pair_weil_integrated_all, grh_data_inner_integrated, grh_proj_real_of_mem_finite_part, grh_has_sum_partial_integral_coset, grh_lift_aux_datum_eq_lift_mod_datum, grh_theta_pair_weil_fock_datum, grh_kernel_form_invariant, grh_integral_eq_class_integral_of_is_level, grh_std_level_index_level_of_subgroup, grh_level_form_inner_eq_petersson, grh_jet_scale_ne_zero, lib_adelic_quotient_finite_volume_reductive, grh_to_poly_weyl_eval, grh_is_std_tableau_set_epsilon, grh_exists_is_compact_finite_part, grh_is_open_level_of, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_pair, grh_has_lift_rank, grh_data_tame_char, grh_int_alg_part, grh_is_chosen, grh_aut_char_l, grh_l_value_data_2, grh_l_value_data_aux_pair, grh_aux_pair_a, grh_aux_pair_b, grh_highest_vector, grh_harmonic_poly, grh_mixed_cartan, grh_poly_vector, grh_real_inner, grh_fock_datum, grh_of_alg_form, grh_trivial_lift_2, grh_vacuum_scale, grh_chosen_group_order, grh_denom_bound, grh_space_is_std, grh_std_space_2, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_param_v, grh_is_sharp, grh_level_indicator, grh_mod_datum, grh_space_quot_measure, grh_space_petersson, grh_is_clean, grh_local_level, grh_to_poly, grh_weyl_gram, grh_weyl_kernel, grh_class_integral, grh_trivial_lift, grh_l_value_data_chosen_level]
tags: [lean, gap-at-import]
formal:
  system: lean4
  decl: "Data.Pair.intAlgPart_eq_mul_L"
  module: "New.Exchange.TriangleLevelExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleLevelExponent.lean"
  lines: "115-122"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with CM field $`E`$, and let $`C`$ be the set of [chosen](../definitions/grh_is_chosen.md) finite places. Let $`p=(\nu,c,\psi,z)`$ be a [pair](../definitions/grh_data_pair.md) of $`D`$ and let $`n`$ be a finite index set such that $`p`$ [has lift rank](../definitions/grh_has_lift_rank.md) $`n`$ ($`|n|=2z`$ and $`z\ge2`$). For a [weight-zero tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ write $`\mu_\vartheta`$ for its underlying character, $`Q_\vartheta`$ for its finite set of places, and $`\mathcal A_p(\vartheta)`$ for the [normalized algebraic part](../definitions/grh_int_alg_part.md) of $`p`$ at $`\vartheta`$ (formed with $`n`$).

Then there is a complex number $`A\ne0`$ such that for every weight-zero tame character $`\vartheta`$ for $`D`$,

```math
\mathcal A_p(\vartheta)=A\cdot L^{C\cup Q_\vartheta}\bigl((\nu\,\mu_\vartheta)^{-1},z\bigr),
```

where $`L^S(\chi,s)`$ is the [partial Hecke L-function](../definitions/grh_aut_char_l.md) of $`x\mapsto\chi(x/\bar x)`$ with the Euler factors at $`S\cup\bar S`$ removed, evaluated at the real number $`s=z`$.

## Proof

Assume the prerequisite assertions invoked below. We use the [twisted L-value datum](../definitions/grh_l_value_data_2.md) $`X=X_\vartheta`$ and its [rank-one auxiliary pair](../definitions/grh_l_value_data_aux_pair.md) $`O`$. Write $`\Phi`$ for the set of infinite places of $`E`$ and $`q_w`$ for the cardinality of its residue field at a finite place $`w`$. Put $`N=|n|=2k`$, $`k=z\ge2`$, $`d_\tau=c(\tau)-k`$, $`\mu=\nu\mu_\vartheta`$, and $`S=C\cup Q_\vartheta`$. The source and target are the [standard spaces](../definitions/grh_space_is_std.md) $`I_1`$ and $`I_n`$, with identity forms and frames as in [the standard-space construction](../definitions/grh_std_space_2.md). Define

```math
R_C=\prod_{w\in C}q_w,\quad R_Q=\prod_{w\in Q_\vartheta}q_w,\quad
\gamma_C=\prod_{w\in C}(q_w-1),\quad\gamma_Q=\prod_{w\in Q_\vartheta}(q_w-1).
```

Every place in $`S`$ is split and the family is conjugate-apart. All products over empty sets are one. The [auxiliary characters](../definitions/grh_aux_pair_a.md) are $`a=1`$ and $`b=\mu\upsilon_{U(1)}^k`$, the latter being the [rank twist](../definitions/grh_aux_pair_b.md). Their weights are $`0`$ and $`-d_\tau`$, respectively: the weight of $`\mu`$ is $`-(d_\tau+k)`$ and that of $`\upsilon_{U(1)}`$ is $`1`$. Their finite tame characters are trivial outside $`S`$.

### Local series and residue factors

Write $`B_w=\mathrm{BC}(\mu)(\varpi_w)`$ for the value at the local-uniformizer idele. Away from $`S\cup\bar S`$, $`\mu`$ is unramified. Hence the value is independent of the uniformizer up to a local unit. For a split pair $`\{w,\bar w\}`$, conjugation and the norm-one definition of base change give $`B_{\bar w}=B_w^{-1}`$ and $`q_{\bar w}=q_w`$. Both values have modulus one.

The rank-one finite unitary group on this pair is $`E_w^\times`$, by $`a\mapsto(a,\bar a^{-1})`$. Its quotient by the integral subgroup has representatives $`a=\varpi_w^m`$, $`m\in\mathbb Z`$. Set $`q=q_w`$, $`B=B_w`$, $`x=q^{-k}`$. Let $`g=(\varpi_w^m,\overline{\varpi_w}^{-m})`$ be this representative and let $`u`$ be a saturating scalar for $`g`$. By the saturation condition, $`u`$ and $`gu`$ are integral and $`u^{-1}=L+Mg`$ for some integral $`L,M`$. Multiplying by $`u`$ gives $`1=Lu+Mgu`$. At each finite place $`v`$, if both $`u`$ and $`gu`$ lay in the maximal ideal, then $`Lu+Mgu=1`$ would also lie there, a contradiction; hence at least one of $`u`$ and $`gu`$ is a local unit. Combined with integrality ($`v(u)\ge 0`$ and $`v(u)+v(g)\ge 0`$), this forces $`\min(v(u),v(u)+v(g))=0`$, so $`v(u)=\max(0,-v(g))`$. Since $`g`$ has valuations $`m`$ and $`-m`$ at $`w`$ and $`\bar w`$ and valuation $`0`$ elsewhere, $`u`$ has valuations $`\max(-m,0)`$ at $`w`$, $`\max(m,0)`$ at $`\bar w`$, and $`0`$ at every other finite place. Its idele norm is therefore $`q^{-\max(-m,0)}q^{-\max(m,0)}=q^{-|m|}`$. Its product with its conjugate has valuation $`|m|`$ at each member of the pair. The splitting character is unramified on finite units and takes inverse values on conjugate local-uniformizer ideles. Consequently its value on this product is one. Equivalently, the splitting-character contribution of the saturating scalar squared cancels the contribution of the unitary representative in the rank twist $`b=\mu\upsilon_{U(1)}^k`$; the remaining contribution to the vacuum coefficient of rank $`2k`$ is

```math
c^{\mathrm{vac}}_{2k,b}(m)=B^{-m}q^{-k|m|}.
```

This equality uses $`\upsilon(g)\upsilon(u)^{2}=1`$ for the saturating scalar $`u`$: the idele $`gu^2`$ has equal valuations at the conjugate places, and its remaining unit factor has splitting-character value one. It does not require a choice of compatible uniformizers beyond their classes modulo units.

Since $`0< x<1`$, absolute convergence permits summing separately over positive and negative integers:

```math
\begin{aligned}
\sum_{m\in\mathbb Z}B^{-m}x^{|m|}
&=1+\sum_{m\ge1}(B^{-1}x)^m+\sum_{m\ge1}(Bx)^m\\
&=\frac{1-x^2}{(1-B^{-1}x)(1-Bx)}.
\end{aligned}
```

If $`w=\bar w`$, a local norm-one element has valuation zero, so the whole local rank-one group is integral and the quotient has one element. The vacuum coefficient at its identity representative is one. Also $`B_w=1`$: $`\varpi_w/\bar\varpi_w`$ is a local unit and the character is unramified.

Choose signs $`\epsilon_w`$ with $`\epsilon_w=1`$ on conjugation-fixed places and opposite signs on the two members of each split pair. Define

```math
Z_E(k)=\prod_w(1-\epsilon_wq_w^{-k})^{-1}.
```

This product converges absolutely and is nonzero. Indeed $`\sum_w q_w^{-k}<\infty`$: at most $`[E:\mathbb Q]`$ prime ideals lie over a rational prime $`p`$ and every one has norm at least $`p`$, so this sum is bounded by $`[E:\mathbb Q]\sum_{j\ge2}j^{-k}`$. All Euler factors are nonzero and the sum of their deviations from one converges. Grouping conjugate pairs makes every grouped factor positive: $`(1-q^{-2k})^{-1}`$ on a split pair, $`(1-q^{-k})^{-1}`$ at a fixed place. Thus $`Z_E(k)>0`$.

A finite adele has nonintegral valuation at only finitely many places. Therefore the quotient away from the level is the direct sum of the copies of $`\mathbb Z`$ at split pairs outside $`S\cup\bar S`$, with no contribution at fixed places. The sum of absolute values of the nonidentity local terms is at most $`2q^{-k}/(1-q^{-k})`$. The bound just proved makes their sum over pairs finite, so the global vacuum series is absolutely convergent and equals the product of its local series. In the notation of the target's partial Hecke L-function, it equals

```math
\Sigma_S(\mu)=\frac{L^S(\mu^{-1},k)}{Z_E(k)\prod_{w\in S}(1-q_w^{-N})}.
```

At a fixed place the numerator and denominator factors are identical and their quotient is one. At a split pair the displayed geometric-series calculation is exactly their quotient. The product over $`S`$ accounts for removing each split pair from $`Z_E(k)`$ once, since $`N=2k`$. This also handles a support place at which the tame character is actually trivial.

### Indicator mass and finite indices

The Chinese remainder theorem identifies residue columns modulo the squarefree level with one column over each $`k_w`$, $`w\in S`$. At a chosen place the level indicator specifies the entire column to be the distinguished basis vector. At a twist place it specifies just its distinguished coordinate to be one, leaving $`N-1`$ free coordinates. Hence the indicator has exactly $`R_Q^{N-1}`$ nonzero residue columns. The scaled indicator has value $`\gamma_Q`$ there, so its squared mass is $`\gamma_Q^2R_Q^{N-1}`$. There are $`(R_CR_Q)^N`$ columns in total and $`\gamma_C\gamma_Q`$ units in the residue ring. Thus the mass appearing in the modular sharpness statement is

```math
c_S=\frac{\gamma_Q^2R_Q^{N-1}}{(R_CR_Q)^N\gamma_C\gamma_Q}.
```

This is also the explicit specialization of [sharpness of modular Weil data](../assets/grh_is_sharp_mod_datum.md) using [the support and norm formula](../assets/grh_level_indicator_support_and_norm_sq.md); their analytic consequences are used below.

At a chosen place the residue-level subgroup fixes a specified nonzero vector, whose orbit is all $`q_w^N-1`$ nonzero vectors. At a twist place it preserves a fixed hyperplane, whose orbit has $`(q_w^N-1)/(q_w-1)`$ elements. To count the latter, every hyperplane is the kernel of a nonzero linear functional and two such functionals have the same kernel precisely when they are nonzero scalar multiples. Each scalar class has $`q_w-1`$ elements. Therefore the product of residue indices is

```math
I_S=\prod_{w\in C}(q_w^N-1)\prod_{w\in Q_\vartheta}\frac{q_w^N-1}{q_w-1}.
```

The source principal chosen-place residue index is $`\gamma_C`$. The combined numerical factor used below is

```math
\gamma_C^2 I_S c_S
=\gamma_C R_Q^{N-1}\prod_{w\in S}(1-q_w^{-N}).
```

For a chosen place this is $`(q_w-1)^2(q_w^N-1)/(q_w^N(q_w-1))=(q_w-1)(1-q_w^{-N})`$. For a twist place it is $`(q_w^N-1)(q_w-1)/(q_w^N(q_w-1))`$ times $`q_w^{N-1}`$, namely $`q_w^{N-1}(1-q_w^{-N})`$. Multiplication proves the displayed equality. Its product with $`\Sigma_S(\mu)`$ cancels every factor $`1-q_w^{-N}`$.


### The fixed archimedean datum and the constant source function

We apply the [doubling form of the Rallis formula](grh_inner_product_formula.md) directly. This version requires rapid automorphy and clean data, so no parameter-correspondence or edge assertion is needed.

Let $`\kappa`$ and $`e_O`$ be the [target weight](../definitions/grh_aux_pair_kappa.md) and [determinant exponent](../definitions/grh_aux_pair_det_exp.md) of $`O`$, and $`l`$ its [doubled Harish--Chandra parameter](../definitions/grh_param_v.md). Here $`\kappa_\tau(1)=d_\tau`$, all other positive-height multiplicities vanish, and $`e_O(\tau)=0`$ for every infinite place. By [the auxiliary-pair parameter theorem](grh_is_hc_param_param_v.md), $`l`$ is the required parameter. At each infinite place its entries in the fixed enumeration, numbered $`j=0,\ldots,N-1`$, are

```math
l_\tau(0)=2d_\tau+N-1,\qquad l_\tau(j)=N-1-2j\quad(1\le j< N).
```

They are strictly decreasing. Let $`\eta=v^+_{\kappa,l}`$ be the [highest coordinate vector](../definitions/grh_highest_vector.md), and put $`\mathscr P=P_O^{\mathrm{harm}}(\eta)`$ using the [harmonic polynomial map](../definitions/grh_harmonic_poly.md). We record explicitly the nonzero polynomial and its source transformation. Write $`i_0`$ for the first index in the target enumeration. The top-vector identity in the [mixed Cartan embedding](../definitions/grh_mixed_cartan.md) sends $`\eta`$ to the positive highest vector tensored with the negative weight-zero vector. There are no negative columns. The [coordinate polynomial](../definitions/grh_to_poly.md) of its positive vector is

```math
\prod_\tau Y_{\tau,i_0,0}^{d_\tau}.
```

Both factors are Weyl evaluation vectors over $`\mathbb C`$ on the finite row set $`n`$ at each of the finitely many places $`\tau`$. Thus the [Gram polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md) identifies each coordinate polynomial with its [Weyl kernel](../definitions/grh_weyl_kernel.md) specialized at the corresponding array. Write $`T`$ for the array to be specialized and $`Y`$ for the polynomial variables. For the positive weight only height one contributes, so the kernel is

```math
\prod_\tau\left(\sum_{i\in n}T_{\tau,i,0}Y_{\tau,i,0}\right)^{d_\tau}.
```

The multinomial expansion pairs each $`Y`$-monomial with the same monomial in $`T`$, with an integer coefficient. In block $`\tau`$ each monomial is a product of $`d_\tau`$ one-entry minors, hence a tableau polynomial of the prescribed shape. By the [chosen standard tableau basis theorem](grh_is_std_tableau_set_epsilon.md) for the finite row set $`n`$ and this shape over $`\mathbb Z`$, each such block monomial expands in the chosen basis. Expanding the $`Y`$-monomials first therefore gives coefficients in the integer span of the tableau products in $`T`$. Both coordinate sections defining the [Weyl Gram matrix](../definitions/grh_weyl_gram.md) thus act on elements of their respective spans. The first column of the positive permutation array is the unit vector at $`i_0`$, giving the displayed monomial in $`Y`$. For the negative vector the same identity at the reversed permutation array gives $`1`$, since every exponent in the zero-weight kernel vanishes. The letter substitution sends $`Y_{\tau,i,0}`$ to $`Z_{\tau,i,*}`$, because the sole source index has sign $`+1`$ and order zero. Consequently

```math
\mathscr P(Z)=\prod_\tau Z_{\tau,i_0,*}^{d_\tau}.
```

In particular $`\mathscr P`$ is nonzero and depends only on $`p,n`$, not on the tame character or its support. Let $`v=v_{\mathscr P}`$ be its [Fock polynomial vector](../definitions/grh_poly_vector.md), and put $`h_v=\langle v,v\rangle_{\mathcal F}`$. The [Fock pairing](../definitions/grh_real_inner.md) gives

```math
h_v=\pi^{-N|\Phi|}\int_{\mathbb C^{\Phi\times n}}|\mathscr P(\overline Z)|^2e^{-\|Z\|^2}\,dZ>0.
```

The integral is finite by Gaussian decay. It is strictly positive because the continuous nonzero polynomial is nonzero on an open set of positive Lebesgue measure. Thus $`h_v`$ is a fixed positive real number.

The [polynomial-vector action formula](grh_real_pair_weil_poly_vector.md), for the all-positive pair and weights $`(0,-\mathbf d)`$ with $`\mathbf d=(d_\tau)_{\tau\in\Phi}`$, shows that $`\omega^\infty_{0,-\mathbf d}(x,1)v=v`$ for every source $`x\in\prod_\tau U(1)`$. Indeed its scalar is $`\prod_\tau x_\tau^{d_\tau}`$, and its substitution sends $`Z_{\tau,i,*}`$ to $`x_\tau^{-1}Z_{\tau,i,*}`$; homogeneity of degree $`d_\tau`$ cancels these factors. This verifies the precise source transformation rather than inferring it from the target weight.

The constant function $`y=1`$ is continuous, rationally invariant, and fixed by every finite right translation. It is automorphic, and [rapid decay for definite signs](grh_mem_rapid_functions.md) therefore puts it in $`\mathcal A^{\mathrm{rd}}(I_1)`$. For a source adelic element $`u`$, write $`R(u)`$ for right translation by $`u`$. The translated Petersson pairing is

```math
\langle1,R(u)1\rangle_{I_1}=V_1,\qquad V_1=\mu_{I_1}(G_{I_1})>0.
```

Both $`V_1`$ and $`V_N=\mu_{I_n}(G_{I_n})`$ are finite by [part 5 of cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) (as well as [finite volume of the adelic unitary quotient](../library/borel_finiteness_properties/assets/lib_adelic_quotient_finite_volume_reductive.md)). Moreover, each rational unitary subgroup is discrete in its locally compact, second-countable Hausdorff adelic unitary group, hence countable, so [part 3 of cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) guarantees the existence of a counting-measure cutoff; thus the chosen density $`\beta`$ defining $`\mu_{I_1}`$ or $`\mu_{I_n}`$ is measurable and satisfies $`\sum_\gamma\beta(\gamma x)=1`$ everywhere. If the integral of $`\beta`$ were zero, all its rational translates would have zero integral on any compact neighbourhood of the identity, and Tonelli together with the orbit-sum identity would force that neighbourhood to have Haar mass zero, a contradiction. Hence $`V_1,V_N>0`$, and these masses depend only on the two fixed spaces and the fixed measures.

### Sharpness and the exact doubling integral

Let $`\mathfrak m`$ be the squarefree product of the primes in $`S`$ and let $`F=\gamma_Q\mathbf1_O^{\mathrm{lev}}`$ be the scaled [level indicator](../definitions/grh_level_indicator.md). Its left inverse on its support is projection to the distinguished coordinate, including at the twist places. Its squared residue mass and sharpness mass are those computed above; they are positive because every $`q_w>1`$. The source signs are all positive, so [modular sharpness](grh_is_sharp_mod_datum.md) applies even if $`S`$ is empty. The modulus is coprime to its conjugate by conjugate-apartness, and $`b`$ has the required tame support as checked above. Thus the finite datum $`D_F`$ named from $`F`$ is [sharp](../definitions/grh_is_sharp.md) with respect to $`S_0=S\cup\bar S`$ and the source principal subgroup $`J`$ modulo $`\mathfrak m`$, with mass $`c_S`$. In particular the [modular datum](../definitions/grh_mod_datum.md) $`f=I(v)D_F`$ is [clean](../definitions/grh_is_clean.md), is vacuum off $`S_0`$, and $`D_F`$ belongs to the finite part. The source function $`1`$ is fixed by $`J`$.

Write $`A_0=S_0^c`$ and $`H=K_{A_0}`$ for the corresponding [local level subgroup](../definitions/grh_local_level.md). For $`h\in H`$, sharpness gives

```math
\langle D_F,\omega_{1,b}((1,h),1)D_F\rangle
=\langle D_F,D_F\rangle\mathbf1_J(h),\qquad
\frac{\langle D_F,D_F\rangle}{[K_0:J]}=c_S.
```

Here $`J\subset K_0`$ is open and finite index. The [factorization of the integrated Weil action](grh_pair_weil_integrated_all.md), [factorization of its pairing](grh_data_inner_integrated.md), and [the real projection on the finite part](grh_proj_real_of_mem_finite_part.md) imply

```math
c^b_f((x,h))=h_v\langle D_F,D_F\rangle\mathbf1_J(h)\quad(h\in H).
```

The source action on $`v`$ is the identity by the preceding calculation. Applying [the factorization of the integrated Weil action](grh_pair_weil_integrated_all.md) at archimedean elements $`(1,1)`$ to the Gaussian vacuum shows that the real vacuum projection commutes with $`\omega_{1,b}((1,h),1)`$, so [the real projection on the finite part](grh_proj_real_of_mem_finite_part.md) fixes both $`D_F`$ and $`\omega_{1,b}((1,h),1)D_F`$. The source archimedean Haar mass is one. Explicitly, in rank one the Cayley density is $`(2\pi)^{-1}(1+t^2/4)^{-1}`$ and its integral over $`\mathbb R`$ is one; taking its product over infinite places proves this normalization. Since the finite Haar mass of $`J`$ is $`[K_0:J]^{-1}`$, we obtain

```math
\int_{G_\infty\times H}c^b_f(g)V_1\,dg=h_v c_S V_1.
```

The [doubling theorem](grh_inner_product_formula.md) applies because $`2< N`$ and $`f`$ is clean, with both source functions equal to $`1`$. It gives integrability of $`c^b_f V_1`$ and

```math
\|\Theta_{a,b}(f,1)\|_{\mathrm{Pet}}^2=V_N\int_{G_{I_1}}c^b_f(g)V_1\,dg.
```

Apply [the partial-integral coset decomposition](grh_has_sum_partial_integral_coset.md) with $`A=D=A_0`$, $`B=\varnothing`$, scalar function identically $`V_1`$, and representatives $`r_\xi`$ of $`G_{1,f}/H`$ obtained by retaining only their components outside $`S_0`$. They are supported on $`A_0`$, and $`r_\xi^{-1}g\in H`$ if and only if $`gH=\xi`$, since their components and the original representatives agree at every place of $`A_0`$. The vacuum hypothesis is sharpness off $`S_0`$; $`K_\varnothing`$ is the entire group, and $`K_D=K_A\cap K_B`$ is immediate. All five hypotheses of that theorem are thus satisfied. Every inner partial integral is the just-computed $`h_vc_SV_1`$, because the scalar function is constant. The absolutely convergent vacuum series computed above therefore gives

```math
\|\Theta_{a,b}(f,1)\|_{\mathrm{Pet}}^2
=V_Nh_vc_SV_1\Sigma_S(\mu).
```

Set $`a_\infty=V_Nh_v>0`$. This is the fixed nonzero analytic constant, independent of the tame character and its support.

### From the theta integral to the algebraic norm

The source $`1`$ is rapid and fixed by the chosen-place principal level. Hence [replacement of the auxiliary datum by the modular datum](grh_lift_aux_datum_eq_lift_mod_datum.md) identifies $`\Theta_{a,b}(f,1)`$ with the lift using $`\phi_O(\eta)`$, the [Fock datum](../definitions/grh_fock_datum.md) at $`\eta`$. The character and level conditions of that replacement are exactly the ones checked above.

Let $`F_{\Xi^0}`$ denote the [highest-vector coefficient](../definitions/grh_of_alg_form.md) of the [unscaled class-sum lift](../definitions/grh_trivial_lift.md), and write $`K_{\mathrm{chosen}}\le K_0`$ for the [chosen principal congruence level](../definitions/grh_l_value_data_chosen_level.md) in $`G_1=G_f(E,\{*\})`$ and $`\Gamma_{I_1,f}\le G_1`$ for the finite adelic image of $`U(I_1)(E)`$. Since the family of chosen places is finite, $`K_{\mathrm{chosen}}`$ is open in $`G_1`$ by [openness of congruence level subgroups](grh_is_open_level_of.md). The vector $`\eta`$ is real, since its coordinates are integer polynomial values at a zero-one array. Fix $`(y,h)`$ in the target adelic unitary group. Write $`B`$ for the [Weyl Gram pairing](../definitions/grh_gram_form.md) of weight $`\kappa`$. The [theta evaluation identity](grh_theta_pair_weil_fock_datum.md) says that the integrand for the auxiliary lift at $`(y,h)`$, as a function of the source $`(x,g)`$, is

```math
B\bigl(\eta,\overline\rho_{\kappa,0}(y^{-1})K_{X,g}(h)\bigr),
```

independent of $`x`$. It is continuous and rationally invariant as a theta kernel. As a function of $`g`$ it is right invariant under $`K_{\mathrm{chosen}}`$ by [kernel-form invariance](grh_kernel_form_invariant.md). The [quotient-to-class-integral formula](grh_integral_eq_class_integral_of_is_level.md) for the standard definite source therefore applies at the open subgroup $`K_{\mathrm{chosen}}\le K_0`$. Its archimedean integral leaves the function unchanged, since the source archimedean Haar mass is one, and its [class integral](../definitions/grh_class_integral.md) at $`K_{\mathrm{chosen}}`$ reduces to the scalar class sum over $`\Gamma_{I_1,f}\backslash G_1/K_{\mathrm{chosen}}`$, because the right stabilizer of $`g\mapsto B(\eta,\overline\rho_{\kappa,0}(y^{-1})K_{X,g}(h))`$ contains $`K_{\mathrm{chosen}}`$. The principal reduction has index $`\gamma_C`$: apply [the reduction-level index formula](grh_std_level_index_level_of_subgroup.md) to the product of the chosen primes and the identity subgroup, and use $`|\mathrm{GL}_1(k_w)|=q_w-1`$.

To move the Gram functional through the vector-valued class sum defining $`\Xi^0`$, we verify that the double-coset set $`\Gamma_{I_1,f}\backslash G_1/K_{\mathrm{chosen}}`$ is finite. By [finite-adelic cocompactness for the definite line](grh_exists_is_compact_finite_part.md) $`I_1`$, there is a compact set $`C_f\subseteq G_1`$ meeting every left $`\Gamma_{I_1,f}`$-orbit. Because $`K_{\mathrm{chosen}}`$ is open in $`G_1`$, every left coset $`gK_{\mathrm{chosen}}`$ is open in $`G_1`$, hence every double coset $`\Gamma_{I_1,f}gK_{\mathrm{chosen}}=\bigcup_{\gamma\in\Gamma_{I_1,f}}\gamma gK_{\mathrm{chosen}}`$ is open in $`G_1`$. In the quotient topology, the double-coset space $`\Gamma_{I_1,f}\backslash G_1/K_{\mathrm{chosen}}`$ is therefore discrete, and the continuous quotient projection maps $`C_f`$ onto $`\Gamma_{I_1,f}\backslash G_1/K_{\mathrm{chosen}}`$ because $`C_f`$ meets every left $`\Gamma_{I_1,f}`$-orbit. As the continuous image of a compact set in a discrete space, $`\Gamma_{I_1,f}\backslash G_1/K_{\mathrm{chosen}}`$ is finite. Consequently, both the vector-valued class sum defining $`\Xi^0`$ and the scalar class sum from the class integral have finite support and are ordinary finite sums over $`\Gamma_{I_1,f}\backslash G_1/K_{\mathrm{chosen}}`$, with the same chosen double-coset representatives $`g_c`$ and rational stabilizer weights $`(\#(\Gamma_{I_1,f}\cap g_cK_{\mathrm{chosen}}g_c^{-1}))_{\mathbb Q}^{-1}`$. Applying the complex-linear (hence $`\mathbb Q`$-linear) functional $`\phi\mapsto B\bigl(\eta,\overline\rho_{\kappa,0}(y^{-1})\phi(h)\bigr)`$ on the target space of algebraic forms term by term to the finite sum defining $`\Xi^0`$ yields

```math
F_{\Xi^0}(y,h)
=\sum_{c\in\Gamma_{I_1,f}\backslash G_1/K_{\mathrm{chosen}}}
\bigl(\#(\Gamma_{I_1,f}\cap g_cK_{\mathrm{chosen}}g_c^{-1})\bigr)_{\mathbb Q}^{-1}
B\bigl(\eta,\overline\rho_{\kappa,0}(y^{-1})K_{X,g_c}(h)\bigr),
```

which equals the class integral above. Since $`(y,h)`$ was arbitrary, we conclude

```math
\Theta_{a,b}(f,1)=\gamma_C^{-1}F_{\Xi^0}.
```

No quotient mass is omitted in this comparison; the quotient-to-class-integral theorem supplies the reciprocal source index, whereas its archimedean mass is one.

The target is standard and its Harish--Chandra parameter has already been checked by the auxiliary-pair parameter theorem. The [level-form Petersson normalization](grh_level_form_inner_eq_petersson.md) consequently gives

```math
\|\Xi^0\|^2=I_Sd_\kappa\|F_{\Xi^0}\|_{\mathrm{Pet}}^2,
\qquad d_\kappa=|I_{n,\kappa}|>0.
```

The Weyl coordinate space is nonzero: the product of first-row powers of degrees $`d_\tau`$ is a nonzero polynomial in the corresponding Schur module, so its tableau spanning set is nonempty. The target level is the reduction preimage of the vector stabilizers at chosen places and the hyperplane stabilizers at twist places, as specified in the definition of the unscaled lift. The squarefree modulus is coprime to its conjugate, so the reduction-level index theorem identifies its adelic index with the residue index $`I_S`$ computed above. Thus

```math
\|\Xi^0_\vartheta\|^2
=\gamma_C^2 I_S d_\kappa a_\infty c_S V_1\Sigma_S(\mu)
=\frac{d_\kappa a_\infty V_1\gamma_C}{Z_E(k)}R_Q^{N-1}L^S(\mu^{-1},k).
```

The second equality is precisely the local Euler calculation and residue cancellation above.

### Fixed scaling and nonvanishing

Put $`\deg(p)=\sum_\tau d_\tau`$ and

```math
s_p=\kappa_0^{N}\bigl(\overline{\pi_G}\mathrm{per}\bigr)^{\deg(p)}.
```

The [scaled lift](../definitions/grh_trivial_lift_2.md) is $`s_p\Xi^0_\vartheta`$. The [vacuum scale](../definitions/grh_vacuum_scale.md) $`\kappa_0`$ is nonzero by its defining witness specification, and [nonvanishing of the derivative scale](grh_jet_scale_ne_zero.md) gives $`\mathrm{per}\ne0`$. The relation $`\pi_G\overline{\pi_G}=g_0g_1`$ and the primality of $`g_0,g_1`$ give $`\pi_G\ne0`$. Thus $`s_p\ne0`$, including when $`\deg(p)=0`$. The [chosen group order](../definitions/grh_chosen_group_order.md) $`M`$ is a positive integer, since it is the cardinality of a finite product of finite general linear groups, each containing its identity. The [denominator bound](../definitions/grh_denom_bound.md) is positive, since its bases $`g_0g_1`$ and $`(g_0g_1)d`$ are positive integers.

Taking the squared norm of the scaled lift and using the [definition of the normalized algebraic part](../definitions/grh_int_alg_part.md) now gives the claimed identity with

```math
A=M\mathrm{den}(p)^2|s_p|^2\,
\frac{d_\kappa a_\infty V_1\gamma_C}{Z_E(k)}.
```

Every factor in this expression is positive, and hence $`A\ne0`$. Each depends only on $`P,D,p,n`$ and the fixed measures and choices: in particular the jet degrees, target weight, polynomial $`\mathscr P`$, masses, chosen places and scales do not vary with $`\vartheta`$. The factor $`R_Q^{N-1}`$ cancels with the denominator in the normalized algebraic part. Since $`k=z`$ and $`\mu=\nu\mu_\vartheta`$, this is the asserted formula for every tame character and every permitted specified support. $`\square`$

## Formalization

```lean
lemma intAlgPart_eq_mul_L : ∃ A ≠ 0, ∀ ϑ, intAlgPart H ϑ =
  A * (p.ν * ϑ.toAutChar)⁻¹.L ({w | D.IsChosen w} ∪ ϑ.Q) p.z
```
