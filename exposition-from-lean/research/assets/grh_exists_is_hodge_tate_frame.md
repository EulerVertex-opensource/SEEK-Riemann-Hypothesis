---
type: lemma
title: "Hodge–Tate frames for potentially crystalline representations"
status: draft
source:
  kind: note
depends_on: [grh_exists_hodge_frame, lib_infinite_galois_theory, lib_tate_cp_galois_invariants]
uses_definitions: [grh_is_pot_crys, grh_is_hodge_tate_frame, grh_has_jumps, grh_hodge_tate_maps, grh_jump, grh_over_gp, lib_amax_bmax, lib_bdr, lib_bdr_plus, grh_bd_r_plus_2, grh_theta_bd_r, grh_t_period, grh_t_unit_2]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "IsPotCrys.exists_isHodgeTateFrame"
  module: "Lib.PadicHodge.Crystalline.HodgeTateFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/HodgeTateFrame.lean"
  lines: "163-170"
  statement_hash: "78f053fcc40d"
  proof_hash: "883d1afe3426"
---

## Statement

Let $`p`$ be prime, let $`\mathbb C_p`$ be the completion of $`\overline{\mathbb Q}_p`$, and let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p`$ with open image. Write $`\mathcal N_\Gamma=j^{-1}(\mathcal N_{G_p}(1))`$ for the pullback of the identity-neighborhood filter on $`G_p`$, so that a property holds for $`\mathcal N_\Gamma`$-almost all $`g`$ when it holds for all $`g`$ with $`j(g)`$ sufficiently close to $`1`$, and let $`\chi:\Gamma\to\mathbb Z_p^\times`$ be the cyclotomic character composed with $`j`$.

Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra algebraic over $`\mathbb Z_p`$. Let $`T`$ be an $`R`$-module equipped with a $`\mathbb Z_p`$-module structure compatible with $`\mathbb Z_p\to R`$, and fix an $`R`$-basis $`(e_i)_{i\in\iota}`$ with $`\iota`$ finite. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Assume $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md), meaning that the vectors of $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ fixed by the diagonal action for $`\mathcal N_\Gamma`$-almost all $`g`$ span that tensor product over $`B_{\mathrm{cris}}`$.

For every $`\mathbb Z_p`$-algebra homomorphism $`\gamma:R\to \mathbb C_p`$, there exist $`P\in\mathrm{GL}_{\iota}(\mathbb C_p)`$ and $`k:\iota\to\mathbb Z`$ with the following properties. Write $`N_\gamma(g)`$ for the matrix of $`\rho(g)`$ in the basis $`e`$, with $`\gamma`$ applied entrywise. Then for $`\mathcal N_\Gamma`$-almost all $`g\in\Gamma`$,

```math
N_\gamma(g)\,j(g)(P)\,\mathrm{diag}_{i\in\iota}\bigl(\chi(g)^{k(i)}\bigr)=P,
```

where $`j(g)`$ acts entrywise and the powers of $`\chi(g)`$ are viewed in $`\mathbb C_p`$.

For $`u\in\mathbb Z`$, let $`\mathrm{HT}_u(\rho,\gamma)`$ be the [space of Hodge–Tate maps of weight](../definitions/grh_hodge_tate_maps.md) $`u`$: the $`\overline{\mathbb Q}_p`$-space of $`\gamma`$-semilinear maps $`f:T\to \mathbb C_p`$ such that, for every $`x\in T`$, the identity $`f(\rho(g)x)=\chi(g)^{-u}j(g)(f(x))`$ holds for $`\mathcal N_\Gamma`$-almost all $`g`$. For every $`u\in\mathbb Z`$, the [Hodge–Tate jump multiplicity](../definitions/grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)`$ equals $`\#\{i\in\iota:k(i)=u\}`$, where the dimension is taken to be zero in infinite dimension. Moreover, the space of all $`\gamma`$-semilinear maps $`T\to \mathbb C_p`$ has a $`\mathbb C_p`$-basis $`(b_i)_{i\in\iota}`$ such that $`b_i\in \mathrm{HT}_{k(i)}(\rho,\gamma)`$ for every $`i`$ and $`b_i(e_\ell)=(P^{-1})_{i\ell}`$ for every $`i,\ell\in\iota`$.

