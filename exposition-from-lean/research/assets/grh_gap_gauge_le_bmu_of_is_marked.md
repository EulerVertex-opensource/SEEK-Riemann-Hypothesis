---
type: lemma
title: "Gauge bound for the restriction of a marked translate of an integral column"
status: draft
source:
  kind: note
depends_on: [grh_gap_gauge_le_mark_operator_pow, grh_gap_sum_low_columns_le, grh_gap_le_jet_exponent, grh_le_loss, grh_m_eq_two_mul_varrho_add_two, grh_ne_and_odd_and_dvd, grh_induced_place_neg_pow_mul_of_odd, grh_log_level_target_mem_icc, grh_p_mem_induced_place, grh_mem_ud4]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_integral_columns, grh_data_b_mu, grh_gauge_le, grh_is_full_mark, grh_is_marked, grh_data_loss, grh_gain, grh_column, grh_hecke_split, grh_ceil_log_m, grh_weyl_gauge, grh_tops, grh_data_phi, grh_is_served, grh_is_small_nonsplit, grh_collision_sum, grh_is_collision, grh_data_place_of_int, grh_data_kappa, grh_data_n, grh_data_f, grh_data_a, grh_data_x1, grh_place_mul_equiv, grh_at_split, grh_boxes, grh_chosen_level, grh_column_level, grh_data_n_2, grh_data_pi, grh_data_tame_char, grh_f_natural, grh_gal_of_place, grh_kf, grh_parameters_place_class, grh_place_of_int]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.gaugeLe_Bmu_of_isMarked"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "255-260"
---

## Statement

Let $`P`$ be admissible parameters ([Definition A.363](../definitions/grh_parameters_2.md)) and $`D`$ admissible data ([Definition A.373](../definitions/grh_data_2.md)) for $`P`$, with $`m`$ theta lifts and CM field $`E`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`\vartheta\in\mathrm{Twist}`$ be a twist ([Definition A.308](../definitions/grh_data_twist.md)) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a good datum ([Definition A.394](../definitions/grh_is_good_datum.md)) for $`\vartheta`$, and let $`v\in\mathcal C_{\mathrm{int},\iota}`$ be an integral column ([Definition A.493](../definitions/grh_integral_columns.md)). Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is fully marked (Definition 3.37 of the paper; in particular marked for $`D`$ at $`p`$). For $`\mathfrak l\in\Lambda`$ write $`T_{\mathfrak l}`$ for the mark operator of $`\mathfrak l`$: the $`\mathcal O_{\iota_p}`$-linear endomorphism $`p^{A_{\mathfrak l}}\,T_{\mathfrak l,r_p}`$ of the column space $`\mathcal C_D`$ ([Definition A.389](../definitions/grh_column.md)), where $`T_{\mathfrak l,r_p}`$ is the Hecke operator at the split place $`\mathfrak l`$ ([Definition A.285](../definitions/grh_hecke_split.md)) restricted to $`\mathcal C_D`$, $`r_p`$ is the ceiling logarithm of $`m`$ to base $`p`$ (Definition 3.36 of the paper), and $`A_{\mathfrak l}`$ is the mark exponent of $`\mathfrak l`$. Let $`Y=\prod_{\mathfrak l\in\Lambda}T_{\mathfrak l}`$, the product taken in a fixed order. Then the Weyl gauge (Definition 3.7 of the paper) of $`B_\mu(\vartheta,\Psi)(Y^m v)`$ at $`1`$ is bounded by $`p^{2\mathrm{loss}_{\mathrm{col}}(p)-\mathrm{gain}(p)}`$ (a real power), where $`B_\mu(\vartheta,\Psi)`$ is the restriction map ([Definition A.495](../definitions/grh_data_b_mu.md)), $`\mathrm{loss}_{\mathrm{col}}(p)`$ is the loss (Definition 3.32 of the paper) and $`\mathrm{gain}(p)`$ is the gain ([Definition A.361](../definitions/grh_gain.md)).

## Proof

**Common place conventions.** Write $`E=E_D=E(P,s_D)`$, $`K=\mathbb Q(i\sqrt d)`$, $`N_1=N_1(P,s_D)`$, and $`\Phi=V^\infty(E)`$. The infinite-place classes and integer labels of Definition 2.10 of the paper use the parameter constructions of [Definitions A.370](../definitions/grh_parameters_place_class.md) and [A.369](../definitions/grh_place_of_int.md). For $`q\mid N_1`$, the class map is the [Cyclotomic isomorphism from infinite places to residue-class units](../definitions/grh_place_mul_equiv.md) followed by reduction modulo $`q`$. At $`q=N_1`$ the reduction is the identity, so $`v\mapsto[v]_{N_1}`$ and $`\mathrm{cyc}`$ are the same map on $`\Phi`$. The class map and the integer labels use this same cyclotomic isomorphism, which is formed from the [Isomorphism from infinite places to the Galois group](../definitions/grh_gal_of_place.md) defined using the base embedding that transports the group structure.

