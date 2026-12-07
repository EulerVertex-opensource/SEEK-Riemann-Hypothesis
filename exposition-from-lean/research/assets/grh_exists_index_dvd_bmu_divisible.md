---
type: lemma
title: "Uniform local divisibility of theta lifts with a module index bound"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_smul, grh_le_of_has_log_bound, grh_exists_index_dvd_fourier_op_pow, grh_gauge_le_bmu_at_n, grh_has_log_upper_of_le_of_nonneg, grh_le_loss, grh_exists_is_marked, grh_mul_collision_sum_le_loss, grh_lt_of_has_log_bound, grh_gap_has_type_prod_mark_operator_pow, grh_gap_gauge_le_bmu_of_is_marked, grh_gap_gauge_le_pow_jet_ceil_smul, grh_gap_gauge_le_collision_sum, grh_gap_gauge_le_one, grh_is_split_level_non_induced_places, grh_norm_p_eq_inv, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_adelic_cutoff_finite_volume_level, grh_chi_k_eq_legendre_sym, grh_exists_is_jet_conjugate_generator, grh_is_open_principal_level, grh_pi_g_bar_ne_zero, grh_principal_level_le_column_level, grh_is_cusp_kernel_param_w, grh_norm_det_compressed_gram_op_arch_le, grh_norm_det_compressed_gram_op_padic_le, grh_volume_iota_eq_prod_lift_volume]
uses_definitions: [grh_nonsplit_primes, grh_gain, grh_allowed_loss, grh_column, grh_index_dvd, grh_integral_columns, grh_is_good_datum, grh_ramified_columns, grh_data_b_mu, grh_integral_forms_at, grh_gauge_le, grh_data_f, grh_weyl_gauge, grh_central_gen, grh_data_loss, grh_data_translations, grh_restrict_to_y, grh_is_served, grh_is_marked, grh_collision_sum, grh_fourier_op, grh_non_induced_rep, grh_data_u3f1, grh_diag_point_n, grh_data_2, grh_chi_k_2, grh_chowla_selberg_const, grh_column_level, grh_data_a, grh_data_n_2, grh_data_stage, grh_data_twist, grh_parameters_2, grh_parameters_n1, grh_parameters_place_class, grh_place_of_int, grh_std_classes, grh_tops, grh_weyl_index, grh_table_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_indexDvd_Bmu_divisible"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "285-307"
  statement_hash: "b6aedd7bad8d"
  proof_hash: "709d7a8edc42"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum for $`P`$. Let $`p\in\mathbb N`$ be prime, and fix a $`p`$-adic place $`\iota\colon\mathbb C\to\mathbb C_p`$. Write $`\mathcal O_\iota=\{z\in\mathbb C:|\iota(z)|_p\le1\}`$. Let $`V`$ be the complex space of columns, consisting of the stage-zero algebraic forms of weight $`(\kappa_D,0)`$ fixed by the stage-zero column level, where $`\kappa_D`$ is the column-multiplicity datum of $`D`$. Write $`n=\dim_{\mathbb C}V`$ for its natural-valued dimension, with value zero in the infinite-dimensional case. Let $`M\subseteq V`$ be the $`\mathcal O_\iota`$-submodule of columns $`\phi`$ with $`\mathrm{weyl\,gauge}(g,\phi(g))\le1`$ for every $`g`$ in the finite adelic unitary group of the source. Let $`R=\mathcal C_{\mathrm{ram}}`$ be the image of the product of the operators $`1-z_w`$ over the finite places $`w`$ dividing $`\pi`$ (the chosen algebraic integer whose product with its conjugate is the level), where $`z_w`$ is the central translation specified by $`z_D^{\mathrm{ad}}(w)`$.

Put $`L=\mathrm{loss}_D(p)`$. Let $`G=\mathrm{gain}(p)`$ when $`p<{x_{D,\mathrm{scale}}}_1`$ and the Legendre symbol $`\chi_K(p)=(p\mid d_P)`$ differs from $`1`$, and put $`G=0`$ otherwise. Let $`A=\mathrm{err}_D(p)`$, given by

```math
A=\begin{cases}
3L & p<{x_{D,\mathrm{scale}}}_1\text{ and }\chi_K(p)\ne1,\\
4m_D\,f_D\,b_D & \text{otherwise, if }p=N_{\mathrm{lev}},\\
0 & \text{otherwise}.
\end{cases}
```

For every $`\beta\in\mathbb Z`$ with $`\beta<G-A+1`$, there exist $`\ell\in\mathbb N`$ with $`\ell\le A n`$ and an $`\mathcal O_\iota`$-submodule $`S\subseteq V`$ such that $`\mathrm{index\,divisibility}(M,S,p^\ell)`$ and the following holds. For every twist $`\vartheta\in \mathrm{Twist}`$ and every finitely supported complex coefficient family $`\Psi`$ on $`\mathrm{Translations}`$, if $`(\vartheta,\Psi)`$ is a good translation datum for $`D`$ and $`\gcd(p,\mathrm{level\,norm}(\vartheta))=1`$, then for every $`\phi\in S\cap R`$,

```math
p^{-\beta} B_{\vartheta,\Psi}(\phi)\in\mathcal A^{\mathrm{int}}_{\iota,1}.
```

The translation tuples consist, at each $`j\in\mathbb N`$, of a finite adelic matrix with rows indexed by $`I_{X_\bullet}(j+1)`$ and columns by $`I_{X_\bullet}(j)`$. The level norm is the product of the residue-field norms at the places in the twist's finite set $`Q`$. The map $`B_{\vartheta,\Psi}`$ uses the underlying tame character of $`\vartheta`$. It takes the $`\Psi`$-weighted combination of the chains of $`m_D`$ theta lifts and applies $`\mathrm{Res}^{X_m}_{Y_m}`$. Here $`\mathcal A^{\mathrm{int}}_{\iota,1}`$ is the submodule of full target forms integral at the identity, so the output condition means that at every $`g`$ in the target finite adelic unitary group, the value of the scaled form has Weyl gauge at most $`1`$ at $`g`$. All inequalities involving $`G`$, $`A`$, $`\beta`$ and the bound on $`\ell`$ are real inequalities.

Here $`\mathrm{index\,divisibility}(M,S,p^\ell)`$ means that for every $`r\in\mathbb N`$ and every family $`(v_k)_{k\in\{k'\in\mathbb N:k'<r\}}`$ in $`M`$, there is an $`r\times r`$ matrix $`C`$ over $`\mathcal O_\iota`$ whose determinant divides $`p^\ell`$ in $`\mathcal O_\iota`$ and for which $`\sum_k C_{ik}v_k\in S`$ for every $`i\in\{k'\in\mathbb N:k'<r\}`$.

## Proof

Fix $`\beta`$ as in the statement. If a target form $`H`$ has Weyl gauge at most $`p^c`$ at the identity lattice parameter, then homogeneity ([Lemma A.127](grh_weyl_gauge_smul.md)) and $`|\iota(p)|_p=p^{-1}`$ ([Lemma A.13](grh_norm_p_eq_inv.md)) give, at every $`g`$,

```math
\mathrm{weyl\,gauge}(g,p^{-\beta}H(g))
=p^\beta\mathrm{weyl\,gauge}(g,H(g))
\le p^{\beta+c}.
```

Thus $`c\le-\beta`$ suffices for integrality. The forms integral at the identity are closed under addition by [Definition A.161](../definitions/grh_integral_forms_at.md).

*Transfer of $`P`$ and $`D`$ to Chapter 2.*
Lemmas 3.38, 3.46, 3.47, 3.48, 3.51, 3.52, and 3.43 of the paper use a Chapter 2 parameter record and a Chapter 2 admissible datum. We first identify the cyclotomic fields and check admissibility, then compare the losses, gains, and column spaces.

*Parameters.*
The appendix record $`P=(N_0,d)`$ satisfies $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid2(d+1)`$, and $`N_0\nmid d+1`$ ([Definition A.363](../definitions/grh_parameters_2.md)). These are the four conditions of Definition 2.1 of the paper, so $`(N_0,d)`$ is a Chapter 2 parameter record. Both constructions use the same embedded field $`K=\mathbb Q(i\sqrt d)\subset\mathbb C`$ and the same ring of integers $`\mathcal O_K`$. Fix the stage $`s=s_D`$. The chapter exponent $`\ell_s=\lfloor\log_3s\rfloor`$ for $`s\ge1`$, with $`\ell_0=0`$, is the appendix exponent $`\ell_3(s)`$. Hence the two constructions have the same

```math
A_s=3^{\ell_s+5}=3^{a_s},\qquad
N_1(s)=N_0A_s2^s,\qquad M_\omega(s)=(N_0d)^{s+6}
```

(Definitions 2.3 of the paper and [A.365](../definitions/grh_parameters_n1.md)).

*Fields and places.*
The chapter field $`E_s=K(\zeta_{N_1(s)})`$ and the appendix field $`E(P,s)`$ are both generated over $`K`$ by a primitive $`N_1(s)`$-th root of unity, and their prescribed $`K`$-embeddings have the same image $`K(\mu_{N_1(s)})\subset\mathbb C`$. Under the shared cyclotomic labeling convention, the choice of embedding in Definition 2.10 of the paper is the single $`K`$-embedding $`\lambda`$ of the appendix group construction for this $`P,s`$ ([Definitions A.370](../definitions/grh_parameters_place_class.md) and [A.369](../definitions/grh_place_of_int.md)). If the two fields are written as separate models with prescribed embeddings $`\lambda_{\mathrm{ch}}`$ and $`\lambda_{\mathrm{app}}`$, identify them by the $`K`$-isomorphism $`\Theta=\lambda_{\mathrm{ch}}^{-1}\circ\lambda_{\mathrm{app}}`$. This matches the prescribed embeddings and transports the infinite and finite places, as in the proof of Lemma 3.46 of the paper.

Both group laws on infinite places are transported from $`\mathrm{Gal}(E/K)`$ along $`\gamma\mapsto v_{\lambda\circ\gamma}`$. In both constructions the full label is the cyclotomic character $`\chi_{\mathrm{cyc}}(\gamma)\in(\mathbb Z/N_1(s)\mathbb Z)^\times`$, since the exponent of $`\gamma`$ on a primitive root is independent of the primitive root used. For every $`q\mid N_1(s)`$, the chapter class $`[\sigma]_q`$ and the appendix class $`\chi_q(\sigma)`$ are therefore the same reduction of the common label. The integer labels agree, $`\iota_s(\nu)=\sigma_\nu`$ for every $`\nu\in\mathbb Z`$, with both constructions using the identity place for nonunit residues. In both constructions the CM-type representative of each place is the unique embedding $`\lambda\circ\gamma`$ extending $`K\subset\mathbb C`$, and the CM involution is the same. Put $`\mathcal T=\Theta(T_D)\subseteq\Phi_s^{\mathrm{places}}`$, where $`T_D`$ is the thick set of $`D`$.

*The datum.*
Define $`D_{\mathrm{ch}}`$ by $`(X,B,X_1)=(L_X,L_B,L_{X_1})`$, the same $`s,m,r`$, the thick set $`\mathcal T`$, the same $`g\colon\{0,1\}\to\mathbb N`$, and the same $`\pi_G\in\mathcal O_K`$. We check the clauses of Definition 2.11 of the paper using [Definition A.373](../definitions/grh_data_2.md).
- *Scale.* The chapter $`C_P`$ (Definition 2.2 of the paper) and the appendix $`C(P)`$ are the real value of the same natural-number witness. The witness is fixed once for $`P`$ by classical choice from the outer existential of the [theorem on uniform vacuum bounds and a generator with conjugate jets](grh_exists_is_jet_conjugate_generator.md), before $`s`$ varies. The remaining summands of $`c`$ and $`c(P)`$ are $`2d+6`$, $`N_0`$, $`|C_{\mathrm{CS}}(d)|`$ for the same Chowla–Selberg constant ([Definition A.77](../definitions/grh_chowla_selberg_const.md)), and the sum of $`\bigl|\log|\Phi_{N_0}'(\xi)|\bigr|`$ over the complex elements of multiplicative order $`N_0`$, which are the primitive $`N_0`$-th roots. Both definitions use the same logarithm convention as Chapter 2, so $`c=c(P)`$. The appendix inequalities

  $`\displaystyle \begin{aligned} 10^{12}c(P)&\le\log L_B, &100\log L_B&\le L_X, &10^6L_X&\le L_{X_1},\\ 10^6L_{X_1}&\le L_B, &6\log L_{X_1}&\le\log L_B, &s&\le32L_X \end{aligned}`$

  are therefore the chapter inequalities for $`(X,B,X_1)`$.
- *Size and power.* With $`x=e^X>0`$ we have $`\sqrt x=\exp(X/2)`$ and $`x^5=\exp(5X)`$. Hence the appendix intervals $`m\in[\exp(L_X/2),2\exp(L_X/2)]`$ and $`r\in[\exp(5L_X),3\exp(5L_X)]`$ give $`\sqrt x\le m\le2\sqrt x`$ and $`x^5\le r\le3x^5`$. The same witnesses give $`m=2^{e+1}`$, $`s=22(e+1)`$, and $`r=3^{e'+1}`$.
- *Thick places.* Let $`q\in\mathbb N`$ divide both $`N_1(s)`$ and $`N_0A_s=N_03^{a_s}`$, and let $`\Theta(\sigma)\in\mathcal T`$ with $`\sigma\in T_D`$. The appendix clause gives $`\chi_q(\sigma)=-1`$, so $`[\Theta(\sigma)]_q=-1`$. Since $`2\mid18480\mid N_0`$, we have $`2^{s+1}\mid N_1(s)`$, and the chapter homomorphism $`\mathrm{place\,class}_{P,s,2^{s+1}}`$ is the appendix homomorphism $`\varphi=\chi_{2^{s+1}}`$ under $`\Theta`$. Take $`\Theta(\sigma),\Theta(\tau),\Theta(\rho)\in\mathcal T`$ and $`0<i<j\le324s`$. Since $`\Theta`$ preserves products and inverses, the quotient $`\Theta(\tau)\Theta(\sigma)^{-1}`$ corresponds to $`\tau/\sigma`$ in the appendix, and likewise for $`\rho`$. The appendix three-term implication then gives the chapter implication.
- *Level primes and generator.* For $`i\in\{0,1\}`$, $`g(i)`$ is prime and $`g(i)\equiv1\pmod{N_1(s)d}`$. Since $`g(i)\ge2`$, $`\max\{g(i)-1,0\}=g(i)-1`$, so $`M_\omega(s)^2\mid g(i)-1`$. With $`b=e^B=\exp L_B`$, the condition $`g(i)\in[(\exp L_B)^{10},(\exp L_B)^{11}]`$ is $`b^{10}\le g_i\le b^{11}`$. The map $`g`$ is injective, and $`\pi_G\overline{\pi_G}=g_0g_1`$ holds in the same $`\mathcal O_K`$ with the same conjugation.
- *Auxiliary primes.* For each real $`U\in[100B,2^s]=[100L_B,2^s]`$, the appendix supplies a prime $`p\equiv1\pmod{M_\omega(s)^2}`$ with $`\log p\in[U,U+\sqrt{L_B}]=[U,U+\sqrt B]`$, using the same square-root convention.

Thus $`D_{\mathrm{ch}}`$ is a Chapter 2 admissible datum for $`P`$. We take $`(P,D_{\mathrm{ch}})`$ as the fixed pair of Chapter 3 and write $`D`$ for both presentations below.

*Derived quantities.*
The two presentations have the same $`x=e^X`$, $`x_1=e^{X_1}`$, $`b=e^B`$, and $`m`$. They have the same rounded scale $`a=N_1\max\{\lceil xb/N_1\rceil,0\}`$ (Definitions 2.14 of the paper and [A.356](../definitions/grh_data_a.md)). They have the same $`f=|\Phi|`$ since $`\Theta`$ is a bijection on infinite places (see [Number of infinite places of the field attached to admissible data](../definitions/grh_data_f.md)), and the same $`k=\max\{r+1-m,0\}`$. In both presentations $`\mathrm{Tops}`$ is the class-$`1`$ fiber modulo $`N_0`$ (Definitions 2.12 of the paper and [A.359](../definitions/grh_tops.md)). The nominal weights are $`a/x`$ on the thick set and $`a/x_1`$ elsewhere, with the thick sets matched by $`\Theta`$ (Definition 2.15 of the paper). The Chapter 3 level integer $`N`$ is the chosen level prime $`N_{\mathrm{lev}}`$ of [Definition A.305](../definitions/grh_data_n_2.md) for this appendix datum. The chosen $`\pi`$ with $`\pi\overline\pi=N`$, the column levels, and the column space $`\mathcal C_D`$ are the appendix objects for $`D`$ used in Chapter 3 through [Definitions A.389](../definitions/grh_column.md) and [A.388](../definitions/grh_column_level.md). The Chapter 3 character $`\chi_K`$ is the character in [Definition A.73](../definitions/grh_chi_k_2.md) for the same prime $`d`$. By [Lemma A.74](grh_chi_k_eq_legendre_sym.md), it equals the Legendre symbol $`(p\mid d_P)`$ of the statement at every natural number.

By [Definitions A.389](../definitions/grh_column.md) and [A.493](../definitions/grh_integral_columns.md), $`V=\mathcal C_D`$ and $`M=\mathcal C_{\mathrm{int},\iota}`$. Let $`E=E_D`$ and $`K^{\mathrm{col}}_0=K_D^{\mathrm{col}}(0)`$, and write $`G_f`$ for the finite adelic unitary group of the stage-zero standard definite space and $`\Gamma_f`$ for the finite adelic image of its rational unitary group. Use the finiteness argument in the proof of [Lemma A.741](grh_exists_index_dvd_fourier_op_pow.md) for this column level. The principal subgroup of modulus $`\overline{\pi_G}\pi`$ is contained in $`K^{\mathrm{col}}_0`$ by [The principal congruence subgroup is contained in the column level](grh_principal_level_le_column_level.md). The modulus is nonzero by Nonvanishing of the conjugate of $`\pi_G`$ [↗](grh_pi_g_bar_ne_zero.md) and $`\pi\overline\pi=N\ne0`$. The principal subgroup is open by [Openness of the principal congruence subgroup of the finite adelic unitary group](grh_is_open_principal_level.md), so $`K^{\mathrm{col}}_0`$ is open. The column level lies in $`K_f`$, and the standard space has identity Gram matrix. Part 6 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) therefore gives finiteness of $`\Xi=\Gamma_f\backslash G_f/K^{\mathrm{col}}_0`$ ([Definition A.167](../definitions/grh_std_classes.md)). This argument uses the column level of $`D`$ and applies at the fixed prime of the present proof.

