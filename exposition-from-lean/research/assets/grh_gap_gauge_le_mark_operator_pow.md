---
type: lemma
title: "Gauge bound for the restriction of a marked translate by the lift losses"
status: draft
source:
  kind: note
depends_on: [grh_exists_move_mark_operator, grh_gauge_le_chain, grh_restrict_to_y_of_diag, grh_p_mem_induced_place, grh_log_level_target_mem_icc]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_integral_columns, grh_data_b_mu, grh_gauge_le, grh_is_marked, grh_column, grh_hecke_split, grh_ceil_log_m, grh_tops, grh_data_phi, grh_data_kappa, grh_data_n, grh_boxes, grh_data_f, grh_data_a, grh_data_place_of_int, grh_data_x, grh_data_translations, grh_translate_datum, grh_data_lift_kernel, grh_kernel_lift, grh_chain_2, grh_chain_comb, grh_raises, grh_column_level, grh_chosen_level, grh_restrict_to_y, grh_is_small_nonsplit, grh_data_x1, grh_data_n_2, grh_log_level_target, grh_pi_places, grh_data_pi, lib_unitary_group_hermitian_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.gaugeLe_markOperator_pow"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "184-196"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) with prime $`d`$ and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts, CM field $`E`$ and group $`\Phi`$ of [infinite places](../definitions/grh_data_phi.md) of $`E`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`\vartheta\in\mathrm{Twist}`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$, and let $`v\in\mathcal C_{\mathrm{int},\iota}`$ be an [integral column](../definitions/grh_integral_columns.md). Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$. For $`\mathfrak l\in\Lambda`$ write $`T_{\mathfrak l}`$ for the mark operator of $`\mathfrak l`$: the $`\mathcal O_{\iota_p}`$-linear endomorphism $`p^{A_{\mathfrak l}}\,T_{\mathfrak l,r_p}`$ of the [column space](../definitions/grh_column.md) $`\mathcal C_D`$, where $`T_{\mathfrak l,r_p}`$ is the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`\mathfrak l`$ restricted to $`\mathcal C_D`$, $`r_p`$ is the [ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$, and $`A_{\mathfrak l}=a\cdot\#\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$ is the mark exponent of $`\mathfrak l`$. Here $`a`$ is the [rounded weight scale](../definitions/grh_data_a.md), $`\mathrm{Tops}`$ the set of [tops](../definitions/grh_tops.md), and $`\mathfrak P_\tau`$ the prime of $`E`$ above $`p`$ induced by $`\iota_p\circ\Phi_\tau`$. Let $`Y=\prod_{\mathfrak l\in\Lambda}T_{\mathfrak l}`$, the product taken in a fixed order.

Put $`\mathrm{ev}=\{\sigma\in\Phi:\mathfrak P_\sigma\in\Lambda\}`$, let $`f`$ be the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, $`n_j`$ the [rank at stage](../definitions/grh_data_n.md) $`j`$, and $`\kappa_\sigma(h)`$ the [number of columns](../definitions/grh_data_kappa.md) of height $`h`$ at $`\sigma`$. For $`j\in\mathbb N`$ and $`\sigma\in\Phi`$ let

```math
r_j(\sigma)=\sum_{\substack{h< n_{j+1}\\ h\ne1}}\kappa_\sigma(h),
```

and let $`J_{p,j}(\mathrm{ev})\in\mathbb R`$ be the jet exponent

```math
J_{p,j}(\mathrm{ev})=\Bigl(\frac1{p-1}-w_{\mathrm{ns}}(p)\Bigr)N+\frac{\chi_K(p)-1}{2}\sum_{\substack{e\le\lfloor\log_pN\rfloor\\ e\text{ odd or }p=d}}\ \sum_{\sigma\in\Phi}c_e\bigl(\sigma,\sigma_{-(p^e)}\sigma\bigr)-f\,n_{j+1}^3\bigl(\lfloor\log_pN\rfloor+1\bigr).
```

Here $`N=|\kappa|_{< n_{j+1}}`$ is the [number of boxes](../definitions/grh_boxes.md) in the columns of height below $`n_{j+1}`$, $`\lfloor\log_pN\rfloor`$ is the natural-number logarithm, $`\chi_K(p)=(p/d)`$ is the Legendre symbol, $`w_{\mathrm{ns}}(p)=\frac{(1+\chi_K(p)^2)/2}{N_K(p)-1}`$ with $`N_K(p)=p^2`$ if $`\chi_K(p)=-1`$ and $`N_K(p)=p`$ otherwise, $`\sigma_{-(p^e)}`$ is the [place attached to the integer](../definitions/grh_data_place_of_int.md) $`-(p^e)`$, and for $`\sigma,\sigma'\in\Phi`$

