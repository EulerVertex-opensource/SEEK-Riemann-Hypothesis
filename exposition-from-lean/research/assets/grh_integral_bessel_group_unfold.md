---
type: lemma
title: "One-Step Unfolding of the Bessel Period of a Theta Integral"
status: draft
source:
  kind: note
depends_on: [grh_tsum_integral_eq_of_not_survives, grh_grade_of_string_reversal, grh_agrees_with_t_mul_iff, grh_integral_tsum_block, grh_has_degree_ge_of_survives, grh_has_degree_ge_zero_mul_string_map_mul_sub, grh_const_term_congr_rat, grh_tsum_const_term_agrees_with_t, grh_has_sum_const_term, grh_exists_agrees_with_t, lib_adelic_quotient_finite_volume_reductive, grh_exists_rat_norm_le_height, grh_weil_model_complete_schwartz_bruhat, grh_is_cocompact_rat_bessel, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_unfold_step, grh_rat_bessel, grh_twisted_pair_weil, grh_space_quot_measure, grh_bessel_measure, grh_pair_theta_ker, grh_nonneg_maps, grh_rat_parabolic, grh_weil_data, grh_space_2, grh_grading_2, grh_bessel_group, grh_space_hom, grh_space_theta, grh_grade_of, grh_string_map, grh_grading_const_term, grh_hom_heis_op, grh_hom_at_point, grh_unipotent, grh_rat_coord_matrix, grh_grading_shift, grh_std_add_char, grh_space_height, grh_survives, grh_hom_bicharacter, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.integral_besselGroup_unfold"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "359-390"
  statement_hash: "eb123cb2928b"
  proof_hash: "d7b28c5f1393"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',X,X'`$ be finite sets, let $`s\in\mathbb N`$ and $`N\in E`$, and let $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon':\iota'\to\mathbb Z^\times`$ be sign vectors. Let $`V`$ and $`V'`$ be Hermitian [spaces](../definitions/grh_space_2.md) with adelic frames of the respective signs. Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameter $`N`$, complementary index set $`X`$, and string length $`s`$. Let $`Y'`$ be a grading of $`V'`$ with the same parameter $`N`$, complementary index set $`X'`$, and string length $`\max(s-1,0)`$. A grading identifies the basis indices with the disjoint union of its complementary indices and its string indices. The Gram matrix is the identity on the complementary block, is zero on the cross blocks, and pairs string indices $`i,j`$ only when $`i+j`$ is the string length minus one, with value $`1`$ for $`i\ne j`$ and $`-N`$ for $`i=j`$. The grading includes $`N=\bar N\ne0`$ and a chosen scalar $`c=\bar c\ne0`$.

Write $`G=G(E,\varepsilon)`$ and $`G'=G(E,\varepsilon')`$ for the adelic unitary groups in the given frames, and write $`\Gamma_V`$ and $`\Gamma_{V'}`$ for their rational subgroups. Let $`B_Y`$ and $`B_{Y'}`$ be the [Bessel subgroups](../definitions/grh_bessel_group.md), with [rational subgroups](../definitions/grh_rat_bessel.md) $`B_Y(E)=\Gamma_V\cap B_Y`$ and $`B_{Y'}(E)=\Gamma_{V'}\cap B_{Y'}`$. Here the Bessel subgroup fixes each nonnegative-grade string vector modulo the span of string vectors of strictly higher grade, in rational coordinates. Write $`\mu_Y`$ for the [Bessel measure](../definitions/grh_bessel_measure.md) on $`B_Y`$, obtained by weighting its specified Haar measure by the chosen counting-measure cutoff for $`B_Y(E)`$. On $`G'`$ let $`\mu_{V'}`$ be the [cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md), and let $`\mu_1`$ be the measure obtained in the same way from $`B_{Y'}(E)`$. These weight the specified Haar measure on $`G'`$ by the chosen counting-measure cutoffs for $`\Gamma_{V'}`$ and $`B_{Y'}(E)`$, respectively.

Let $`P:G\to\mathbb C`$. For each finite set $`n`$, let $`\alpha_n`$ be a continuous circle-valued character of the norm-one adelic group of $`E`$ that is trivial on its rational points, and put $`\mathbf a=(\alpha_n)_n`$. Let $`W=\mathrm{Hom}(V,V')`$ be the [Hermitian Hom space](../definitions/grh_space_hom.md) and $`\Phi\in\mathcal S(W)`$, its Weil representation model. Write $`\omega_{\mathbf a}`$ for the [determinant-twisted Weil representation of the pair](../definitions/grh_twisted_pair_weil.md), with twist $`\alpha_\iota(\det h)\alpha_{\iota'}(\det g)^{-1}`$ at $`(g,h)`$, and $`\theta_W`$ for the [theta functional](../definitions/grh_space_theta.md) on that model. Write $`\lambda=\mathrm{gr}_Y`$ and $`\lambda'=\mathrm{gr}_{Y'}`$ for the integer [grades](../definitions/grh_grade_of.md), and let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). For a target weight function $`d:\iota'\to\mathbb Z`$, write $`C_{Y,d}(f;w)`$ for the [constant term along maps of positive degree](../definitions/grh_grading_const_term.md). It is the Haar probability mean over adelic rectangular matrices modulo rational matrices, evaluated at the chosen representatives $`z`$, of $`(\varrho_{V\to V'}(w) f)(\mathrm{vec}_{V,V'}(z_{>0,d}))`$. Here $`\varrho_{V\to V'}`$ is the [Heisenberg operator](../definitions/grh_hom_heis_op.md), $`\mathrm{vec}_{V,V'}`$ are the [frame coordinates](../definitions/grh_hom_at_point.md), and $`z_{>0,d}`$ keeps precisely the entries $`(b,a)`$ with $`d(b)>\lambda(a)`$.