Choose a representative $`r_c`$ for each $`c\in\Xi`$. At any point $`g=\gamma_f r_c k`$ with $`\gamma`$ rational unitary and $`k\in K^{\mathrm{col}}_0`$, left equivariance and right invariance give $`\phi(g)=\rho_{\kappa_D,0}(\gamma)\phi(r_c)`$ ([Definition A.389](../definitions/grh_column.md)). Consequently the evaluation map

```math
V\longrightarrow\prod_{c\in\Xi}\mathbb C^{I_{X_0,\kappa_D}},
\qquad
\phi\longmapsto(\phi(r_c))_{c\in\Xi}
```

is complex-linear and injective. The Weyl index $`I_{X_0,\kappa_D}`$ is finite because it is a product of finite sets of chosen tableaux over the finitely many infinite places of the number field $`E`$ (see [Families of chosen standard fillings over places with a common row type](../definitions/grh_weyl_index.md)). Both the number of factors and the dimension of each factor are finite. Hence $`V`$ is finite-dimensional and its natural-valued dimension $`n`$ equals the dimension $`d_V`$ of Chapter 3.

Write $`X=\log x^{(D)}`$, $`X_1=\log {x_{D,\mathrm{scale}}}_1`$, $`B=\log b_D`$, $`x_1=e^{X_1}`$, $`b=b_D=e^B`$, $`m=m_D`$, $`f=f_D`$, and $`a=a_D^{\mathrm{round}}`$. Consider any pair $`(\vartheta,\Psi)`$ as in the statement. The appendix twist $`\vartheta`$ ([Definition A.308](../definitions/grh_data_twist.md)) has a weight-zero tame character in the sense of Definition 3.3 of the paper. The character is continuous and circle-valued, is trivial on rational norm-one points, and has archimedean factor $`1`$ since all exponents are zero. Its residue-field characters are trivial off the finite set $`Q`$, and $`\overline w\notin Q`$ for $`w\in Q`$. Moreover $`\gcd(g_0g_1N,\prod_{w\in Q}q_w)=1`$ with the same $`g_0g_1`$ and $`N`$ as above. Since $`\psi_w\ne1`$ for every $`w\in Q`$, $`\vartheta`$ is an ordinary twist (Definition 3.4 of the paper) with $`\mathrm N(\vartheta)=\mathrm{level\,norm}(\vartheta)`$. The pair is assumed to be a good translation datum for $`D`$ ([Definition A.394](../definitions/grh_is_good_datum.md)) in the sense of Definition 3.15 of the paper, which is the Chapter 3 hypothesis. The map $`B_{\vartheta,\Psi}`$ uses the tame character of $`\vartheta`$, the $`\Psi`$-weighted chain of $`m`$ lifts, and $`\mathrm{Res}^{X_m}_{Y_m}`$. It is thus the Chapter 3 map $`B_\mu^{\vartheta,\Psi}`$ defined through [Definition A.495](../definitions/grh_data_b_mu.md). The given coprimality $`\gcd(p,\mathrm{level\,norm}(\vartheta))=1`$ is the prime hypothesis of the Chapter 3 local gauge estimates. The place $`\iota`$ is the chosen $`p`$-adic place, and $`M=\mathcal C_{\mathrm{int},\iota}`$ is their module of integral columns (Definition 3.7 of the paper).