## Proof

Fix $`\gamma`$. Throughout, "for almost all $`g`$" means for $`\mathcal N_\Gamma`$-almost all $`g`$, i.e. for all $`g`$ with $`j(g)`$ in some neighborhood of $`1`$ in $`G_p`$. A finite intersection of such conditions is again such a condition. Write $`M(g)\in\mathrm{Mat}_\iota(R)`$ for the matrix of $`\rho(g)`$ in the basis $`e`$, so that $`\rho(g)e_\ell=\sum_mM(g)_{m\ell}e_m`$, and $`[x]\in R^\iota`$ for the coordinate vector of $`x\in T`$, so that $`[\rho(g)x]=M(g)[x]`$. Write $`\chi_{\mathrm{cyc}}`$ for the cyclotomic character of $`G_p`$, so $`\chi(g)=\chi_{\mathrm{cyc}}(j(g))`$.

We use the following standard facts on the period rings. The Galois group $`G_p`$ acts on $`B_{\mathrm{dR}}^+`$ and on its fraction field $`B_{\mathrm{dR}}`$ ([the de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md)) by ring automorphisms; $`\overline{\mathbb Q}_p`$ embeds $`G_p`$-equivariantly in $`B_{\mathrm{dR}}^+`$, and $`\theta_{\mathrm{dR}}\colon B_{\mathrm{dR}}^+\to\mathbb C_p`$ [↗](../definitions/grh_theta_bd_r.md) is a $`G_p`$-equivariant $`\mathbb Q_p`$-algebra homomorphism which is the identity on $`\overline{\mathbb Q}_p`$ ([the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$ and its map $`\theta`$). [Fontaine's period](../definitions/grh_t_period.md) $`t\in B_{\mathrm{dR}}^+`$ satisfies $`\sigma(t)=\chi_{\mathrm{cyc}}(\sigma)t`$ for $`\sigma\in G_p`$, since $`t`$ is the image of $`t_A\in A_{\max}`$ under the $`G_p`$-equivariant maps $`A_{\max}\to B^+\to B_{\mathrm{dR}}^+`$, and $`t`$ is a [unit](../definitions/grh_t_unit_2.md) of $`B_{\mathrm{dR}}`$; hence $`\sigma(t^n)=\chi_{\mathrm{cyc}}(\sigma)^nt^n`$ for all $`n\in\mathbb Z`$. Finally, $`B=B_{\mathrm{cris}}=B^+[1/\mu]`$ of the definition of [potential crystallinity](../definitions/grh_is_pot_crys.md), with $`B^+=A_{\max}[1/p]`$ ([the period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md)), maps to $`B_{\mathrm{dR}}`$: the completion map $`B^+\to B_{\mathrm{dR}}^+\subset B_{\mathrm{dR}}`$ is $`G_p`$-equivariant and sends $`\mu`$ to a unit, because $`t`$ is the image of $`p\mu u`$ with $`u\in A_{\max}^\times`$ and $`t,p`$ are units of $`B_{\mathrm{dR}}`$. By the universal property of localization this gives a $`G_p`$-equivariant ring homomorphism $`\iota_B\colon B\to B_{\mathrm{dR}}`$ (equivariance holds on $`B^+`$ and on $`\mu^{-1}`$, hence everywhere).

**Claim 1 (algebraic lift of $`\gamma`$).** There is a $`\mathbb Z_p`$-algebra homomorphism $`\delta\colon R\to\overline{\mathbb Q}_p`$ with $`\gamma(r)=\delta(r)`$ for all $`r`$, and for every $`c\in\overline{\mathbb Q}_p`$ we have $`j(g)(c)=c`$ for almost all $`g`$.

*Proof.* Let $`r\in R`$. Since $`R`$ is algebraic over $`\mathbb Z_p`$, there is a nonzero $`f\in\mathbb Z_p[X]`$ with $`f(r)=0`$; as $`\gamma`$ is a $`\mathbb Z_p`$-algebra map, $`f(\gamma(r))=0`$, so $`\gamma(r)\in\mathbb C_p`$ is algebraic over $`\mathbb Q_p`$. The algebraically closed field $`\overline{\mathbb Q}_p\subset\mathbb C_p`$ contains every element of $`\mathbb C_p`$ algebraic over $`\mathbb Q_p`$ (such an element is algebraic over $`\overline{\mathbb Q}_p`$, hence lies in it). So $`\gamma`$ takes values in $`\overline{\mathbb Q}_p`$, and its corestriction $`\delta`$ is a $`\mathbb Z_p`$-algebra homomorphism. For $`c\in\overline{\mathbb Q}_p`$, the subgroup $`\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p(c))`$ is open in $`G_p`$ because $`\mathbb Q_p(c)/\mathbb Q_p`$ is finite ([infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md)); it is a neighborhood of $`1`$ on which $`c`$ is fixed. $`\square`$

Write $`N_\delta(g)\in\mathrm{Mat}_\iota(B_{\mathrm{dR}})`$ for $`M(g)`$ with $`\delta`$ followed by $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}`$ applied entrywise, and $`N_\gamma(g)`$ for $`M(g)`$ with $`\gamma`$ applied entrywise, as in the statement. Let $`G_p`$ act on $`B_{\mathrm{dR}}^\iota`$ and on matrices entrywise.

**Claim 2 (invariant vectors span).** Let $`S\subseteq B_{\mathrm{dR}}^\iota`$ be the set of $`v`$ with $`N_\delta(g)\,j(g)(v)=v`$ for almost all $`g`$. Then $`S`$ spans $`B_{\mathrm{dR}}^\iota`$ over $`B_{\mathrm{dR}}`$.

*Proof.* The map $`B\times T\to B_{\mathrm{dR}}^\iota`$, $`(b,x)\mapsto\iota_B(b)\,\delta([x])`$, is $`\mathbb Z_p`$-bilinear (the coordinate map $`x\mapsto[x]`$ is $`R`$-linear, hence $`\mathbb Z_p`$-linear by the compatibility of the scalar actions, and $`\delta`$ is $`\mathbb Z_p`$-linear), so it induces a $`\mathbb Z_p`$-linear map $`\Phi\colon B\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}^\iota`$, $`\Phi(b\otimes x)=\iota_B(b)\delta([x])`$. It is $`B`$-linear for the action of $`B`$ on $`B_{\mathrm{dR}}^\iota`$ through $`\iota_B`$, and $`\Phi(1\otimes e_\ell)=\varepsilon_\ell`$, the $`\ell`$-th standard basis vector.

Let $`b\in B`$, $`x\in T`$, and let $`g`$ be such that $`j(g)`$ fixes $`\delta(x_m)`$ for every coordinate $`x_m`$ of $`x`$. Then, using that $`\iota_B`$ is equivariant and $`j(g)`$ acts by ring automorphisms,
```math
\Phi\bigl(j(g)b\otimes\rho(g)x\bigr)=j(g)(\iota_B(b))\,N_\delta(g)\,\delta([x])=N_\delta(g)\,\bigl(j(g)(\iota_B(b))\,j(g)(\delta([x]))\bigr)=N_\delta(g)\,j(g)\bigl(\Phi(b\otimes x)\bigr).
```
Now let $`y=\sum_{s=1}^nb_s\otimes x_s`$ be fixed by $`j(g)\otimes\rho(g)`$ for almost all $`g`$. By Claim 1 applied to the finitely many elements $`\delta(x_{s,m})`$, for almost all $`g`$ the vector $`y`$ is fixed and $`j(g)`$ fixes every $`\delta(x_{s,m})`$; for such $`g`$, by additivity of $`N_\delta(g)j(g)`$ and the display,
```math
N_\delta(g)\,j(g)\bigl(\Phi(y)\bigr)=\sum_s\Phi\bigl(j(g)b_s\otimes\rho(g)x_s\bigr)=\Phi\bigl((j(g)\otimes\rho(g))y\bigr)=\Phi(y).
```
So $`\Phi`$ maps every such fixed vector into $`S`$. By potential crystallinity, $`1\otimes e_\ell=\sum_sc_sy_s`$ with $`c_s\in B`$ and $`y_s`$ fixed vectors; applying $`\Phi`$ gives $`\varepsilon_\ell=\sum_s\iota_B(c_s)\Phi(y_s)\in\mathrm{span}_{B_{\mathrm{dR}}}S`$. The $`\varepsilon_\ell`$ span $`B_{\mathrm{dR}}^\iota`$. $`\square`$

**Claim 3 (an invariant invertible matrix).** There is $`U\in\mathrm{GL}_\iota(B_{\mathrm{dR}})`$ with $`N_\delta(g)\,j(g)(U)=U`$ for almost all $`g`$.

*Proof.* A spanning set of the $`|\iota|`$-dimensional $`B_{\mathrm{dR}}`$-vector space $`B_{\mathrm{dR}}^\iota`$ contains a basis, which has $`|\iota|`$ elements (Lang, *Algebra*, Ch. III, §5); by Claim 2 we may index such a basis contained in $`S`$ as $`(v_i)_{i\in\iota}`$. Let $`U`$ be the matrix with columns $`v_i`$; it is invertible since its columns form a basis. Intersecting the finitely many conditions $`N_\delta(g)j(g)(v_i)=v_i`$, for almost all $`g`$ every column of $`N_\delta(g)j(g)(U)`$, namely $`N_\delta(g)j(g)(v_i)`$, equals $`v_i`$. $`\square`$

**Claim 4 (Hodge frame).** Apply [the existence of a Hodge frame](grh_exists_hodge_frame.md) with $`A=R`$, the map $`R\to\overline{\mathbb Q}_p`$ given by $`\delta`$ and $`R\to B_{\mathrm{dR}}`$ given by $`\delta`$ followed by $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}`$ (so the compatibility holds by construction), $`N=M`$, the filter $`\mathcal F=\mathcal N_\Gamma`$ (its members trivially belong to $`\mathcal N_\Gamma`$), and $`U`$ from Claim 3. Of its conclusions we use: there are $`k\colon\iota\to\mathbb Z`$ and $`W\in\mathrm{GL}_\iota(B_{\mathrm{dR}}^+)`$ such that $`H=W\,D(k)`$, $`D(k)=\mathrm{diag}(t^{k(i)})`$, satisfies
```math
N_\delta(g)\,j(g)(H)=H\qquad\text{for almost all }g. \qquad\text{(4.1)}
```