Suppose $`P`$ is $`Y`$-generic. This means that $`P`$ is continuous, is left invariant under $`B_Y(E)`$, and satisfies

```math
P(ug)=\psi_E\!\left(\frac{j}{2}\mathrm{tr}(\mathsf L_Y\,M_V(u))\right)P(g)
```

for every $`g\in G`$ and every $`u`$ in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$ for which $`M_V(u)-I`$ raises grades by at least two. Here $`M_V(u)`$ is the [matrix](../definitions/grh_rat_coord_matrix.md) of $`u`$ in rational coordinates, $`\mathsf L_Y`$ is the [shift matrix](../definitions/grh_grading_shift.md) of $`Y`$, $`j`$ is the distinguished scalar in the Weil datum, and $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$.

For every $`x\in G`$ and every $`y:G'\to\mathbb C`$ that is automorphic and rapidly decreasing in the following senses, the conclusion below holds. Automorphy means that $`y`$ is continuous, is left invariant under $`\Gamma_{V'}`$, and is right invariant under some open subgroup of the finite adelic factor. Rapid decay means that for every $`m\in\mathbb N`$ there is a real constant $`C_m`$ such that $`|y(h)|\,\mathrm{ht}_{V'}(h)^m\le C_m`$ for all $`h\in G'`$, where $`\mathrm{ht}_{V'}`$ is the [height](../definitions/grh_space_height.md).

Define the unfolded function times $`y`$ by

```math
F(h)=\left(\int_{B_Y} P(rx)\,C_{Y,\lambda'}\bigl(\omega_{\mathbf a}(rx,h)\Phi;\mathsf T\bigr)\,d\mu_Y(r)\right)y(h).
```

Then $`F`$ is integrable on $`G'`$ with respect to $`\mu_1`$, and

```math
\int_{B_Y} P(rx)\left(\int_{G'}\theta_W\bigl(\omega_{\mathbf a}(rx,h)\Phi\bigr)y(h)\,d\mu_{V'}(h)\right)d\mu_Y(r)
=\int_{G'}F(h)\,d\mu_1(h).
```