For a natural prime $`p`$, membership in $`\mathcal P_{\mathrm{ns}}`$ ([Definition A.349](../definitions/grh_nonsplit_primes.md)) is equivalent to $`p<x_1`$ and $`\chi_K(p)\ne1`$, since $`p<\lceil x_1\rceil_{\mathbb N}`$ is equivalent to $`p<x_1`$. Admissibility ([Definition A.373](../definitions/grh_data_2.md)) gives $`22\le s_D\le32X`$, $`X_1\ge10^6X`$, and $`B\ge10^6X_1`$. Hence $`X\ge11/16`$, $`X_1>0`$, and $`B>1`$. The [logarithmic bounds for the scales of an admissible datum](grh_has_log_bound_scales.md) give lower logarithmic exponents $`X/2`$, $`11X`$, and $`B`$ for $`m,f,b`$, respectively, so $`mfb\ge1`$.

If $`p<x_1`$, then $`p`$ has upper logarithmic exponent $`X_1`$ by [An exponential upper bound passes to a smaller nonnegative real](grh_has_log_upper_of_le_of_nonneg.md). It has lower exponent $`0`$, so $`1/p`$ has lower exponent $`-X_1`$. The lower exponents $`\log B`$ for $`B`$ and $`B+X`$ for $`a`$, together with the [arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md), give lower exponent $`11X+2\log B+B+X-X_1>0`$ for $`fB^2a/p`$. Thus $`1\le fB^2a/p\le L`$, using [A lower bound for the allowed loss](grh_le_loss.md).