```math
c_e(\sigma,\sigma')=\min\Bigl(\frac{t(\sigma)}{p^e},\,r_j(\sigma')+t(\sigma')\Bigr)+\frac{r_j(\sigma)}{p^e}+\min\Bigl(\frac{B(\sigma)}{p^e},\,B(\sigma')\Bigr),
```

with $`t(\sigma)=\sum_{h< n_{j+1},\,h=1,\,\sigma\notin\mathrm{ev}}\kappa_\sigma(h)`$ and $`B(\sigma)=\sum_{h< n_{j+1},\,h\ne1}h\,\kappa_\sigma(h)`$. All quantities are read in $`\mathbb R`$, with division by zero equal to $`0`$. Define the lift loss $`\lambda_j=r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)-J_{p,j}(\mathrm{ev})`$ and the natural number $`\delta_p=r_p\,f\,(n_m+r_p)`$. Then the [Weyl gauge](../definitions/grh_gauge_le.md) of $`B_\mu(\vartheta,\Psi)(Y^m v)`$ at $`1`$ is bounded by

```math
p^{\sum_{j< m}\left(\#\Lambda\,\delta_p+\lambda_j\right)},
```

where $`B_\mu(\vartheta,\Psi)`$ [↗](../definitions/grh_data_b_mu.md) is the restriction map.

## Proof

**Notation.** For $`i\in\mathbb N`$ let $`X_i`$ be the [basis index set](../definitions/grh_data_x.md) at stage $`i`$, $`G_i=G_f(E,X_i)`$ the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) on $`X_i`$, $`K_f(E,X_i)\le G_i`$ the stabilizer of the standard integral lattice, and $`K^{\mathrm{col}}_i\le G_i`$ the [column congruence subgroup](../definitions/grh_column_level.md). Let $`k_i=\mathcal K^X_{\vartheta,i}`$ be the [lift kernel](../definitions/grh_data_lift_kernel.md) from stage $`i`$ to stage $`i+1`$, with datum space $`S_i`$, representation $`\omega_i`$ of $`G_i\times G_{i+1}`$ on $`S_i`$, and [theta lift](../definitions/grh_kernel_lift.md) $`\Theta_{k_i}`$. For a [translation family](../definitions/grh_data_translations.md) $`x`$ let $`v_{x,i}=x\cdot\Upsilon_i\in S_i`$ be the [finite Heisenberg translate of the normalized vacuum](../definitions/grh_translate_datum.md), and let $`C_{x,i}`$ be the [chain](../definitions/grh_chain_2.md) of the first $`i`$ theta lifts with these data: $`C_{x,0}=\mathrm{id}`$ and $`C_{x,i+1}=\Theta_{k_i}(v_{x,i})\circ C_{x,i}`$. A column $`y\in\mathcal C_D`$ is regarded as a stage-zero algebraic form through the inclusion of the [column space](../definitions/grh_column.md). Write $`A_{\mathfrak l}`$ for the mark exponent and $`T_{\mathfrak l}=p^{A_{\mathfrak l}}T_{\mathfrak l,r_p}`$ for the mark operator of $`\mathfrak l\in\Lambda`$, as in the statement.

Let $`(\mathfrak l_1,\ldots,\mathfrak l_k)`$, $`k=\#\Lambda`$, be the fixed enumeration of $`\Lambda`$ (each element exactly once) in which the product $`Y`$ is taken, so that $`Y=T_{\mathfrak l_1}\circ\cdots\circ T_{\mathfrak l_k}`$, an endomorphism of $`\mathcal C_D`$. Put

```math
r(j)=\#\Lambda\,\delta_p+\lambda_j\in\mathbb R\qquad(j\in\mathbb N),
```

so the claimed bound is $`p^{\sum_{j< m}r(j)}`$.

**Step 1 (choice of the modified data).** For every $`j\in\mathbb N`$ apply [moving mark operators into the lift datum of one stage](grh_exists_move_mark_operator.md) to $`P,D,p,\iota_p,\vartheta,\Psi,\Lambda`$ (all its hypotheses are hypotheses of the present statement), to the stage $`j`$, and to the list $`L=(\mathfrak l_1,\ldots,\mathfrak l_k)`$, which has no repetitions. Its operator $`Y_L=T_{\mathfrak l_1}\circ\cdots\circ T_{\mathfrak l_k}`$ is exactly $`Y`$. We obtain a complex-linear endomorphism $`t_j`$ of $`S_j`$ such that, writing $`\Phi_{x,j}=t_j(v_{x,j})`$, for every $`x\in\mathrm{supp}\Psi`$:

- (A) $`\omega_j(a,b)\Phi_{x,j}=t_j(\omega_j(a,b)v_{x,j})`$ for all $`a\in G_j`$ and $`b\in K_f(E,X_{j+1})`$;
- (B) $`\Theta_{k_j}(\Phi_{x,j})(C_{x,j}(y))=C_{x,j+1}(Y y)`$ for every column $`y\in\mathcal C_D`$;
- (C) if $`j< m`$, then for every family $`g=(g_{\mathfrak l})_{\mathfrak l\in\Lambda}`$ satisfying the conditions there, $`\omega_j(1,\iota_\Lambda(g))\Phi_{x,j}\in S^{\le c_j}_{k_j}(1,1)`$ with $`c_j=p^{\sum_{i=1}^{k}(\delta_p-A_{\mathfrak l_i})+\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+\lambda_j}`$.

For $`x\in\mathrm{supp}\Psi`$ let $`C'_{x,i}`$ be the chain of theta lifts with the modified data: $`C'_{x,0}=\mathrm{id}`$ and $`C'_{x,i+1}=\Theta_{k_i}(\Phi_{x,i})\circ C'_{x,i}`$.

**Claim 1.** For every $`x\in\mathrm{supp}\Psi`$, every $`i\in\mathbb N`$ and every column $`y\in\mathcal C_D`$,

```math
C'_{x,i}(y)=C_{x,i}(Y^iy).
```

*Proof.* Induction on $`i`$. For $`i=0`$ both sides equal $`y`$, since $`C'_{x,0}`$, $`C_{x,0}`$ and $`Y^0`$ are identities. Suppose the identity holds for $`i`$. Since $`Y`$ is an endomorphism of $`\mathcal C_D`$, the element $`Y^iy`$ is again a column, and (B) at stage $`i`$ applied to the column $`Y^iy`$ gives

```math
C'_{x,i+1}(y)=\Theta_{k_i}(\Phi_{x,i})\bigl(C'_{x,i}(y)\bigr)=\Theta_{k_i}(\Phi_{x,i})\bigl(C_{x,i}(Y^iy)\bigr)=C_{x,i+1}\bigl(Y(Y^iy)\bigr)=C_{x,i+1}(Y^{i+1}y).
```

This completes the induction.

**Claim 2.** Let $`f=\sum_{x\in\mathrm{supp}\Psi}\Psi(x)\,C'_{x,m}(v)`$, the [finite linear combination of theta-lift chains](../definitions/grh_chain_comb.md) $`\Theta^{\Psi,F}_{\vartheta,m}(v)`$ with the modified data $`F_{x,j}=\Phi_{x,j}`$. Then $`B_\mu(\vartheta,\Psi)(Y^mv)=\mathrm{Res}^{X_m}_{Y_m}f`$, where $`\mathrm{Res}^{X_m}_{Y_m}`$ is the [normalized restriction](../definitions/grh_restrict_to_y.md).

*Proof.* By the [definition](../definitions/grh_data_b_mu.md) of $`B_\mu`$, for a column $`y`$ the form $`B_\mu(\vartheta,\Psi)(y)`$ is the normalized restriction of $`\sum_{x\in\mathrm{supp}\Psi}\Psi(x)\,C_{x,m}(y)`$: evaluating this restriction at $`h`$ gives exactly the defining formula (evaluation at $`\mathrm{diag}(h,1)`$, then the branching matrix, then the scalar $`\prod_\tau\Phi_\tau(\overline\pi)^{-b_\tau}`$). Take $`y=Y^mv`$, a column because $`v\in\mathcal C_D`$ and $`Y`$ preserves $`\mathcal C_D`$. By Claim 1 with $`i=m`$, $`C_{x,m}(Y^mv)=C'_{x,m}(v)`$ for every $`x\in\mathrm{supp}\Psi`$, so the inner sum equals $`f`$.

**Claim 3.** For every $`g\in G_m`$, the [Weyl gauge](../definitions/grh_gauge_le.md) satisfies $`\lVert f(g)\rVert_{\iota_p,g}\le p^{\sum_{j< m}r(j)}`$.