The full label map is a bijection and transports multiplication in both conventions, so the group laws and the identity places coincide. Each base embedding represents the place labeled $`1`$ and extends the inclusion of $`K`$ into $`\mathbb C`$. The two embeddings representing any infinite place are complex conjugates and restrict to distinct embeddings of the imaginary quadratic field $`K`$. Thus exactly one representative extends the inclusion of $`K`$, and the two base embeddings agree. For the same reason, at each $`v\in\Phi`$ the fixed CM-type representative specified in [Definition A.448](../definitions/grh_f_natural.md) and the over-$`K`$ representative used in [Marked finite places at a small nonsplit prime](../definitions/grh_is_marked.md) are the same embedding $`\Phi_v`$. The induced prime in both conventions is therefore

```math
\mathfrak P_v=\{z\in\mathcal O_E:|\iota_p(\Phi_v(z))|_p<1\}=w_{\iota_p}(v).
```

The common labeling gives the same set $`\mathrm{Tops}`$ of places of class $`1`$ modulo $`N_0`$ ([Definition A.359](../definitions/grh_tops.md)). It also gives $`u(\nu)=\sigma_\nu`$ for every integer $`\nu`$, since both integer labels assign the identity place to a nonunit class ([Definition A.369](../definitions/grh_place_of_int.md) and Infinite place of $`E_D`$ attached to an integer $`\nu`$ [↗](../definitions/grh_data_place_of_int.md)). Hence the order of the class of $`u(-p)`$ modulo $`N_0`$ is $`o_0(p)`$ in [When a natural number is served](../definitions/grh_is_served.md). The short-number test, the ceiling logarithm, and the small nonsplit condition agree by Definitions 3.31 and 3.36 of the paper. The markedness and covering conditions of Definition 3.37 of the paper therefore hold for the same $`\Lambda`$, $`\mathrm{Tops}`$, and induced primes $`\mathfrak P_v`$ in the library conventions.

Put $`\mathrm{ev}=\{\sigma\in\Phi:\mathfrak P_\sigma\in\Lambda\}`$, $`T=\#(\mathrm{Tops}\cap\mathrm{ev})`$, $`f=\#\Phi`$, $`L=\log b`$, $`\ell=\mathrm{loss}_{\mathrm{col}}(p)`$, and $`\gamma=\mathrm{gain}(p)`$. Use the rounded scale $`a`$, the scale $`x_1`$, the ranks $`n_j`$, and the column multiplicities $`\kappa_\sigma(h)`$ of $`D`$. With the lift loss and jet exponent of Definitions 3.40 and 3.41 of the paper, put, for $`j<m`$,

```math
\begin{aligned}
r_j(\sigma)&=\sum_{\substack{h<n_{j+1}\\h\ne1}}\kappa_\sigma(h),&
J_j&=J_{p,j}(\mathrm{ev}),\\
\lambda_j&=r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)-J_j,&
\delta_p&=r_p f(n_m+r_p).
\end{aligned}
```

By [Lemma A.400](grh_m_eq_two_mul_varrho_add_two.md), $`m=2\varrho+2\ge2`$.

**Step 1 (restriction of the Hecke operator and reduction to an exponent bound).** Fix $`\mathfrak l\in\Lambda`$. Markedness gives $`\mathfrak l\ne\overline{\mathfrak l}`$, so the pair lies over a split place of the maximal real subfield. The place $`\mathfrak l`$ is some $`\mathfrak P_\sigma`$ and contains $`p`$ by The induced prime ideal contains $`p`$ [↗](grh_p_mem_induced_place.md). Its conjugate also contains $`p`$. Write $`N=N_{\mathrm{lev}}`$ for the chosen prime level of [Definition A.305](../definitions/grh_data_n_2.md) and $`g_i=\mathbf g_D(i)`$ for $`i=0,1`$. Since $`p<x_1`$ and $`p\ge2`$, we have $`\log x_1>0`$. Admissibility ([Definition A.373](../definitions/grh_data_2.md)) gives $`L\ge10^6\log x_1`$ and $`g_i\ge e^{10L}`$. By [Bounds for the logarithmic level target](grh_log_level_target_mem_icc.md) and the choice of $`N`$, we have $`mL\le\lambda_N\le\log N`$. Thus