Also $`d_P\le c(P)`$ since $`c(P)`$ contains $`2d_P+6`$ and its other summands are nonnegative. The inequalities $`10^{12}c(P)\le\log B`$ and $`100\log B\le X`$ in [Definition A.373](../definitions/grh_data_2.md) imply $`d_P\le X<X_1`$. Since $`d_P`$ has upper logarithmic exponent $`d_P`$ and $`x_1`$ has lower exponent $`X_1`$, the [strict comparison from logarithmic bounds](grh_lt_of_has_log_bound.md) gives $`d_P<x_1`$.

*Small nonsplit primes.*
Here $`A=3L`$. The Chapter 3 loss (Definition 3.32 of the paper) equals $`L`$ because it uses $`faB^2/p`$ and the same short-prime multiplier ([Definitions A.381](../definitions/grh_allowed_loss.md) and 3.31 of the paper). The Chapter 3 gain equals $`G`$ because the formulas use the same top places, integer-labeled places, nominal weights, exponent selection, and column rank $`k=\max\{r+1-m,0\}`$ (Definitions 3.30 of the paper and [A.361](../definitions/grh_gain.md)). Thus

```math
\beta<G-3L+1\le G-2L,
```

so a gauge bound with exponent at most $`2L-G`$ suffices.

If $`p`$ is served (Definition 3.36 of the paper), choose a full marking $`\Lambda`$ at $`\iota`$ by Lemma 3.38 of the paper and Definition 3.37 of the paper. Let $`T=Y_\Lambda^m`$ for the ordered product $`Y_\Lambda`$ of Definition 3.44 of the paper. Set