*Proof.* Apply [the gauge bound for a chain of modified theta lifts](grh_gauge_le_chain.md) to $`P,D,p,\iota_p,\vartheta,\Psi`$, the operators $`t_j`$ of Step 1, the elements $`d_j=1\in G_j`$ for all $`j`$, the function $`r`$ above, and the column $`\phi=v`$. Its standing hypotheses are that $`\Psi`$ is a good datum for $`\vartheta`$ and that $`p`$ is coprime to $`\mathrm N(\vartheta)=\prod_{w\in Q}q_w`$; both are hypotheses here. We check its three remaining hypotheses.

1. *Commutation.* Let $`j\in\mathbb N`$, $`x\in\mathrm{supp}\Psi`$, $`a\in K^{\mathrm{col}}_j`$ and $`b\in K^{\mathrm{col}}_{j+1}`$. By the definition of the column congruence subgroup, $`K^{\mathrm{col}}_{j+1}`$ is contained in the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md) on $`X_{j+1}`$, whose elements are by definition elements of the base subgroup $`K_f(E,X_{j+1})`$. Hence $`b\in K_f(E,X_{j+1})`$, and $`a\in G_j`$; so (A) gives $`\omega_j(a,b)t_j(v_{x,j})=t_j(\omega_j(a,b)v_{x,j})`$.
2. *Raising.* Let $`x\in\mathrm{supp}\Psi`$ and $`j< m`$. Take the family $`g`$ with $`g_{\mathfrak l}=1`$ for every $`\mathfrak l\in\Lambda`$. Every $`\mathfrak l\in\Lambda`$ occurs in the list $`(\mathfrak l_1,\ldots,\mathfrak l_k)`$, so the condition "$`g_{\mathfrak l}=1`$ for $`\mathfrak l`$ in the list" holds and the condition for $`\mathfrak l`$ outside the list is vacuous. Each split-place embedding sends the identity to the identity, since its underlying matrix is $`1^{(\mathfrak l)}\bigl((1^{-1})^{(\mathfrak l)}\bigr)^*=I`$; hence $`\iota_\Lambda(g)=\prod_{\mathfrak l}\iota_{\mathfrak l}(1)=1`$. Since $`\omega_j`$ is a representation, $`\omega_j(1,1)`$ is the identity of $`S_j`$. Thus (C) gives $`\Phi_{x,j}\in S^{\le c_j}_{k_j}(1,1)`$. Because the list contains each element of $`\Lambda`$ exactly once,

   $`\displaystyle \sum_{i=1}^{k}(\delta_p-A_{\mathfrak l_i})+\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}=\#\Lambda\,\delta_p-\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}=\#\Lambda\,\delta_p,`$

   so $`c_j=p^{\#\Lambda\delta_p+\lambda_j}=p^{r(j)}`$. This is the required membership $`t_j(v_{x,j})=\Phi_{x,j}\in S^{\le p^{r(j)}}_{k_j}(d_j,d_{j+1})`$.
3. *Initial bound.* Since $`v`$ is an [integral column](../definitions/grh_integral_columns.md), $`\lVert v(g)\rVert_{\iota_p,g}\le1`$ for every $`g\in G_0`$, which is the hypothesis $`\mathcal G_0(gd_0,v(g))\le1`$ with $`d_0=1`$.

The lemma therefore gives $`\mathcal G_m(gd_m,\Theta^{\Psi,F}_{\vartheta,m}(v)(g))\le p^{\sum_{j< m}r(j)}`$ for every $`g\in G_m`$. Since $`d_m=1`$ and $`\Theta^{\Psi,F}_{\vartheta,m}(v)=\sum_{x}\Psi(x)\,C'_{x,m}(v)=f`$ (the composite of the $`m`$ lifts with data $`\Phi_{x,0},\ldots,\Phi_{x,m-1}`$ in order is $`C'_{x,m}`$), this is the claim.

**Claim 4.** $`p\ne N`$, where $`N`$ is the [chosen prime level](../definitions/grh_data_n_2.md) of $`D`$.

*Proof.* We show $`p< N`$. Since $`\Lambda`$ is marked, $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), so $`p< x_1=\exp(\log x_1)`$, the [scale](../definitions/grh_data_x1.md) $`x_1`$. By the requirements on [admissible data](../definitions/grh_data_2.md), $`s=22(e+1)`$ for some $`e\in\mathbb N`$ and $`s\le32\log x`$; hence $`\log x\ge 22/32>0`$. The scale inequalities $`10^6\log x\le\log x_1`$ and $`10^6\log x_1\le\log b`$ then give $`\log x_1>0`$ and $`\log b>0`$, and $`\log x_1\le10^{-6}\log b<\log b`$. The number of lifts is $`m=2^{e'+1}\ge1`$ for some $`e'\in\mathbb N`$, so the [interval bounds for the logarithmic level target](grh_log_level_target_mem_icc.md) give $`\lambda_N\ge m\log b\ge\log b`$, using $`\log b>0`$. By the definition of $`N`$, $`\log N\ge\lambda_N`$, where $`N`$ is prime, so $`N>0`$ and $`\exp(\log N)=N`$. Altogether $`\log x_1<\log N`$, and since $`\exp`$ is strictly increasing, $`x_1< N`$. Hence $`p< x_1< N`$.

