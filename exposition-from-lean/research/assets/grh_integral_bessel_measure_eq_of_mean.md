---
type: lemma
title: "Reduction of a Bessel integral to a periodic mean along unipotent coordinates"
status: draft
source:
  kind: note
depends_on: [grh_exists_bessel_group_proj, grh_is_cocompact_rat_bessel, grh_exists_eichler_map, grh_is_embedding_rat_coord_matrix, grh_mem_unipotent, grh_vec_mul_j_apply, grh_exists_integral_quot_measure_push, grh_is_mul_right_invariant_of_finite_covolume, grh_average_quot_measure_eq_quot_mean, grh_adelic_cutoff_finite_volume_level, grh_mem_bessel_group_iff, grh_measure_preserving_haar_u, grh_exists_is_compact_finite_part, grh_exists_has_fund_domain_to_adele, grh_integral_quot_measure_stages]
uses_definitions: [grh_grade_of, grh_rat_coord_matrix, grh_rat_bessel, grh_unipotent, grh_quot_mean, grh_std_space_2, grh_bessel_measure, grh_eichler_map, grh_string_reversal, grh_graded_gram, grh_bessel_group, grh_space_quot_measure, grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.integral_besselMeasure_eq_of_mean"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "112-144"
  statement_hash: "a2f08dfdcaed"
  proof_hash: "3a61890dd539"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E`$ for its adele ring and use these embeddings in the diagonal embedding $`E\hookrightarrow \mathbb A_E`$. Let $`\iota`$ and $`X`$ be finite index sets, let $`\varepsilon\colon\iota\to\{\pm1\}`$, and let $`V=(J,x_V)`$ be a Hermitian space with a chosen adelic point of signs $`\varepsilon`$. Thus $`J`$ is an $`\iota\times\iota`$ matrix over $`E`$, $`x_V\in\mathrm{GL}_{\iota}(\mathbb A_E)`$, and $`x_V^*J_{\mathbb A}x_V`$ is $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the entrywise image of $`J`$ in $`\mathbb A_E`$. Let $`G_V=G(E,\varepsilon)`$ be the product of the archimedean unitary groups of $`\mathrm{diag}(\varepsilon)`$ and the finite adelic unitary group of the identity form. Write $`M_V(g)=x_Vgx_V^{-1}`$ for the [matrix](../definitions/grh_rat_coord_matrix.md) of $`g`$ in rational coordinates and put $`\Gamma_V=x_V^{-1}U(J)(E)x_V`$.

Let $`s\in\mathbb N`$, $`N\in E`$, and let $`Y`$ be a grading of $`V`$ with parameters $`N,X,s`$. Its indexing bijection is $`e\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$, and we identify $`X`$ and $`\{0,\ldots,s-1\}`$ with the two summands. The element $`N`$ and the scalar $`c`$ of $`Y`$ are nonzero and fixed by the CM involution. In the indexing given by $`e`$, the matrix $`J`$ is block diagonal with identity on $`X`$. Its string entry at $`(t,u)`$ is zero unless $`t+u+1=s`$, and in that case it is $`1`$ if $`t\ne u`$ and $`-N`$ if $`t=u`$. The integer grade $`d=\mathrm{gr}_Y`$ is zero on $`e(X)`$ and is $`s-1-2t`$ on the string index $`e(t)`$.

Let $`B_Y`$ be the [Bessel subgroup](../definitions/grh_bessel_group.md) of $`G_V`$, defined by $`M_V(g)_{ik}=\delta_{ik}`$ whenever $`k`$ is a string index of nonnegative grade and $`d(i)\le d(k)`$. Let $`N_Y`$ be the [unipotent subgroup](../definitions/grh_unipotent.md) of $`G_V`$, defined by $`(M_V(g)-I)_{ik}=0`$ whenever $`d(i)\le d(k)`$. Let $`B_Y(E)=\Gamma_V\cap B_Y`$ be the [rational Bessel subgroup](../definitions/grh_rat_bessel.md). Let $`G_X=G(E,1_X)`$ be the adelic unitary group of the [standard definite space](../definitions/grh_std_space_2.md) $`I_X`$ on $`X`$, whose Gram matrix and adelic point are both the identity. Write $`\Gamma_X`$ for its rational subgroup and $`i_Y\colon G_X\to G_V`$ for the inclusion of the definite factor, acting on $`X`$ and fixing the string in rational coordinates. Let $`\mu_Y`$ be the [Bessel measure](../definitions/grh_bessel_measure.md) on $`B_Y`$ and $`\mu_X`$ the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_{I_X}`$ on $`G_X`$. These are the respective specified Haar measures weighted by the chosen cutoffs for counting measure on $`B_Y(E)`$ and $`\Gamma_X`$.

Fix a finite index set $`q`$ and an injection $`v\colon q\hookrightarrow\{i\in\iota:d(i)=1\}`$. Put $`T=\mathbb A_E^{q\times X}`$ and let $`E^{q\times X}\subseteq T`$ be the coordinatewise diagonal image of $`E^{q\times X}`$. Define $`\rho\colon G_V\to T`$ by

```math
\rho(g)(j,z)=c\,(M_V(g)-I)_{v(j),e(z)},
```

where the scalar $`c`$ is viewed in $`\mathbb A_E`$. Then there exists $`\kappa\in\mathbb C`$ such that the following holds for every $`\varphi\colon G_V\to\mathbb C`$, $`f\colon G_X\to(T\to\mathbb C)`$, and $`M\colon G_X\to\mathbb C`$. Assume that $`\varphi`$ is left invariant under $`B_Y(E)`$ and continuous, and that for every $`n\in N_Y`$ and every $`a\in G_X`$,

```math
\varphi(n\,i_Y(a))=f(a)(\rho(n)).
```

Assume that for every $`a\in G_X`$, the function $`f(a)`$ is continuous and $`E^{q\times X}`$-periodic and its [mean](../definitions/grh_quot_mean.md) $`\int_{T/E^{q\times X}}f(a)(\tilde b)\,db`$ against Haar probability measure is $`M(a)`$. Finally assume that $`M`$ is continuous and left invariant under $`\Gamma_X`$. Then

```math
\int_{B_Y}\varphi(r)\,d\mu_Y(r)=\kappa\int_{G_X}M(a)\,d\mu_X(a).
```

When $`q\times X`$ is empty, $`T`$ and $`T/E^{q\times X}`$ are singletons and the quotient mean is evaluation at the unique point.

## Proof

For the given grading $`Y`$, the [matrix-entry criterion for Bessel membership](grh_mem_bessel_group_iff.md) identifies the defining column condition with $`M_V(g)_{ik}=\delta_{ik}`$ for every pair with $`d(i)\le d(k)`$ and at least one string index. Indeed, if $`g\in B_Y`$, the column condition also holds for $`g^{-1}\in B_Y`$. Every required pair outside the specified columns has $`i`$ a string index with $`d(i)\le d(k)\le 0`$. String reversal negates grades, so the inverse column condition applies at $`(\mathrm{rev}_Y(k),\mathrm{rev}_Y(i))`$. Taking the Gram adjoint of $`M_V(g^{-1})-I`$ gives $`M_V(g)-I`$ and carries this zero entry to $`(i,k)`$. Conversely, restriction to the specified columns recovers the defining condition. Thus the projection and cocompactness results below use this same $`B_Y`$ and the same rational subgroup $`\Gamma_V\cap B_Y`$.

By [the continuous projection of the adelic Bessel group onto the definite unitary factor](grh_exists_bessel_group_proj.md), there is a continuous homomorphism $`p\colon B_Y\to G_X`$ with kernel $`N_Y`$, with $`p(i_Y(a))=a`$ for every $`a\in G_X`$, and with $`p(B_Y(E))\subseteq\Gamma_X`$. Here $`N_Y`$ and the image of $`i_Y`$ lie in $`B_Y`$. In particular, $`p`$ is surjective. For each $`r\in B_Y`$ set $`n_r=r\,i_Y(p(r))^{-1}\in N_Y`$, so that $`r=n_r\,i_Y(p(r))`$.

The groups $`G_X`$ and $`G_V`$ are locally compact, second countable Hausdorff groups with their Borel structures. Because $`B_Y`$ is cut out in $`G_V`$ by entrywise equations on the continuous map $`M_V`$ (since $`M_V`$ [is a topological embedding](grh_is_embedding_rat_coord_matrix.md)) into the Hausdorff space of adelic matrices, $`B_Y`$ is a closed subgroup of $`G_V`$ and hence inherits the same properties. The rational subgroups $`\Gamma_V`$ and $`\Gamma_X`$ are discrete, and hence so is $`B_Y(E)=\Gamma_V\cap B_Y`$. By [the cocompactness of the rational points in the adelic Bessel subgroup](grh_is_cocompact_rat_bessel.md), there is a compact set $`D\subseteq B_Y`$ into which each $`r\in B_Y`$ has a left translate by an element of $`B_Y(E)`$. For any $`a\in G_X`$, take $`r\in B_Y`$ with $`p(r)=a`$ and choose $`\gamma\in B_Y(E)`$ with $`\gamma r\in D`$. Then $`p(\gamma)\in\Gamma_X`$ and $`p(\gamma)a=p(\gamma r)\in p(D)`$. Since $`p`$ is continuous, $`p(D)\subseteq G_X`$ is compact and gives the corresponding cocompactness on $`G_X`$.

Whenever $`H`$ is a locally compact, second countable Hausdorff group with its Borel structure, $`\Lambda\le H`$ is a discrete subgroup, $`\nu`$ is a left Haar measure on $`H`$, and $`C\subseteq H`$ is a compact subset meeting every left $`\Lambda`$-orbit, the cutoff-weighted measure $`\beta_\Lambda\nu`$ is finite. Indeed, by part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), the chosen cutoff $`\beta\colon H\to[0,\infty]`$ is Borel measurable and satisfies $`\sum_{\lambda\in\Lambda}\beta(\lambda x)=1`$ for every $`x\in H`$. Because $`\Lambda`$ is discrete in the second countable space $`H`$, it is countable. Since the terms are nonnegative and Borel measurable, interchanging the countable sum and the integral and applying left invariance of $`\nu`$ (substituting $`y=\lambda x`$ in the $`\lambda`$-th term) yield

```math
\nu(C)=\int_H \mathbf 1_C(x)\sum_{\lambda\in\Lambda}\beta(\lambda x)\,d\nu(x)
=\sum_{\lambda\in\Lambda}\int_H \mathbf 1_C(\lambda^{-1}y)\,\beta(y)\,d\nu(y)
=\int_H \beta(y)\sum_{\lambda\in\Lambda}\mathbf 1_{\lambda C}(y)\,d\nu(y).
```

Every $`y\in H`$ admits $`\gamma\in\Lambda`$ with $`\gamma y\in C`$, so $`y\in\gamma^{-1}C`$ and hence $`\sum_{\lambda\in\Lambda}\mathbf 1_{\lambda C}(y)\ge 1`$. Therefore $`(\beta_\Lambda\nu)(H)=\int_H\beta(y)\,d\nu(y)\le\nu(C)<\infty`$, as $`C`$ is compact and $`\nu`$ is finite on compact sets.

Let $`\alpha_Y`$ and $`\alpha_X`$ be the left Haar measures underlying $`\mu_Y`$ and $`\mu_X`$. Applying the preceding estimate to $`(B_Y,B_Y(E),\alpha_Y,D)`$ and to $`(G_X,\Gamma_X,\alpha_X,p(D))`$ shows that both cutoff-weighted measures $`\mu_Y`$ and $`\mu_X`$ are finite. Since $`B_Y(E)`$ is discrete and $`\mu_Y`$ is finite, [unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md) gives right invariance of $`\alpha_Y`$. For $`\alpha_X`$, consider the factors of the specified product Haar measure. At each infinite place the form is $`I_X`$, a Hermitian involution. For $`b\in U(I_X)`$, the bijection $`g\mapsto gb`$ satisfies $`b^*I_Xb=I_X`$, so [Haar measure preservation under two-sided matrix multiplication](grh_measure_preserving_haar_u.md), with left multiplier $`I_X`$ and scalar $`1`$, gives right invariance. On the finite adelic factor, the image of $`\Gamma_X`$ is discrete because $`\Gamma_X`$ is closed and discrete and the archimedean factor is compact. Indeed, the inverse image of a compact set under projection is compact and meets $`\Gamma_X`$ in finitely many points. The standard space is definite, so [cocompactness of its finite adelic rational image](grh_exists_is_compact_finite_part.md) supplies a compact set meeting every left orbit. The cutoff estimate gives finite covolume, and the same unimodularity result gives right invariance on the finite factor. Right translation acts coordinatewise, so it preserves the product measure $`\alpha_X`$. The inclusion $`B_Y(E)\subseteq p^{-1}(\Gamma_X)`$ now allows us to apply [the scaling of quotient integrals under a surjective group homomorphism](grh_exists_integral_quot_measure_push.md) (with target space $`\mathbb C`$ viewed as a real normed vector space). It gives a real scalar whose action on $`\mathbb C`$ is multiplication by a fixed $`\kappa\in\mathbb C`$ and, for every measurable left $`\Gamma_X`$-invariant function $`L\colon G_X\to\mathbb C`$, gives

```math
\int_{B_Y} L(p(r))\,d\mu_Y(r)=\kappa\int_{G_X} L(a)\,d\mu_X(a).
```

Fix $`\varphi,f,M`$ satisfying the hypotheses. The functions $`\varphi|_{B_Y}`$ and $`M\circ p`$ are continuous and left $`B_Y(E)`$-invariant, the latter by $`p(B_Y(E))\subseteq\Gamma_X`$, and $`M`$ is continuous and left $`\Gamma_X`$-invariant. By invariance, the modulus of each of $`\varphi|_{B_Y}`$ and $`M\circ p`$ is bounded everywhere on $`B_Y`$ by its finite maximum on the nonempty compact set $`D`$ (and likewise $`|M|`$ is bounded on $`G_X`$ by its maximum on $`p(D)`$); since $`\mu_Y`$ and $`\mu_X`$ are finite measures, $`\varphi|_{B_Y}`$ and $`M\circ p`$ are $`\mu_Y`$-integrable and $`M`$ is $`\mu_X`$-integrable. Set $`F=\varphi|_{B_Y}-M\circ p`$. Since $`M`$ is continuous (hence Borel measurable) and left $`\Gamma_X`$-invariant, the pushforward identity with $`L=M`$ and linearity of the $`\mu_Y`$-integral reduce the statement to proving that $`F`$ has integral zero against $`\mu_Y`$.

For $`b\in T`$, let $`\xi(i)`$ be $`1`$ on indices of grade $`1`$ and $`0`$ elsewhere, and define the column vector $`\eta_b`$ by

```math
\eta_b(i)=\sum_{(j,z)\in q\times X}\mathbf 1_{i=e(z)}\,c^{-1}\overline{b(j,z)}.
```

The bar denotes the adelic involution. The support of $`\xi`$ lies in grades strictly above zero, and that of $`\eta_b`$ lies in grade zero. These are the two support conditions of [the existence of an adelic Eichler transformation](grh_exists_eichler_map.md) in $`N_Y`$ at $`k=0`$. That result and the formula for the [Eichler map](../definitions/grh_eichler_map.md) give $`u(b)\in N_Y`$ with

```math
M_V(u(b))=I+\xi(\eta_b^*J_{\mathbb A})-(\eta_b+\sigma_b\xi)(\xi^*J_{\mathbb A}),
\qquad \sigma_b=2^{-1}\eta_b^*J_{\mathbb A}\eta_b.
```

The matrix on the right depends continuously on $`b`$, by continuity of the adelic ring operations and involution. Since $`M_V`$ [is a topological embedding](grh_is_embedding_rat_coord_matrix.md), it determines $`u(b)`$ uniquely and makes $`u\colon T\to N_Y`$ continuous in the subgroup topology.

The $`e(z)`$ column of $`J_{\mathbb A}`$ is the corresponding identity column, so $`(\xi^*J_{\mathbb A})_{e(z)}=0`$ and $`(\eta_b^*J_{\mathbb A})_{e(z)}=\overline{\eta_b(e(z))}`$. There is at most one grade-$`1`$ index: it must be a string index and its position $`t`$ solves $`s-1-2t=1`$ in the integers. Consequently, for any $`j\in q`$, injectivity of $`v`$ forces every first coordinate in $`q`$ to equal $`j`$. Injectivity of $`e`$ on $`X`$ then leaves just the $`(j,z)`$ summand in $`\eta_b(e(z))`$. Using $`\xi(v(j))=1`$ and $`\bar c=c\ne0`$, we obtain

```math
\rho(u(b))(j,z)=c\,\overline{\eta_b(e(z))}=b(j,z).
```

This proves $`\rho(u(b))=b`$ also for an empty coordinate set, where the equality is vacuous. For $`n\in N_Y`$, multiplicativity of $`M_V`$ gives

```math
M_V(nu(b))-I=(M_V(n)-I)+(M_V(u(b))-I)+(M_V(n)-I)(M_V(u(b))-I).
```

By [the characterization of membership](grh_mem_unipotent.md) in $`N_Y`$ by degree in rational coordinates, the two factors in the last term each raise grades by at least one. Thus their product raises grades by at least two by the lower degree bounds for matrix products and has zero entries from grade zero to grade one. Taking the row coordinates yields $`\rho(nu(b))=b+\rho(n)`$.

Put $`K=p^{-1}(\Gamma_X)\subseteq B_Y`$. The discrete subgroup $`\Gamma_X`$ of the Hausdorff group $`G_X`$ is closed, so $`K`$ is closed. It contains $`B_Y(E)`$, and $`D\cap K`$ is a compact set into which every element of $`K`$ has a left translate by $`B_Y(E)`$. Indeed, the translating element supplied by $`D`$ belongs to $`K`$, so the translated point belongs to $`D\cap K`$. With its inherited topology and Borel structure, $`K`$ is locally compact, second countable, and Hausdorff, with $`B_Y(E)`$ discrete, so the cutoff-finiteness estimate above applied to $`D\cap K`$ gives finite cutoff measure for $`B_Y(E)`$ on $`K`$. Its Haar measure $`\alpha_K`$ is right invariant by [unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md).

Let $`\lambda`$ be the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) of $`E^{q\times X}`$ on $`T`$ for the specified additive Haar measure. Since $`E`$ is CM, the [volume-one fundamental domain for a totally complex field in its adeles](grh_exists_has_fund_domain_to_adele.md) applies to the chosen embeddings. Its finite product over $`q\times X`$ is a measurable fundamental domain of volume one contained in a compact set. Each coordinate has a unique rational translate into the original domain. Thus the diagonal image $`E^{q\times X}`$ is a lattice of covolume one in $`T`$, which gives compactness of $`T/E^{q\times X}`$ and makes $`\lambda`$ a probability measure. For $`r\in B_Y`$ define $`j_r(b)=u(b)n_r^{-1}`$. It belongs to $`N_Y\subseteq K`$ and is continuous, hence measurable, as a function of $`b`$ into $`K`$. For each $`t=j_r(b)`$, write $`R_t^{B_Y}`$ and $`R_t^K`$ for right translation by $`t`$ on the indicated groups. The Haar pushforwards satisfy

```math
(R_t^{B_Y})_*\alpha_Y=\alpha_Y,
\qquad (R_t^K)_*\alpha_K=\alpha_K.
```

The equality on the ambient group $`B_Y`$ uses its right-invariant Haar measure established above. The equality on $`K`$ uses its own right-invariant Haar measure.

Fix $`h\in K`$ and $`r\in B_Y`$, and put $`a=p(r)`$ and $`w=n_{h^{-1}}^{-1}\in N_Y`$. The decomposition of $`h^{-1}`$ gives $`h=i_Y(p(h))w`$, and $`n_r^{-1}r=i_Y(a)`$. Therefore

```math
hj_r(b)r=i_Y(p(h))\,w u(b)\,i_Y(a).
```

Since $`p(h)\in\Gamma_X`$ and rational points of the standard summand map into the rational Bessel subgroup, $`i_Y(p(h))\in B_Y(E)`$. Left invariance of $`\varphi`$, the factorization hypothesis, and the row identity show that $`\varphi`$ on this product is $`f(a)(b+\rho(w))`$. Also $`p(j_r(b))=1`$, so by left invariance of $`M`$ the value of $`M\circ p`$ at the product is $`M(p(h)a)=M(a)`$. Hence

```math
F(hj_r(b)r)=f(a)(b+\rho(w))-M(a).
```

The translated function $`b\mapsto f(a)(b+\rho(w))`$ is continuous and $`E^{q\times X}`$-periodic, and the translation invariance of the quotient mean gives its quotient mean as $`M(a)`$. It descends to a continuous function on the compact quotient $`T/E^{q\times X}`$ and is therefore bounded and integrable against $`\lambda`$. The hypotheses of [the equality of the average of a continuous periodic function with its quotient Haar mean](grh_average_quot_measure_eq_quot_mean.md) hold here: $`T`$ is a finite product of locally compact Polish additive adelic groups with their Borel structures, the volume is additive Haar measure, and $`E^{q\times X}`$ is discrete with finite cutoff measure by the lattice property. Since $`\lambda`$ has mass one, the average in that result equals the integral. Subtracting $`M(a)`$ therefore gives

```math
\int_T F(hj_r(b)r)\,d\lambda(b)=0
```

for every $`h\in K`$ and $`r\in B_Y`$. Write $`\Lambda=B_Y(E)`$ and let $`\beta`$ be the counting-measure cutoff for $`\Lambda`$ on $`K`$. For $`r\in B_Y`$ put

```math
I(r)=\int_K \beta(h)F(hr)\,d\alpha_K(h).
```

To unfold the ambient integral, choose a measurable cutoff $`\chi`$ for left translation by $`K`$ on $`B_Y`$, using part 1 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md). The action is proper because $`K`$ is closed, and the groups are locally compact and second countable with $`\alpha_K`$ bi-invariant. Put $`dm(r)=\chi(r)\,d\alpha_Y(r)`$. This measure is s-finite, since $`\alpha_Y`$ is $`\sigma`$-finite and $`\chi`$ is a nonnegative measurable density. The map $`(r,h)\mapsto hr`$ carries $`m\otimes\alpha_K`$ to $`\alpha_Y`$. Indeed, testing against a nonnegative Borel function and substituting $`x=hr`$ leaves the density $`\int_K\chi(h^{-1}x)\,d\alpha_K(h)=1`$ by inversion invariance and the cutoff identity. The inclusion $`K\hookrightarrow B_Y`$ carries $`\Lambda`$ onto the ambient rational Bessel subgroup, and $`F`$ is measurable, left $`\Lambda`$-invariant and $`\mu_Y`$-integrable. Hence [unfolding a quotient integral in stages](grh_integral_quot_measure_stages.md), with the identity map on the parameter $`r`$, gives

```math
\int_{B_Y} F\,d\mu_Y=\int_{B_Y}I(r)\,dm(r).
```

Fix $`r`$ and $`b`$, and put $`t=j_r(b)`$. Right invariance of $`\alpha_K`$ gives

```math
\int_K\beta(h)F(htr)\,d\alpha_K(h)
=\int_K\beta(ht^{-1})F(hr)\,d\alpha_K(h)=I(r).
```

For the second equality, $`\beta'(h)=\beta(ht^{-1})`$ is another $`\Lambda`$-cutoff, since its orbit sum at $`h`$ is the orbit sum of $`\beta`$ at $`ht^{-1}`$. Insert $`1=\sum_{\gamma\in\Lambda}\beta(\gamma h)`$ in the integral with $`\beta'`$, and substitute $`k=\gamma h`$ in each term. Left invariance of $`F`$ under $`\Lambda`$ leaves $`F(kr)`$, and $`\sum_{\gamma\in\Lambda}\beta'(\gamma^{-1}k)=1`$ leaves the weight $`\beta(k)`$. The sum and integral may be interchanged because $`F`$ is bounded and $`\beta'\alpha_K`$ has the same finite mass as $`\beta\alpha_K`$ by right invariance.

Average the equality over $`b`$ against the probability measure $`\lambda`$. The map $`(h,b)\mapsto F(hj_r(b)r)`$ is continuous and bounded, and $`\beta\alpha_K`$ is finite, so Fubini and the pointwise zero average give

```math
I(r)=\int_K\left(\int_T F(hj_r(b)r)\,d\lambda(b)\right)\beta(h)\,d\alpha_K(h)=0.
```

Thus the integral in stages gives $`\int_{B_Y}F\,d\mu_Y=0`$. By integrability and linearity, the integral of $`\varphi|_{B_Y}`$ equals that of $`M\circ p`$. The pushforward identity with $`L=M`$ proves the result with the same $`\kappa`$ for every admissible triple.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L112-L144)

```lean
/-- For distinct grade 1 indices v, one κ gives ∫_{[B]} φ = κ∫_{[U(X)]} M whenever φ is
continuous on U(V)(𝔸), left invariant under rational points of B, and φ(na) = f_a(c·(n −
1)_{v,X}) for unipotent n, f_a continuous periodic of mean M(a), M continuous on [U(X)]. -/
lemma integral_besselMeasure_eq_of_mean {q} [Fintype q] (v : q ↪ {l // Y.gradeOf l = 1}) :
  let row n (p : q × X) := Y.c * (V.ratCoordMatrix n - 1) (v p.1) (Y.indexEquiv (.inl p.2))
  ∃ κ, ∀ {φ} {f : _ → _ → ℂ} {M}, Y.ratBessel.FixesLeft φ → Continuous φ → (∀ᵉ (n ∈ Y.unipotent)
    (a), φ (n * Y.inclX a) = f a (row n)) → (∀ a, IsContPeriodic (_root_.ratVectors ..) (f a) ∧
    quotMean (_root_.ratVectors ..) (f a) = M a) → Continuous M → (stdSpace ..).Γ.FixesLeft M → ∫ r,
    φ r ∂Y.besselMeasure = κ * ∫ a, M a ∂(stdSpace ..).quotMeasure := by
  intro row
  obtain ⟨⟨p, hp, hu, hX, h1', hΓ⟩, C⟩ := Y.exists_besselGroup_proj, Y.isCocompact_ratBessel
  choose u v' e using fun b : q × X → _ ↦ Y.exists_eichlerMap (Pi.single 1 1 ∘ Y.gradeOf) (fun l ↦
    ∑ k, ite (l = Y.indexEquiv (.inl k.2)) ↑Y.c.1⁻¹ 0 * star (b k)) 0
  have := V.isEmbedding_ratCoordMatrix.continuous_iff.2
    ((continuous_congr e).2 (by fun_prop [eichlerMap]))
  have w (n : Y.unipotent) b : row (n * u b) = b + row n := funext fun k ↦ by
    have := (Y.mem_unipotent.1 n.2).mul (Y.mem_unipotent.1 (v' b)) le_rfl
    suffices row (u b) k = b k by simp [row, mul_sub, sub_mul] at *; grind
    have := @v.2.subsingleton _ _ _ ⟨by simp [reindex_equiv Y.indexEquiv]; omega⟩
    simp [row, e, (v _).2, vecMulVec_apply, Y.vecMul_J_apply, stringReversal, gradedGram,
      ← mul_assoc, Y.c.2, sum_prod_type, sum_subsingleton _ k.1, ← map_mul]
  have o : IsClosed ((stdSpace ..).Γ.comap p).carrier := isClosed_of_discreteTopology.preimage hp
  refine (exists_integral_quotMeasure_push _ _ _ hp (⟨_, hX ·⟩) hΓ).imp' _ fun κ H φ f M hi hc k fp
    l l' ↦ .trans (sub_eq_zero.1 ((integral_sub ?_ ?_).symm.trans
    (integral_quotMeasure_eq_zero_of_mean _ ?_ ?_ (mem_comap.2 ∘ hΓ ·) (_root_.ratVectors ..).qms
    (fun r b ↦ ⟨⟨_, Y.unipotent_le_besselGroup (v' b)⟩ * ⟨_, Y.unipotent_le_besselGroup
    (hu r)⟩⁻¹, ?_⟩) 1 ?_ zero_ne_one (fun g r ↦ ?_) ?_))) (H M l.measurable l')
  repeat' first | apply integrable_of_cocompact C | fun_prop | simp +contextual [*,
    (isMulRightInvariant_of_finite_covolume (isFiniteMeasure_quotMeasure_of_cocompact haar (Γ :=
    (Y.ratBessel.subgroupOf _).subgroupOf _) (C.imp' _
    fun _ ↦ .imp (·.preimage_val o) (· · |>.rec (⟨⟨·, hΓ _ ‹_ ∧ _›.1⟩, ·⟩))))).1, (h1' _).1]
  simp [fun b ↦ by simpa [↓w ⟨_, inv_mem (hu _)⟩] using (hi _
    (Y.inclX_mem_ratBessel g.2) _).trans (k _ (mul_mem (inv_mem (hu g⁻¹)) (v' b)) (p r)), l' _ g.2]
  rw [← (fp _).2, ← quotMean_translate (fp _).1, ← average_quotMeasure_eq_quotMean _ volume,
    integral_sub_average]
  exact (fp _).1.imp (by fun_prop) (by simp +contextual [add_assoc])
```
