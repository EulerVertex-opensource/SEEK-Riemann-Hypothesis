---
type: lemma
title: "Hodge–Tate jumps, crystallinity, and inertial annihilation for a column lattice"
status: draft
source:
  kind: note
depends_on: [grh_exists_induces_place, grh_of_jointly_injective, grh_is_admissible_of_jointly_injective, grh_base_change_linear_frob, grh_linear_frob_apply]
uses_definitions: [lib_amax_bmax, grh_is_column, grh_place_over, grh_complex_emb_of, grh_the_prime, grh_unram_cm_field, grh_has_jumps, grh_in_class, grh_places_above_g, grh_poly_kills_at, grh_parameters_2, grh_data_2, grh_padic_iso, grh_is_conj_self_dual, grh_is_finite_type_at, grh_has_jumps_at, grh_is_good_at, grh_coeff_emb, grh_hodge_tate_maps, grh_is_killed_by, grh_linear_frob, grh_jumps_rel_at, grh_places_dividing, grh_dpcris, grh_is_lattice_in]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inClass_of_isLatticeIn"
  module: "New.Selmer.RowBalanced"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RowBalanced.lean"
  lines: "43-66"
  statement_hash: "21393eaa2e8b"
  proof_hash: "84ef35184c3f"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$, an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, a prime $`\ell`$, and the [chosen ring isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell:\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Let $`E`$ be the CM field of $`D`$, with its prescribed embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, write $`g_0,g_1`$ for the level primes of $`D`$, and put $`K=\overline{\mathbb Q}_\ell`$. Let $`O`$ be the ring of integers of a finite Galois intermediate field of $`K/\mathbb Q_\ell`$, with inclusion $`i:O\hookrightarrow K`$. Let $`n`$ be a finite index set, let $`\tau`$ assign a finite multiset of integers to each ring homomorphism $`E\to\mathbb C`$, and let $`u:\mathrm{Gal}(\Omega/E)\to\mathrm{Mat}_n(O)`$ be a monoid homomorphism into the multiplicative matrix monoid.

Let $`R\in\mathrm{Hom}(G_E,\mathrm{GL}_n(K))`$ be an $`\ell`$-adic Galois representation, that is, a monoid homomorphism $`\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_n(K)`$. Let $`t\in\mathbb N`$, let $`S`$ be a set of finite places of $`E`$, let $`w`$ be a finite place of $`E`$ above $`\ell`$, and let $`\mathcal R`$ be a predicate on $`\mathrm{Hom}(G_E,\mathrm{GL}_n(K))`$. Assume that $`R`$ is a [conjugate self-dual column of level](../definitions/grh_is_column.md) $`S`$ for $`t`$ and $`\tau`$, and that $`\mathcal R(R)`$ holds. Write $`W=\mathcal P_{g_0g_1}`$ for the set of [places above either](../definitions/grh_places_above_g.md) $`g_0`$ or $`g_1`$, and $`\{v\mid\ell\}`$ for the set of places dividing $`\ell`$. The column hypothesis includes that $`R`$ is [conjugate self-dual](../definitions/grh_is_conj_self_dual.md) of weight $`t`$, and requires that for every finite place $`v_0\notin S\setminus(\{v\mid\ell\}\cup W)`$ and every place $`A_0`$ of $`\Omega`$ over $`v_0`$, $`R`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A_0`$ and [has Hodge–Tate jumps](../definitions/grh_has_jumps_at.md) $`\tau`$ at $`A_0`$, and that $`R`$ is [good](../definitions/grh_is_good_at.md) at $`A_0`$ if $`v_0\notin W`$.

Set $`A=A_w`$, the [chosen valuation subring](../definitions/grh_place_over.md) of $`\Omega`$ over $`w`$, and let $`\Gamma`$ be its decomposition group in $`\mathrm{Gal}(\Omega/E)`$. Let $`v`$ be the lattice $`O^n`$ with the action $`\rho_v`$ of $`u|_\Gamma`$ on column vectors. Write $`(e,j)`$ for the chosen local chart $`\iota_{\ell,w}`$ at $`w`$, where $`e:\Omega\to K`$ and $`j:\Gamma\to G_\ell=\mathrm{Gal}(K/\mathbb Q_\ell)`$. For $`g\in G_\ell`$ set

```math
J(g)=\tau\bigl(\iota_\ell^{-1}\circ g^{-1}\circ e\circ(E\hookrightarrow\Omega)\bigr).
```

Let $`\gamma_g`$ be the [Galois-twisted coefficient embedding](../definitions/grh_coeff_emb.md), the $`\mathbb Z_\ell`$-algebra map $`O\to\mathbb C_\ell`$ given by $`a\mapsto g(i(a))`$ followed by the inclusion into $`\mathbb C_\ell`$. Write $`\sigma`$ for a chosen right inverse of $`g\mapsto\gamma_g`$, which exists because every coefficient-ring embedding is the restriction of a local Galois automorphism. For each $`\mathbb Z_\ell`$-algebra map $`\gamma:O\to\mathbb C_\ell`$, let $`U(\gamma)`$ be the finite set underlying the multiset $`J(\sigma(\gamma))`$.

Write $`B`$ for [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}=A_{\max}[1/\ell,1/\mu]`$, with $`\mu=[\varepsilon]-1`$ the specified Teichmüller element minus one. Potential crystallinity means that the elements of the period tensor product over $`\mathbb Z_\ell`$ fixed under the diagonal action by all $`a\in\Gamma`$ with $`j(a)`$ sufficiently near $`1`$ span the tensor product over $`B`$. The neighbourhood may depend on the period. Crystallinity uses periods fixed by every $`a\in\Gamma`$.

Suppose that $`u`$ is an integral form of $`R`$, meaning that there is an $`M\in\mathrm{GL}_n(K)`$ such that $`M^{-1}R(a)M=i(u(a))`$ for every $`a\in\mathrm{Gal}(\Omega/E)`$, where $`i`$ acts entrywise. Then both of the following hold.

1. For every $`g\in G_\ell`$ and every $`k\in\mathbb Z`$, the Hodge–Tate jump multiplicity of $`\rho_v`$ at $`(\gamma_g,k)`$ is the multiplicity of $`k`$ in $`J(g)`$. The jump multiplicity is the dimension over $`K`$ of the space $`\mathrm{HT}_k(\rho_v,\gamma_g)`$ of [Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md), with value zero in infinite dimension.
2. The lattice $`v`$ [lies in the class](../definitions/grh_in_class.md) given by the following three conditions.
   - If $`w\in W`$, then $`\rho_v`$ is potentially crystalline. If $`w\notin W`$, then $`\rho_v`$ is crystalline.
   - For every $`\mathbb Z_\ell`$-algebra map $`\gamma:O\to\mathbb C_\ell`$ and every $`k\in\mathbb Z`$, a nonzero jump multiplicity at $`(\gamma,k)`$ implies $`k\in U(\gamma)`$.
   - For every $`s\in\Gamma`$ and $`Q\in O[X]`$, suppose $`w\in W`$ and that for every $`R'\in\mathrm{Hom}(G_E,\mathrm{GL}_n(K))`$ satisfying $`\mathcal R(R')`$ there is an $`H\in K[X]`$ that [annihilates](../definitions/grh_poly_kills_at.md) $`R'`$ at $`(A,s)`$ and such that every $`y\in K`$ with $`H(y)=0`$ satisfies $`(i_*Q)(y)=0`$, where $`i_*Q`$ is the coefficient image of $`Q`$. Then, if $`j(s)`$ is in inertia, $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`\rho_v`$. In the annihilation condition, $`s`$ is viewed in $`\mathrm{Gal}(\Omega/E)`$. This condition requires $`H(R'(s))=0`$ if $`\ell`$ is a unit at $`A`$, and requires that $`H`$ kill the corresponding linear Frobenius on the restriction of $`R'`$ to $`\Gamma`$ at each local chart inducing $`A`$ and each index $`m\in\mathbb N`$ for which the image of $`s`$ and $`m`$ form a Weil pair for that chart. The concluding killing condition asserts potential crystallinity and the annihilation by $`Q`$ of the [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,0}`$ on $`B\otimes_{\mathbb Z_\ell}O^n`$, with coefficients acting on the $`O^n`$ factor.

## Proof

Let $`\rho_R=R|_{D_A}`$, the restriction of $`R`$ to the decomposition group, act on $`K^n`$. Since $`w`$ lies above $`\ell`$, it belongs to $`\{v\mid\ell\}`$ and hence lies outside $`S\setminus(\{v\mid\ell\}\cup W)`$. Since the chosen valuation subring lies over the given finite place, $`A`$ lies over $`w`$. The local conditions of the column show that $`R`$ is of finite type at $`A`$ and has jumps $`\tau`$ at $`A`$, and that it is good at $`A`$ if $`w\notin W`$. In the chosen chart, the local crystalline clauses of finite type and of goodness give potential crystallinity of $`\rho_R`$ and crystallinity when $`w\notin W`$.

Choose $`M`$ witnessing the integral form and define $`F:O^n\to K^n`$ by $`F(x)=M i(x)`$ with entrywise inclusion on vectors. This map is injective because $`i`$ is injective and $`M`$ is invertible. It is $`i`$-semilinear, hence $`\mathbb Z_\ell`$-linear, and carries the standard basis of $`O^n`$ to the image under $`M`$ of the standard basis of $`K^n`$, which is a $`K`$-basis. For every $`a\in\Gamma`$ and $`x\in O^n`$, the lattice identity gives

```math
F(\rho_v(a)x)=M i(u(a))i(x)=R(a)M i(x)=\rho_R(a)F(x).
```

Fix $`g\in G_\ell`$ and $`k\in\mathbb Z`$, and write $`\chi`$ for the $`\ell`$-adic cyclotomic character composed with $`j`$. The coefficient map $`\widetilde\gamma_g:K\to\mathbb C_\ell`$ given by $`g`$ followed by inclusion restricts along $`i`$ to $`\gamma_g`$. We show that precomposition with $`F`$ induces a $`K`$-linear isomorphism $`\mathrm{HT}_k(\rho_R,\widetilde\gamma_g)\xrightarrow{\sim}\mathrm{HT}_k(\rho_v,\gamma_g)`$ (invariance of Hodge–Tate jump multiplicities under base change). First, if $`f\in\mathrm{HT}_k(\rho_R,\widetilde\gamma_g)`$, then $`f\circ F`$ is $`\gamma_g`$-semilinear because $`F`$ is $`i`$-semilinear and $`\widetilde\gamma_g\circ i=\gamma_g`$; for each $`x\in O^n`$, the equivariance $`F(\rho_v(a)x)=\rho_R(a)F(x)`$ gives $`(f\circ F)(\rho_v(a)x)=\chi(a)^{-k}\,j(a)((f\circ F)(x))`$ on the neighbourhood of $`1`$ in $`G_\ell`$ where $`f`$ satisfies this identity at $`F(x)`$. Thus $`f\mapsto f\circ F`$ maps $`\mathrm{HT}_k(\rho_R,\widetilde\gamma_g)`$ into $`\mathrm{HT}_k(\rho_v,\gamma_g)`$ and is $`K`$-linear for pointwise scalar multiplication. Let $`(b_\alpha)_{\alpha\in n}`$ be the standard $`O`$-basis of $`O^n`$ and set $`b'_\alpha=F(b_\alpha)`$, which is a $`K`$-basis of $`K^n`$. Evaluating on $`(b_\alpha)`$ and $`(b'_\alpha)`$ identifies both ambient spaces of semilinear maps into $`\mathbb C_\ell`$ with $`\mathbb C_\ell^n`$, so $`f\mapsto f\circ F`$ is bijective on the ambient spaces, with inverse sending a $`\gamma_g`$-semilinear map $`h:O^n\to\mathbb C_\ell`$ to the unique $`\widetilde\gamma_g`$-semilinear map $`\widetilde h:K^n\to\mathbb C_\ell`$ defined by $`\widetilde h(\sum_{\alpha\in n}c_\alpha b'_\alpha)=\sum_{\alpha\in n}\widetilde\gamma_g(c_\alpha)h(b_\alpha)`$ for $`c_\alpha\in K`$. If $`h\in\mathrm{HT}_k(\rho_v,\gamma_g)`$, then for each $`\alpha\in n`$, equivariance of $`F`$ and $`\widetilde h\circ F=h`$ give $`\widetilde h(\rho_R(a)b'_\alpha)=h(\rho_v(a)b_\alpha)=\chi(a)^{-k}\,j(a)(\widetilde h(b'_\alpha))`$ on the neighbourhood of $`1`$ in $`G_\ell`$ for $`h`$ at $`b_\alpha`$. For any vector $`y=\sum_{\alpha\in n}c_\alpha b'_\alpha\in K^n`$, each $`\widetilde\gamma_g(c_\alpha)=g(c_\alpha)`$ lies in $`K=\overline{\mathbb Q}_\ell`$ and is therefore algebraic over $`\mathbb Q_\ell`$, so it is fixed by $`j(a)`$ on an open neighbourhood of $`1`$ in $`G_\ell`$. Intersecting these finitely many neighbourhoods with the neighbourhoods for the basis vectors $`b'_\alpha`$ yields a neighbourhood of $`1`$ in $`G_\ell`$ on which $`K`$-linearity of $`\rho_R(a)`$, $`\widetilde\gamma_g`$-semilinearity of $`\widetilde h`$, and additivity and multiplicativity of the $`G_\ell`$-action on $`\mathbb C_\ell`$ give

```math
\widetilde h(\rho_R(a)y)=\sum_{\alpha\in n}\widetilde\gamma_g(c_\alpha)\,\widetilde h(\rho_R(a)b'_\alpha)=\chi(a)^{-k}\,j(a)\Bigl(\sum_{\alpha\in n}\widetilde\gamma_g(c_\alpha)\,\widetilde h(b'_\alpha)\Bigr)=\chi(a)^{-k}\,j(a)(\widetilde h(y)).
```

Hence $`\widetilde h\in\mathrm{HT}_k(\rho_R,\widetilde\gamma_g)`$, so precomposition with $`F`$ is a $`K`$-linear isomorphism $`\mathrm{HT}_k(\rho_R,\widetilde\gamma_g)\xrightarrow{\sim}\mathrm{HT}_k(\rho_v,\gamma_g)`$. Taking $`K`$-dimensions gives

```math
\mathrm{jump}(\rho_v,\gamma_g,k)=\mathrm{jump}(\rho_R,\widetilde\gamma_g,k).
```

In the definition of having Hodge–Tate jumps $`\tau`$ at $`A`$, use the chosen chart and the map $`\widetilde\gamma_g`$, which agrees pointwise with $`g`$ viewed in $`\mathbb C_\ell`$. The equality in the [relation between prescribed multiplicities and Hodge–Tate jumps](../definitions/grh_jumps_rel_at.md) identifies the right-hand side with the count of $`k`$ in $`J(g)`$. This proves the first conclusion. For an arbitrary $`\gamma`$, the right-inverse property gives $`\gamma_{\sigma(\gamma)}=\gamma`$. The first conclusion at $`\sigma(\gamma)`$ identifies each nonzero jump multiplicity at $`\gamma`$ with a nonzero count in $`J(\sigma(\gamma))`$. Thus the jump belongs to $`U(\gamma)`$.

For the period condition in the class, write $`\mathcal N_\Gamma=j^*(\mathcal N_{G_\ell}(1))`$ for the filter of elements near the identity, where $`j^*`$ denotes filter comap. The filter $`\inf_{h:w\in W}\bot`$ is $`\bot`$ when $`w\in W`$ and $`\top`$ when $`w\notin W`$ by the empty-infimum convention. Its join with $`\mathcal N_\Gamma`$ is therefore $`\mathcal N_\Gamma`$ in the first case and $`\top`$ in the second. Denote the join by $`\mathcal F`$. The local conditions give admissibility of $`\rho_R`$ for $`\mathcal F`$ in both cases. The [local chart](grh_exists_induces_place.md) at $`A`$ gives $`j`$ open image. Since $`\mathcal N_\Gamma\le\mathcal F`$, apply [admissibility from a finite jointly injective family](grh_is_admissible_of_jointly_injective.md) to the singleton family consisting of $`F`$. Its joint kernel is zero by injectivity, and global equivariance gives equivariance along $`\mathcal F`$. This yields the required admissibility of $`\rho_v`$.

Finally, fix $`s\in\Gamma`$ and $`Q\in O[X]`$ satisfying the polynomial hypothesis and assume that $`j(s)`$ lies in inertia. Then $`(j(s),0)`$ is a Weil pair. Applying the hypothesis to $`R`$ using $`\mathcal R(R)`$ supplies $`H\in K[X]`$. The Weil-pair clause of the annihilation condition, applied to the chosen chart at index zero, shows that $`H`$ kills $`\beta_{s,0}`$ on $`\rho_R`$. Put $`\beta=\beta_{s,0}`$, the linear Frobenius of $`\rho_R`$, on $`B\otimes_{\mathbb Z_\ell}K^n`$. For $`c\in K`$, multiplication $`f_c(x)=cx`$ on $`K^n`$ is $`\mathbb Z_\ell`$-linear and satisfies $`f_c(\rho_R(a)x)=\rho_R(a)f_c(x)`$ for every $`a\in\Gamma`$ by $`K`$-linearity of $`\rho_R(a)`$. Apply the [Frobenius intertwining lemma](grh_base_change_linear_frob.md) to $`f_c`$ with both representations equal to $`\rho_R`$ and $`m=0`$. The chart map $`j`$ has open image, $`\rho_R`$ is potentially crystalline, and $`(j(s),0)`$ is a Weil pair. The lemma gives $`(1\otimes f_c)\beta=\beta(1\otimes f_c)`$, where $`1\otimes f_c`$ is the action of $`c`$ on the second tensor factor. Thus polynomial evaluation at $`\beta`$ with this coefficient action defines a ring homomorphism $`\Psi:K[X]\to\mathrm{End}_B(B\otimes_{\mathbb Z_\ell}K^n)`$. The annihilation clause for $`H`$ gives $`\Psi(H)=0`$.

Let $`D_{\mathrm{pcris}}(\rho_R)\subseteq B\otimes_{\mathbb Z_\ell}K^n`$ be the set of [potentially crystalline periods](../definitions/grh_dpcris.md) of $`\rho_R`$, and write $`A_g=j(g)\otimes\rho_R(g)`$ for the diagonal $`\mathbb Z_\ell`$-linear action of $`g\in\Gamma`$ on $`B\otimes_{\mathbb Z_\ell}K^n`$. Since $`\rho_R`$ is potentially crystalline, $`D_{\mathrm{pcris}}(\rho_R)`$ spans $`B\otimes_{\mathbb Z_\ell}K^n`$ over $`B`$. Express each standard basis tensor $`1\otimes e_\alpha`$ ($`\alpha\in n`$) as a finite $`B`$-linear combination of periods $`d_{\alpha,r}\in D_{\mathrm{pcris}}(\rho_R)`$. Since $`n`$ is finite, only finitely many periods $`d_{\alpha,r}`$ occur; each is fixed by $`A_a`$ for all $`a\in\Gamma`$ with $`j(a)`$ in some neighbourhood $`U_{\alpha,r}`$ of $`1`$ in $`G_\ell`$, so their finite intersection $`U=\bigcap_{\alpha,r}U_{\alpha,r}`$ is a neighbourhood of $`1`$ in $`G_\ell`$. If $`a\in\Gamma`$ satisfies $`j(a)\in U`$ and $`(j(a),0)`$ is a Weil pair, then [the linear Frobenius agrees with the semilinear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md) (at $`m=0`$, where $`\varphi^0=\mathrm{id}_B`$) gives $`\beta_{a,0}(d_{\alpha,r})=A_a(d_{\alpha,r})=d_{\alpha,r}`$ for every $`d_{\alpha,r}`$. By $`B`$-linearity, $`\beta_{a,0}`$ fixes every $`1\otimes e_\alpha`$. Moreover, applying the [Frobenius intertwining lemma](grh_base_change_linear_frob.md) at $`(a,0)`$ to each multiplication map $`f_c(x)=cx`$ ($`c\in K`$) shows that $`\beta_{a,0}`$ commutes with $`1\otimes f_c`$; together with $`B`$-linearity, $`\beta_{a,0}`$ is $`(B\otimes_{\mathbb Z_\ell}K)`$-linear, so fixing the generating tensors $`1\otimes e_\alpha`$ forces $`\beta_{a,0}=1`$.

Next, $`A_s`$ preserves $`D_{\mathrm{pcris}}(\rho_R)`$: for $`d\in D_{\mathrm{pcris}}(\rho_R)`$, choose a neighbourhood $`U_d`$ of $`1`$ in $`G_\ell`$ such that $`A_a(d)=d`$ for every $`a\in\Gamma`$ with $`j(a)\in U_d`$. Then $`j(s)U_dj(s)^{-1}`$ is a neighbourhood of $`1`$ in $`G_\ell`$, and for any $`a\in\Gamma`$ with $`j(a)\in j(s)U_dj(s)^{-1}`$ we have $`j(s^{-1}as)\in U_d`$ and hence $`A_a(A_s(d))=A_s(A_{s^{-1}as}(d))=A_s(d)`$. By induction on $`k\in\mathbb N`$, applying [the linear Frobenius agrees with the semilinear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md) at $`(s,0)`$ gives $`\beta^k(d)=A_s^k(d)=A_{s^k}(d)`$ for every $`d\in D_{\mathrm{pcris}}(\rho_R)`$. Now choose an open normal subgroup $`N\trianglelefteq G_\ell`$ contained in $`U`$. The image of $`j(s)`$ in the finite quotient $`G_\ell/N`$ has finite order, so there is an integer $`b>0`$ with $`j(s^b)=j(s)^b\in N\subseteq U`$. Since $`j(s)`$ lies in inertia, $`j(s^b)=j(s)^b`$ also fixes the valuation ring and residue field of $`\overline{\mathbb Q}_\ell`$, so $`(j(s^b),0)`$ is a Weil pair. Applying [the linear Frobenius agrees with the semilinear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md) at $`(s^b,0)`$ yields $`\beta^b(d)=A_{s^b}(d)=\beta_{s^b,0}(d)`$ for every $`d\in D_{\mathrm{pcris}}(\rho_R)`$. Since both $`\beta^b`$ and $`\beta_{s^b,0}`$ are $`B`$-linear and $`D_{\mathrm{pcris}}(\rho_R)`$ spans $`B\otimes_{\mathbb Z_\ell}K^n`$ over $`B`$, we obtain

```math
\Psi(X)^b=\beta^b=\beta_{s^b,0}=1.
```

By the choice of $`H`$, every root of $`H`$ in $`K`$ is a root of $`i_*Q`$. The vanishing under a polynomial ring homomorphism from root containment applies over the algebraically closed field $`K`$ of characteristic zero, using the positive power identity and $`\Psi(H)=0`$, and gives $`\Psi(i_*Q)=0`$. Indeed, $`X^b-1`$ is square-free and belongs to the kernel of $`\Psi`$. The monic greatest common divisor of $`H`$ and $`X^b-1`$ also belongs to the kernel by Bézout’s identity. It has only simple roots, all of which are roots of $`i_*Q`$, so it divides $`i_*Q`$. This argument includes $`H=0`$ and a constant greatest common divisor.

Together with the potential crystallinity of $`\rho_R`$, this proves that $`i_*Q`$ kills $`\beta_{s,0}`$ on $`\rho_R`$. Apply [the descent of Frobenius annihilation along a jointly injective family](grh_of_jointly_injective.md) to the singleton family $`F`$ with coefficient map $`i`$ and equivariance filter $`\top`$. The filter inequality $`\mathcal N_\Gamma\vee\mathrm{pure}(s)\le\top`$ holds. The map $`F`$ has zero kernel and is equivariant for every group element. The target polynomial is the coefficient image of $`Q`$, and $`F(ax)=i(a)F(x)`$ for all $`a\in O`$ and $`x\in O^n`$ gives the required scalar compatibility. The lemma shows that $`Q`$ kills $`\beta_{s,0}`$ on $`\rho_v`$, completing the third condition of the class.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RowBalanced.lean#L43-L66)

```lean
/-- Let u be a lattice in a column R ∈ 𝓡, and w ∣ ℓ. At w, u has jumps τ and is potentially
crystalline, crystalline unless w ∣ g; if w ∣ g, inertial s is killed by each Q vanishing,
for every R' ∈ 𝓡, at the roots of some polynomial killing s on R'. -/
lemma inClass_of_isLatticeIn {R t S} w {𝓡 : _ → Prop} (h : IsColumn D t τ S R) (m : 𝓡 R) :
  let v := matrixLattice (u.comp (decompGroup _ (placeOver w.1)).subtype)
  let J g := τ (complexEmbOf ((localChart ℓ _ w).e.comp (algebraMap ..)) g)
  IsLatticeIn R u → (∀ g, HasJumps v.ρ (coeffEmb O g) (J g)) ∧ InClass (⨅ _ : ↑w ∈ placesAboveG
    D, ⊥) (fun s Q ↦ w.1 ∈ placesAboveG D ∧ ∀ R, 𝓡 R → ∃ P, PolyKillsAt R (placeOver w.1) s.1 P ∧
    ∀ y, P.IsRoot y → Q.aeval y = 0) (toFinset ∘ J ∘ surjInv coeffEmb_surjective) v := by
  let ⟨⟨_, c⟩, d, z⟩ := h.local_conditions _ (by simp) w.1.isPlaceOver_placeOver
  intro v J ⟨P, hP⟩
  let L := P.toLin.toLinearEquiv
  let F := L.1.restrictScalars _ ∘ₗ O.1.val.toLinearMap.compLeft n
  have hf g x : F (v.ρ g x) = decompRep R _ g (F x) := congr(L $(funext
    (O.1.val.1.map_mulVec _ x))).trans (hP g ▸ by simp [L, F, mul_assoc]; rfl)
  suffices _ from ⟨this,
    .of_jointly_injective le_sup_left (by by_cases ↑w ∈ placesAboveG D <;> simp [*, (z _).2]) _
    (fun _ ↦ .of_forall hf) ?I, by simp [← count_ne_zero, ← this .., surjInv_eq], fun s Q k hs ↦
    (k.2 R m).rec fun _ ⟨a, _⟩ ↦ .of_jointly_injective hs _ (by tauto) ?I le_top (fun _ ↦ ⟨c,
    map_eq_zero_of_roots (eval₂RingHom' _ _ (commute_coefEnd_linearFrob c hs))
    ((((mapClusterPt_one_atTop_pow _).frequently (mem_comap'.1 c.eventually_linearFrob_eq_one)).mono
    (by simpa [← linearFrob_pow c hs ·] using · (map_pow ..) (hs.pow _))).forall_exists_of_atTop 1)
    (a.2 hs).2 (by simpa [eval_map])⟩) rfl fun () _ _ ↦ L.map_smul ..⟩
  any_goals intro g _; rw [coeffEmb, ← jump_baseChange ⟨F.1, fun _ _ ↦ L.map_smul
    ..⟩ (basisFun ..) ((basisFun ..).map L) (fun _ ↦ congr(L $(by ext; simp [apply_ite])))
    (.of_forall hf), ← @d _ _ g]
  all_goals simp [F, v, J, funext_iff]; tauto
```
