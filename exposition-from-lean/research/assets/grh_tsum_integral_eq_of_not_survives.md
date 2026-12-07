---
type: lemma
title: "Vanishing of nonsurviving orbits in Bessel unfolding"
status: draft
source:
  kind: note
depends_on: [grh_is_cocompact_rat_bessel, grh_has_sum_const_term, grh_exists_splitting_const_term, grh_const_term_congr_rat, grh_const_term_mul, grh_integral_tsum_orbit, grh_gap_unipotent_mul_const_term, grh_has_degree_ge_zero_of_mem_bessel_group, grh_continuous_pair_weil, grh_adelic_cutoff_finite_volume_level, grh_integral_quot_measure_stages, grh_integral_quot_measure_tsum]
uses_definitions: [grh_string_reversal, grh_grade_of, grh_nonneg_maps, grh_bessel_group, grh_grading_const_term, grh_twisted_pair_weil, grh_survives, grh_rat_bessel, grh_rat_parabolic, grh_bessel_measure, grh_agrees_with_t, grh_rat_coord_matrix, grh_pair_weil, grh_space_2, grh_grading_2, grh_unipotent, grh_weil_data, grh_aut_char, grh_space_hom, grh_grading_is_generic, grh_grading_shift, grh_string_map, grh_hom_bicharacter, grh_raw_theta, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.tsum_integral_eq_of_not_survives"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "313-349"
  statement_hash: "9cb2a2f5eb57"
  proof_hash: "9e4898885c61"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`\mathbb A_E`$ for its adele ring. Let $`\iota,\iota',X,X'`$ be finite index sets, let $`s\in\mathbb N`$ and $`N\in E`$, and let $`\varepsilon:\iota\to\{\pm1\}`$ and $`\varepsilon':\iota'\to\{\pm1\}`$. Take framed Hermitian [spaces](../definitions/grh_space_2.md) $`V,V'`$ with these index sets and signs. A frame identifies the adelic Gram matrix with the specified diagonal sign matrix at the infinite places and with the identity at the finite places. Write $`G=G(E,\varepsilon)`$ and $`G'=G(E,\varepsilon')`$ for the corresponding adelic unitary groups in frame coordinates, $`M_V(g)`$ and $`M_{V'}(h)`$ for their [matrices in rational coordinates](../definitions/grh_rat_coord_matrix.md), and $`\Gamma_V,\Gamma_{V'}`$ for their rational subgroups.

Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with residual index set $`X`$, parameter $`N`$, and string length $`s`$. Let $`Y'`$ be a grading of $`V'`$ with residual index set $`X'`$, the same parameter $`N`$, and string length $`\max(s-1,0)`$. Here a grading of length $`m`$ specifies a basis-index bijection from the disjoint union of the residual indices and $`\{0,\ldots,m-1\}`$, with the identity Gram block on the residual indices and an orthogonal string block. In the string block, position $`i`$ pairs with position $`m-1-i`$ with entry $`1`$, or with entry $`-N`$ when these positions coincide. The grading also requires $`N`$ to be nonzero and fixed by conjugation and supplies a nonzero conjugation-fixed scalar $`c`$. Write $`\mathrm{gr}_Y`$ and $`\mathrm{gr}_{Y'}`$ for the integer [grades](../definitions/grh_grade_of.md), equal to zero on the residual indices and to $`m-1-2i`$ on string position $`i`$ in length $`m`$. Let the [string reversal](../definitions/grh_string_reversal.md) $`\mathrm{rev}_{Y'}`$ fix the residual indices of $`Y'`$ and reverse its string.

Let $`B_Y\le G`$ be the [Bessel subgroup](../definitions/grh_bessel_group.md). In rational coordinates its defining condition is that each nonnegative-grade string column of $`M_V(r)`$ agrees with the identity in all rows of grade at most that of the column. Let $`\Lambda=B_Y(E)=\Gamma_V\cap B_Y`$ be the [rational Bessel subgroup](../definitions/grh_rat_bessel.md), and let $`\mu_Y`$ be the [Bessel measure](../definitions/grh_bessel_measure.md) on $`B_Y`$, the chosen Haar measure $`\mu_{B_Y}`$ weighted by the cutoff for $`\Lambda\backslash B_Y`$. Write $`N_Y`$ for the [unipotent subgroup](../definitions/grh_unipotent.md) of elements $`u`$ for which $`M_V(u)-I`$ strictly raises $`Y`$-grades. A matrix has degree at least $`j`$ from weights $`p`$ to weights $`q`$ if its entry $`(b,a)`$ vanishes whenever $`q(b)< p(a)+j`$.

Take $`P:G\to\mathbb C`$, fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$, and let $`\mathbf a=(\alpha(n))_n`$ assign to each finite set $`n`$ an element $`\alpha(n)`$ of $`\widehat{[U(1)]}`$, the [continuous circle-valued characters of the norm-one adeles trivial on rational points](../definitions/grh_aut_char.md). Put $`W=\mathrm{Hom}(V,V')`$, the framed Hermitian [Hom space](../definitions/grh_space_hom.md), and let $`\Phi\in\mathcal S(W)`$, the oscillator Banach model with its $`L^1`$ norm. Write $`\omega_{\mathbf a}(g,h)=\omega_{\alpha(\iota),\alpha(\iota')}(g,h)`$ for the [determinant-twisted Weil representation on the Hom space](../definitions/grh_pair_weil.md). This is the Weil action on the Hom space for $`(g,h)`$ acting by $`z\mapsto hzg^{-1}`$ in frame coordinates, multiplied by $`\alpha(\iota)(\det h)\alpha(\iota')(\det g)^{-1}`$.

Assume that $`P`$ is $`Y`$-generic [↗](../definitions/grh_grading_is_generic.md). Thus $`P`$ is continuous and left $`\Lambda`$-invariant, and for $`u\in N_Y`$ with $`M_V(u)-I`$ of degree at least $`2`$ from $`\mathrm{gr}_Y`$ to $`\mathrm{gr}_Y`$, it satisfies $`P(ug)=\psi_E((j/2)\mathrm{tr}(\mathsf L_Y\,M_V(u)))P(g)`$ for every $`g\in G`$. Here $`\psi_E`$ is the standard adelic additive character, $`j`$ is from the Weil datum, and $`\mathsf L_Y`$ is the grading's rational [string shift](../definitions/grh_grading_shift.md). Fix $`x\in G`$. Take $`y:G'\to\mathbb C`$ and assume that $`y`$ is automorphic for $`V'`$, meaning that $`y`$ is continuous, left $`\Gamma_{V'}`$-invariant, and right invariant under some open subgroup of the finite adelic factor. Fix $`d:\iota'\to\mathbb Z`$ satisfying $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ and $`d(b)\le\max(\mathrm{gr}_{Y'}(b),0)`$ for every $`b\in\iota'`$.