**Claim 5.** For every $`c\in\mathbb R`$: if $`\lVert f(g)\rVert_{\iota_p,g}\le c`$ for every $`g\in G_m`$, then $`\lVert(\mathrm{Res}^{X_m}_{Y_m}f)(g)\rVert_{\iota_p,g}\le c`$ for every $`g\in G_f(E,Y_m)`$.

*Proof.* Apply [the diagonal gauge transfer](grh_restrict_to_y_of_diag.md) to $`Y_m`$ with $`d=1`$ and the stage-$`m`$ form $`f`$ (an algebraic form of weight $`(\kappa,e_m)`$ on $`X_m`$, being a linear combination of outputs of $`m`$ theta lifts). With $`d=1`$ its hypothesis on $`f`$ is exactly ours, so it remains to check its diagonal hypothesis $`M_\tau(1)=\mathrm{diag}(I,u_\tau)`$ for every $`\tau\in\Phi`$. Since $`\hat\sigma_\tau`$ is a unital ring homomorphism applied entrywise to $`1^{-1}=1`$, $`M_\tau(1)`$ is the identity matrix, so we must show $`u_\tau=1`$, that is, $`\overline{\mathfrak P_\tau}\notin\mathcal P_\pi`$, where $`\mathcal P_\pi`$ is the [set of places dividing](../definitions/grh_pi_places.md) $`\pi`$.

Suppose $`\overline{\mathfrak P_\tau}\in\mathcal P_\pi`$, so $`\pi\in\overline{\mathfrak P_\tau}`$. Since $`\pi\overline\pi=N`$ by the [choice](../definitions/grh_data_pi.md) of $`\pi`$ and $`\overline{\mathfrak P_\tau}`$ is an ideal, $`N\in\overline{\mathfrak P_\tau}`$. By [the membership](grh_p_mem_induced_place.md) of $`p`$ in the induced place, $`p\in\mathfrak P_\tau`$. The ideal $`\overline{\mathfrak P_\tau}`$ is the image of $`\mathfrak P_\tau`$ under complex conjugation of $`\mathcal O_E`$, which fixes the rational integer $`p`$; hence $`p=\overline p\in\overline{\mathfrak P_\tau}`$. By Claim 4, $`p`$ and $`N`$ are distinct primes, hence coprime, so there are integers $`\alpha,\beta`$ with $`\alpha p+\beta N=1`$. Then $`1\in\overline{\mathfrak P_\tau}`$, contradicting that $`\overline{\mathfrak P_\tau}`$ is a prime, hence proper, ideal. Thus $`u_\tau=1`$ for every $`\tau`$, and the lemma applies.

**Conclusion.** By Claim 3, the Weyl gauge of $`f`$ at $`1`$ is bounded by $`c=p^{\sum_{j< m}r(j)}`$. By Claim 5, the Weyl gauge of $`\mathrm{Res}^{X_m}_{Y_m}f`$ at $`1`$ is bounded by the same $`c`$, and by Claim 2, $`\mathrm{Res}^{X_m}_{Y_m}f=B_\mu(\vartheta,\Psi)(Y^mv)`$. Since $`r(j)=\#\Lambda\,\delta_p+\lambda_j`$, this is

```math
\lVert B_\mu(\vartheta,\Psi)(Y^mv)(g)\rVert_{\iota_p,g}\le p^{\sum_{j< m}\left(\#\Lambda\,\delta_p+\lambda_j\right)}\qquad\text{for every }g,
```

which is the statement.

## Formalization

```lean
lemma Data.IsGoodDatum.gaugeLe_markOperator_pow {v} (hv : v ∈ integralColumns) :
  GaugeLe 1 (p ^ ∑ j ∈ range D.m, (#Λ * D.deltaP p + liftLoss Λ j))
  (Bμ ϑ Ψ (((Λ.attach.toList.map hΛ.markOperator).prod ^ D.m) v)) :=
```