The Bochner integrals use item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`\mathrm{Mat}_{\iota'\times\iota}(E)`$ for the additive group of rational rectangular matrices embedded in the adeles. For $`d=0`$ or $`d=\lambda'`$, let $`\mathcal M^{\ge0}_{Y,d}`$ be the [subgroup of rational matrices of nonnegative degree](../definitions/grh_nonneg_maps.md) and $`Q_d=\mathrm{Mat}_{\iota'\times\iota}(E)/\mathcal M^{\ge0}_{Y,d}`$. Thus $`\mathcal M^{\ge0}_{Y,d}`$ consists of matrices whose $`(b,a)`$ entry is zero whenever $`d(b)<\lambda(a)`$. The spaces $`Q_d`$ are countable. Since [string reversal negates the grade](grh_grade_of_string_reversal.md), string reversal negates $`\lambda'`$, so both choices of $`d`$ are negated by string reversal and satisfy $`d\le\max(\lambda',0)`$ pointwise. These are the two weight hypotheses of [the vanishing of nonsurviving orbits in Bessel unfolding](grh_tsum_integral_eq_of_not_survives.md).

For $`q\in Q_d`$, let $`w_q`$ denote its chosen rational representative. Define

```math
k_d(q,h,r)=P(rx)\,C_{Y,d}\bigl(\omega_{\mathbf a}(rx,h)\Phi;w_q\bigr)y(h),
\qquad J_d(q,h)=\int_{B_Y} k_d(q,h,r)\,d\mu_Y(r).
```

Let $`S_d\subseteq Q_d`$ be the set on which $`w_q`$ agrees with $`\mathsf T`$ in every entry $`(b,a)`$ with $`0<\lambda(a)`$ and $`\lambda'(b)<\lambda(a)`$. These entries are independent of the representative because $`d(b)\le\max(\lambda'(b),0)<\lambda(a)`$ at every such position. For $`\gamma\in B_Y(E)`$ and $`\delta\in P_{V',d}(E)`$, the [rational parabolic subgroup](../definitions/grh_rat_parabolic.md), the action on $`Q_d`$ sends $`[w]`$ to $`[M_{V'}(\delta)wM_V(\gamma)^{-1}]`$. The source and target factors commute. By [the characterization of the Bessel subgroup by agreement with the string map](grh_agrees_with_t_mul_iff.md), if $`q\in S_d`$, its translate by $`(\gamma,\delta)`$ belongs to $`S_d`$ exactly when $`\delta\in B_{Y'}`$. Since $`\delta`$ is rational, this is equivalent to $`\delta\in B_{Y'}(E)`$. In particular the source factor preserves $`S_d`$.

The cancellation result for nonsurviving orbits gives joint continuity of $`k_d(q,\cdot,\cdot)`$ and the covariance $`k_d((\gamma,\delta)q,\delta h,\gamma r)=k_d(q,h,r)`$. It also gives the following identity for each $`h`$. If $`A\subseteq L\subseteq Q_d`$ and every $`q\in L\setminus A`$ has a representative $`w_q`$ that does not [survive](../definitions/grh_survives.md) for $`(Y,Y',d)`$, and $`L\setminus A`$ is preserved by the source factor, then

```math
\sum_{q\in A}J_d(q,h)=\int_{B_Y}\sum_{q\in L}k_d(q,h,r)\,d\mu_Y(r).
```

Here the survival test is equality of the two [Hom-space bicharacter](../definitions/grh_hom_bicharacter.md) values $`\beta_{V,V'}(\mathsf TM_V(u),\mathsf T)`$ and $`\beta_{V,V'}(w_qM_V(u),w_q)`$ for every $`u\in N_Y`$ such that $`M_V(u)-I`$ raises source grades by at least two and $`w_q(M_V(u)-I)`$ raises degrees from $`\lambda`$ to $`d`$ by at least one.

We record absolute bounds before using this identity. The same cancellation result supplies, for each $`d`$, a finite constant $`A_d`$ such that for every subset $`S\subseteq Q_d`$, every $`r,h`$ and every $`\delta\in P_{V',d}(E)`$,