Let $`Q`$ be the additive group of rational $`\iota'\times\iota`$ matrices, embedded diagonally in the adelic matrices, modulo the subgroup of matrices of degree at least zero from $`\mathrm{gr}_Y`$ to $`d`$. For $`w\in Q`$ write $`\widetilde w`$ for a fixed rational matrix representative. Let $`P_{V',d}(E)\le\Gamma_{V'}`$ be the [rational parabolic subgroup](../definitions/grh_rat_parabolic.md), consisting of elements whose rational-coordinate matrices have degree at least zero from $`d`$ to $`d`$. The action of $`\Lambda\times P_{V',d}(E)`$ on $`Q`$ sends $`w`$ to the class of $`M_{V'}(\eta)\widetilde w M_V(\lambda^{-1})`$ for $`\gamma=(\lambda,\eta)`$.

Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). It kills the residual block and its only possible nonzero entries match equal string positions in source and target. In odd source length the coefficient is $`1`$, $`-Nc`$, or $`c`$ according as the source grade is positive, zero, or negative, where $`c`$ is the scalar of $`Y`$. In even source length the coefficient is $`c`$ at positive grade and $`1`$ at negative grade. A matrix $`z`$ [agrees](../definitions/grh_agrees_with_t.md) with $`\mathsf T`$ above positive grades when $`z_{ba}=\mathsf T_{ba}`$ whenever $`0<\mathrm{gr}_Y(a)`$ and $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$; we then say briefly that $`z`$ agrees with $`\mathsf T`$. A matrix $`z`$ [survives](../definitions/grh_survives.md) for $`(Y,Y',d)`$ when every $`u\in N_Y`$ such that $`M_V(u)-I`$ has $`Y`$-degree at least $`2`$ and $`z(M_V(u)-I)`$ has degree at least $`1`$ from $`\mathrm{gr}_Y`$ to $`d`$ satisfies $`\beta_{V,V'}(\mathsf TM_V(u),\mathsf T)=\beta_{V,V'}(zM_V(u),z)`$. Here $`\beta_{V,V'}`$ is the [Heisenberg bicharacter](../definitions/grh_hom_bicharacter.md) of $`W`$ in rational matrix coordinates.