**Claim 5 (the frame relation over $`\mathbb C_p`$).** Put $`P=\theta_{\mathrm{dR}}(W)`$, entrywise. Then $`P\in\mathrm{GL}_\iota(\mathbb C_p)`$, and for every $`g`$ satisfying (4.1),
```math
N_\gamma(g)\,j(g)(P)\,\mathrm{diag}_{i\in\iota}\bigl(\chi(g)^{k(i)}\bigr)=P .
```

*Proof.* $`\theta_{\mathrm{dR}}`$ is a ring homomorphism, so applied entrywise it is multiplicative on matrices and sends $`W^{-1}`$ to an inverse of $`P`$. Fix $`g`$ satisfying (4.1) and $`l,i\in\iota`$. The $`(l,i)`$ entry of (4.1) reads, using $`j(g)(t^{k(i)})=\chi(g)^{k(i)}t^{k(i)}`$,
```math
\sum_m\delta(M(g)_{lm})\,j(g)(W_{mi})\,\chi(g)^{k(i)}t^{k(i)}=W_{li}\,t^{k(i)}\quad\text{in }B_{\mathrm{dR}}.
```
Multiplying by the unit $`t^{-k(i)}`$ gives $`\sum_m\delta(M(g)_{lm})\,j(g)(W_{mi})\,\chi(g)^{k(i)}=W_{li}`$. Both sides lie in $`B_{\mathrm{dR}}^+`$ (as $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}^+`$, $`\chi(g)^{k(i)}\in\mathbb Z_p^\times`$, and the action on $`B_{\mathrm{dR}}`$ extends that on $`B_{\mathrm{dR}}^+`$), and $`B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ is injective, so this holds in $`B_{\mathrm{dR}}^+`$. Apply $`\theta_{\mathrm{dR}}`$: it is the identity on $`\overline{\mathbb Q}_p`$, so $`\theta_{\mathrm{dR}}(\delta(M(g)_{lm}))=\gamma(M(g)_{lm})`$; it is $`G_p`$-equivariant, so $`\theta_{\mathrm{dR}}(j(g)W_{mi})=j(g)(P_{mi})`$; it is $`\mathbb Q_p`$-linear, so it fixes $`\chi(g)^{k(i)}`$. Hence $`\sum_m\gamma(M(g)_{lm})\,j(g)(P_{mi})\,\chi(g)^{k(i)}=P_{li}`$, which is the $`(l,i)`$ entry of the asserted identity. $`\square`$