```math
\sum_{q\in S}|k_d(q,h,r)|\le A_d\,|y(h)|\,\|\omega_{\mathbf a}(1,\delta h)\|.
```

By [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), $`\mathcal S(W)`$ is a complex Banach space under its $`L^1`$ norm, so the [theta kernel for the pair](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{V,V'}_{\alpha_\iota,\alpha_{\iota'}}`$ is a theta kernel for the spaces $`V,V'`$ on $`\mathcal S(W)`$ with representation $`\omega_{\mathbf a}`$. Apply [the polynomial height bound for theta-kernel operator norms](grh_exists_rat_norm_le_height.md) to this kernel at the source identity $`1\in G`$. Fix a natural exponent $`m`$ above its threshold. For each $`h\in G'`$ choose $`\delta\in\Gamma_{V'}`$ with $`\|\omega_{\mathbf a}(1,\delta h)\|\le 2^m\mathrm{ht}_{V'}(h)^m`$. At weight zero every rational target element preserves the grading filtration, so this $`\delta`$ belongs to $`P_{V',0}(E)`$. Substituting it in the cancellation bound and applying rapid decay at the same exponent gives

```math
\sum_{q\in S}|k_0(q,h,r)|
\le A_0\cdot 2^m |y(h)|\mathrm{ht}_{V'}(h)^m
\le A_0\cdot 2^m C_m = M
```

for every $`h,r,S`$. To see that $`\mu_Y`$ is finite, put $`\Lambda=B_Y(E)`$ and let $`\mu`$ be the specified left Haar measure on $`B_Y`$, so that $`d\mu_Y=\beta\,d\mu`$. Each adelic unitary group $`G,G'`$ is locally compact, second countable, and Hausdorff with its Borel $`\sigma`$-algebra, and its rational subgroup is discrete because $`E`$ is discrete in $`\mathbb A_E`$. Since $`B_Y`$ is defined by closed entrywise equations on the continuous rational-coordinate matrix $`M_V`$, it is a closed subgroup of $`G`$ and therefore locally compact, second countable, and Hausdorff with its Borel $`\sigma`$-algebra; its subgroup $`\Lambda=\Gamma_V\cap B_Y`$ is discrete in $`B_Y`$ and hence countable. By part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), a counting-measure cutoff for $`\Lambda`$ on $`B_Y`$ exists, so the chosen density $`\beta\colon B_Y\to[0,\infty]`$ is measurable and satisfies $`\sum_{\gamma\in\Lambda}\beta(\gamma r)=1`$ for every $`r\in B_Y`$. Because $`B_Y(E)`$ [is cocompact](grh_is_cocompact_rat_bessel.md) in $`B_Y`$, there is a compact (hence closed and Borel measurable) set $`C\subseteq B_Y`$ meeting every left $`\Lambda`$-orbit, so $`\sum_{\gamma\in\Lambda}\mathbf 1_C(\gamma r)\ge1`$ for all $`r\in B_Y`$. By Tonelli's theorem, left invariance of $`\mu`$ (substituting $`t=\gamma r`$), and the cutoff identity (reindexing $`\gamma\mapsto\gamma^{-1}`$ in $`\Lambda`$),

```math
\mu_Y(B_Y)
=\int_{B_Y}\beta(r)\,d\mu(r)
\le\int_{B_Y}\sum_{\gamma\in\Lambda}\mathbf 1_C(\gamma r)\,\beta(r)\,d\mu(r)
=\sum_{\gamma\in\Lambda}\int_C\beta(\gamma^{-1}t)\,d\mu(t)
=\int_C\sum_{\gamma\in\Lambda}\beta(\gamma^{-1}t)\,d\mu(t)
=\mu(C)<\infty,
```