```math
j_p=\left\lceil\frac{2mfa}{p}\right\rceil_{\mathbb N}.
```

This is the natural ceiling of the same real quotient $`2mfa/p`$, with the common $`m,f,a`$, that appears in Lemma 3.46 of the paper and in the second bound of Lemma 3.48 of the paper. The marking index bound gives $`T(M)\subseteq M`$ and an $`\ell\in\mathbb N`$ with $`\ell\le3Ld_V=3Ln`$ and

```math
\mathrm{index\,divisibility}(M,T(M)+p^{j_p}M,p^\ell).
```

Take $`S=T(M)+p^{j_p}M`$, an $`\mathcal O_\iota`$-submodule. The determinantal condition of Definition 3.26 of the paper is the one in the statement.

Fix any good pair $`(\vartheta,\Psi)`$ satisfying coprimality. For $`\phi\in S`$, write $`\phi=Tu+p^{j_p}v`$ with $`u,v\in M`$. Lemma 3.47 of the paper, applied to $`u\in M`$ under the hypotheses checked above, gives exponent $`2\mathrm{loss}_{\mathrm{col}}(p)-\mathrm{gain}(p)=2L-G`$ for the gauge of $`B_{\vartheta,\Psi}(Tu)`$ at lattice parameter $`1`$. The second bound of Lemma 3.48 of the paper, applied to $`v\in M`$ with $`p<x_1`$ and $`\chi_K(p)\ne1`$, gives exponent $`L-G`$ for the gauge of $`B_{\vartheta,\Psi}(p^{j_p}v)`$. Here we use the identifications of the Chapter 3 loss and gain with $`L`$ and $`G`$, and the gauge at lattice parameter $`1`$ is the pointwise gauge at $`g\cdot1=g`$ for every $`g`$. Both exponents are at most $`-\beta`$. Scaling the two images gives integral forms. Linearity of $`B_{\vartheta,\Psi}`$ ([Definition A.495](../definitions/grh_data_b_mu.md)) and closure under addition give the required integrality.