Claims 4 and 5 give the first assertion of the statement for this $`P`$ and $`k`$.

**Claim 6 (row relation).** Put $`Q=P^{-1}`$. For almost all $`g`$, for all $`i,l\in\iota`$,
```math
\bigl(Q\,N_\gamma(g)\bigr)_{il}=\chi(g)^{-k(i)}\,j(g)(Q_{il}).
```

*Proof.* Take $`g`$ as in Claim 5 and write $`\Delta=\mathrm{diag}(\chi(g)^{k(i)})`$. Multiplying the identity of Claim 5 on the left by $`Q`$ gives $`Q\,N_\gamma(g)\,j(g)(P)\,\Delta=1`$. Since $`j(g)`$ acts on $`\mathbb C_p`$ by a ring automorphism, it acts entrywise on matrices multiplicatively, so $`j(g)(P)\,j(g)(Q)=j(g)(1)=1`$. Therefore $`Q\,N_\gamma(g)=\Delta^{-1}\,j(g)(Q)`$, whose $`(i,l)`$ entry is the claim. $`\square`$

**Claim 7 (the basis of semilinear maps).** Let $`V_\gamma`$ be the $`\mathbb C_p`$-space of $`\gamma`$-semilinear maps $`T\to\mathbb C_p`$ (pointwise operations). There is a $`\mathbb C_p`$-basis $`(b_i)_{i\in\iota}`$ of $`V_\gamma`$ with $`b_i(e_l)=Q_{il}=(P^{-1})_{il}`$ and $`b_i\in\mathrm{HT}_{k(i)}(\rho,\gamma)`$.