For $`F\in\mathcal S(W)`$ and an adelic matrix $`z`$, write $`C_{Y,d}(F;z)`$ for the [constant term](../definitions/grh_grading_const_term.md). This is the Haar probability integral over $`\mathbb A_E^{\iota'\times\iota}/E^{\iota'\times\iota}`$ obtained by taking the chosen representative of the integration variable, retaining only coordinates $`(b,a)`$ with $`d(b)>\mathrm{gr}_Y(a)`$, and evaluating the Heisenberg translate of $`F`$ by $`z`$ at that retained matrix in the frame of $`W`$. Both $`z`$ and the retained matrix are converted from rational to frame coordinates. Evaluation of a model vector $`F`$ at a frame vector $`v`$ here is $`\theta^{\mathrm{raw}}_W(\varrho_W(v)F)`$, where $`\theta^{\mathrm{raw}}_W`$ is the [raw theta functional](../definitions/grh_raw_theta.md).

Suppose $`k:Q\times G'\times B_Y\to\mathbb C`$ has the formula

```math
k(w,h,r)=P(rx)\,C_{Y,d}(\omega_{\mathbf a}(rx,h)\Phi;\widetilde w)\,y(h).
```

Then all four assertions hold.

1. For every $`h\in G'`$ and $`A,B\subseteq Q`$ with $`A\subseteq B`$, suppose that for each $`w\in B\setminus A`$, the matrix $`\widetilde w`$ does not survive for $`(Y,Y',d)`$ and $`(\lambda,1)\cdot w\in B\setminus A`$ for every $`\lambda\in\Lambda`$. Then

   $`\displaystyle \sum_{w\in A}'\int_{B_Y} k(w,h,r)\,d\mu_Y(r) =\int_{B_Y}\sum_{w\in B}' k(w,h,r)\,d\mu_Y(r).`$

2. For every $`\gamma=(\lambda,\eta)\in\Lambda\times P_{V',d}(E)`$ and $`w\in Q`$, one has $`k(\gamma\cdot w,\eta h,\lambda r)=k(w,h,r)`$ for every $`h\in G'`$ and $`r\in B_Y`$, and

   $`\displaystyle \widetilde{\gamma\cdot w}\text{ agrees with }\mathsf T \quad\Longleftrightarrow\quad M_{V'}(\eta)\widetilde w M_V(\lambda^{-1})\text{ agrees with }\mathsf T.`$

3. For every $`w\in Q`$, the map $`(h,r)\mapsto k(w,h,r)`$ is continuous on $`G'\times B_Y`$.

4. There exists a finite nonnegative real number $`a`$ such that, for every $`h\in G'`$, $`\delta\in P_{V',d}(E)`$, $`S\subseteq Q`$, and $`r\in B_Y`$,

```math
\sum_{w\in S}'\|k(w,h,r)\|_e\le
\bigl\|y(h)\,\omega_{\mathbf a}(1,\delta h)\bigr\|_e\,a.
```

The norm on the left is the complex modulus. The norm on the right is the extended operator norm of the scalar multiple of the bounded operator. Both norms and $`a`$ are viewed in $`[0,\infty]`$. The sums range over the indicated subsets. The prime denotes the unordered sum, with value zero for a nonsummable complex family, and the integrals are Bochner integrals, with value zero for a nonintegrable integrand.

## Proof

