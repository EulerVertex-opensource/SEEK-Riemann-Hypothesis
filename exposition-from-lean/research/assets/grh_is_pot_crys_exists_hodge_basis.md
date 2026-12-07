---
type: lemma
title: "Hodge basis of a potentially crystalline lattice over B_dR"
status: draft
source:
  kind: note
depends_on: [grh_exists_hodge_frame, lib_artin_independence_of_characters, lib_infinite_galois_theory, lib_tate_cp_galois_invariants, lib_bdr_plus_complete_dvr]
uses_definitions: [grh_over_gp, grh_is_pot_crys, grh_has_jumps, lib_bdr, grh_bd_r_plus_2, grh_hodge_fil, grh_t_unit_2, grh_t_period, grh_theta_bd_r, grh_hodge_tate_maps, grh_jump, lib_bdr_plus, lib_amax_bmax]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsPotCrys.exists_hodge_basis"
  module: "Lib.PadicHodge.BlochKato.CocycleContinuity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/BlochKato/CocycleContinuity.lean"
  lines: "19-37"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is [open](../definitions/grh_over_gp.md). Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be an $`R`$-module with a compatible $`\mathbb Z_p`$-module structure, and let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$ which is [potentially crystalline](../definitions/grh_is_pot_crys.md). Let $`\iota`$ be a finite set and let $`e=(e_i)_{i\in\iota}`$ be a $`\mathbb Z_p`$-basis of $`T`$.

For $`g\in\Gamma`$ let $`M(g)\in\mathrm{Mat}_\iota(\mathbb Z_p)`$ be the matrix of $`\rho(g)`$ in the basis $`e`$. Let $`\Gamma`$ act $`\mathbb Z_p`$-linearly on $`B_{\mathrm{dR}}^\iota`$, with $`B_{\mathrm{dR}}`$ the [de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md), by
```math
g\star y=M(g)\,\bigl(j(g)y\bigr),
```
where $`j(g)`$ acts on each coordinate and the entries of $`M(g)`$ are mapped into $`B_{\mathrm{dR}}`$. Write $`B_{\mathrm{dR}}^+`$ for the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), $`\mathrm{Fil}^mB_{\mathrm{dR}}`$ for the [de Rham filtration](../definitions/grh_hodge_fil.md), and $`t\in B_{\mathrm{dR}}^\times`$ for [Fontaine’s period](../definitions/grh_t_unit_2.md).

Then there exist integers $`k=(k_i)_{i\in\iota}`$ and a $`\mathbb Z_p`$-linear bijection $`N\colon B_{\mathrm{dR}}^\iota\to B_{\mathrm{dR}}^\iota`$ with the following four properties.

1. The representation $`\rho`$, viewed as a $`\mathbb Z_p`$-linear representation, [has Hodge–Tate jumps](../definitions/grh_has_jumps.md) equal to the multiset $`\{k_i:i\in\iota\}`$ at the canonical map $`\mathbb Z_p\to\mathbb C_p`$.
2. For all $`g\in\Gamma`$ and $`y\in B_{\mathrm{dR}}^\iota`$, $`N(g\star y)=j(g)\,N(y)`$, where $`j(g)`$ acts on each coordinate.
3. For every $`b\in B_{\mathrm{dR}}^\iota`$, there is $`x\in(B_{\mathrm{dR}}^+)^\iota`$ with $`N(x)=b`$ if and only if $`b_i\in\mathrm{Fil}^{-k_i}B_{\mathrm{dR}}`$ for every $`i\in\iota`$. Here $`x`$ is viewed in $`B_{\mathrm{dR}}^\iota`$ coordinatewise.
4. There is an invertible matrix $`W\in\mathrm{GL}_\iota(B_{\mathrm{dR}}^+)`$ such that, with $`H=W\cdot\mathrm{diag}(t^{k_i})_{i\in\iota}\in\mathrm{Mat}_\iota(B_{\mathrm{dR}})`$, one has $`M(g)\,j(g)(H)=H`$ for every $`g\in\Gamma`$, where $`j(g)`$ acts on the entries of $`H`$.

## Proof