*Proof.* The evaluation map $`E\colon V_\gamma\to\mathbb C_p^\iota`$, $`f\mapsto(f(e_l))_l`$, is $`\mathbb C_p`$-linear and bijective: injective because a semilinear map vanishing on the $`R`$-basis $`e`$ vanishes on $`\sum_lr_le_l`$, and surjective because for $`c\in\mathbb C_p^\iota`$ the map $`\sum_lr_le_l\mapsto\sum_l\gamma(r_l)c_l`$ is well defined ($`e`$ is a basis) and $`\gamma`$-semilinear. The rows $`(Q_{il})_l`$, $`i\in\iota`$, of the invertible matrix $`Q`$ form a basis of $`\mathbb C_p^\iota`$, so $`b_i=E^{-1}((Q_{il})_l)`$ defines a basis of $`V_\gamma`$ with $`b_i(e_l)=Q_{il}`$.

For $`g`$ as in Claim 6, semilinearity gives
```math
b_i(\rho(g)e_l)=\sum_m\gamma(M(g)_{ml})\,Q_{im}=\bigl(Q\,N_\gamma(g)\bigr)_{il}=\chi(g)^{-k(i)}\,j(g)\bigl(b_i(e_l)\bigr).
```
Let $`x=\sum_lr_le_l\in T`$. By Claims 1 and 6, for almost all $`g`$ the display holds for all $`l`$ and $`j(g)`$ fixes each $`\gamma(r_l)=\delta(r_l)\in\overline{\mathbb Q}_p`$. For such $`g`$, since $`\rho(g)`$ is $`R`$-linear and $`j(g)`$ is a ring automorphism of $`\mathbb C_p`$ commuting with the $`\mathbb Z_p`$-scalar $`\chi(g)^{-k(i)}`$,
```math
b_i(\rho(g)x)=\sum_l\gamma(r_l)\,\chi(g)^{-k(i)}j(g)(b_i(e_l))=\chi(g)^{-k(i)}\,j(g)\Bigl(\sum_l\gamma(r_l)\,b_i(e_l)\Bigr)=\chi(g)^{-k(i)}\,j(g)(b_i(x)).
```
This is the defining condition of $`b_i\in\mathrm{HT}_{k(i)}(\rho,\gamma)`$. $`\square`$