Fix $`\gamma=(\lambda,\eta)`$ and $`w`$. The matrix $`z=M_{V'}(\eta)\widetilde w M_V(\lambda^{-1})`$ is rational and represents $`\gamma\cdot w`$. Indeed the rational subgroups preserve rational matrices, and multiplying on either side by the indicated matrices preserves degree at least zero on the subgroup defining $`Q`$, since [Bessel subgroup elements have degree at least zero in rational coordinates](grh_has_degree_ge_zero_of_mem_bessel_group.md), by the definition of $`P_{V',d}(E)`$, and by the lower degree bounds for matrix products. By [the invariance of the constant term on rational cosets](grh_const_term_congr_rat.md), the chosen representative of $`\gamma\cdot w`$ can be replaced by $`z`$ in the constant term. The rational-pair case of [the transformation of the constant term under rational Bessel and parabolic elements](grh_const_term_mul.md), with $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$, then sends the matrix argument back to $`M_{V'}(\eta^{-1})zM_V(\lambda)=\widetilde w`$ as it removes the left translations by $`\lambda`$ and $`\eta`$ from the two Weil arguments. Left invariance of $`P`$ and $`y`$ gives the asserted equality of kernels. Also, $`\widetilde{\gamma\cdot w}-z`$ has degree at least zero from $`\mathrm{gr}_Y`$ to $`d`$. If $`0<\mathrm{gr}_Y(a)`$ and $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$, then $`d(b)\le\max(\mathrm{gr}_{Y'}(b),0)<\mathrm{gr}_Y(a)`$. The two representatives therefore have the same $`(b,a)`$ entry at every position tested by agreement with $`\mathsf T`$. This proves the equivalence in assertion 2.

Under the same oddness assumption on $`d`$, [the splitting of the Hom space along positive degrees](grh_exists_splitting_const_term.md) expresses $`F\mapsto C_{Y,d}(F;\widetilde w)`$ as the Heisenberg operator at $`\widetilde w`$ followed by the splitting's bounded zero-term map and the bounded theta functional of its residual space. It is thus a continuous complex-linear functional for every fixed $`w`$. By definition, $`\omega_{\mathbf a}=\omega_{\alpha(\iota),\alpha(\iota')}`$, so by [joint continuity of the determinant-twisted Weil representation of a unitary pair](grh_continuous_pair_weil.md), the map $`((g,h),F)\mapsto\omega_{\mathbf a}(g,h)F`$ is continuous on $`G\times G'\times\mathcal S(W)`$. Since $`B_Y\le G`$ carries the subspace topology and right multiplication by $`x`$ in $`G`$ is continuous, the map $`(h,r)\mapsto((rx,h),\Phi)`$ from $`G'\times B_Y`$ to $`G\times G'\times\mathcal S(W)`$ is continuous; composing the two maps shows that $`(h,r)\mapsto\omega_{\mathbf a}(rx,h)\Phi`$ is continuous into $`\mathcal S(W)`$. Composing with the continuous linear functional $`F\mapsto C_{Y,d}(F;\widetilde w)`$ and multiplying by $`(h,r)\mapsto P(rx)`$ and $`(h,r)\mapsto y(h)`$—which are continuous because $`P`$ is continuous by $`Y`$-genericity, $`y`$ is continuous by automorphicity, and $`r\mapsto rx`$ is continuous on $`B_Y\le G`$—proves assertion 3.

The uniform-bound part of [the summation of graded constant terms](grh_has_sum_const_term.md) supplies a finite $`C\ge0`$ such that, for every $`F\in\mathcal S(W)`$,

```math
\sum_{w\in Q}'\|C_{Y,d}(F;\widetilde w)\|_e\le C\|F\|_e.
```

By [the cocompactness of the rational points in the adelic Bessel subgroup](grh_is_cocompact_rat_bessel.md), there is a compact $`K\subseteq B_Y`$ such that every $`r\in B_Y`$ has $`\lambda r\in K`$ for some $`\lambda\in\Lambda`$. By [joint continuity of the determinant-twisted Weil representation of a unitary pair](grh_continuous_pair_weil.md) composed with $`t\mapsto((tx,1),\Phi)`$, together with the continuity of $`P`$ and of right multiplication in $`G`$, the map $`t\mapsto\|P(tx)\,\omega_{\mathbf a}(tx,1)\Phi\|`$ is continuous on $`B_Y`$. Since $`K\subseteq B_Y`$ is compact, this continuous nonnegative function on $`K`$ has a finite nonnegative upper bound $`D`$. Given $`h,\delta,S,r`$, choose such a $`\lambda`$ and set $`t=\lambda r`$. Assertion 2 gives $`k(w,h,r)=k((\lambda,\delta)\cdot w,\delta h,t)`$. The reindexing is injective since it is a group action. Set $`F=y(\delta h)P(tx)\,\omega_{\mathbf a}(tx,\delta h)\Phi`$. The translated summands are constant terms of $`F`$ by linearity. Their extended norm sum is bounded by the sum over all of $`Q`$ and hence by $`C\|F\|_e`$. The composition law for the representation applied to $`(tx,\delta h)=(1,\delta h)(tx,1)`$, together with $`y(\delta h)=y(h)`$, gives