If $`p`$ is unserved, take $`\ell=0`$ and $`S=M`$. Identity matrices witness index divisibility by $`p^0=1`$, and $`0\le3Ln`$. For a good pair satisfying coprimality and any $`\phi\in M`$, the first bound of Lemma 3.48 of the paper gives exponent $`mC_D(p,\varnothing)+L-G`$. Apply [the loss bound for collisions at an unserved small nonsplit prime](grh_mul_collision_sum_le_loss.md) to the appendix datum $`D`$ with $`p<x_1`$, $`\chi_K(p)=(p\mid d)\ne1`$, and $`p`$ unserved. This gives

```math
mC_D(p,\varnothing)\le fB^2(a/p)\lambda_p=L,
```

where $`\lambda_p=m`$ for a short prime and $`\lambda_p=1`$ otherwise. Its collision sum is the one in Definition 3.42 of the paper used by Lemma 3.48 of the paper, since both use the same $`a`$, $`d`$, $`\mathrm{Tops}`$, and integer labels $`\sigma_{-p^e}=\iota_s(-p^e)`$. Its served and short tests are those of Definitions 3.36 and 3.31 of the paper for the common $`m`$, $`N_0`$, and labels. The exponent is at most $`2L-G`$, so scaling gives integrality. Both small nonsplit cases apply to every $`\phi\in S`$, hence to $`S\cap R`$.