**Claim 8 (jump multiplicities).** For every $`u\in\mathbb Z`$, $`\mathrm{HT}_u(\rho,\gamma)`$ is the $`\overline{\mathbb Q}_p`$-span of the $`b_i`$ with $`k(i)=u`$, and these $`b_i`$ are $`\overline{\mathbb Q}_p`$-linearly independent. Hence $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)=\#\{i\in\iota:k(i)=u\}`$, a finite number, so this is the [jump multiplicity](../definitions/grh_jump.md) at $`u`$.

*Proof.* The $`b_i`$ are $`\mathbb C_p`$-linearly independent, hence $`\overline{\mathbb Q}_p`$-linearly independent, and those with $`k(i)=u`$ lie in the $`\overline{\mathbb Q}_p`$-subspace $`\mathrm{HT}_u(\rho,\gamma)`$ by Claim 7; so the span is contained in $`\mathrm{HT}_u(\rho,\gamma)`$.

Conversely let $`\varphi\in\mathrm{HT}_u(\rho,\gamma)`$ and write $`\varphi=\sum_ic_ib_i`$ with $`c_i\in\mathbb C_p`$. Intersecting finitely many neighborhoods, there is a neighborhood $`V`$ of $`1`$ in $`G_p`$ such that for all $`g`$ with $`j(g)\in V`$ and all $`i,l`$: $`\varphi(\rho(g)e_l)=\chi(g)^{-u}j(g)(\varphi(e_l))`$ and $`b_i(\rho(g)e_l)=\chi(g)^{-k(i)}j(g)(b_i(e_l))`$. For such $`g`$,
```math
\varphi(\rho(g)e_l)=\chi(g)^{-u}\sum_ij(g)(c_i)\,j(g)(b_i(e_l))=\sum_i\chi(g)^{k(i)-u}j(g)(c_i)\,b_i(\rho(g)e_l).
```
So the two $`\gamma`$-semilinear maps $`\varphi\circ\rho(g)`$ and $`\bigl(\sum_i\chi(g)^{k(i)-u}j(g)(c_i)\,b_i\bigr)\circ\rho(g)`$ (semilinear since $`\rho(g)`$ is $`R`$-linear) agree on the basis $`e`$, hence are equal. As $`\rho(g)`$ is bijective (with inverse $`\rho(g^{-1})`$), $`\varphi=\sum_i\chi(g)^{k(i)-u}j(g)(c_i)\,b_i`$, and comparing coordinates in the basis $`(b_i)`$,
```math
j(g)(c_i)=\chi_{\mathrm{cyc}}(j(g))^{u-k(i)}\,c_i\qquad\text{for all }i\text{ and all }g\text{ with }j(g)\in V.
```
Fix $`i`$ and put $`n=u-k(i)`$. The set $`H_i=\{\sigma\in G_p:\sigma(c_i)=\chi_{\mathrm{cyc}}(\sigma)^nc_i\}`$ is a subgroup of $`G_p`$ (if $`\sigma,\tau\in H_i`$ then $`\sigma\tau(c_i)=\chi_{\mathrm{cyc}}(\tau)^n\sigma(c_i)=\chi_{\mathrm{cyc}}(\sigma\tau)^nc_i`$, and applying $`\sigma^{-1}`$ to $`\sigma(c_i)=\chi_{\mathrm{cyc}}(\sigma)^nc_i`$ gives $`\sigma^{-1}\in H_i`$), and it contains $`V\cap j(\Gamma)`$, a neighborhood of $`1`$ because $`j(\Gamma)`$ is open. A subgroup containing a neighborhood of $`1`$ is open, so by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) $`H_i=\mathrm{Gal}(\overline{\mathbb Q}_p/K)=G_K`$ for a finite extension $`K/\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$, whose cyclotomic character is the restriction of $`\chi_{\mathrm{cyc}}`$ and whose $`\mathbb C_p`$ is the completion of $`\overline K=\overline{\mathbb Q}_p`$. For every $`\sigma\in G_K=H_i`$, the defining equality for $`H_i`$ gives $`\chi_{\mathrm{cyc}}(\sigma)^{-n}\sigma(c_i)=c_i`$, so $`c_i\in\mathbb C_p(-n)^{G_K}`$. By [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md), $`c_i=0`$ if $`n\ne0`$, i.e. if $`k(i)\ne u`$, and $`c_i\in\mathbb C_p^{G_K}=K\subseteq\overline{\mathbb Q}_p`$ if $`k(i)=u`$. Hence $`\varphi=\sum_{k(i)=u}c_ib_i`$ lies in the $`\overline{\mathbb Q}_p`$-span of the $`b_i`$ with $`k(i)=u`$. $`\square`$

**Conclusion.** For the $`P\in\mathrm{GL}_\iota(\mathbb C_p)`$ and $`k\colon\iota\to\mathbb Z`$ of Claims 4 and 5: the frame identity holds for almost all $`g`$ by Claim 5; for every $`u`$, $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)=\#\{i:k(i)=u\}`$ by Claim 8; and the basis $`(b_i)`$ of Claim 7 satisfies $`b_i\in\mathrm{HT}_{k(i)}(\rho,\gamma)`$ and $`b_i(e_\ell)=(P^{-1})_{i\ell}`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/HodgeTateFrame.lean#L163-L170)

