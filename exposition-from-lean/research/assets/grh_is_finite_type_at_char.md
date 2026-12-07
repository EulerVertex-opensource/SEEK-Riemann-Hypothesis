---
type: lemma
title: "Characters with finite image on inertia are of finite type with jump zero"
status: draft
source:
  kind: note
depends_on: [grh_linear_frob_apply, grh_frobenius_spec, lib_infinite_galois_theory, lib_henselian_dvr_finite_extension, lib_continuity_galois_action_cp_cyclotomic, lib_tilt_cp_valuation_ring_alg_closed, lib_witt_vectors_finite_field, lib_ax_sen_tate, lib_hodge_tate_map_injective, grh_has_jumps_of_cyclotomic_gp_zpow, grh_is_pot_crys_of_unramified_char, grh_padic_place_embedding_is_weil_pair_zero_iff, grh_smul_eq_of_fixed_near_one]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_embedded_number_field, grh_is_finite_type_at, grh_has_jumps_at, grh_poly_kills_at, grh_is_pot_crys, grh_jump, grh_is_killed_by, grh_linear_frob, grh_dpcris, grh_hodge_tate_maps, grh_induces_place, lib_ainf, lib_fontaine_theta, lib_amax_bmax, grh_inertia_group, grh_jumps_rel_at, grh_cyc_char, grh_decomp_group, grh_padic_place_embedding]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isFiniteTypeAt_char"
  module: "Lib.PadicHodge.Characters.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Characters/LocalCharacters.lean"
  lines: "29-37"
---

## Statement

Let $`\ell`$ be a prime, with the ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$ fixed. Let $`E`$ be a number field with a chosen embedding into the fixed algebraic closure of $`\mathbb Q`$, let $`\Omega=\overline{\mathbb Q}`$, and let $`A`$ be a valuation subring of $`\Omega`$. Write $`F=\overline{\mathbb Q_\ell}`$, $`G=\mathrm{Gal}(\Omega/E)`$. Write $`I_A(G)`$ for the inertia subgroup of $`G`$ at $`A`$ and abbreviate it to $`I_A`$, and write $`D_A`$ for the decomposition group of $`G`$ at $`A`$. Let $`m`$ be a finite type with exactly one element. Suppose that

```math
\mu:G\longrightarrow F^\times
```

is a continuous group homomorphism and that $`\mu(I_A)`$ is finite. Define $`r:G\to\mathrm{GL}_m(F)`$ by $`r(s)=\mu(s)\mathrm{Id}`$.

Then

```math
\mathrm{is\,finite\,type\,at}(r,A)\ \land\ \mathrm{has\,HT\,jumps\,at}(r,A,\tau\mapsto\{0\})\ \land\ \forall s\in G,\ \mathrm{poly\,kills\,at}_{\ell,E,m}\bigl(r,A,s,X-\mu(s)\bigr).
```

Here $`\{0\}`$ is a multiset containing zero exactly once, and $`\mu(s)`$ in the polynomial denotes the underlying element of $`F`$.

More explicitly, the first assertion means that if $`\bigl(\lvert\cdot\rvert_A\bigr)(\ell)=1`$, then every sufficiently identity-near $`s\in G`$ belonging to $`I_A`$ satisfies $`r(s)=1`$. Moreover, for every $`L=(e_L,j_L)\in\mathrm{Emb}_\ell(A)`$, where $`\mathrm{Emb}_\ell(A)`$ consists of pairs formed by a field embedding $`e_L\colon\Omega\to F`$ and a group homomorphism $`j_L\colon D_A\to\mathrm{Gal}(F/\mathbb Q_\ell)`$ such that $`e_L^{-1}(\mathcal O_F)=A`$ for the valuation ring $`\mathcal O_F`$ of $`F`$, $`j_L(d)(e_L(x))=e_L(d(x))`$ for all $`d\in D_A`$ and $`x\in\Omega`$, and $`j_L`$ is an open embedding with image the pointwise stabilizer of $`e_L(E)`$, the representation $`\rho=r|_{D_A}`$ on $`F^m`$ is potentially crystalline.

The jump assertion means that for every such $`L`$, every $`\mathbb Q_\ell`$-algebra homomorphism $`\gamma:F\to\mathbb C_\ell`$, and every $`g\in\mathrm{Gal}(F/\mathbb Q_\ell)`$ satisfying $`\gamma(x)=g(x)`$ after the canonical inclusion into $`\mathbb C_\ell`$ for all $`x\in F`$, and then every $`u\in\mathbb Z`$,

```math
\mathrm{mult}_{\mathrm{HT}}(\rho,\gamma,u)=
\begin{cases}1,&u=0,\\0,&u\ne0\end{cases}.
```