```math
p<x_1<e^L\le e^{mL}\le e^{\lambda_N}\le N,\qquad
g_i\ge e^{10L}>x_1.
```

The primes $`N,g_0,g_1`$ differ from the rational prime $`p`$, so their images are units at both places of the pair. The integer $`\pi`$ of [Chosen algebraic integer whose product with its conjugate is the level](../definitions/grh_data_pi.md) is a unit there as well, since $`\pi`$ and $`\overline\pi`$ are integral and $`\pi\overline\pi=N`$.

By [Definition A.389](../definitions/grh_column.md), write $`\mathcal C_D=V_D^{K_D}`$ in the right-translation representation $`\rho_D`$, with $`K_D=K_D^{\mathrm{col}}(0)`$. Put $`U_{\mathfrak l}=\mathrm{GL}_{X_0}(\mathcal O_{E_{\mathfrak l}})`$ and let $`\iota_{\mathfrak l}`$ be the split embedding of [Homomorphism into the finite adelic unitary group at a split place](../definitions/grh_at_split.md). For $`u\in U_{\mathfrak l}`$, its image has components $`u`$ and $`(\overline{u^{-1}})^T`$ at the pair and identity elsewhere. The image and its inverse are integral everywhere, so the image lies in the integral subgroup of [Definition A.132](../definitions/grh_kf.md), using the componentwise integrality criterion of [Lemma A.87](grh_mem_ud4.md). Its chosen-place reductions are identities because those places lie over the $`g_i`$ ([Definition A.385](../definitions/grh_chosen_level.md)). The last-row condition modulo $`\pi`$ of [Definition A.388](../definitions/grh_column_level.md) is automatic at the pair, where $`\pi`$ is a unit, and holds elsewhere by the identity components. Thus $`\iota_{\mathfrak l}(U_{\mathfrak l})\subseteq K_D`$. Conversely, for $`k\in K_D`$ the component $`u=k_{\mathfrak l}`$ lies in $`U_{\mathfrak l}`$, and unitarity gives $`k_{\overline{\mathfrak l}}=(\overline{u^{-1}})^T`$. Hence $`\iota_{\mathfrak l}(u)^{-1}k`$ is in $`K_D`$ and has identity components at the pair.

On a $`K_D`$-fixed vector each summand of the split Hecke operator of [Definition A.285](../definitions/grh_hecke_split.md) is independent of the representative of $`xU_{\mathfrak l}`$. Its support is invariant under multiplication on either side by $`U_{\mathfrak l}`$. Integral matrices and their integral inverses preserve the entry bounds on the matrices and their inverses, and unit determinants preserve determinant valuation. Applying the same observation to multiplication by the inverse gives equality of the supports. The action of $`\iota_{\mathfrak l}(U_{\mathfrak l})`$ on the sum permutes the contributing cosets. The subgroup with identity components at the pair commutes with each summand and fixes the input vector. If the support is infinite, the defining finitary sum is zero. Thus the split Hecke operator preserves $`\mathcal C_D`$.