since Haar measure is finite on compact sets. Because $`G'`$ and $`B_Y`$ are second countable and $`\mu_Y`$ is finite, joint continuity of $`k_0(q,\cdot,\cdot)`$ and the uniform bound $`M`$ imply that every $`J_0(q,\cdot)`$ is Borel measurable. By the triangle inequality for integrals and Tonelli, $`\sum_{q\in S}|J_0(q,h)|\le\int_{B_Y}\sum_{q\in S}|k_0(q,h,r)|\,d\mu_Y(r)\le M\mu_Y(B_Y)<\infty`$, and Fubini then permits interchanging the countable sum over $`S`$ with integration in $`r`$. [The measure](../library/borel_finiteness_properties/assets/lib_adelic_quotient_finite_volume_reductive.md) $`\mu_{V'}`$ is finite, as [finite quotient volume, part 5](grh_adelic_cutoff_finite_volume_level.md) gives for the framed space $`V'`$. Thus the bound $`M\mu_Y(B_Y)`$ has finite integral against $`\mu_{V'}`$.

Let $`D\subseteq Q_0`$ be the saturation of $`S_0`$ under $`\Gamma_{V'}`$. If $`w_q`$ survives at weight zero, [the rational unitary normalization of a surviving matrix](grh_exists_agrees_with_t.md) gives $`\delta\in\Gamma_{V'}`$ for which $`M_{V'}(\delta)w_q`$ agrees with $`\mathsf T`$. Representative independence of the prescribed entries then gives $`\delta q\in S_0`$, so $`q\in D`$. Thus the survival test fails on $`Q_0\setminus D`$. This complement is preserved by $`B_Y(E)`$ because the source factor preserves $`S_0`$ and commutes with the target action. Taking $`A=D`$ and $`L=Q_0`$ in the cancellation identity gives

```math
\sum_{q\in D}J_0(q,h)=\int_{B_Y}\sum_{q\in Q_0}k_0(q,h,r)\,d\mu_Y(r).
```

Apply [unfolding of integrals over the saturation of a block](grh_integral_tsum_block.md) to the inclusion $`\Gamma_{V'}\hookrightarrow G'`$, the subgroup $`B_{Y'}(E)`$, the action on $`Q_0`$, the sets $`S_0,D`$, and the functions $`J_0`$. The image is discrete, and the ambient measure is the specified Haar measure. The condition on translates of elements of $`S_0`$ is the agreement criterion above, and the saturation condition holds by definition of $`D`$. Covariance with $`\gamma=1`$ gives $`J_0(\delta q,\delta h)=J_0(q,h)`$. Measurability and the required finite integral of $`\sum_{q\in D}|J_0(q,h)|`$ follow from the preceding bounds. The result thus proves that $`H(h)=\sum_{q\in S_0}J_0(q,h)`$ is $`\mu_1`$-integrable and that

```math
\int_{G'}\sum_{q\in D}J_0(q,h)\,d\mu_{V'}(h)=\int_{G'}H(h)\,d\mu_1(h).
```

For fixed $`r,h`$, apply [the summation of graded constant terms](grh_has_sum_const_term.md) at $`d=0`$ to $`f=\omega_{\mathbf a}(rx,h)\Phi`$. It gives $`\sum_{q\in Q_0}C_{Y,0}(f;w_q)=f(0)=\theta_W(f)`$, where the final equality is the evaluation convention of the Weil model at zero. The bound on the sum of absolute values of $`k_0`$ and finiteness of $`\mu_Y`$ and $`\mu_{V'}`$ give absolute integrability on their product. Thus the last two displayed identities and Fubini identify $`\int_{G'}H\,d\mu_1`$ with the iterated integral on the left of the theorem. In fact the inner integral is absolutely convergent for each $`r`$. Rational invariance of the theta kernel allows $`h`$ to be replaced by the height-reduced $`\delta h`$ inside the theta factor. Factoring the representation as $`\omega_{\mathbf a}(rx,1)\omega_{\mathbf a}(1,\delta h)`$ then bounds the absolute inner integrand by $`\|\theta_W\|\,\|\omega_{\mathbf a}(rx,1)\|\,\|\Phi\|\,2^m C_m`$, which is integrable against $`\mu_{V'}`$.