*The level prime outside the small nonsplit set.*
Suppose $`p=N=N_{\mathrm{lev}}`$. Then $`G=0`$ and $`A=4mfb`$. Use the canonical split level from [The conjugates of the induced places form a split level at the chosen prime](grh_is_split_level_non_induced_places.md). Let $`W=\mathrm{Stage}(D,0)`$ ([Definition A.383](../definitions/grh_data_stage.md)) with scalars restricted to $`\mathcal O_\iota`$, and let $`i\colon V\hookrightarrow W`$ be the inclusion. Write $`F`$ for the Fourier operator of the non-induced-place representation (Definitions 3.49 and 3.50 of the paper), $`q=\varrho+1`$ for the exponent from the truncated half-count ([Definition A.310](../definitions/grh_data_u3f1.md)), and $`d_0=d_{N,0}`$ for the stage-zero diagonal point (Definition 3.49 of the paper). Write $`A(u)`$ for the submodule of columns integral at the translate $`u`$ in the sense of Definition 3.7 of the paper, viewed in $`W`$. The Fourier index bound (Lemmas 3.51 of the paper and [A.741](grh_exists_index_dvd_fourier_op_pow.md)) gives $`\ell\in\mathbb N`$ with $`\ell\le4mfb\,n`$ and

```math
\mathrm{index\,divisibility}\bigl(A(1),(F^q)^{-1}A(d_0),N^\ell\bigr).
```

The preimage is in $`W`$ and the dimension in the bound is the natural-valued dimension of $`V`$.

We have $`i^{-1}(A(1))=M`$. Take $`S=(F^q i)^{-1}(A(d_0))`$, an $`\mathcal O_\iota`$-submodule by linearity. For the pullback (Lemma 3.28 of the paper), apply the ambient index condition to the images under $`i`$ of any finite family in $`M`$. The same matrix, with determinant dividing $`N^\ell`$, gives row combinations of the original family in $`S`$ by linearity of $`i`$. This proves the required index divisibility. For any good pair satisfying coprimality and any $`\phi\in S\cap R`$, the level-prime gauge bound (Lemma 3.52 of the paper) applies since $`\phi`$ is ramified and $`F^qi(\phi)\in A(d_0)`$. Its exponent is $`3mfb`$. Since $`\beta<1-4mfb\le-3mfb`$, the scaled form is integral.