Throughout, $`V=B_{\mathrm{dR}}^\iota`$, vectors are columns, $`\varepsilon_\ell`$ is the $`\ell`$-th standard basis vector, and $`\sigma\in G_p`$ acts on vectors and matrices entrywise. A property holds *near $`1`$&#8203;* if there is a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that it holds for every $`g\in\Gamma`$ with $`j(g)\in U`$; finitely many such properties hold simultaneously near $`1`$ (intersect the neighborhoods). Write $`\chi_{\mathrm{cyc}}\colon G_p\to\mathbb Z_p^\times`$ for the cyclotomic character and $`\chi=\chi_{\mathrm{cyc}}\circ j`$.

**Standing facts.** (F1) $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring ($`B_{\mathrm{dR}}^+`$ [is a complete discrete valuation ring](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md)), so it is a domain, $`B_{\mathrm{dR}}`$ is a field, and $`B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ is an injective ring homomorphism; we regard $`B_{\mathrm{dR}}^+\subset B_{\mathrm{dR}}`$. (F2) $`G_p`$ acts on $`B_{\mathrm{dR}}^+`$ by ring automorphisms and on its fraction field $`B_{\mathrm{dR}}`$ by the induced field automorphisms ([the de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md)); $`\overline{\mathbb Q}_p`$ embeds $`G_p`$-equivariantly in $`B_{\mathrm{dR}}^+`$, and $`\theta_{\mathrm{dR}}\colon B_{\mathrm{dR}}^+\to\mathbb C_p`$ [↗](../definitions/grh_theta_bd_r.md) is a $`G_p`$-equivariant $`\mathbb Q_p`$-algebra homomorphism ([the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$ and its map $`\theta`$). $`G_p`$ acts on $`\mathbb C_p`$ by field automorphisms fixing $`\mathbb Q_p`$. (F3) The scalar map $`\mathbb Z_p\to B_{\mathrm{dR}}`$, written $`a\mapsto\bar a`$, is the composite $`\mathbb Z_p\subset\mathbb Q_p\subset\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}^+\subset B_{\mathrm{dR}}`$ (the algebra structures form a scalar tower). Since $`G_p`$ fixes $`\mathbb Q_p`$ and the embedding is equivariant, $`\sigma(\bar a)=\bar a`$ for all $`\sigma\in G_p`$, $`a\in\mathbb Z_p`$. (F4) [Fontaine's period](../definitions/grh_t_period.md) satisfies $`\sigma(t)=\chi_{\mathrm{cyc}}(\sigma)t`$, and $`t`$ is a [unit](../definitions/grh_t_unit_2.md) of $`B_{\mathrm{dR}}`$; since $`\sigma`$ is multiplicative on $`B_{\mathrm{dR}}^\times`$, $`\sigma(t^n)=\chi_{\mathrm{cyc}}(\sigma)^nt^n`$ for all $`n\in\mathbb Z`$. (F5) Let $`B=B^+[1/\mu]`$ be the period ring of the definition of [potential crystallinity](../definitions/grh_is_pot_crys.md), $`B^+=A_{\max}[1/p]`$ ([the period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md)). The completion map $`B^+\to B_{\mathrm{dR}}^+\subset B_{\mathrm{dR}}`$ is a $`G_p`$-equivariant $`\mathbb Z_p`$-algebra homomorphism, and it sends $`\mu`$ to a unit, because $`t`$ is the image of $`p\mu u`$ with $`u\in A_{\max}^\times`$ ([Fontaine's period](../definitions/grh_t_period.md)) and $`t,p`$ are units of $`B_{\mathrm{dR}}`$. By the universal property of localization it extends uniquely to a ring homomorphism $`\iota_B\colon B\to B_{\mathrm{dR}}`$. It is $`G_p`$-equivariant: for $`\sigma\in G_p`$, $`\iota_B\circ\sigma`$ and $`\sigma\circ\iota_B`$ are ring homomorphisms $`B\to B_{\mathrm{dR}}`$ agreeing on $`B^+`$, hence equal by the uniqueness part of that universal property.

For $`g\in\Gamma`$ let $`M(g)\in\mathrm{Mat}_\iota(\mathbb Z_p)`$ be the matrix of $`\rho(g)`$ in $`e`$: $`\rho(g)e_\ell=\sum_mM(g)_{m\ell}e_m`$ ($`\rho(g)`$ is $`R`$-linear, hence $`\mathbb Z_p`$-linear by the scalar tower). For $`x\in T`$ let $`[x]\in\mathbb Z_p^\iota`$ be its coordinate vector, so $`[\rho(g)x]=M(g)[x]`$. Write $`\tau(g)y=g\star y=\overline{M(g)}\,j(g)(y)`$.

**Claim 1 ($`\tau`$ is a semilinear action).** For $`g,h\in\Gamma`$, $`a\in B_{\mathrm{dR}}`$, $`y,y'\in V`$: $`\tau(g)(y+y')=\tau(g)y+\tau(g)y'`$, $`\tau(g)(ay)=j(g)(a)\,\tau(g)y`$, $`\tau(1)=\mathrm{id}`$ and $`\tau(gh)=\tau(g)\tau(h)`$. Moreover $`j(g)(XY)=j(g)(X)\,j(g)(Y)`$ for matrices (or a matrix and a vector) $`X,Y`$ over $`B_{\mathrm{dR}}`$, and $`j(g)(\overline X)=\overline X`$ for $`X`$ over $`\mathbb Z_p`$.

