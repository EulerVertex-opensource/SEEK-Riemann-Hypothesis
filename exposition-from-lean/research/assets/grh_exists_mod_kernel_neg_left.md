---
type: lemma
title: "Negating the first space conjugates the modular theta kernel"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_theta_omega_map, grh_std_omega_map, grh_weil_multiplier_neg, grh_map_name, grh_std_map_integrated, grh_hol_coord_eq, grh_is_vacuum_ext, grh_exists_theta_neg_source, grh_pair_weil_neg_source]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_neg, grh_aut_char, grh_upsilon_u1, grh_modulus_2, grh_mod_kernel, grh_g_neg, grh_norm_neg_one, grh_poly_vector, grh_space_hom, grh_hom_signs, grh_norm_neg_one_idele, grh_std, grh_adelic_sum, grh_std_lattice_psi0, grh_std_map, grh_real_map, grh_space_theta, grh_space_omega, grh_space_rat_vectors, grh_pair_weil, grh_pair_char, grh_weil_multiplier, grh_mod_datum, grh_modulus_lift_fn, grh_is_schwartz_bruhat_2, grh_name, grh_vac_elem, grh_integrated, grh_pair_theta, grh_hol_coord, grh_real_heis, grh_real_measure, grh_std_lattice_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_modKernel_neg_left"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "102-115"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md). Let $`n,n'`$ be finite index sets with signs $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$, let $`S`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) on $`(n,s)`$ and $`(n',s')`$, and let $`S^-`$ be the [negation](../definitions/grh_space_neg.md) of $`S`$, a space on $`(n,-s)`$. Write $`g\mapsto g^-`$ for the [identification](../definitions/grh_g_neg.md) $`G(E,s)\to G(E,-s)`$ under reversal of signs and $`\upsilon_{U(1)}`$ for the [restricted splitting character](../definitions/grh_upsilon_u1.md).