```math
F=\bigl(y(h)\,\omega_{\mathbf a}(1,\delta h)\bigr)\bigl(P(tx)\,\omega_{\mathbf a}(tx,1)\Phi\bigr).
```

The operator-norm inequality bounds $`\|F\|_e`$ by $`\|y(h)\,\omega_{\mathbf a}(1,\delta h)\|_e D`$. Thus $`a=CD`$ works simultaneously for all four variables in assertion 4.

Fix $`h`$ and sets $`A,B`$ satisfying assertion 1. For every $`S\subseteq Q`$, assertion 4 with $`\delta=1`$ bounds the nonnegative sum of the norms by a finite constant independent of $`r`$. To see that $`\mu_Y(B_Y)<\infty`$, write $`\mu_Y=\beta\nu`$ where $`\nu`$ is the left Haar measure on $`B_Y`$ and $`\beta\colon B_Y\to[0,\infty]`$ is the chosen counting-measure cutoff for $`\Lambda`$ on $`B_Y`$ (which satisfies $`\sum_{\lambda\in\Lambda}\beta(\lambda r)=1`$ for every $`r\in B_Y`$, as a measurable counting-measure cutoff exists for the discrete subgroup $`\Lambda`$ of the locally compact, second-countable Hausdorff group $`B_Y`$). For the compact set $`K\subseteq B_Y`$ constructed above, every $`r\in B_Y`$ has $`\lambda r\in K`$ for some $`\lambda\in\Lambda`$, so $`\sum_{\lambda\in\Lambda}\mathbf 1_K(\lambda r)\ge 1`$. Integrating against $`\beta(r)\,d\nu(r)`$, applying Tonelli's theorem (valid since $`\Lambda`$ is countable and $`\nu`$ is $`\sigma`$-finite), substituting $`t=\lambda r`$ by left invariance of $`\nu`$, and reindexing $`\lambda\mapsto\lambda^{-1}`$ gives

```math
\mu_Y(B_Y)=\int_{B_Y}\beta(r)\,d\nu(r)\le\int_{B_Y}\beta(r)\sum_{\lambda\in\Lambda}\mathbf 1_K(\lambda r)\,d\nu(r)=\int_K\sum_{\lambda\in\Lambda}\beta(\lambda^{-1}t)\,d\nu(t)=\nu(K)<\infty.
```

Hence the measure $`\mu_Y`$ is finite, so the lower integral of that sum is finite. The quotient $`Q`$ is countable, and the summands on $`B_Y`$ are measurable by assertion 3. The finite lower integral also bounds the sum of the absolute values of their integrals, by Tonelli and the integral norm inequality. In particular summing integrals of a countable family with integrable absolute sum gives, for each $`S`$,

```math
J(S):=\sum_{w\in S}'\int_{B_Y} k(w,h,r)\,d\mu_Y(r)
=\int_{B_Y}\sum_{w\in S}'k(w,h,r)\,d\mu_Y(r).
```

Put $`Z=B\setminus A`$. Since $`B=A\sqcup Z`$, absolute convergence gives $`J(B)=J(A)+J(Z)`$. The stability hypothesis makes $`Z`$ a $`\Lambda`$-set via $`\lambda\mapsto(\lambda,1)`$. Partition $`Z`$ into its $`\Lambda`$-orbits. Absolute convergence allows regrouping $`J(Z)`$ by the fibers of the orbit map, so it suffices to show that the sum of the integrals on each orbit is zero.

For an orbit $`O\subseteq Z`$, choose a representative $`w_0\in O`$. Let $`\mu_{B_Y}`$ be the Haar measure on $`B_Y`$ used in $`\mu_Y`$, and let $`\Lambda_{w_0}\le B_Y`$ be the image of the stabilizer of $`w_0`$ under the inclusion $`\Lambda\hookrightarrow B_Y`$. Write $`\mu_{\Lambda_{w_0}}`$ for $`\mu_{B_Y}`$ weighted by the chosen cutoff for $`\Lambda_{w_0}`$. The source rational subgroup is discrete, so its subgroups $`\Lambda`$ and $`\Lambda_{w_0}`$ are discrete in $`B_Y`$. The adelic unitary group is locally compact, second countable, and Hausdorff with its Borel measurable structure. Its closed subgroup $`B_Y`$ inherits these properties, using the closedness of the Bessel subgroup. Assertion 2 with second group component $`1`$ yields the equivariance required by [unfolding an orbit sum over the image of a stabilizer](grh_integral_tsum_orbit.md) on $`Z`$. Its finiteness hypothesis holds by the lower integral bound for $`S=Z`$. Applying it to the inclusion $`\Lambda\hookrightarrow B_Y`$ and the orbit of $`w_0`$ yields