*Proof.* $`j(g)`$ is a ring automorphism of $`B_{\mathrm{dR}}`$, and the entries of a product are sums of products of entries; this gives the multiplicativity, and (F3) gives the last assertion. Additivity and semilinearity follow since matrix multiplication by $`\overline{M(g)}`$ is $`B_{\mathrm{dR}}`$-linear. $`M(1)=1`$ and $`j(1)=\mathrm{id}`$. Since $`\rho(gh)=\rho(g)\rho(h)`$, $`M(gh)=M(g)M(h)`$, and $`j(gh)=j(g)j(h)`$; so $`\tau(g)\tau(h)y=\overline{M(g)}\,j(g)\bigl(\overline{M(h)}\,j(h)(y)\bigr)=\overline{M(g)}\,\overline{M(h)}\,j(g)j(h)(y)=\tau(gh)y`$. $`\square`$

**Claim 2 (vectors fixed near $`1`$ span).** Let $`S_{\mathrm{near}}`$ be the set of $`v\in V`$ with $`\tau(g)v=v`$ near $`1`$. Then $`S_{\mathrm{near}}`$ spans $`V`$ over $`B_{\mathrm{dR}}`$.

*Proof.* The map $`B\times T\to V`$, $`(b,x)\mapsto\iota_B(b)\,\overline{[x]}`$, is $`\mathbb Z_p`$-bilinear ($`x\mapsto[x]`$ is $`\mathbb Z_p`$-linear and $`\iota_B`$ is $`\mathbb Z_p`$-linear by (F5)), so it induces $`\Phi\colon B\otimes_{\mathbb Z_p}T\to V`$ with $`\Phi(b\otimes x)=\iota_B(b)\overline{[x]}`$; it is $`B`$-linear for the action of $`B`$ on $`V`$ through $`\iota_B`$, and $`\Phi(1\otimes e_\ell)=\varepsilon_\ell`$. For all $`g\in\Gamma`$, $`b\in B`$, $`x\in T`$, by (F5) and Claim 1,
```math
\Phi\bigl(j(g)b\otimes\rho(g)x\bigr)=j(g)(\iota_B(b))\,\overline{M(g)}\,\overline{[x]}=\overline{M(g)}\,j(g)\bigl(\iota_B(b)\overline{[x]}\bigr)=\tau(g)\Phi(b\otimes x),
```
and by additivity $`\Phi\circ(j(g)\otimes\rho(g))=\tau(g)\circ\Phi`$ on all of $`B\otimes_{\mathbb Z_p}T`$. Hence if $`y`$ is fixed by $`j(g)\otimes\rho(g)`$ near $`1`$, then $`\Phi(y)\in S_{\mathrm{near}}`$. By potential crystallinity, $`1\otimes e_\ell=\sum_sc_sy_s`$ with $`c_s\in B`$ and such $`y_s`$; applying $`\Phi`$ gives $`\varepsilon_\ell=\sum_s\iota_B(c_s)\Phi(y_s)\in\mathrm{span}_{B_{\mathrm{dR}}}S_{\mathrm{near}}`$. The $`\varepsilon_\ell`$ span $`V`$. $`\square`$