Then there is $`c\in\mathbb C`$ with $`|c|=1`$ such that the following holds for all [characters of the norm-one adeles](../definitions/grh_aut_char.md) $`a,b\in\widehat{[U(1)]}`$, every [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$, every function $`\Psi\colon\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, every complex polynomial $`P`$ in the variables indexed by $`V_E^\infty\times(n'\times n)`$, every $`g\in G(E,s)`$ and every $`h\in G(E,s')`$:

```math
\overline{\theta^{S,T}_{a,b}[\Psi,P](g,h)}
=c\,\theta^{S^-,T}_{a^{-1}\upsilon_{U(1)}^{|n|},\,b^{-1}\upsilon_{U(1)}^{|n'|}}\bigl[\Psi^\flat,\overline P\bigr](g^-,h).
```

Here $`\theta^{S,T}_{a,b}[\Psi,P]`$ is the [modular theta kernel](../definitions/grh_mod_kernel.md) (and likewise for $`S^-,T`$ with the indicated characters, the same modulus $`\mathfrak m`$ and the indicated data); $`\overline P`$ is the polynomial obtained from $`P`$ by conjugating every coefficient; and $`\Psi^\flat\colon\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ is

```math
\Psi^\flat(X)=\overline{\Psi\bigl(\eta_{\mathfrak m}^{-1}X\bigr)},
```

where $`\eta_{\mathfrak m}\in(\mathcal O_E/\mathfrak m)^\times`$ is the image of the chosen [integral finite adelic unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$ $`\varepsilon\in\widehat{\mathcal O}_E^\times`$ under the reduction homomorphism $`\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$, and $`\eta_{\mathfrak m}^{-1}X`$ is entrywise multiplication.

## Proof

**Notation.** Put $`I=n'\times n`$ and $`t(i,j)=s'(i)s(j)`$ for $`(i,j)\in I`$. Let $`V=\mathrm{Hom}(S,T)`$ and $`V^-=\mathrm{Hom}(S^-,T)`$ be the [Hom spaces](../definitions/grh_space_hom.md). Their index set is $`I`$. By the [product sign vector](../definitions/grh_hom_signs.md), $`V`$ has signs $`t`$ and $`V^-`$ has signs $`(i,j)\mapsto s'(i)(-s(j))=-t(i,j)`$. Write $`\mathcal S(V)`$ and $`\mathcal S(V^-)`$ for their adelic vacuum models, $`\theta_V,\theta_{V^-}`$ for their [theta functionals](../definitions/grh_space_theta.md) (continuous and complex linear), and $`\omega_V,\omega_{V^-}`$ for their [adelic Weil representations](../definitions/grh_space_omega.md). Let $`\varepsilon\in\widehat{\mathcal O}_E^\times`$ be the [chosen unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, so $`\bar\varepsilon\varepsilon=-1`$ and $`\varepsilon^{-1}=-\bar\varepsilon\in\widehat{\mathcal O}_E`$. Let $`\varepsilon_{\mathbb A}=(1,\varepsilon)`$ be the [chosen idele](../definitions/grh_norm_neg_one_idele.md), with $`\varepsilon_{\mathbb A}^{-1}=(1,\varepsilon^{-1})`$. Write $`\Pi`$ for the set of finite places dividing $`\mathfrak m`$, $`e_Q`$ for the finite adele that is $`1`$ on a set $`Q`$ of finite places and $`0`$ elsewhere, and $`\mathrm{red}_{\mathfrak m}\colon\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ for the reduction map, so that $`\eta_{\mathfrak m}=\mathrm{red}_{\mathfrak m}(\varepsilon)`$. Complex conjugation $`\sigma=\overline{\,\cdot\,}`$ is an isometric unital ring homomorphism of $`\mathbb C`$ with $`\sigma\circ\sigma=\mathrm{id}`$.

**Claim 1 (the coordinate change $`D`$).** Define three maps from the coordinates with signs $`-t`$ to the coordinates with signs $`t`$:

```math
\phi\colon\mathbb A_E^I\to\mathbb A_E^I,\ \phi(x)_k=\varepsilon_{\mathbb A}^{-1}x_k;\qquad
\phi_\infty=\mathrm{id}\ \text{on }\mathbb C^{V_E^\infty\times I};\qquad
\phi_f\colon\mathbb A_{E,f}^I\to\mathbb A_{E,f}^I,\ \phi_f(z)_k=\varepsilon^{-1}z_k.
```

Then $`D=(\phi,\phi_\infty,\phi_f)`$ is an [adelic coordinate change](../definitions/grh_std.md) $`D\in\mathrm{Std}_\sigma(t,-t)`$.

*Proof.* Each map is additive and continuous, with continuous inverse given by multiplication by $`\varepsilon_{\mathbb A}`$, the identity, and multiplication by $`\varepsilon`$ respectively, since $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ are topological rings. We check the six conditions of the definition.

1. The [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md) are $`\Sigma_r(u,v)_k=\kappa\cdot((u_{w,k})_w,v_k)`$ for either sign function $`r`$. Since $`\mathbb A_E`$ is commutative and $`\varepsilon_{\mathbb A}^{-1}`$ has infinite components $`1`$, we get $`\varepsilon_{\mathbb A}^{-1}\kappa((u_{w,k})_w,v_k)=\kappa((u_{w,k})_w,\varepsilon^{-1}v_k)`$. Hence $`\phi(\Sigma_{-t}(u,v))=\Sigma_t(\phi_\infty u,\phi_f v)`$.
2. Write $`\beta_r(x,y)=\exp(\tfrac12\sum_{(w,k)}r(k)(\overline{y_{w,k}}x_{w,k}-\overline{x_{w,k}}y_{w,k}))`$. Each number $`\overline{y}x-\overline{x}y`$ is purely imaginary, so the exponent is purely imaginary. Since $`\overline{\exp z}=\exp\bar z`$, we get $`\overline{\beta_t(x,y)}=\exp(-\tfrac12\sum t(k)(\cdots))=\beta_{-t}(x,y)`$, which is condition 2 because $`\phi_\infty=\mathrm{id}`$.
3. The Gaussian is unchanged by the identity map.
4. Put $`h(y,x)=\sum_k\overline{y_k}x_k`$ on $`\mathbb A_{E,f}^I`$. Then $`h(\phi_fy,\phi_fx)=\overline{\varepsilon^{-1}}\varepsilon^{-1}h(y,x)=(\bar\varepsilon\varepsilon)^{-1}h(y,x)=-h(y,x)`$. The [character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$ is additive and takes values in the unit circle, because $`\psi_f`$ does. Hence $`\psi_0(-a)=\psi_0(a)^{-1}=\overline{\psi_0(a)}`$, and therefore $`\overline{\psi_0(\tfrac12h(\phi_fy,\phi_fx))}=\overline{\psi_0(-\tfrac12h(y,x))}=\psi_0(\tfrac12h(y,x))`$.
5. By the computation in 4, $`h(\phi_fx,\phi_fx)=-h(x,x)`$.
6. Since $`\varepsilon`$ and $`\varepsilon^{-1}`$ both lie in $`\widehat{\mathcal O}_E`$, the vector $`\varepsilon^{-1}z`$ is integral exactly when $`z=\varepsilon(\varepsilon^{-1}z)`$ is integral. $`\square`$

Write $`\phi^*\colon\mathcal S(V)\to\mathcal S(V^-)`$ for the [semilinear transport](../definitions/grh_std_map.md) $`(\phi^*f)(x)=\overline{f(\phi x)}`$ under $`D`$, and $`\phi_\infty^*`$ for the [archimedean pullback](../definitions/grh_real_map.md) $`(\phi_\infty^*v)(z)=\overline{v(z)}`$. Both are additive and satisfy $`\phi^*(\lambda f)=\bar\lambda\,\phi^*f`$.

**Claim 2 (the theta functional).** There is $`c\in\mathbb C`$ with $`|c|=1`$ such that $`\overline{\theta_V(f)}=c\,\theta_{V^-}(\phi^*f)`$ for every $`f\in\mathcal S(V)`$.

*Proof.* The frame of $`S^-`$ is $`\varepsilon_{\mathbb A}x_S`$, whose inverse is $`\varepsilon_{\mathbb A}^{-1}x_S^{-1}`$ because $`\varepsilon_{\mathbb A}`$ is a central unit. The Kronecker product is bilinear over the commutative ring $`\mathbb A_E`$. So the frame of $`V^-`$ is

```math
X_{V^-}=x_T\otimes\bigl(\varepsilon_{\mathbb A}^{-1}x_S^{-1}\bigr)^{\mathsf T}=\varepsilon_{\mathbb A}^{-1}\bigl(x_T\otimes(x_S^{-1})^{\mathsf T}\bigr)=\varepsilon_{\mathbb A}^{-1}X_V.
```

By the definition of [rational vectors](../definitions/grh_space_rat_vectors.md), and since frames are invertible, $`x\in R_U`$ holds exactly when $`X_Ux\in\iota(E)^I`$. Hence

```math
x\in R_{V^-}\iff\varepsilon_{\mathbb A}^{-1}X_Vx\in\iota(E)^I\iff X_V(\varepsilon_{\mathbb A}^{-1}x)\in\iota(E)^I\iff\phi(x)\in R_V .
```

In particular, $`\phi(x)\in R_V`$ implies $`1\cdot x\in R_{V^-}`$. Apply [the theta-functional transport lemma](grh_gap_exists_theta_omega_map.md) to $`\sigma`$, to $`D\in\mathrm{Std}_\sigma(t,-t)`$, to the spaces $`V^-`$ (signs $`-t`$) and $`V`$ (signs $`t`$, in the role of $`V_1`$), and to $`g=1\in G(E,-t)`$. It gives $`c_0\in\mathbb C`$ with $`|c_0|=1`$ such that $`\theta_V(f)=c_0\,\overline{\theta_{V^-}(\omega_{V^-}(1)\phi^*f)}`$ for all $`f\in\mathcal S(V)`$. Here $`\omega_{V^-}(1)`$ is the identity because $`\omega_{V^-}`$ is a monoid homomorphism. Conjugating gives $`\overline{\theta_V(f)}=\bar c_0\,\theta_{V^-}(\phi^*f)`$, so $`c=\bar c_0`$ works. $`\square`$

Fix this $`c`$. It depends only on $`S`$ and $`T`$. Now fix $`a,b,\mathfrak m,\Psi,P,g,h`$ as in the statement.

**Claim 3 (a determinant).** Let $`R`$ be a commutative ring, and let $`A`$ and $`B`$ be square matrices over $`R`$ indexed by finite sets $`K`$ and $`M`$. Then $`\det(A\otimes B)=\det(A)^{|M|}\det(B)^{|K|}`$.

*Proof.* The mixed-product rule gives $`A\otimes B=(A\otimes 1_M)(1_K\otimes B)`$. Indeed, the $`((i,j),(i',j'))`$ entry of the right side is $`\sum_{(k,l)}A_{ik}\delta_{jl}\delta_{ki'}B_{lj'}=A_{ii'}B_{jj'}`$. The entries of $`1_K\otimes B`$ are $`\delta_{ii'}B_{jj'}`$, so this matrix is block diagonal for the partition of $`K\times M`$ into the fibres $`\{i\}\times M`$, and each block is $`B`$. The determinant of a block-diagonal matrix is the product of the determinants of its blocks, so $`\det(1_K\otimes B)=\det(B)^{|K|}`$. Likewise $`A\otimes 1_M`$ has entries $`A_{ii'}\delta_{jj'}`$, so it is block diagonal for the partition into the fibres $`K\times\{j\}`$, with each block $`A`$. Hence $`\det(A\otimes 1_M)=\det(A)^{|M|}`$. Multiplicativity of the determinant concludes. $`\square`$

**Claim 4 (intertwining).** Put $`a'=a^{-1}\upsilon_{U(1)}^{|n|}`$ and $`b'=b^{-1}\upsilon_{U(1)}^{|n'|}`$. For every $`f\in\mathcal S(V)`$,

```math
\phi^*\bigl(\omega^{S,T}_{a,b}(g,h)f\bigr)=\omega^{S^-,T}_{a',b'}(g^-,h)\,\phi^*f,
```

where $`\omega^{S,T}_{a,b}`$ and $`\omega^{S^-,T}_{a',b'}`$ are the [determinant-twisted Weil representations](../definitions/grh_pair_weil.md).

*Proof.* Let $`p=\rho_{\mathrm{Hom}}(g,h)\in G(E,t)`$ and $`q=\rho_{\mathrm{Hom}}(g^-,h)\in G(E,-t)`$. By [the definition](../definitions/grh_g_neg.md) of $`g^-`$, $`g^-`$ has the same adelic matrix as $`g`$. So $`p`$ and $`q`$ have the same adelic matrix $`h\otimes(g^{-1})^{\mathsf T}`$, and both act by $`X\mapsto hXg^{-1}`$ on adelic $`n'\times n`$ matrices. Since $`\varepsilon_{\mathbb A}^{-1}`$ is a scalar of the commutative ring $`\mathbb A_E`$,

```math
\phi(qX)=\varepsilon_{\mathbb A}^{-1}hXg^{-1}=h(\varepsilon_{\mathbb A}^{-1}X)g^{-1}=p\,\phi(X).
```

The sign function $`-t`$ of $`q`$ is the negative of the sign function $`t`$ of $`p`$, and $`q,p`$ have the same matrix. So [the multiplier identity under negated signs](grh_weil_multiplier_neg.md), applied with $`q\in G(E,-t)`$ in the role of $`g`$ and $`p\in G(E,t)`$ in the role of $`g_1`$, gives $`\overline{\Delta_{\mathbb A}(p)}=\upsilon_{U(1)}(\det p)\Delta_{\mathbb A}(q)`$, where $`\Delta_{\mathbb A}`$ is the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md). These are the hypotheses of [the transport of Weil actions](grh_std_omega_map.md) for $`D`$, with $`V^-`$ in the role of $`V`$, $`V`$ in the role of $`V_1`$, $`g=q`$, $`g_1=p`$, and constant $`\upsilon_{U(1)}(\det p)`$. It gives, for every $`f\in\mathcal S(V)`$,

```math
\phi^*\bigl(\omega_V(p)f\bigr)=\upsilon_{U(1)}(\det p)\,\omega_{V^-}(q)\phi^*f .
```

Write $`d_g=\det g=\det g^-`$ and $`d_h=\det h`$, both in $`U(1)(\mathbb A)`$. Claim 3 over $`R=\mathbb A_E`$, with $`A=h`$ indexed by $`n'`$ and $`B=(g^{-1})^{\mathsf T}`$ indexed by $`n`$, gives $`\det p=d_h^{|n|}d_g^{-|n'|}`$. Since $`\upsilon_{U(1)}`$ is a character, $`\upsilon_{U(1)}(\det p)=\upsilon_{U(1)}(d_h)^{|n|}\upsilon_{U(1)}(d_g)^{-|n'|}`$. The [determinant character](../definitions/grh_pair_char.md) values $`a(d_h)`$ and $`b(d_g)`$ lie on the unit circle, so $`\overline{a(d_h)b(d_g)^{-1}}=a(d_h)^{-1}b(d_g)`$. Using $`\phi^*(\lambda f)=\bar\lambda\phi^*f`$,

```math
\begin{aligned}
\phi^*\bigl(\omega^{S,T}_{a,b}(g,h)f\bigr)
&=\phi^*\bigl(a(d_h)b(d_g)^{-1}\omega_V(p)f\bigr)
=a(d_h)^{-1}b(d_g)\,\upsilon_{U(1)}(d_h)^{|n|}\upsilon_{U(1)}(d_g)^{-|n'|}\,\omega_{V^-}(q)\phi^*f\\
&=a'(d_h)\,b'(d_g)^{-1}\,\omega_{V^-}(q)\phi^*f=\omega^{S^-,T}_{a',b'}(g^-,h)\,\phi^*f. \qquad\square
\end{aligned}
```

**Claim 5 (the lifted functions).** Let $`F_\Psi=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$ and $`F_{\Psi^\flat}=\mathrm{infl}_{\mathfrak m}(\Psi^\flat\circ\mathrm{vec}^{-1})`$ be the [inflations](../definitions/grh_modulus_lift_fn.md) used in the [modulus data](../definitions/grh_mod_datum.md), functions on $`\mathbb A_{E,f}^I`$. Then:

(a) $`\overline{F_\Psi(\phi_fx)}=F_{\Psi^\flat}(x)`$ for every $`x\in\mathbb A_{E,f}^I`$;

(b) $`F_\Psi`$ is [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`\Pi`$;

(c) for $`Q=\Pi`$ and $`Q=\Pi\cup\overline\Pi`$ and every $`x`$, $`\phi_f(e_Qx)=e_Q\phi_fx`$; moreover $`\Pi\cap\overline\Pi=\varnothing`$.

*Proof.* (c) Coordinatewise, $`\varepsilon^{-1}(e_Qx_k)=e_Q(\varepsilon^{-1}x_k)`$ by commutativity of $`\mathbb A_{E,f}`$. If $`w\in\Pi\cap\overline\Pi`$, then $`\mathfrak m\subseteq w`$ and $`\mathfrak m\subseteq\bar w`$, which the [modulus](../definitions/grh_modulus_2.md) condition excludes.

(a) For each $`k\in I`$, $`e_\Pi(\varepsilon^{-1}x_k)=\varepsilon^{-1}(e_\Pi x_k)`$. Since $`\varepsilon^{\pm1}\in\widehat{\mathcal O}_E`$, this element lies in $`\widehat{\mathcal O}_E`$ exactly when $`e_\Pi x_k`$ does. If the integrality condition fails for some $`k`$, then both $`F_\Psi(\phi_fx)`$ and $`F_{\Psi^\flat}(x)`$ are $`0`$, and $`\bar 0=0`$. Otherwise, $`\mathrm{red}_{\mathfrak m}`$ is a ring homomorphism on $`\widehat{\mathcal O}_E`$ and maps the unit $`\varepsilon`$ to $`\eta_{\mathfrak m}`$, hence $`\varepsilon^{-1}`$ to $`\eta_{\mathfrak m}^{-1}`$. This gives $`\mathrm{red}_{\mathfrak m}(\varepsilon^{-1}e_\Pi x_k)=\eta_{\mathfrak m}^{-1}\mathrm{red}_{\mathfrak m}(e_\Pi x_k)`$. With $`X=(\mathrm{red}_{\mathfrak m}(e_\Pi x_{ij}))_{i,j}`$ we obtain $`F_\Psi(\phi_fx)=\Psi(\eta_{\mathfrak m}^{-1}X)`$, so $`\overline{F_\Psi(\phi_fx)}=\Psi^\flat(X)=F_{\Psi^\flat}(x)`$.

(b) *Invariance.* Since $`e_\Pi e_\Pi=e_\Pi`$, both the integrality test and the reduced matrix depend only on $`(e_\Pi x_k)_k`$, so $`F_\Psi(e_\Pi x)=F_\Psi(x)`$.

*Local constancy.* Choose a nonzero $`\alpha_0\in\mathfrak m`$. Since $`\widehat{\mathcal O}_E`$ is open in $`\mathbb A_{E,f}`$ and multiplication by the idele $`\alpha_0`$ is a homeomorphism, $`U=(\alpha_0\widehat{\mathcal O}_E)^I`$ is an open subgroup of $`\mathbb A_{E,f}^I`$. Let $`y\in U`$. Then $`e_\Pi y_k\in\alpha_0\widehat{\mathcal O}_E\subseteq\mathfrak m\widehat{\mathcal O}_E\subseteq\widehat{\mathcal O}_E`$, and $`\mathrm{red}_{\mathfrak m}(e_\Pi y_k)=0`$ because $`\mathfrak m\widehat{\mathcal O}_E`$ is the kernel. So $`e_\Pi(x_k+y_k)`$ is integral exactly when $`e_\Pi x_k`$ is, and in that case the two reductions agree. Hence $`F_\Psi`$ is constant on the open neighbourhood $`x+U`$ of each $`x`$.

*Compact support.* If $`F_\Psi(x)\ne0`$, then every $`e_\Pi x_k`$ lies in $`\widehat{\mathcal O}_E`$, so $`e_\Pi x\in\widehat{\mathcal O}_E^I`$. This set is compact, since $`\widehat{\mathcal O}_E=\prod_w\mathcal O_{E,w}`$ is a product of compact rings (Tychonoff). $`\square`$

**Claim 6 (the polynomial vectors).** Let $`v^{t}_P`$ and $`v^{-t}_{\overline P}`$ be the [polynomial vectors](../definitions/grh_poly_vector.md) for the archimedean signs $`(w,k)\mapsto t(k)`$ and $`(w,k)\mapsto -t(k)`$. Then $`\phi_\infty^*v^t_P=v^{-t}_{\overline P}`$.

*Proof.* By [the coordinate formula](grh_hol_coord_eq.md) for $`\zeta`$, $`\zeta_t(z)_{w,k}=\overline{z_{w,k}}`$ if $`t(k)=1`$ and $`z_{w,k}`$ otherwise. As $`t(k)\in\{1,-1\}`$, we have $`-t(k)=1`$ exactly when $`t(k)\ne1`$. Hence $`\zeta_{-t}(z)_{w,k}=\overline{\zeta_t(z)_{w,k}}`$ for every coordinate. Conjugating a polynomial value conjugates the coefficients and the arguments, so $`\overline{P(u)}=\overline P(\bar u)`$. The Gaussian $`\varphi^\circ_\infty`$ is real. Therefore

```math
(\phi_\infty^*v^t_P)(z)=\overline{P(\zeta_t(z))}\,\varphi^\circ_\infty(z)=\overline P(\zeta_{-t}(z))\,\varphi^\circ_\infty(z)=v^{-t}_{\overline P}(z)
```

for every $`z`$. Both vectors lie in the Fock model of the archimedean Heisenberg datum with signs $`-t`$, on the second-countable group $`\mathbb C^{V_E^\infty\times I}`$. By [extensionality in a vacuum model](grh_is_vacuum_ext.md), they are equal. $`\square`$

**Claim 7 (the data).** Let $`F=I_V(v^t_P)\bigl(\mathcal N_{V,\Pi}(F_\Psi)\varphi^\circ_V\bigr)\in\mathcal S(V)`$ be the datum of the kernel $`\theta^{S,T}_{a,b}[\Psi,P]`$. Let $`F^-=I_{V^-}(v^{-t}_{\overline P})\bigl(\mathcal N_{V^-,\Pi}(F_{\Psi^\flat})\varphi^\circ_{V^-}\bigr)\in\mathcal S(V^-)`$ be the datum of $`\theta^{S^-,T}_{a',b'}[\Psi^\flat,\overline P]`$. Here $`\mathcal N`$ is the [naming map](../definitions/grh_name.md), $`\varphi^\circ`$ the [vacuum element](../definitions/grh_vac_elem.md) and $`I`$ the [integrated Heisenberg action](../definitions/grh_integrated.md), as in the [modular theta kernel](../definitions/grh_mod_kernel.md). Then $`\phi^*F=F^-`$.

*Proof.* Claim 5(b) and (c) give the hypotheses of [the transport of named vectors](grh_map_name.md), with both sets of places equal to $`\Pi`$, the function $`F_\Psi`$ on $`\mathbb A_{E,f}^I`$, and $`D`$. Together with Claim 5(a), it gives

```math
\phi^*\bigl(\mathcal N_{V,\Pi}(F_\Psi)\varphi^\circ_V\bigr)=\mathcal N_{V^-,\Pi}(\sigma\circ F_\Psi\circ\phi_f)\varphi^\circ_{V^-}=\mathcal N_{V^-,\Pi}(F_{\Psi^\flat})\varphi^\circ_{V^-}.
```

[The transport of integrated actions](grh_std_map_integrated.md) gives $`\phi^*(I_V(v)f)=I_{V^-}(\phi_\infty^*v)\phi^*f`$. Combining it with the last display and Claim 6 gives $`\phi^*F=I_{V^-}(v^{-t}_{\overline P})\bigl(\mathcal N_{V^-,\Pi}(F_{\Psi^\flat})\varphi^\circ_{V^-}\bigr)=F^-`$. $`\square`$

**Conclusion.** By the definitions of the [modular theta kernel](../definitions/grh_mod_kernel.md) and the [pair theta kernel](../definitions/grh_pair_theta.md), $`\theta^{S,T}_{a,b}[\Psi,P](g,h)=\theta_V(\omega^{S,T}_{a,b}(g,h)F)`$ and $`\theta^{S^-,T}_{a',b'}[\Psi^\flat,\overline P](g^-,h)=\theta_{V^-}(\omega^{S^-,T}_{a',b'}(g^-,h)F^-)`$. Claims 2, 4 and 7 then give

```math
\overline{\theta^{S,T}_{a,b}[\Psi,P](g,h)}
=c\,\theta_{V^-}\bigl(\phi^*(\omega^{S,T}_{a,b}(g,h)F)\bigr)
=c\,\theta_{V^-}\bigl(\omega^{S^-,T}_{a',b'}(g^-,h)\phi^*F\bigr)
=c\,\theta^{S^-,T}_{a',b'}[\Psi^\flat,\overline P](g^-,h).
```

The constant $`c`$ with $`|c|=1`$ was chosen in Claim 2 before $`a,b,\mathfrak m,\Psi,P,g,h`$, so it is the same for all of them. $`\blacksquare`$

## Formalization

```lean
lemma exists_modKernel_neg_left : ∃ c, ‖c‖ = 1 ∧ ∀ a b 𝔪 Ψ P g h, conj (modKernel S T a b 𝔪 Ψ P g
  h) = c * modKernel S.neg T (a⁻¹ * upsilonU1 ^ card n) (b⁻¹ * upsilonU1 ^ card n') 𝔪 (conj <| Ψ <|
  𝔪.normNegOne⁻¹ • ·) (map conj P) (.neg g) h := by
```