```math
\sum_{w\in O}'\int_{B_Y} k(w,h,r)\,d\mu_Y(r)
=\int_{B_Y} k(w_0,h,r)\,d\mu_{\Lambda_{w_0}}(r).
```

The same result gives left $`\Lambda_{w_0}`$-invariance and integrability for the representative kernel against the stabilizer's cutoff measure. The kernel is continuous by assertion 3.

Since $`\widetilde w_0`$ does not survive, there is $`u\in N_Y`$ with both degree conditions in the definition of survival and with unequal bicharacter values there. View $`u`$ in $`B_Y`$, since the unipotent subgroup is contained in the Bessel subgroup. Apply [the transformation law of the constant term](grh_gap_unipotent_mul_const_term.md) of a $`Y`$-generic function under the unipotent subgroup with both source arguments equal to $`rx`$ and target argument $`h`$. Since $`(ur)x=u(rx)`$, multiplication by $`y(h)`$ gives, for every $`r\in B_Y`$,

```math
k(w_0,h,ur)=\xi\,k(w_0,h,r),\qquad
\xi=\frac{\beta_{V,V'}(\mathsf TM_V(u),\mathsf T)}{\beta_{V,V'}(\widetilde w_0M_V(u),\widetilde w_0)}.
```

Both bicharacter values have modulus one. Hence the denominator is nonzero, $`|\xi|=1`$, and the inequality of the two values gives $`\xi\ne1`$. Write $`\Delta=\Lambda_{w_0}`$ and $`F(r)=k(w_0,h,r)`$. For $`s,t\in B_Y`$ set $`\psi(s,t)=|F(sut)-\xi F(st)|`$, and let $`H`$ be the stabilizer of $`\psi`$ under left translation in its first variable. This subgroup is closed, since $`F`$ is continuous and hence each condition $`\psi(vs,t)=\psi(s,t)`$ is closed in $`v`$. It contains $`\Delta`$ by left invariance of $`F`$. It also contains $`u`$, since left translation by $`u`$ multiplies both terms inside the absolute value by $`\xi`$ and $`|\xi|=1`$. Thus for $`s\in H`$ and $`t\in B_Y`$ we have $`\psi(s,t)=\psi(1,t)=0`$, so $`F(sut)=\xi F(st)`$.

Since $`H`$ is a closed subgroup of the locally compact, second-countable Hausdorff topological group $`B_Y`$, it inherits these properties with its Borel measurable structure, and therefore carries a left Haar measure $`\nu`$. The left action of the closed subgroup $`H`$ on $`B_Y`$ is continuous and proper. By [cutoff existence, part 1](grh_adelic_cutoff_finite_volume_level.md), applied to the image of $`\nu`$ under inversion (a right Haar measure, which is nonzero, finite on compact sets, and $`\sigma`$-finite), there is a measurable density $`p:B_Y\to[0,\infty]`$ with $`\int_H p(s^{-1}r)\,d\nu(s)=1`$ for every $`r\in B_Y`$. Put $`m=p\,\mu_{B_Y}`$. Since $`\mu_{B_Y}`$ is $`\sigma`$-finite and $`p`$ is measurable, $`m`$ is s-finite, and $`(t,s)\mapsto st`$ carries $`m\otimes\nu`$ to $`\mu_{B_Y}`$ because, by left invariance of $`\mu_{B_Y}`$ and Tonelli's theorem, the image measure has density $`\int_H p(s^{-1}r)\,d\nu(s)=1`$ against $`\mu_{B_Y}`$. Viewed in $`H`$, the subgroup $`\Delta`$ is discrete in the subspace topology. Let $`b:H\to[0,\infty]`$ be the chosen counting cutoff for $`\Delta`$ in $`H`$, which exists by [part 3](grh_adelic_cutoff_finite_volume_level.md) and satisfies $`\sum_{\gamma\in\Delta}b(\gamma s)=1`$ for every $`s\in H`$; in particular $`0\le b(s)\le 1`$ for every $`s\in H`$. The inclusion $`H\hookrightarrow B_Y`$ maps $`\Delta\le H`$ onto $`\Delta=\Lambda_{w_0}\le B_Y`$, and $`F`$ is continuous (hence Borel measurable), left $`\Delta`$-invariant, and integrable against $`\mu_\Delta`$. Hence [unfolding in stages](grh_integral_quot_measure_stages.md) gives