To identify $`H`$, fix $`r,h`$ and again write $`f=\omega_{\mathbf a}(rx,h)\Phi`$. By [Fourier averaging of constant terms on classes agreeing with the string map](grh_tsum_const_term_agrees_with_t.md), the sums of $`C_{Y,d}(f;w_q)`$ over $`S_d`$ for $`d=0`$ and $`d=\lambda'`$ are equal. Both equal the same Haar probability mean over adelic matrices $`v:V'\to V`$ modulo rational matrices, at the chosen representatives, of

```math
\frac{(\varrho_{V\to V'}(A(v)^{\#}) f)(0)}{\psi_E\bigl(j\mathrm{tr}(A(v)\mathsf T)\bigr)},
\qquad
A(v)_{ab}=\begin{cases}
v_{ab}&\max(0,\lambda'(b))<\lambda(a),\\
0&\text{otherwise}.
\end{cases}
```

Here $`{}^{\#}`$ is the form adjoint. The formula depends on $`\lambda,\lambda'`$ and $`\mathsf T`$, and its character denominator has modulus one. The constant-term bound in the summation result gives absolute summability at both weights for this fixed $`f`$. Multiplying by $`P(rx)y(h)`$ and using the justified sum-integral interchange at weight zero gives

```math
H(h)=\int_{B_Y}\sum_{q\in S_{\lambda'}}k_{\lambda'}(q,h,r)\,d\mu_Y(r).
```

Let $`q_{\mathsf T}=[\mathsf T]\in Q_{\lambda'}`$. The matrix $`\mathsf T`$ is rational by its definition, and $`q_{\mathsf T}\in S_{\lambda'}`$. If $`q\in S_{\lambda'}`$ survives at weight $`\lambda'`$, then [the nonnegative degree of the difference from the string map under survival](grh_has_degree_ge_of_survives.md) gives $`w_q-\mathsf T\in \mathcal M^{\ge0}_{Y,\lambda'}`$, hence $`q=q_{\mathsf T}`$. The source factor fixes $`q_{\mathsf T}`$. Indeed [the degree bound for the change in the string map under the two Bessel group actions](grh_has_degree_ge_zero_mul_string_map_mul_sub.md), with the target element equal to $`1`$ and the source element equal to $`\gamma^{-1}`$, gives $`\mathsf TM_V(\gamma)^{-1}-\mathsf T\in \mathcal M^{\ge0}_{Y,\lambda'}`$. Since the source factor preserves $`S_{\lambda'}`$ and acts by bijections, it preserves $`S_{\lambda'}\setminus\{q_{\mathsf T}\}`$. The cancellation identity at $`d=\lambda'`$ now applies with $`A=\{q_{\mathsf T}\}`$ and $`L=S_{\lambda'}`$. It gives $`H(h)=J_{\lambda'}(q_{\mathsf T},h)`$. In this singleton term [the invariance of the constant term on rational cosets](grh_const_term_congr_rat.md) permits evaluation at $`\mathsf T`$ in place of the chosen representative of $`q_{\mathsf T}`$. Pulling the scalar $`y(h)`$ out of the $`r`$-integral yields $`J_{\lambda'}(q_{\mathsf T},h)=F(h)`$. The $`\mu_1`$-integrability and integral identity already proved for $`H`$ therefore give both conclusions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L359-L390)