```lean
/-- For j of open image, R algebraic over Z_p, T potentially crystalline with finite basis: some
invertible P over C_p has γ(ρ(g))·gP·diag(χ(g)^k_i) = P near 1, the k_i are the jumps at γ,
and the rows of P⁻¹ give a basis of γ-semilinear forms, the i-th in `hodgeTateMaps` for k_i. -/
lemma IsPotCrys.exists_isHodgeTateFrame (h : IsPotCrys ρ) (γ : R →ₐ[_] _) : ∃ P : GL ι _, ∃ k,
  (∀ᶠ g in nearOne Γ, IsHodgeTateFrame (((ρ g).toMatrix e e).map γ) P.1 k (toGp g)) ∧
  HasJumps ρ γ (univ.1.map k) ∧ ∃ b : Basis ι ℂ_[p] _, (∀ i, b i ∈ hodgeTateMaps ρ γ (k i)) ∧ ∀ i l,
  b i (e l) = P⁻¹ i l := (exists_GL_col_mem_of_span _ (h.top_le_span_fixed ..)).rec
  fun U u ↦ (exists_hodge_frame Γ le_rfl U.isUnit (.mono (.all u) fun _ ↦ ext_col)).elim fun _ ⟨_,
  k, P, _, _, E, _⟩ ↦ (fun H ↦ ⟨.map thetaBdR P.unit, k, H, hasJumps_of_rows e _ _ (H.mono fun _ ↦
  inv_mul_apply_of_isHodgeTateFrame)⟩) (funext (exists_algHom_lift γ).choose_spec ▸ E.mono fun _ ↦
  isHodgeTateFrame_of_hodgeMatrix)
```