**Claim 3 (open subgroups).** Let $`O`$ be a neighborhood of $`1`$ in $`G_p`$. There is a finite extension $`L/\mathbb Q_p`$ in $`\overline{\mathbb Q}_p`$ such that $`J=\mathrm{Gal}(\overline{\mathbb Q}_p/L)\subseteq O`$. Such $`J`$ is an open subgroup of finite index $`[L:\mathbb Q_p]`$, and every $`\sigma\in G_p`$ fixing pointwise the subfield $`F_J=\{a\in B_{\mathrm{dR}}:\sigma'(a)=a\text{ for all }\sigma'\in J\}`$ lies in $`J`$.

*Proof.* By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) the cosets $`\sigma\mathrm{Gal}(\overline{\mathbb Q}_p/L)`$, $`L/\mathbb Q_p`$ finite, form a basis of the topology; so the interior of $`O`$ contains such a coset containing $`1`$, and a coset of a subgroup containing $`1`$ is the subgroup itself. By the same theorem $`J`$ is open of index $`[L:\mathbb Q_p]`$, closed, and $`\overline{\mathbb Q}_p^{\,J}=L`$. Let $`\sigma`$ fix $`F_J`$ pointwise and let $`c\in L`$. The image of $`c`$ in $`B_{\mathrm{dR}}`$ is fixed by $`J`$ (equivariance, (F2)), so lies in $`F_J`$, so is fixed by $`\sigma`$; by equivariance it equals the image of $`\sigma(c)`$, and the embedding is injective (a homomorphism of fields), so $`\sigma(c)=c`$. Thus $`\sigma\in\mathrm{Gal}(\overline{\mathbb Q}_p/L)=J`$. $`\square`$

**Claim 4 (Galois descent).** Let $`V^\Gamma=\{w\in V:\tau(g)w=w\text{ for all }g\in\Gamma\}`$. Every $`v\in S_{\mathrm{near}}`$ lies in $`\mathrm{span}_{B_{\mathrm{dR}}}V^\Gamma`$.

*Proof.* By Claim 3 choose $`J`$ with $`\tau(g)v=v`$ whenever $`j(g)\in J`$. Put $`\Gamma'=j^{-1}(J)`$, a subgroup of $`\Gamma`$. The map $`g\Gamma'\mapsto j(g)J`$ from left cosets of $`\Gamma'`$ to left cosets of $`J`$ is well defined and injective, since $`j(g)J=j(h)J\iff j(h^{-1}g)\in J\iff h^{-1}g\in\Gamma'`$. So $`n=[\Gamma:\Gamma']\le[G_p:J]<\infty`$; choose representatives $`g_1=1,g_2,\dots,g_n`$ of the left cosets of $`\Gamma'`$. Let $`F=F_J`$ as in Claim 3 (a subfield of $`B_{\mathrm{dR}}`$, as $`J`$ acts by field automorphisms).