```math
\int_{B_Y} F\,d\mu_\Delta=\int_{B_Y} I(t)\,dm(t),\qquad
I(t)=\int_H F(st)\,d(b\nu)(s).
```

Fix $`t\in B_Y`$. If $`I(t)=0`$, this fiber contributes zero. Suppose $`I(t)\ne0`$. By item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), $`s\mapsto F(st)`$ is then integrable against $`b\nu`$. Since $`0\le b(s)\le 1`$ for all $`s\in H`$, the function $`\varphi_t(s)=b(s)F(st)`$ is $`\nu`$-integrable with integral $`\int_H\varphi_t\,d\nu=\int_H F(st)\,d(b\nu)(s)=I(t)`$. Since $`u\in H`$, right translation $`R_u(s)=su`$ is a homeomorphism of $`H`$ commuting with left translations. Its image measure $`(R_u)_*\nu`$ is therefore a left Haar measure on $`H`$, so by uniqueness of left Haar measure up to a positive scalar we have $`(R_u)_*\nu=d_u\nu`$ for some $`d_u>0`$. In particular, $`\varphi_t\circ R_u`$ is $`\nu`$-integrable with integral $`\int_H(\varphi_t\circ R_u)\,d\nu=\int_H\varphi_t\,d((R_u)_*\nu)=d_u\int_H\varphi_t\,d\nu=d_u I(t)`$. Apply [unfolding a subgroup orbit sum](grh_integral_quot_measure_tsum.md) to $`\varphi_t\circ R_u`$ for the discrete subgroup $`\Delta\le H`$. For every $`s\in H`$, left $`\Delta`$-invariance of $`F`$, the cutoff identity $`\sum_{\gamma\in\Delta}b(\gamma su)=1`$, and the relation $`F(sut)=\xi F(st)`$ yield the unconditionally convergent orbit sum

```math
\sum_{\gamma\in\Delta} b(\gamma su)F(\gamma sut)
=F(sut)\sum_{\gamma\in\Delta} b(\gamma su)
=\xi F(st).
```

Integrating against $`b\nu`$ gives $`d_u I(t)=\int_H(\varphi_t\circ R_u)\,d\nu=\int_H\xi F(st)\,d(b\nu)(s)=\xi I(t)`$. Since $`d_u>0`$, $`|\xi|=1`$, and $`\xi\ne 1`$, we have $`d_u\ne\xi`$ (the only positive real number of modulus one is $`1`$), contradicting $`I(t)\ne0`$. Thus $`I(t)=0`$ for every $`t\in B_Y`$, so $`\int_{B_Y} F\,d\mu_\Delta=\int_{B_Y} I(t)\,dm(t)=0`$, and hence both the stabilizer integral and the orbit sum on $`O`$ vanish. This holds on every orbit, giving $`J(Z)=0`$. The formula for $`J(B)`$ then gives the equality in assertion 1.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L313-L349)