*The other primes.*
Suppose $`p\notin\mathcal P_{\mathrm{ns}}`$ and $`p\ne N_{\mathrm{lev}}`$. Then $`G=A=0`$, so the integer $`\beta<1`$ satisfies $`\beta\le0`$. The prime $`d_P`$ ([Definition A.363](../definitions/grh_parameters_2.md)) satisfies $`d_P<x_1`$ and $`\chi_K(d_P)=0`$ ([Definition A.73](../definitions/grh_chi_k_2.md)), hence belongs to $`\mathcal P_{\mathrm{ns}}`$. In particular $`p\ne d_P`$. Take $`\ell=0`$ and $`S=M`$ with identity matrices as witnesses. For any good pair satisfying coprimality and any $`\phi\in M`$, the gauge bound away from $`N_{\mathrm{lev}}`$ and $`d_P`$ (Lemma 3.43 of the paper) gives bound $`1`$. Its exponent $`0`$ is at most $`-\beta`$, so scaling gives the required integrality on $`S\cap R`$. In each case the witnesses $`\ell,S`$ were chosen before the twist, coefficients, and column.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/LocalStatement.lean#L285-L307)

```lean
/-- For an integer β < gain(p) − err(p) + 1 (err = `Data.allowedLoss`; gain omitted unless p < x₁ is
non-split), some O_ι-module S of columns has index (`IndexDvd`) dividing p^l, l ≤ err(p)·dim, in the
ι-integral columns, and v(B_μφ) ≥ β for ramified φ ∈ S, all twists with Q prime to p, all good Ψ.

Divisibility of the chain of theta lifts at each prime. -/
lemma Data.exists_indexDvd_Bmu_divisible {β : ℤ} (hc : β < ite (p ∈ D.nonsplitPrimes) (D.gain p) 0 -
  D.allowedLoss p + 1) : ∃ l : ℕ, l ≤ D.allowedLoss p * finrank ℂ D.Column ∧ ∃ S,
  IndexDvd integralColumns S (p ^ l) ∧ ∀ ϑ Ψ, IsGoodDatum ϑ Ψ → p.Coprime ϑ.levelNorm → ∀ φ
  ∈ S, φ ∈ D.ramifiedColumns → (p : ℂ) ^ (-β) • Bμ ϑ Ψ φ ∈ integralFormsAt ⊤ 1 := by
  have k {ϑ Ψ φ} {c : ℝ} (h : GaugeLe 1 (p ^ c) (D.Bμ ϑ Ψ φ)) (e : c ≤ -β := by linarith) :
      (p : ℂ) ^ (-β) • Bμ ϑ Ψ φ ∈ integralFormsAt ⊤ 1 := ⟨⟨⟩, fun g ↦ by
    erw [weylGauge_smul]; grw [h g, e] <;> simp [norm_p_eq_inv, rpow_neg, NeZero.one_le, NeZero.ne]⟩
  unfold allowedLoss at *; split_ifs at * with h hN <;> simp [Nat.lt_ceil, hp.1] at h; swap
  · subst hN; have : 1 ≤ D.m * D.f * D.b :=
      D.le_of_hasLogBound; peel D.exists_indexDvd_fourierOp_pow
    exact ⟨_, this.comap _ le_rfl fun _ _ ↦ mem_comap.2, fun _ _ G _ _ c r ↦
      k (D.gaugeLe_Bmu_at_N _ G r c)⟩
  have := D.hasLogUpper_of_le_of_nonneg h.1.le; have :=
    D.le_of_hasLogBound (F := 1).trans (D.le_loss p)
  obtain ⟨Λ, hΛ⟩ | s := (em _).imp (D.exists_isMarked h.1) (mul_collisionSum_le_loss h)
  · peel hΛ.hasType_prod_markOperator_pow.2; refine ⟨_, this, fun _ _ G Q _ e _ ↦ ?_⟩
    obtain ⟨_, ⟨u, U, rfl⟩, _, ⟨v, V, rfl⟩, rfl⟩ := mem_sup.1 e
    simpa using!
      add_mem (k (G.gaugeLe_Bmu_of_isMarked Q U hΛ)) (k (G.gaugeLe_pow_jetCeil_smul Q V h))
  all_goals use 0, mod_cast by bound, D.integralColumns, by simp, fun _ _ G Q φ c _ ↦ ?_
  exact k (G.gaugeLe_collisionSum Q c h)
  exact k (rpow_zero _ ▸ G.gaugeLe_one Q c hN
    (by rintro rfl; simpa [chiK] using h D.lt_of_hasLogBound)) (by norm_cast at *; lia)
```