The Hodge–Tate jump multiplicity $`\mathrm{mult}_{\mathrm{HT}}(\rho,\gamma,u)`$ is the $`F`$-dimension of $`\mathrm{HT}_u(\rho,\gamma)`$ when the space is finite-dimensional, and zero otherwise.

Finally, for every $`s\in G`$, if $`\bigl(\lvert\cdot\rvert_A\bigr)(\ell)=1`$, evaluation of $`X-\mu(s)`$ at the underlying matrix $`r(s)`$ is zero. For every $`L`$ as above, every membership witness $`h:s\in D_A`$, and every $`k`$ for which $`\mathrm{Weil\,pair}(j_L(s,h),k)`$ holds, one also has

```math
\mathrm{is\,killed\,by}\bigl(\rho,(s,h),k,X-\mu(s)\bigr).
```

This last predicate asserts both potential crystallinity of $`\rho`$ and vanishing of the polynomial evaluated at the linear Frobenius for $`\rho`$ at $`(s,h)`$ with parameter $`k`$, with coefficients acting by scalar multiplication on $`F^m`$ in the second tensor factor. The convention for a Weil pair is exactly that for the pair $`(t,k)`$, $`t^{-1}`$ stabilizes the valuation ring of $`F`$ and induces $`z\mapsto z^{\ell^k}`$ on its residue field. In particular it uses the inverse of $`t`$.

## Proof

Put $`S_0=\mu(I_A)\setminus\{1\}`$. Since $`S_0`$ is finite and $`F^\times`$ is Hausdorff, $`S_0`$ is closed. By continuity of $`\mu`$ and $`\mu(1)=1`$, the set

```math
U=G\setminus\mu^{-1}(S_0)
```

is an open neighborhood of the identity in $`G`$. For $`s\in U\cap I_A`$ we have $`\mu(s)=1`$, hence $`r(s)=1`$. This gives the identity-neighborhood condition in [Definition A.224](../definitions/grh_is_finite_type_at.md).

Fix an arbitrary $`L=(e_L,j_L)\in\mathrm{Emb}_\ell(A)`$. Write $`j=j_L`$, $`\nu=\mu|_{D_A}`$, and $`\rho=r|_{D_A}`$. The character $`\nu`$ is continuous for the subspace topology on $`D_A`$. The inverse image of $`U`$ under the continuous inclusion $`D_A\hookrightarrow G`$ is an identity neighborhood in $`D_A`$. By [Weil pairs of exponent zero characterize inertia under a p-adic place embedding](grh_padic_place_embedding_is_weil_pair_zero_iff.md), any $`d`$ in this neighborhood for which $`\mathrm{Weil\,pair}(j(d),0)`$ holds belongs to $`I_A`$. Hence $`\nu(d)=1`$.

We use the scalar-character argument of [Potential crystallinity and Frobenius of scalar characters trivial on inertia near the identity](grh_is_pot_crys_of_unramified_char.md) with $`p=\ell`$, $`\Gamma=D_A`$, and $`T=F^m`$. The place condition makes $`j`$ an open embedding into $`G_\ell=\mathrm{Gal}(F/\mathbb Q_\ell)`$. Since $`G_\ell`$ preserves the $`\ell`$-adic norm, $`j(d)^{-1}`$ stabilizes both the valuation ring $`\mathcal O_F`$ and its maximal ideal $`\mathfrak m_F`$. The congruence

```math
j(d)^{-1}(x)\equiv x^{\ell^k}\pmod{\mathfrak m_F}
\qquad(x\in\mathcal O_F)
```

expresses the residue-field condition for a Weil pair. At $`k=0`$ the neighborhood $`U\cap D_A`$ therefore gives the eventual triviality on inertia used in the argument.

Equip $`T`$ with coordinatewise multiplication and unit $`(1)_{i\in m}`$. The diagonal unital map $`\Delta\colon F\to T`$, $`\Delta(a)=(a)_{i\in m}`$, makes $`T`$ a commutative $`F`$-algebra with its usual $`F`$-scalar action. Its coordinatewise $`\mathbb Z_\ell`$-algebra map is the composite

```math
\mathbb Z_\ell\hookrightarrow\mathbb Q_\ell\hookrightarrow F\xrightarrow{\Delta}T.
```

Thus the given $`\mathbb Z_\ell`$-action is obtained by restriction of scalars. For $`d\in D_A`$ and $`x\in T`$,

```math
\rho(d)x=r(d)x=\nu(d)x=\Delta(\nu(d))x,
```

where the last product is in $`T`$. For the period calculation, use the crystalline period ring $`B=B_{\mathrm{cris}}=B_{\max}`$ and the diagonal action on $`B\otimes_{\mathbb Z_\ell}T`$.