For each $`m`$, $`\chi_m\colon F^\times\to B_{\mathrm{dR}}^\times`$, $`a\mapsto j(g_m)(a)`$, is a monoid homomorphism. They are pairwise distinct: if $`\chi_m=\chi_l`$, then $`\sigma=j(g_l)^{-1}j(g_m)`$ fixes $`F^\times`$ and $`0`$, hence $`F`$, pointwise, so $`\sigma=j(g_l^{-1}g_m)\in J`$ by Claim 3, so $`g_l^{-1}g_m\in\Gamma'`$ and $`m=l`$. By [Artin's theorem on linear independence of characters](../library/lang_algebra/assets/lib_artin_independence_of_characters.md), $`\chi_1,\dots,\chi_n`$ are linearly independent over $`B_{\mathrm{dR}}`$. Hence the vectors $`w_a=(\chi_1(a),\dots,\chi_n(a))\in B_{\mathrm{dR}}^n`$, $`a\in F^\times`$, span $`B_{\mathrm{dR}}^n`$: otherwise their span is a proper subspace, and some nonzero linear form $`z\mapsto\sum_mc_mz_m`$ vanishes on it (extend a basis of the subspace to a basis of $`B_{\mathrm{dR}}^n`$), i.e. $`\sum_mc_m\chi_m(a)=0`$ for all $`a`$, a contradiction. In Claim 4, write $`\varepsilon_1`$ for the first standard basis vector of $`B_{\mathrm{dR}}^n`$. In particular $`\varepsilon_1=\sum_s\lambda_sw_{a_s}`$ for finitely many $`\lambda_s\in B_{\mathrm{dR}}`$, $`a_s\in F^\times`$.

Let $`\Psi\colon B_{\mathrm{dR}}^n\to V`$ be the $`B_{\mathrm{dR}}`$-linear map $`\Psi(z)=\sum_mz_m\,\tau(g_m)v`$. By Claim 1, $`\Psi(w_a)=\sum_mj(g_m)(a)\,\tau(g_m)v=\sum_m\tau(g_m)(av)`$. We show $`\Psi(w_a)\in V^\Gamma`$. Let $`h\in\Gamma`$. Left multiplication by $`h`$ permutes the left cosets of $`\Gamma'`$, so $`hg_m=g_{\pi(m)}\gamma_m`$ with $`\pi`$ a permutation of $`\{1,\dots,n\}`$ and $`\gamma_m\in\Gamma'`$. As $`j(\gamma_m)\in J`$ fixes $`a\in F`$ and $`\tau(\gamma_m)v=v`$, Claim 1 gives $`\tau(\gamma_m)(av)=j(\gamma_m)(a)\,\tau(\gamma_m)v=av`$, hence
```math
\tau(h)\Psi(w_a)=\sum_m\tau(g_{\pi(m)})\tau(\gamma_m)(av)=\sum_m\tau(g_{\pi(m)})(av)=\Psi(w_a).
```
Finally $`v=\tau(g_1)v=\Psi(\varepsilon_1)=\sum_s\lambda_s\Psi(w_{a_s})\in\mathrm{span}_{B_{\mathrm{dR}}}V^\Gamma`$. $`\square`$

**Claim 5 (a globally invariant frame).** There is $`U\in\mathrm{GL}_\iota(B_{\mathrm{dR}})`$ with $`\overline{M(g)}\,j(g)(U)=U`$ for every $`g\in\Gamma`$.

*Proof.* By Claims 2 and 4, $`V^\Gamma`$ spans the $`|\iota|`$-dimensional $`B_{\mathrm{dR}}`$-space $`V`$, so it contains a basis, which has $`|\iota|`$ elements; index it as $`(v_i)_{i\in\iota}`$ and let $`U`$ have columns $`v_i`$. Its columns form a basis, so $`U`$ is invertible. The $`i`$-th column of $`\overline{M(g)}\,j(g)(U)`$ is $`\tau(g)v_i=v_i`$. $`\square`$

**Claim 6 (Hodge frame).** Apply [the existence of a Hodge frame](grh_exists_hodge_frame.md) with $`A=\mathbb Z_p`$, the maps $`\mathbb Z_p\to\overline{\mathbb Q}_p`$ and $`\mathbb Z_p\to B_{\mathrm{dR}}`$ the canonical ones (compatible by (F3)), $`N=M`$, the filter $`\mathcal F=\{\Gamma\}`$ (its only member $`\Gamma`$ belongs to $`\mathcal N_\Gamma`$, and "$`\mathcal F`$-almost all $`g`$" means "all $`g`$"), and $`U`$ from Claim 5. Its conclusions 1 and 4 give $`k\colon\iota\to\mathbb Z`$ and $`W\in\mathrm{Mat}_\iota(B_{\mathrm{dR}}^+)`$, invertible over $`B_{\mathrm{dR}}^+`$, such that $`H=W\,D(k)`$, $`D(k)=\mathrm{diag}(t^{k_i})_{i\in\iota}`$, satisfies
```math
\overline{M(g)}\,j(g)(H)=H\qquad\text{for every }g\in\Gamma. \qquad\text{(6.1)}
```
This is property 4. Moreover $`H`$ is invertible over $`B_{\mathrm{dR}}`$: $`W`$ is (apply the ring homomorphism $`B_{\mathrm{dR}}^+\subset B_{\mathrm{dR}}`$ to $`WW^{-1}=W^{-1}W=1`$), and $`D(k)^{-1}=D(-k)`$.

**Claim 7 (row relation over $`\mathbb C_p`$).** Let $`P=\theta_{\mathrm{dR}}(W)`$ entrywise and $`Q=P^{-1}`$. Then $`P\in\mathrm{GL}_\iota(\mathbb C_p)`$ and, with $`M(g)`$ viewed in $`\mathbb C_p`$, for all $`g\in\Gamma`$ and $`i,\ell\in\iota`$,
```math
\bigl(Q\,M(g)\bigr)_{i\ell}=\chi(g)^{-k_i}\,j(g)(Q_{i\ell}).
```

*Proof.* $`\theta_{\mathrm{dR}}`$ applied entrywise is multiplicative on matrices, so $`\theta_{\mathrm{dR}}(W^{-1})`$ is inverse to $`P`$. Fix $`g`$ and $`l,i\in\iota`$. By Claim 1 and (F4), $`j(g)(H)=j(g)(W)\,\mathrm{diag}(\chi(g)^{k_i}t^{k_i})`$, so the $`(l,i)`$ entry of (6.1) reads
```math
\sum_m\overline{M(g)_{lm}}\,j(g)(W_{mi})\,\chi(g)^{k_i}t^{k_i}=W_{li}\,t^{k_i}.
```
Multiplying by $`t^{-k_i}`$ gives $`\sum_m\overline{M(g)_{lm}}\,j(g)(W_{mi})\,\chi(g)^{k_i}=W_{li}`$, an identity between elements of $`B_{\mathrm{dR}}^+`$, hence valid in $`B_{\mathrm{dR}}^+`$ by (F1). Apply $`\theta_{\mathrm{dR}}`$: it is a $`\mathbb Q_p`$-algebra homomorphism, so it sends $`\overline{M(g)_{lm}}`$ to $`M(g)_{lm}`$ and the $`\mathbb Z_p`$-scalar $`\chi(g)^{k_i}`$ to itself, and it is $`G_p`$-equivariant. So $`\sum_mM(g)_{lm}\,j(g)(P_{mi})\,\chi(g)^{k_i}=P_{li}`$, i.e. $`M(g)\,j(g)(P)\,\Delta=P`$ with $`\Delta=\mathrm{diag}(\chi(g)^{k_i})`$. Multiply on the left by $`Q`$: $`Q\,M(g)\,j(g)(P)\,\Delta=1`$. As $`j(g)`$ is a ring automorphism of $`\mathbb C_p`$, $`j(g)(P)\,j(g)(Q)=j(g)(1)=1`$. Hence $`Q\,M(g)=\Delta^{-1}j(g)(Q)`$, whose $`(i,\ell)`$ entry is the claim. $`\square`$

**Claim 8 (a basis of Hodge–Tate maps).** Let $`X`$ be the $`\mathbb C_p`$-space (pointwise operations) of $`\mathbb Z_p`$-linear maps $`T\to\mathbb C_p`$; these are exactly the maps $`f`$ of the definition of [Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) for $`\rho`$ viewed over $`\mathbb Z_p`$ and $`\gamma`$ the canonical map. There is a $`\mathbb C_p`$-basis $`(b_i)_{i\in\iota}`$ of $`X`$ with $`b_i(e_\ell)=Q_{i\ell}`$ and, for all $`g\in\Gamma`$ and $`x\in T`$, $`b_i(\rho(g)x)=\chi(g)^{-k_i}j(g)(b_i(x))`$; in particular $`b_i\in\mathrm{HT}_{k_i}`$.

*Proof.* Evaluation $`E\colon X\to\mathbb C_p^\iota`$, $`f\mapsto(f(e_\ell))_\ell`$, is $`\mathbb C_p`$-linear and bijective because $`e`$ is a $`\mathbb Z_p`$-basis of $`T`$. The rows of the invertible $`Q`$ form a basis of $`\mathbb C_p^\iota`$; put $`b_i=E^{-1}((Q_{i\ell})_\ell)`$. By Claim 7, $`b_i(\rho(g)e_\ell)=\sum_mM(g)_{m\ell}Q_{im}=(QM(g))_{i\ell}=\chi(g)^{-k_i}j(g)(b_i(e_\ell))`$. For $`x=\sum_\ell r_\ell e_\ell`$ with $`r_\ell\in\mathbb Z_p`$, as $`\rho(g)`$ is $`\mathbb Z_p`$-linear and $`j(g)`$ is a field automorphism of $`\mathbb C_p`$ fixing $`\mathbb Q_p\supseteq\mathbb Z_p`$,
```math
b_i(\rho(g)x)=\sum_\ell r_\ell\,\chi(g)^{-k_i}j(g)(b_i(e_\ell))=\chi(g)^{-k_i}j(g)\Bigl(\sum_\ell r_\ell\,b_i(e_\ell)\Bigr)=\chi(g)^{-k_i}j(g)(b_i(x)).
```
This holds for all $`g`$, so in particular near $`1`$. $`\square`$

**Claim 9 (property 1).** For every $`u\in\mathbb Z`$, $`\mathrm{HT}_u`$ (for $`\rho`$ over $`\mathbb Z_p`$ at the canonical map) has $`\overline{\mathbb Q}_p`$-basis $`\{b_i:k_i=u\}`$; hence its [jump multiplicity](../definitions/grh_jump.md) is $`\#\{i:k_i=u\}`$, and $`\rho`$ over $`\mathbb Z_p`$ [has Hodge–Tate jumps](../definitions/grh_has_jumps.md) $`\{k_i:i\in\iota\}`$.

*Proof.* The $`b_i`$ are $`\mathbb C_p`$-, hence $`\overline{\mathbb Q}_p`$-, linearly independent, and those with $`k_i=u`$ lie in $`\mathrm{HT}_u`$ by Claim 8. Conversely let $`\varphi\in\mathrm{HT}_u`$ and write $`\varphi=\sum_ic_ib_i`$, $`c_i\in\mathbb C_p`$. There is a neighborhood $`O`$ of $`1`$ in $`G_p`$ with $`\varphi(\rho(g)e_\ell)=\chi(g)^{-u}j(g)(\varphi(e_\ell))`$ for all $`\ell`$ and all $`g`$ with $`j(g)\in O`$. For such $`g`$, using Claim 8,
```math
\varphi(\rho(g)e_\ell)=\chi(g)^{-u}\sum_ij(g)(c_i)\,j(g)(b_i(e_\ell))=\sum_i\chi(g)^{k_i-u}j(g)(c_i)\,b_i(\rho(g)e_\ell).
```
Thus the $`\mathbb Z_p`$-linear maps $`\varphi\circ\rho(g)`$ and $`\bigl(\sum_i\chi(g)^{k_i-u}j(g)(c_i)b_i\bigr)\circ\rho(g)`$ agree on the basis $`e`$, hence are equal; as $`\rho(g)`$ is bijective (inverse $`\rho(g^{-1})`$), $`\varphi=\sum_i\chi(g)^{k_i-u}j(g)(c_i)b_i`$, and comparing coordinates, $`j(g)(c_i)=\chi_{\mathrm{cyc}}(j(g))^{u-k_i}c_i`$. Fix $`i`$, put $`d=u-k_i`$ and $`\Sigma_i=\{\sigma\in G_p:\sigma(c_i)=\chi_{\mathrm{cyc}}(\sigma)^dc_i\}`$. It is a subgroup (if $`\sigma,\sigma'\in\Sigma_i`$ then $`\sigma\sigma'(c_i)=\chi_{\mathrm{cyc}}(\sigma')^d\sigma(c_i)=\chi_{\mathrm{cyc}}(\sigma\sigma')^dc_i`$, and applying $`\sigma^{-1}`$ to $`\sigma(c_i)=\chi_{\mathrm{cyc}}(\sigma)^dc_i`$ gives $`\sigma^{-1}\in\Sigma_i`$), and it contains $`O\cap j(\Gamma)`$, a neighborhood of $`1`$ since $`j(\Gamma)`$ is [open](../definitions/grh_over_gp.md). A subgroup containing an open set $`O'\ni1`$ is open (it is $`\bigcup_{h\in\Sigma_i}hO'`$). By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\Sigma_i=G_K=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$ with $`K=\overline{\mathbb Q}_p^{\,\Sigma_i}`$ finite over $`\mathbb Q_p`$; the cyclotomic character of $`G_K`$ is the restriction of $`\chi_{\mathrm{cyc}}`$ and $`\mathbb C_p`$ is the completion of $`\overline K=\overline{\mathbb Q}_p`$. Thus $`\chi_{\mathrm{cyc}}(\sigma)^{-d}\sigma(c_i)=c_i`$ for every $`\sigma\in G_K`$, so $`c_i\in\mathbb C_p(-d)^{G_K}`$, and by [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md) $`c_i=0`$ if $`k_i\ne u`$, while $`c_i\in K\subseteq\overline{\mathbb Q}_p`$ if $`k_i=u`$. Hence $`\varphi`$ is in the $`\overline{\mathbb Q}_p`$-span of $`\{b_i:k_i=u\}`$. The dimension is finite and equals $`\#\{i:k_i=u\}`$, the number of occurrences of $`u`$ in the multiset $`\{k_i:i\in\iota\}`$. $`\square`$

**Claim 10 (property 2).** Let $`L\colon V\to V`$, $`L(y)=Hy`$, and $`N=L^{-1}`$. Then $`N`$ is a $`\mathbb Z_p`$-linear bijection and $`N(g\star y)=j(g)N(y)`$.

*Proof.* $`L`$ is $`B_{\mathrm{dR}}`$-linear, hence $`\mathbb Z_p`$-linear, and bijective with inverse $`y\mapsto H^{-1}y`$ (Claim 6); so $`N`$ is a $`\mathbb Z_p`$-linear bijection. Given $`y`$, put $`b=N(y)`$, so $`y=Hb`$. By Claim 1 and (6.1),
```math
g\star y=\overline{M(g)}\,j(g)(H)\,j(g)(b)=H\,j(g)(b)=L\bigl(j(g)N(y)\bigr),
```
and applying $`N`$ gives the claim. $`\square`$

**Claim 11 (property 3).** For $`b\in V`$: there is $`x\in(B_{\mathrm{dR}}^+)^\iota`$ with $`N(x)=b`$ iff $`b_i\in\mathrm{Fil}^{-k_i}B_{\mathrm{dR}}`$ for all $`i`$.

*Proof.* $`N(x)=b\iff x=Hb`$, so the left side says $`Hb\in(B_{\mathrm{dR}}^+)^\iota`$. Since $`Hb=W(D(k)b)`$, $`D(k)b=W^{-1}(Hb)`$, and $`W,W^{-1}`$ have entries in $`B_{\mathrm{dR}}^+`$, this is equivalent to $`D(k)b\in(B_{\mathrm{dR}}^+)^\iota`$, i.e. $`t^{k_i}b_i\in B_{\mathrm{dR}}^+`$ for all $`i`$. Multiplying by the unit $`t^{\mp k_i}`$, $`t^{k_i}b_i=a\in B_{\mathrm{dR}}^+`$ iff $`b_i=a\,t^{-k_i}`$, which by definition of the [de Rham filtration](../definitions/grh_hodge_fil.md) means $`b_i\in\mathrm{Fil}^{-k_i}B_{\mathrm{dR}}`$. $`\square`$

**Conclusion.** With $`k`$ and $`W`$ from Claim 6 and $`N`$ from Claim 10, property 1 is Claim 9, property 2 is Claim 10, property 3 is Claim 11 and property 4 is (6.1). (For $`\iota=\emptyset`$ all assertions hold trivially with the empty data, and the argument above applies verbatim.) $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/BlochKato/CocycleContinuity.lean#L19-L37)

```lean
/-- Hodge decomposition: for j of open image, T potentially crystalline with finite Z_p-basis e,
there are integers k_i, the jumps of T over Z_p, and a Z_p-linear automorphism of B_dR^ι
turning `coordAction` into the coordinatewise action and mapping (B_dR^+)^ι onto ∏
t^(−k_i)B_dR^+. -/
lemma IsPotCrys.exists_hodge_basis {ι} [Fintype ι] (h : IsPotCrys ρ) e : ∃ k, ∃ N : (ι → BdR)
  ≃ₗ[ℤ_[p]] ι → BdR, HasJumps (overZp ρ) (ofId ..) (univ.1.map k) ∧ (∀ g y, N (coordAction ρ e g
  y) = toGp g • N y) ∧ (∀ b, (∃ x : ι → BdRPlus, N ((↑) ∘ x) = b) ↔ ∀ i, b i ∈ hodgeFil (-k i)) ∧
  ∃ W : _ˣ, ∀ g, (repMatrix ρ e g).map (↑) * toGp g • hodgeMatrix W.1 k = hodgeMatrix W k := by
```