```lean
/-- One unfolding step, s = s' + 1: for P as in `Grading.IsGeneric` and y rapid continuous on [G'],
the [B]-period at x of P times the theta integral of y is ∫ P'_x·y over B'(E⁺)∖G'(𝔸), which
converges absolutely.

Known result: Transfer of Bessel and Fourier–Jacobi periods under a theta lift (one unfolding
step). -/
lemma integral_besselGroup_unfold : let F := Y.unfoldStep Y' α Φ P x * y; Integrable F
    Y'.ratBessel.qms ∧ ∫ r, P (r * x) * ∫ h, θ _ (twistedPairWeil α (val r * x, h) Φ) * y
    h ∂V'.quotMeasure ∂Y.besselMeasure = Y'.ratBessel.qms[F] := by
  choose _ _ R Q using ((pairThetaKer V V' _ _).exists_rat_norm_le_height 1).exists
  obtain ⟨⟨k, hk⟩, L⟩ := exists_eq, tsum_integral_eq_of_not_survives Y' α Φ hP x hy
  obtain ⟨⟨e, ⟨o⟩⟩, K, n, m, _, B⟩ := L _ Y'.gradeOf_stringReversal (by simp) rfl,
    L 0 (by simp) (by simp) hk
  have B h := (B h ⟨_, R h, nofun⟩ · · |>.trans (by grw [← ofReal_norm, norm_smul, Q,
    mul_left_comm, (hy' _).choose_spec]))
  have t γ w h := (n γ w).2.trans (Y.agreesWithT_mul_iff _ γ⁻¹.1.2.2 h _)
  let := compHom (ratMatrices E ι' ι ⧸ Y.nonnegMaps 0) (.inr Y.ratBessel (V'.ratParabolic 0))
  have I := (integral_tsum_block (μ := ℙ) val_injective ((V'.ratParabolic 0).range_subtype.trans
    (inf_of_le_left nofun)) inf_le_left (fun δ ↦ (t _ · ·.out |>.trans (and_iff_right δ.2.1).symm))
    (@mem_ofPred _ · _) (m · |>.stronglyMeasurable.integral_prod_right (ν := Y.besselMeasure)
    |>.measurable) (by simp [← n ⟨1, ·⟩ · |>.1 ·, (mk_eq_one _).2]) (.inl (by
    grw [enorm_integral_le_lintegral_enorm, (lintegral_tsum (by fun_prop)).ge, B]
    simp [mul_lt_top_iff, -withDensity_apply]))).imp_right (·.1)
  have e := (e · {.mk'' ⟨_, _, rfl⟩} _ (by exact fun w e b a _ l ↦ sub_eq_zero.1 (eq_iff_sub_mem.1
    (w.out_eq'.trans e) b a (by omega))) fun w ⟨h, l⟩ ↦ ⟨(l <| out_eq' w ▸ eq_iff_sub_mem.2 ·) ∘
    Y.hasDegreeGe_of_survives _ h.out, fun γ ↦
    ⟨(o ..).2.2 ((Y.agreesWithT_mul_iff _ γ⁻¹.2.2 h _).2 (by simp)), ((MulAction.injective _).ne
    l).trans_eq (eq_iff_sub_mem.2 (Y.hasDegreeGe_zero_mul_stringMap_mul_sub γ⁻¹.2.2 (by simp)))⟩⟩)
  rw [funext (K · _ _ .rfl nofun), funext (K · _ univ le_top ?_), integral_integral_swap] at I
  simp (disch := simp) only [hk, (hasSum_unique _).tsum_eq, tsum_mul_left, tsum_mul_right,
    default_coe_singleton, integral_mul_const,
    Y.constTerm_congr_rat Y'.gradeOf_stringReversal _ _ (out_eq' _), Y.tsum_constTerm_agreesWithT,
    (tsum_univ _).trans (Y.hasSum_constTerm (Y' := Y') _).1.tsum_eq] at *
  simpa only [← e, mul_assoc, integral_const_mul] using! I
  exacts [⟨by fun_prop, .of_bounded_enorm coe_ne_top (.of_forall fun _ ↦
    enorm_tsum_le_tsum_enorm.trans (B ..))⟩, fun w ⟨_, h⟩ ↦ ⟨(Y.exists_agreesWithT _ _ w.out.2
    · |>.elim fun δ ⟨e, i⟩ ↦ h ⟨⟨δ, e, nofun⟩, (n ..).2.2 (by simpa)⟩), (⟨⟨⟩, fun ⟨δ, e⟩ ↦ h ⟨δ, by
    simpa [smul_smul] using t ⟨·⁻¹, 1⟩ _ e⟩⟩)⟩]
```