By Definition 3.44 of the paper and the common top and induced-place conventions, the mark exponent is $`A_{\mathfrak l}=a\,\#\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$. The scaled, restricted operator is complex-linear, hence $`\mathcal O_{\iota_p}`$-linear. By [Definition A.308](../definitions/grh_data_twist.md), the twist supplies the tame character for the restriction map of [Definition A.495](../definitions/grh_data_b_mu.md), with the same support $`Q`$ as in [Weight-zero automorphic characters with prescribed tame support](../definitions/grh_data_tame_char.md). Since full marking implies marking, [Lemma A.736](grh_gap_gauge_le_mark_operator_pow.md) applies to $`\vartheta,\Psi,v,\Lambda`$ with the same operators and product order. For every $`g`$ it gives

```math
\bigl\lVert B_\mu(\vartheta,\Psi)(Y^m v)(g)\bigr\rVert_{\iota_p,g}\le p^c,
\qquad c=\sum_{j<m}\bigl(\#\Lambda\,\delta_p+\lambda_j\bigr).
```

The gauge at translate $`1`$ uses the lattice at $`g\cdot1=g`$ (Definition 3.7 of the paper). Since $`p>1`$, it suffices to show $`c\le 2\ell-\gamma`$.

**Claim 1 ($`\Lambda\ne\varnothing`$ and $`\chi_K(p)=-1`$).** The identity place has class $`1`$ modulo $`N_0`$, so it is a top. Full covering puts its induced prime or its conjugate in $`\Lambda`$, so $`\Lambda\ne\varnothing`$. The served clause then gives $`\chi_K(p)=-1`$ (Definitions 3.37 of the paper and 3.36 of the paper).

**Claim 2 ($`C_D(p,\mathrm{ev})=0`$).** Suppose $`(p,e)`$ gives a collision at $`\tau`$ outside $`\mathrm{ev}`$ in the sense of [Collision of infinite places outside an excluded set](../definitions/grh_is_collision.md). By [Prime exclusion, parity, and order divisibility for a collision](grh_ne_and_odd_and_dvd.md), $`e`$ is odd. Since $`\tau\in\mathrm{Tops}\setminus\mathrm{ev}`$, full covering puts $`\overline{\mathfrak P_\tau}`$ in $`\Lambda`$. By Claim 1 and the oddness of $`e`$, [Conjugation of the induced prime by an odd power of the class of an inert prime's negative](grh_induced_place_neg_pow_mul_of_odd.md) gives

```math
\mathfrak P_{\sigma_{-(p^e)}\tau}=\overline{\mathfrak P_\tau}\in\Lambda.
```

Thus $`\sigma_{-(p^e)}\tau\in\mathrm{ev}`$, contradicting the collision condition. The sum of Definition 3.42 of the paper and the [Weighted sum of collisions outside an excluded set](../definitions/grh_collision_sum.md) use the same tests and weights by the common labeling and top set. Every summand vanishes, so $`C_D(p,\mathrm{ev})=0`$.

**Step 2 (bound at each stage).** Fix $`j<m`$. The Loss term $`\mathrm{loss}_D(p)`$ at a natural-number index [↗](../definitions/grh_data_loss.md) equals $`\ell`$ by the shared formula and short-number test (Definition 3.32 of the paper). For the marked set with the common $`\mathrm{ev}`$, [Bound for the low columns at the even places of a marked set](grh_gap_sum_low_columns_le.md) gives

```math
\#\Lambda\,\delta_p+r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)
\le\frac{\ell}{m}+T\frac{a}{x_1}.
```

Markedness gives the small nonsplit condition, so [Lower bound for the jet exponent by the gain and the collision sum](grh_gap_le_jet_exponent.md) also applies at $`j`$ and $`\mathrm{ev}`$. The two jet formulas use the same box count ([Number of boxes in columns of height below a cutoff](../definitions/grh_boxes.md)), the same three terms of the coupling count, and the same product $`\sigma_{-(p^e)}\sigma`$. Their column multiplicities ([Number of columns of a given height at an infinite place](../definitions/grh_data_kappa.md)) agree because they use the same ranks, top and thick sets, and rounded weights of $`D`$. The jet exponent in the bound is therefore $`J_j`$ (Definition 3.41 of the paper). Its gain is $`\gamma`$, since the local ask uses the same integer labels, place multiplication, and nominal weights, followed by the same sum over tops and the same forced part (Definitions 3.30 of the paper and [A.361](../definitions/grh_gain.md)). Claim 1 gives $`(1-\chi_K(p))/2=1`$ and Claim 2 gives $`C_D(p,\mathrm{ev})=0`$. Hence

```math
J_j\ge\frac{\gamma}{m}+T\frac{a}{x_1}-\frac{fL^2(a/p)}{m}.
```

By [A lower bound for the allowed loss](grh_le_loss.md), $`fL^2(a/p)\le\ell`$. Subtracting the jet lower bound from the low-column upper bound and using $`m>0`$ gives

```math
\#\Lambda\,\delta_p+\lambda_j
\le\frac{\ell-\gamma+fL^2(a/p)}{m}
\le\frac{2\ell-\gamma}{m}.
```

**Step 3 (summation).** Summing over the $`m`$ stages gives $`c\le2\ell-\gamma`$. The gauge bound in Step 1 therefore gives the asserted bound $`p^{2\ell-\gamma}`$ at translate $`1`$.


## Formalization

```lean
lemma Data.IsGoodDatum.gaugeLe_Bmu_of_isMarked (hΛ : D.IsFullMark Λ) : GaugeLe 1 (p ^ (2 * D.loss
  p - D.gain p)) (Bμ ϑ Ψ (((Λ.attach.toList.map hΛ.markOperator).prod ^ D.m) v)) :=
```