```lean
/-- Let s′ = s − 1, P generic (`Grading.IsGeneric`), y continuous and invariant under rational
points, d odd under duality, d ≤ max(grade, 0). The terms k_w(h, r) = P(rx)·ct_d(ω(rx, h)Φ)(w)·y(h)
are continuous, rationally equivariant and absolutely summable uniformly in r; ∑_A ∫ k_w dr = ∫ ∑_B
k_w dr if A ⊆ B, with B∖A stable under `Grading.ratBessel` and satisfying the negation of
`Grading.Survives` at d. -/
lemma tsum_integral_eq_of_not_survives (hd : ∀ b, d (Y'.stringReversal b) = -d b) (hS : d ≤
  Y'.gradeOf ⊔ 0) {k} (hk : k = fun (w : _ ⧸ Y.nonnegMaps d) h (r : Y.besselGroup) ↦ P (r * x) *
  Y.constTerm d (twistedPairWeil α (r.1 * x, h) Φ) w.out * y h) : (∀ h (A B : Set _), A ⊆ B
  → (∀ w ∈ B \ A, ¬Y.Survives Y' d w.out ∧ ∀ γ, ((γ, 1) : Y.ratBessel × V'.ratParabolic d) • w ∈ B \
  A) → ∑' w : A, Y.besselMeasure[k w h] = ∫ r, ∑' w : B, k w.1 h r ∂Y.besselMeasure) ∧
  (∀ (γ : Y.ratBessel × V'.ratParabolic d) w, (∀ h r, k (γ • w) (γ.2 * h) (⟨_, γ.1.2.2⟩ * r) =
  k w h r) ∧ (Y.AgreesWithT Y' (γ • w).out ↔ Y.AgreesWithT Y' (V'.ratCoordMatrix γ.2 * (w.out.1 *
  V.ratCoordMatrix γ⁻¹.1)))) ∧ (∀ w, Continuous ↿(k w)) ∧ ∃ a : NNReal, ∀ h (δ : V'.ratParabolic d)
  (S : Set _) r, ∑' w : S, ‖k w.1 h r‖ₑ ≤ ‖y h • pairWeil V V' (α ι) (α ι') (1, δ * h)‖ₑ * a := by
  choose _ K hK γ n i using And.intro hP.1 Y.isCocompact_ratBessel
  obtain ⟨⟨_, b, s⟩, ⟨a, ha⟩, _, _, _, _, _, ⟨⟩⟩ := Y.hasSum_constTerm hd (f := Φ),
    hK.bddAbove_image (f := fun r ↦ ‖P (r.1 * x) • twistedPairWeil α (r.1 * x, 1) Φ‖₊)
    (by with_reducible fun_prop), hy.1, Y.exists_splitting_constTerm hd
  refine (fun e m ↦ (fun hb ↦ ⟨fun h A B hA hZ ↦ ?_, e, m, b * a, hb⟩) fun h δ S r ↦ ?_)
    (fun γ w ↦ have o := (γ • w).out_eq'.trans (congrArg _ w.out_eq'.symm)
    ⟨by simp [hk, hy.2 _ γ.2.2.1, hP.2, constTerm_congr_rat hd _ _ o, constTerm_mul hd, ← map_mul,
      ← (V'.ratCoordMatrix _⁻¹).mul_assoc], forall₄_congr fun b a _ _ ↦ sub_eq_zero.1
      (eq_iff_sub_mem.1 o b a ((hS b).trans_lt (by simp [*]))) ▸ .rfl⟩) (by simp [*]; fun_prop)
  simp [← (e (⟨_, n r⟩, δ) _).1 h]
  apply (tsum_comp_le_tsum_of_injective (MulAction.injective _).injOn.injective (‖k · ..‖ₑ)).trans
  grw [mul_left_comm, ← ha ⟨_, i r, rfl⟩, ← enorm_eq_nnnorm, ← le_opENorm, ← s]
  simp [*, rep_apply_apply, hy.2 _ δ.2.1]; ac_nf
  have l S := IsFiniteMeasure.lintegral_lt_top_of_bounded_to_ennreal Y.besselMeasure ⟨_, hb h 1 S⟩
  have s S := hasSum_integral_of_lintegral (l S)
  let := compHom (_ ⧸ Y.nonnegMaps d) (.inl Y.ratBessel (V'.ratParabolic d))
  let Z := SubMulAction.mk _ fun γ _ h ↦ (hZ _ h).2 γ
  rw [(s B).unique (union_sdiff_cancel hA ▸ (s A).add_disjoint (f := (Y.besselMeasure[k · h]))
    disjoint_sdiff_right (s Z)), (s _).tsum_eq, left_eq_add, ← ((s _).tsum_fiberwise (Quot.mk
    (orbitRel Y.ratBessel _))).tsum_eq]
  convert tsum_zero with ⟨o⟩
  choose u v t c using by simpa only [not_forall] using (hZ _ o.2).1
  exact (integral_tsum_orbit (inclusion_injective _) (by simp) (by fun_prop) (fun γ (w : Z) ↦
    one_mul h ▸ (e (γ, 1) w).1 h :) (right_eq_inf.2 ((map_le_range ..).trans (inclusion_range
    inf_le_right).le)) fun _ ↦ Quotient.eq.trans comm).elim fun f O ↦ (O (.inl (l Z))).2.2.trans
    (integral_quotMeasure_eq_zero_of_twist _ f (by fun_prop) (u :=
    ⟨_, Y.unipotent_le_besselGroup v⟩) (by simp)
    (div_ne_one_of_ne c) (by simp [hk, hP.unipotent_mul_constTerm hd v t.1 t.2, field]))
```