Choose an open subgroup $`U_0\leq D_A`$ contained in the above identity neighborhood and in $`\{g:|\nu(g)-1|_\ell<1\}`$. Such subgroups form an identity basis because $`j`$ identifies $`D_A`$ with an open subgroup of the profinite group $`G_\ell`$. Put $`H=j(U_0)`$ and $`K=F^H`$. The open subgroup $`H`$ is closed, so $`K/\mathbb Q_\ell`$ is finite and $`H=\mathrm{Gal}(F/K)`$. Let $`k_K`$ and $`k_F`$ be the residue fields of $`K`$ and $`F`$, respectively, with $`|k_K|=\ell^f`$ for $`f\geq1`$. The local-field residue sequence is

```math
1\longrightarrow I_H\longrightarrow H
\xrightarrow{\,r_{\mathrm{res}}\,}\mathrm{Gal}(k_F/k_K)\longrightarrow 1,
```

where $`r_{\mathrm{res}}`$ is the continuous residue-action map. All of $`H`$ preserves $`\mathcal O_F`$, so [Definition A.206](../definitions/grh_inertia_group.md) identifies the kernel with $`I_H`$. Restriction to the maximal unramified extension of $`K`$ in $`F`$ is onto. Reduction identifies its Galois group with $`\mathrm{Gal}(k_F/k_K)`$, where $`k_F`$ is an algebraic closure of $`k_K`$, by the compatible residue-field identifications for finite unramified extensions of $`K`$. See [Romyar Sharifi, *Algebraic Number Theory*, Propositions 6.4.8 and 6.4.10](https://math.ucla.edu/~sharifi/notes/algnum-ch06.html).

Let $`\mathrm{Fr}`$ be $`z\mapsto z^{\ell^f}`$ on $`k_F`$, and lift it to $`j(\sigma)\in H`$ with $`\sigma\in U_0`$. The nonnegative powers of $`\mathrm{Fr}`$ meet every element of every finite cyclic quotient $`\mathrm{Gal}(\mathbb F_{\ell^{fd}}/k_K)`$, $`d\geq1`$, so they are dense in the inverse-limit topology. The continuous surjection $`r_{\mathrm{res}}`$ from the compact group $`H`$ to a Hausdorff group induces a homeomorphism from $`H/I_H`$ onto its target and is open. The inverse image $`\bigcup_{n\geq0}j(\sigma)^n I_H`$ of the powers is thus dense in $`H`$. Pulling back by the homeomorphism $`j|_{U_0}`$ gives the dense set of $`\sigma^n i`$ with $`n\geq0`$ and $`i\in U_0\cap j^{-1}(I_H)`$. Each such $`i`$ gives a Weil pair $`(j(i),0)`$ since its inverse acts trivially on $`k_F`$. The choice of $`U_0`$ gives $`\nu(i)=1`$.

Factor $`X^f-\nu(\sigma)`$ over $`F`$ and evaluate at $`1`$. The product of the norms of the factors there is less than $`1`$, so some root $`a`$ satisfies $`a^f=\nu(\sigma)`$ and $`|1-a|_\ell<1`$. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ in $`F`$ containing $`a`$. Then $`O`$ is finite free over $`\mathbb Z_\ell`$, $`a\in O^\times`$, and $`(1-a)^N\in\ell O`$ for some $`N\geq1`$.

Put

```math
R=\mathcal O_{\mathbb C_\ell}^{\flat}
=\varprojlim_{z\mapsto z^\ell}\mathcal O_{\mathbb C_\ell}/\ell\mathcal O_{\mathbb C_\ell}.
```

This is a perfect valuation ring of characteristic $`\ell`$ with algebraically closed fraction field. Its valuation is $`v_R(z)=v(z^\sharp)`$, where $`v`$ is the valuation on $`\mathbb C_\ell`$ and $`z^\sharp`$ is the limit of the $`\ell^n`$-th powers of lifts of its coordinates [Jean-Marc Fontaine and Yi Ouyang, *Theory of p-adic Galois representations*, Props. 5.2, 5.3, Def. 5.4 and Thm. 5.5, §§5.1.1–5.1.2, and Prop. 5.7].

For a perfect ring $`A'`$ of characteristic $`\ell`$, $`W(A')`$ is $`\ell`$-adically complete and separated, Witt Frobenius raises each coordinate to its $`\ell`$-th power, and $`\ell^rW(A')`$ consists of vectors with first $`r`$ coordinates zero. Indeed, multiplication by $`\ell`$ is $`\mathsf V\varphi`$, where Verschiebung $`\mathsf V`$ shifts the coordinates and inserts a zero, and $`\varphi`$ is bijective. Thus the $`\ell`$-adic inverse limit is the limit of the coordinate truncations, and $`W(A')/\ell W(A')=A'`$. A map of coefficient rings induces the coordinatewise map on Witt vectors, and $`W(\mathbb F_\ell)=\mathbb Z_\ell`$ [Serre, *Local Fields*, Ch. II, §6, Thms. 6–8].

Put $`S=A_{\inf}\otimes_{\mathbb Z_\ell}O`$ with $`A_{\inf}=W(R)`$. Let $`\varphi`$ and $`G_\ell`$ act on the first factor, and write $`\alpha=1\otimes a`$ and $`\delta=1-\alpha`$. The map $`\varphi-1`$ is surjective on $`A_{\inf}`$. Modulo $`\ell`$ it is $`t\mapsto t^\ell-t`$, which is onto $`R`$. Indeed, for every $`b\in R`$, the polynomial $`X^\ell-X-b`$ has a root in $`\mathrm{Frac}(R)`$, and that root lies in the integrally closed valuation ring $`R`$. Given a solution modulo $`\ell^r`$, divide the error by $`\ell^r`$ and solve the reduced error equation in $`R`$. Adding $`\ell^r`$ times a lift of that correction gives a solution modulo $`\ell^{r+1}`$. Completeness and continuity of $`\varphi-1`$ give a solution in $`A_{\inf}`$. Expanding in a $`\mathbb Z_\ell`$-basis of $`O`$ gives surjectivity on $`S`$.

For $`D(t)=\alpha\varphi(t)-t`$, if $`\varphi(h)-h=b`$ then

```math
D(t)+\delta^r b=D(t+\delta^r h)+\delta^{r+1}\varphi(h).
```

Starting with $`t=0`$ and $`r=0`$, apply this identity $`N`$ times to express any $`v\in S`$ as $`D(t)+\ell v_1`$, since $`\delta^N\in\ell S`$. Apply the same procedure to each remainder, starting with $`v=1`$. The corrections sum with factors $`1,\ell,\ell^2,\ldots`$ in the $`\ell`$-adically complete ring $`S`$. As $`D`$ is $`\mathbb Z_\ell`$-linear and continuous, the sum $`x_0`$ satisfies $`D(x_0)=1`$. The element $`y=1+\delta x_0`$ is a unit by the geometric series since $`(\delta x_0)^N\in\ell S`$, and $`\alpha\varphi(y)=y`$ since $`\alpha\varphi(y)-y=\delta(D(x_0)-1)`$.

Each $`s\in G_\ell`$ extends isometrically from $`F`$ to $`\mathbb C_\ell`$ and preserves $`\mathcal O_{\mathbb C_\ell}`$ and its ideal $`\ell\mathcal O_{\mathbb C_\ell}`$. It commutes with the transition maps defining $`R`$ and therefore acts on each coordinate. The formula for $`z^\sharp`$ gives $`(sz)^\sharp=s(z^\sharp)`$, so $`s`$ also preserves the tilt valuation [Jean-Marc Fontaine and Yi Ouyang, *Theory of p-adic Galois representations*, Thm. 5.5 and §5.2]. On $`W(R)`$ this induces the componentwise Witt action and commutes with $`\varphi`$.

For $`M=\varphi^k\circ s`$ with $`s\in G_\ell`$, the quotient $`(My)y^{-1}`$ is fixed by $`\varphi`$ because $`M`$ commutes with $`\varphi`$ and fixes $`\alpha`$. The Witt components fixed by $`\varphi`$ lie in $`\mathbb F_\ell`$, and $`W(\mathbb F_\ell)=\mathbb Z_\ell`$. Expanding in a $`\mathbb Z_\ell`$-basis of $`O`$ therefore gives $`My=(1\otimes o)y`$ for some $`o\in O`$.

Let $`\kappa`$ be the residue field of the tilt. The projection to the zeroth tilt coordinate followed by residue reduction is $`G_\ell`$-equivariant. Its kernel is the maximal ideal of $`R`$ because $`z^\sharp`$ reduces modulo $`\ell`$ to the zeroth coordinate of $`z`$, and its residue vanishes exactly when $`v_R(z)>0`$. The projection followed by reduction is onto the residue field of $`\mathbb C_\ell`$. In fact, by density every residue class there has an integral representative $`b`$ in $`F`$, and successive $`\ell`$-power roots of $`b`$ in $`F`$ give a tilt sequence lifting the class. Thus the isometric inclusion of $`F`$ into $`\mathbb C_\ell`$ identifies its residue field with $`\kappa`$ equivariantly. For a Weil pair $`(s,k)`$, the inverse convention gives $`(st)^{\ell^k}=t`$ for every $`t\in\kappa`$. Consequently $`\varphi^k\circ s`$ acts as the identity after reduction to $`W(\kappa)\otimes_{\mathbb Z_\ell}O`$. Reducing $`My=(1\otimes o)y`$ and cancelling the image of the unit $`y`$ gives $`o=1`$, since the map $`O\to W(\kappa)\otimes_{\mathbb Z_\ell}O`$ is injective by freeness and $`\mathbb Z_\ell\hookrightarrow W(\kappa)`$. Commutation and $`\varphi(y)=\alpha^{-1}y`$ now give

```math
\varphi^k(sy)=y,\qquad sy=(1\otimes a^k)y
```

for every such pair.

Fontaine's map $`\theta\colon W(R)\to\mathcal O_{\mathbb C_\ell}`$ sends the Teichmüller expansion to the following sum [Jean-Marc Fontaine, *Le corps des périodes p-adiques*, n<sup>o</sup> 1.2.2, p. 63].

```math
\theta\!\left(\sum_{n\geq0}\ell^n[z_n]\right)=\sum_{n\geq0}\ell^n z_n^\sharp.
```

The coordinatewise action, $`(sz)^\sharp=s(z^\sharp)`$, and continuity of each $`s`$ on $`\mathbb C_\ell`$ make $`\theta`$ equivariant.

For a $`\mathbb Z_\ell`$-algebra map $`\gamma\colon F\to\mathbb C_\ell`$, set $`\Theta_\gamma(b\otimes o)=\theta(b)\gamma(o)`$. This defines a unital map $`S\to\mathbb C_\ell`$. Write $`\Theta`$ for the map with $`\gamma`$ the canonical inclusion $`F\hookrightarrow\mathbb C_\ell`$. Each $`\Theta_\gamma(y)`$ is nonzero since $`y`$ is a unit. Write $`y=\sum_i b_i\otimes o_i`$. By equivariance of $`\theta`$, the map

```math
g\longmapsto\Theta(j(g)^{-1}y)
=\sum_i o_i\,j(g)^{-1}\bigl(\theta(b_i)\bigr)
```

is continuous on $`U_0`$. Every orbit map on $`\mathbb C_\ell`$ is a uniform limit of the locally constant orbit maps of algebraic approximants, since the Galois action is isometric. The expression $`\nu(g)\Theta(y)`$ is also continuous. For $`g=\sigma^n i`$ in the dense set above, $`(j(g)^{-1},fn)`$ is a Weil pair and $`a^{fn}=\nu(g)`$, so $`\Theta(j(g)^{-1}y)=\nu(g)\Theta(y)`$. By density this equality holds for every $`g\in U_0`$.

For $`g\in U_0`$, take the scalar $`o_g\in O`$ obtained above with $`M=j(g)`$, so $`j(g)y=(1\otimes o_g)y`$. The equality after applying $`\Theta`$ at $`g^{-1}\in U_0`$ gives

```math
o_g\Theta(y)=\Theta(j(g)y)=\nu(g)^{-1}\Theta(y).
```

Cancelling $`\Theta(y)`$ gives $`o_g=\nu(g)^{-1}`$ in $`F`$. In particular $`\nu(g)^{-1}\in O`$, and $`j(g)y=(1\otimes\nu(g)^{-1})y`$ in $`S`$.

Let $`\iota\colon A_{\inf}\to B`$ be the period-ring structure map and let $`\Phi\colon S\to V=B\otimes_{\mathbb Z_\ell}T`$ be induced by $`\iota`$ and $`O\hookrightarrow F\to T`$. The Frobenius and Galois actions on $`B`$ extend those on $`A_{\inf}`$ through $`A_{\max}`$, $`B^+`$, and localization at the image of $`[\varepsilon]-1`$. In particular, if $`M_A=\varphi^k\circ s`$ on $`A_{\inf}`$ and $`M_B`$ is its counterpart on $`B`$, then $`M_B\iota(b)=\iota(M_A b)`$, as in the proof of [A Weil-pair Frobenius fixes every period fixed near the identity](grh_smul_eq_of_fixed_near_one.md). Give $`S`$ the action $`M_A\otimes 1`$. For $`z=\sum_i b_i\otimes o_i`$ in $`S`$ and any $`g\in D_A`$, the pure-tensor formula gives

```math
\begin{aligned}
(M_B\otimes\rho(g))\bigl((1\otimes x)\Phi(z)\bigr)
&=\sum_i\iota(M_A b_i)\otimes\nu(g)o_i x\\
&=(1\otimes\nu(g)x)\Phi\bigl((M_A\otimes 1)z\bigr).
\end{aligned}
```

Here $`o_i`$ multiplies in $`T`$ via $`F`$, $`\rho(g)`$ is $`F`$-linear, and the action on $`S`$ leaves the coefficient factor fixed.

For $`d_x=(1\otimes x)\Phi(y)`$, take $`M_A=j(g)`$ with $`g\in U_0`$. The tensor identity with coefficient $`\nu(g)^{-1}`$ gives $`(j(g)\otimes\rho(g))d_x=d_x`$. Since $`j(U_0)`$ is open in $`G_\ell`$, each $`d_x`$ belongs to $`D_{\mathrm{pcris}}(\rho)`$. The elements $`1\otimes x`$ span $`V`$ over $`B`$, and multiplication by the unit $`\Phi(y)`$ is a $`B`$-linear automorphism. Hence the $`d_x`$ span $`V`$, proving potential crystallinity.

Write $`\rho_0`$ for the trivial action on $`T`$. To compare the Hodge–Tate multiplicities, fix a $`\mathbb Z_\ell`$-algebra map $`\gamma\colon F\to\mathbb C_\ell`$ and $`u\in\mathbb Z`$. The finitely many $`\gamma(o_i)`$ in the expansion of $`y`$ lie in the canonical image of $`F`$ in $`\mathbb C_\ell`$ because they are algebraic over $`\mathbb Q_\ell`$. Intersect their open stabilizers with $`j(U_0)`$. On this neighborhood, equivariance of $`\theta`$ and the fact that $`j(g)`$ fixes every $`\gamma(o_i)`$ give $`j(g)w=\Theta_\gamma(j(g)y)`$ for $`w=\Theta_\gamma(y)`$. The identity $`j(g)y=(1\otimes\nu(g)^{-1})y`$ then gives $`\Theta_\gamma(j(g)y)=\gamma(\nu(g))^{-1}w`$. For $`h\in\mathrm{HT}_u(\rho,\gamma)`$, intersect this neighborhood with the neighborhood for the weight equation at each $`x`$. Writing $`\chi`$ for the cyclotomic character composed with $`j`$, semilinearity gives

```math
\chi(g)^{-u}j(g)(w h(x))
=\gamma(\nu(g))^{-1}w h(\rho(g)x)=w h(x).
```

Multiplication by $`w`$ preserves $`\gamma`$-semilinearity and is $`F`$-linear for pointwise scalars on the map spaces. The calculation reverses with multiplication by $`w^{-1}`$, giving an isomorphism $`\mathrm{HT}_u(\rho,\gamma)\simeq\mathrm{HT}_u(\rho_0,\gamma)`$. Thus $`\mathrm{mult}_{\mathrm{HT}}(\rho)=\mathrm{mult}_{\mathrm{HT}}(\rho_0)`$ at every $`\gamma`$ and $`u`$.

Fix $`d\in D_A`$ and $`k\in\mathbb N`$ such that $`(j(d),k)`$ is a Weil pair. By [The linear Frobenius agrees with the semilinear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md), when $`j`$ has open image and $`\rho`$ is potentially crystalline, the chosen $`B`$-linear $`\beta_{d,k}`$ agrees with $`(\varphi^k\circ j(d))\otimes\rho(d)`$ on every vector of $`D_{\mathrm{pcris}}(\rho)`$. The place condition gives the open image, and the spanning argument gives potential crystallinity. The lemma supplies existence of the extension implicit in the choice of $`\beta_{d,k}`$ and applies in particular to each $`d_x`$. Using $`\varphi^k(j(d)y)=y`$ and the tensor calculation gives

```math
\beta_{d,k}(d_x)=(1\otimes\nu(d)x)\Phi(y)=L_{\nu(d)}(d_x),
```

where $`L_{\nu(d)}(b\otimes x)=b\otimes\nu(d)x`$ is the coefficient action in [Polynomial annihilation of a Frobenius–Galois pair](../definitions/grh_is_killed_by.md). Since the $`d_x`$ span $`V`$ over $`B`$, the two $`B`$-linear endomorphisms agree on $`V`$. Thus evaluation of $`X-\nu(d)`$ gives $`\beta_{d,k}-L_{\nu(d)}=0`$. Together with potential crystallinity this proves $`\mathrm{is\,killed\,by}(\rho,d,k,X-\nu(d))`$, including at $`k=0`$.

Because $`L`$ was arbitrary, potential crystallinity supplies the remaining conjunct of the finite-type condition at $`A`$.

For this same $`L`$, fix any $`(\gamma,g)`$ satisfying the conditions in the jump assertion. The map $`\gamma`$ fixes $`\mathbb Q_\ell`$ and hence is a $`\mathbb Z_\ell`$-algebra homomorphism. To compute the jumps of $`\rho_0`$, specialize the calculation in [Hodge–Tate jumps of a scalar cyclotomic power](grh_has_jumps_of_cyclotomic_gp_zpow.md) to coefficient ring $`F`$ and exponent zero. The field $`F`$ is algebraic over $`\mathbb Z_\ell`$ because a nonzero polynomial over $`\mathbb Q_\ell`$ annihilating a given element of $`F`$ can be multiplied by a power of $`\ell`$ to clear denominators. The module $`T`$ is finite free over $`F`$ of rank $`|m|=1`$ and has the induced $`\mathbb Z_\ell`$-action. The image of $`j`$ is open, and $`\rho_0(d)`$ acts by the scalar $`\chi(d)^0=1`$, where $`\chi=\chi_{G_\ell}\circ j`$ as in [Definition A.208](../definitions/grh_cyc_char.md).

For each $`a\in F`$, a nonzero polynomial over $`\mathbb Q_\ell`$ annihilating $`a`$ also annihilates $`\gamma(a)`$. Since it splits over $`F`$, we have $`\gamma(a)\in F`$.

Let $`V_\gamma`$ be the space of additive $`\gamma`$-semilinear maps $`F^m\to\mathbb C_\ell`$ with pointwise scalar multiplication. Evaluation on the coordinate basis $`(e_i)_{i\in m}`$ is a $`\mathbb C_\ell`$-linear, hence $`F`$-linear, isomorphism

```math
\mathrm{ev}\colon V_\gamma\xrightarrow{\sim}\mathbb C_\ell^m,
\qquad \lambda\longmapsto(\lambda(e_i))_{i\in m}.
```

Its inverse sends $`(z_i)_{i\in m}`$ to the map $`\sum_i a_i e_i\mapsto\sum_i\gamma(a_i)z_i`$.

Since $`\rho_0`$ is trivial, the eventual identity defining $`\mathrm{HT}_u(\rho_0,\gamma)`$ takes the following form. A map $`\lambda\in V_\gamma`$ belongs to this space exactly when for every $`x\in F^m`$ there is a neighborhood $`U_x`$ of $`1`$ in $`G_\ell`$ such that

```math
\lambda(x)=\chi(d)^{-u}j(d)(\lambda(x))
\qquad\text{for every }d\in D_A\text{ with }j(d)\in U_x.
```

For such a $`\lambda`$, fix $`x`$. Since $`j(D_A)`$ is open, $`U_x\cap j(D_A)`$ is a neighborhood of $`1`$. In the Krull topology the subgroups fixing finite Galois subextensions form an identity neighborhood basis [Neukirch, *Algebraic Number Theory*, Ch. IV, §1]. Thus the intersection contains $`G_{K_x}=\mathrm{Gal}(F/K_x)`$ for some finite Galois extension $`K_x/\mathbb Q_\ell`$ in $`F`$. Every $`h\in G_{K_x}`$ is $`j(d)`$ for a $`d`$ covered by the displayed identity. The restriction of $`\chi_{G_\ell}`$ to $`G_{K_x}`$ is the cyclotomic character of $`G_{K_x}`$, since both characters are defined by the action on the same $`\ell`$-power roots of unity. Thus $`\lambda(x)`$ is fixed by $`G_{K_x}`$ in the twist $`\mathbb C_\ell(-u)`$ with action $`h\cdot z=\chi_{G_\ell}(h)^{-u}h(z)`$.

Here $`K_x`$ is a finite extension of $`\mathbb Q_\ell`$, $`F`$ is its algebraic closure, and $`\mathbb C_\ell`$ is the completion of that closure. The Tate–Sen theorem (Brinon and Conrad, Theorem 2.2.7) gives

```math
\mathbb C_\ell(-u)^{G_{K_x}}=\{0\}\quad\text{if }u\ne 0,
\qquad
\mathbb C_\ell^{G_{K_x}}=K_x\quad\text{if }u=0.
```

As $`x`$ was arbitrary, $`\mathrm{HT}_u(\rho_0,\gamma)=\{0\}`$ for $`u\ne0`$. For $`u=0`$, every such $`\lambda`$ takes values in $`F`$, so $`\mathrm{ev}(\lambda)\in F^m`$.

Conversely, if $`\mathrm{ev}(\lambda)\in F^m`$, the coordinate formula and $`\gamma(F)\subseteq F`$ give $`\lambda(x)\in F`$ for every $`x`$. The subgroup $`U_x=\mathrm{Gal}(F/\mathbb Q_\ell(\lambda(x)))`$ contains the subgroup fixing the finite Galois closure of $`\mathbb Q_\ell(\lambda(x))`$, so it is open in the Krull topology. Every $`j(d)\in U_x`$ fixes $`\lambda(x)`$, giving the weight-zero identity. Hence evaluation restricts to an $`F`$-linear isomorphism $`\mathrm{HT}_0(\rho_0,\gamma)\simeq F^m`$.

Since $`|m|=1`$, the jump multiplicity for $`\rho_0`$ is one at $`u=0`$ and zero at every other weight. The isomorphism with the Hodge–Tate spaces for $`\rho`$ transfers these multiplicities to $`\rho`$. In [Prescribed Hodge–Tate jump multiplicities at a valuation subring](../definitions/grh_has_jumps_at.md), the prescribed multiset is constant, so its evaluation at the embedding in the definition is $`\{0\}`$ for every qualifying pair $`(\gamma,g)`$. Since $`L`$ was arbitrary, this proves the jump assertion.

Finally, for every $`s\in G`$,

```math
\left.(X-\mu(s))\right|_{X=r(s)}=r(s)-\mu(s)\mathrm{Id}=0.
```

This gives the matrix-evaluation condition in [Definition A.226](../definitions/grh_poly_kills_at.md) whenever $`\bigl(\lvert\cdot\rvert_A\bigr)(\ell)=1`$. For any $`L`$, witness $`h:s\in D_A`$, and qualifying Weil-pair parameter $`k`$, apply the polynomial-annihilation conclusion above to $`d=(s,h)`$. Because $`\nu(d)=\mu(s)`$, it gives exactly $`\mathrm{is\,killed\,by}\bigl(\rho,(s,h),k,X-\mu(s)\bigr)`$, the second polynomial-annihilation condition.

*Results from the literature on which this result depends:* Fundamental theorem of infinite Galois theory [Neukirch, *Algebraic Number Theory*, Ch. IV, Prop. (1.1) and Theorem (1.2), pp. 262–264]; Finite extensions of a henselian discretely valued field: $`n=ef`$ [Neukirch, *Algebraic Number Theory*, Ch. II, Prop. (6.8), pp. 150–151]; Continuity of the Galois action on $`\mathbb C_p`$ and of the cyclotomic character [Jean-Marc Fontaine and Yi Ouyang, *Theory of p-adic Galois representations*, cf. §4.1.2, p. 91; §2.1.2, (2.5)–(2.6), p. 50, with Definition 2.4 and Example 2.6, p. 48; §10.1.1, p. 257, and Example 10.3, p. 258]; The tilt ring of the integers of C is a valuation ring with algebraically closed fraction field [Jean-Marc Fontaine and Yi Ouyang, *Theory of p-adic Galois representations*, Props. 5.2, 5.3, Def. 5.4 and Thm. 5.5, §5.1.1–5.1.2, pp. 113–115; Prop. 5.7, p. 117]; Witt vectors of a perfect field and of a finite field [Serre, *Local Fields*, Ch. II, §5, Th. 3, p. 36]; Ax–Sen–Tate theorem [Ax, *Zeros of polynomials over local fields—The Galois action*, Theorem, Introduction, p. 417] (Note: Misprint in Ax, J. Algebra 15, p. 426: the text prints $`w(k,\alpha,l)`$; “there exists $`\alpha\in\sqrt k`$”; it should read $`w(k,\lambda,l)`$; “$`a\in\sqrt k`$”.); Injectivity of the Hodge–Tate map for C-representations [Jean-Marc Fontaine and Yi Ouyang, *Theory of p-adic Galois representations*, Prop. 6.4, §6.1, p. 136 (for $`W=C\otimes V`$); Thm. 4.40, p. 104 (the summand $`k=0`$)]; Fontaine's ring $`A_{\inf}=W(\mathcal O_C^\flat)`$ [Jean-Marc Fontaine, *Le corps des périodes p-adiques*, n° 1.2.2, p. 63; n° 1.2.4 e), p. 65]; Fontaine's map $`\theta\colon A_{\inf}\to\mathcal O_C`$ [Jean-Marc Fontaine, *Le corps des périodes p-adiques*, n° 1.2.2, p. 63; n° 1.5.1, p. 71]; The period rings $`A_{\max}`$, $`B_{\max}^+`$ and $`B_{\max}`$ [Colmez, *Théorie d'Iwasawa des représentations de de Rham d'un corps local*, §III.2, p. 24].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Characters/LocalCharacters.lean#L29-L37)

```lean
lemma isFiniteTypeAt_char [Unique m] (c : Continuous μ) (H :
  (μ '' inertiaGroup Gal(Ω/E) A).Finite) : let r := (scalar m).comp μ
  IsFiniteTypeAt r A ∧ HasJumpsAt r A (fun _ ↦ {0}) ∧ ∀ s, PolyKillsAt r A s (X - C (μ s).1) :=
```
