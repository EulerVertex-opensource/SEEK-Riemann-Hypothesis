---
type: lemma
title: "Bloch–Kato rank formula for crystalline cocycles"
status: draft
source:
  kind: note
depends_on: [grh_is_pot_crys_exists_hodge_basis, grh_bcris_exists_padic_eq_of_frob_end_fixed, grh_bcris_fundamental_sequence_surjective, lib_infinite_galois_theory, lib_bdr_galois_invariants, lib_bdr_plus_complete_dvr]
uses_definitions: [lib_amax_bmax, grh_is_pot_crys, grh_has_jumps, grh_crys_cocycles, grh_d0, lib_bdr, grh_bd_r_plus_2, grh_frob_gal, grh_theta_bd_r, grh_hodge_fil, grh_over_gp, lib_bdr_plus]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "crysCocycles.finrank_eq"
  module: "Lib.PadicHodge.BlochKato.BlochKato"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/BlochKato/BlochKato.lean"
  lines: "37-90"
  statement_hash: "852cf2980ede"
  proof_hash: "25d8f0418b50"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be an $`R`$-module with a compatible $`\mathbb Z_p`$-module structure, and let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Assume $`T`$ is finite free over $`\mathbb Z_p`$.

Write $`B=B_{\mathrm{cris}}`$ for the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), Colmez’s $`B_{\max}`$. On $`B\otimes_{\mathbb Z_p}T`$, let $`g\in\Gamma`$ act by $`b\otimes x\mapsto j(g)(b)\otimes\rho(g)x`$. Assume $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md) in the following sense. The elements $`y`$ fixed by every $`g`$ in the inverse image under $`j`$ of some neighborhood of $`1`$ in $`G_p`$, with the neighborhood allowed to depend on $`y`$, span $`B\otimes_{\mathbb Z_p}T`$ over $`B`$.

Let $`J`$ be a finite multiset of integers. Assume that for every $`u\in\mathbb Z`$, the multiplicity of $`u`$ in $`J`$ equals the dimension over $`\overline{\mathbb Q}_p`$ of the space of $`\mathbb Z_p`$-linear maps $`f\colon T\to\mathbb C_p`$ such that for each $`x\in T`$ and every $`g`$ with $`j(g)`$ sufficiently near $`1`$,
```math
f(\rho(g)x)=\chi(g)^{-u}\,j(g)\bigl(f(x)\bigr).
```
Here $`\chi`$ is the cyclotomic character pulled back along $`j`$, the neighborhood may depend on $`x`$, and the dimension is taken to be zero for an infinite-dimensional space. The coefficient map for these jumps is the canonical map $`\mathbb Z_p\to\mathbb C_p`$.

Let $`Z^1_f(T)`$ be the [submodule of crystalline cocycles](../definitions/grh_crys_cocycles.md) of the space of all functions $`\Gamma\to T`$ consisting of those $`c`$ for which there exists $`y\in B\otimes_{\mathbb Z_p}T`$ satisfying $`1\otimes c(g)=g\cdot y-y`$ for every $`g\in\Gamma`$. Then $`Z^1_f(T)`$ is finitely generated over $`\mathbb Z_p`$, and
```math
\mathrm{rank}_{\mathbb Z_p} Z^1_f(T)
=\mathrm{rank}_{\mathbb Z_p} T+[G_p:j(\Gamma)]\,\#\{u\in J:u<0\},
```
where the negative entries of $`J`$ are counted with multiplicity.

## Proof

Throughout, "rank" means rank over $`\mathbb Z_p`$: for a $`\mathbb Z_p`$-module $`M`$, $`\mathrm{rk}M=\dim_{\mathbb Q_p}(\mathbb Q_p\otimes_{\mathbb Z_p}M)`$, a cardinal. We use four standard facts. (R1) Since $`\mathbb Q_p`$ is flat over $`\mathbb Z_p`$, rank is additive on short exact sequences; in particular an injective linear map does not change rank, and $`\mathrm{rk}M=0`$ exactly when every element of $`M`$ is killed by a nonzero element of $`\mathbb Z_p`$. (R2) If $`W`$ is a $`\mathbb Q_p`$-vector space, then $`\mathbb Q_p\otimes_{\mathbb Z_p}W\cong W`$, so $`\mathrm{rk}W=\dim_{\mathbb Q_p}W`$. (R3) For a $`\mathbb Z_p`$-linear map $`e\colon M\to M'`$ and a submodule $`P\subseteq M'`$, the sequence $`0\to\ker e\to e^{-1}(P)\to P\cap e(M)\to0`$ is exact, so $`\mathrm{rk}e^{-1}(P)=\mathrm{rk}(P\cap e(M))+\mathrm{rk}\ker e`$. (R4) If $`a+f=b+f`$ for cardinals $`a,b`$ and a finite cardinal $`f`$, then $`a=b`$.

**Step 0 (setup).** Let $`n=\mathrm{rk}T`$ and let $`e=(e_i)_{i\in\iota}`$ be a $`\mathbb Z_p`$-basis of $`T`$, $`|\iota|=n`$. For $`g\in\Gamma`$ let $`M(g)\in\mathrm{Mat}_\iota(\mathbb Z_p)`$ be the matrix of $`\rho(g)`$ in $`e`$. Write $`B=B_{\max}`$ as in the statement, $`\varphi`$ for the action of $`(\varphi,1)`$ of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md) on $`B`$, and $`\iota_B\colon B\to B_{\mathrm{dR}}`$ for the canonical embedding into the [de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md). We use the standard properties of these period rings: the Galois action and $`\varphi`$ are ring endomorphisms of $`B`$ fixing $`\mathbb Q_p`$; $`\varphi`$ commutes with every $`h\in G_p`$, because $`(\varphi,1)`$ and $`(1,h)`$ commute in $`\varphi^{\mathbb N}\times G_p`$; $`\iota_B`$ is an injective $`\mathbb Q_p`$-algebra map compatible with the $`G_p`$-actions; and $`\overline{\mathbb Q}_p`$ embeds $`G_p`$-equivariantly into $`B_{\mathrm{dR}}^+`$ compatibly with $`\theta`$ ([the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$).

For a ring $`A`$ with a $`G_p`$-action by $`\mathbb Z_p`$-algebra automorphisms (here $`A=B`$, $`B_{\mathrm{dR}}`$ or $`B_{\mathrm{dR}}^+`$), let $`\Gamma`$ act on $`A^\iota`$ by $`g\star y=M(g)\,(j(g)y)`$, with $`j(g)`$ acting on each coordinate. Identifying $`B\otimes_{\mathbb Z_p}T`$ with $`B^\iota`$ through $`\sum_ib_i\otimes e_i\leftrightarrow(b_i)_i`$, the map $`D_g`$ of the definition of [crystalline cocycles](../definitions/grh_crys_cocycles.md) becomes $`y\mapsto g\star y`$: indeed $`D_g(b\otimes e_l)=j(g)b\otimes\sum_iM(g)_{il}e_i`$. Also $`1\otimes t`$ becomes the image in $`B^\iota`$ of the coordinate vector $`[t]\in\mathbb Z_p^\iota`$ of $`t\in T`$.

Let $`V=B^\iota`$ and let $`D\colon V\to V^\Gamma`$ be the [degree-zero coboundary](../definitions/grh_d0.md) of $`\star`$, $`D(y)(g)=g\star y-y`$. Let $`E\colon T^\Gamma\to V^\Gamma`$ send $`c`$ to $`g\mapsto[c(g)]`$, viewed in $`B^\iota`$. $`E`$ is $`\mathbb Z_p`$-linear and injective, since $`e`$ is a basis and $`\mathbb Z_p\to B`$ is injective. By the identification above, as $`\mathbb Z_p`$-modules
```math
Z^1_f(T)=E^{-1}\bigl(D(V)\bigr).
```

Apply [the Hodge basis lemma](grh_is_pot_crys_exists_hodge_basis.md) to $`\rho`$, which is potentially crystalline, and to $`e`$. It gives integers $`(k_i)_{i\in\iota}`$ and a $`\mathbb Z_p`$-linear bijection $`N`$ of $`B_{\mathrm{dR}}^\iota`$ such that: (H1) $`\rho`$ has Hodge–Tate jumps $`\{k_i\}`$ over $`\mathbb Z_p`$ at the canonical map; (H2) $`N(g\star y)=j(g)N(y)`$; (H3) $`b\in N((B_{\mathrm{dR}}^+)^\iota)`$ if and only if $`b_i\in\mathrm{Fil}^{-k_i}B_{\mathrm{dR}}`$ for all $`i`$. Comparing (H1) with the hypothesis on $`J`$, for every $`u\in\mathbb Z`$ the multiplicity of $`u`$ in $`J`$ and in $`\{k_i\}`$ both equal the jump multiplicity at $`u`$. So $`J=\{k_i:i\in\iota\}`$ as multisets, and with $`I_-=\{i\in\iota:k_i<0\}`$ we get $`\#\{u\in J:u<0\}=|I_-|`$.

Let $`H=j(\Gamma)`$, an open, hence closed, subgroup of $`G_p`$, and $`K=\overline{\mathbb Q}_p^{H}`$. By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`K/\mathbb Q_p`$ is finite, $`H=\mathrm{Gal}(\overline{\mathbb Q}_p/K)=G_K`$, and $`[K:\mathbb Q_p]=[G_p:j(\Gamma)]`$.

Put $`u=N\circ\iota_B\colon V\to B_{\mathrm{dR}}^\iota`$ (with $`\iota_B`$ applied to each coordinate), an injective $`\mathbb Z_p`$-linear map, and let $`w\colon K^\iota\to B_{\mathrm{dR}}^\iota`$ be the coordinatewise embedding. Let $`L=N((B_{\mathrm{dR}}^+)^\iota)`$, a $`\mathbb Z_p`$-submodule of $`B_{\mathrm{dR}}^\iota`$, and $`\pi\colon B_{\mathrm{dR}}^\iota\to Q=B_{\mathrm{dR}}^\iota/L`$ the quotient map.

**Claim 1 (equivariance).** For $`y\in V`$ and $`g\in\Gamma`$: $`u(g\star y)=j(g)u(y)`$, and $`u(D(y)(g))=j(g)u(y)-u(y)`$. Moreover $`\varphi`$ (applied to each coordinate) commutes with $`\star`$ and with $`D`$: $`D(\varphi y)=\varphi\circ D(y)`$.

*Proof.* $`\iota_B`$ is a ring map fixing $`\mathbb Z_p`$ and commuting with $`j(g)`$, so $`\iota_B((g\star y)_i)=\sum_lM(g)_{il}\,j(g)\iota_B(y_l)=(g\star\iota_By)_i`$. Then (H2) gives the first identity, and the second follows by linearity. Likewise $`\varphi`$ fixes the entries of $`M(g)`$ and commutes with $`j(g)`$, so $`\varphi(g\star y)=g\star\varphi(y)`$; hence $`D(\varphi y)(g)=\varphi(D(y)(g))`$. $`\square`$

**Claim 2 (descent in $`B_{\mathrm{dR}}`$).** Let $`S\subseteq B_{\mathrm{dR}}`$ be either $`\{0\}`$ or $`\mathrm{Fil}^mB_{\mathrm{dR}}=t^mB_{\mathrm{dR}}^+`$ for some $`m\in\mathbb Z`$. If $`x\in B_{\mathrm{dR}}`$ satisfies $`j(g)x-x\in S`$ for every $`g\in\Gamma`$, then $`x-a\in S`$ for some $`a\in K`$.

*Proof.* Since $`j(\Gamma)=G_K`$, the hypothesis says that $`x`$ is $`G_K`$-invariant modulo $`S`$. If $`S=\{0\}`$, then $`x\in B_{\mathrm{dR}}^{G_K}=K`$ by [the Galois invariants](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_galois_invariants.md) of $`B_{\mathrm{dR}}`$; take $`a=x`$. If $`S=t^mB_{\mathrm{dR}}^+`$, recall that $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring whose maximal ideal is $`\ker\theta`$ ($`B_{\mathrm{dR}}^+`$ [is a complete DVR](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md)). The period $`t`$ of the [filtration](../definitions/grh_hodge_fil.md) is a prime element of $`B_{\mathrm{dR}}^+`$, hence a generator of $`\ker\theta`$, so $`t^mB_{\mathrm{dR}}^+=\pi_0^mB_{\mathrm{dR}}^+`$ for every generator $`\pi_0`$ of $`\ker\theta`$; in particular this is the filtration used in the library result below. Each $`h\in G_K`$ is a ring automorphism of $`B_{\mathrm{dR}}^+`$ preserving $`\ker\theta`$ ($`\theta`$ is equivariant), so $`h(t)`$ is again a generator and $`h(t^mB_{\mathrm{dR}}^+)=h(t)^mB_{\mathrm{dR}}^+=t^mB_{\mathrm{dR}}^+`$; thus $`S`$ is $`G_K`$-stable. So the image of $`x`$ in $`B_{\mathrm{dR}}/t^mB_{\mathrm{dR}}^+`$ is $`G_K`$-invariant. By the same library result this invariant space is the image of $`K`$ when $`m\ge1`$, and is $`0`$ when $`m\le0`$. In the first case $`x-a\in S`$ for some $`a\in K`$; in the second $`x\in S`$ and we take $`a=0`$. $`\square`$

**Claim 3 (algebraic numbers in the filtration).** For $`x\in\overline{\mathbb Q}_p\subseteq B_{\mathrm{dR}}^+`$ and $`m\in\mathbb Z`$: $`x\in\mathrm{Fil}^mB_{\mathrm{dR}}`$ if and only if ($`m>0\Rightarrow x=0`$).

*Proof.* If $`m\le0`$, then $`x=t^m(t^{-m}x)`$ with $`t^{-m}x\in B_{\mathrm{dR}}^+`$, so $`x\in\mathrm{Fil}^m`$. If $`m>0`$ and $`x\in\mathrm{Fil}^m\subseteq\mathrm{Fil}^1=\ker(\theta\colon B_{\mathrm{dR}}^+\to\mathbb C_p)`$ ($`B_{\mathrm{dR}}^+`$ [is a complete DVR](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md)), then, since $`\theta`$ restricts to the inclusion $`\overline{\mathbb Q}_p\subseteq\mathbb C_p`$, $`x=\theta(x)=0`$. Conversely $`0\in\mathrm{Fil}^m`$. $`\square`$

**Step 1 (two submodules of $`V`$).** Put
```math
X_1=D^{-1}\bigl(E(T^\Gamma)\bigr),\qquad X_2=\{y\in V:\ \varphi(y)-y\in\ker D\ \text{ and }\ \pi(u(y))\in\pi(w(K^\iota))\}.
```
Both are $`\mathbb Z_p`$-submodules ($`\varphi`$ is additive and fixes $`\mathbb Z_p`$). We show $`X_1\subseteq X_2`$. Let $`y\in X_1`$, say $`D(y)=E(c)`$.

(a) The values of $`E(c)`$ have coordinates in $`\mathbb Z_p`$, which $`\varphi`$ fixes. By Claim 1, $`D(\varphi y-y)=\varphi\circ E(c)-E(c)=0`$.

(b) For each $`g`$, $`\iota_B(E(c)(g))\in(B_{\mathrm{dR}}^+)^\iota`$, so by (H3) $`u(D(y)(g))_i=N(\iota_B E(c)(g))_i\in\mathrm{Fil}^{-k_i}`$ for every $`i`$. By Claim 1 this says $`j(g)u(y)_i-u(y)_i\in\mathrm{Fil}^{-k_i}`$ for all $`g`$. By Claim 2 there are $`a_i\in K`$ with $`u(y)_i-a_i\in\mathrm{Fil}^{-k_i}`$ for all $`i`$. By (H3), $`u(y)-w(a)\in L`$, that is, $`\pi(u(y))=\pi(w(a))`$.

**Step 2 ($`X_2/X_1`$ is torsion).** Let $`y\in X_2`$. Choose $`a\in K^\iota`$ with $`u(y)-w(a)\in L`$, and write $`u(y)-w(a)=N(x)`$ with $`x\in(B_{\mathrm{dR}}^+)^\iota`$. Let $`|\cdot|`$ be the absolute value of $`\mathbb C_p`$, and let $`\|\theta\circ x\|_\infty=\sup_{l\in\iota}|\theta(x_l)|`$ be the finite-product sup norm of $`(\theta(x_l))_{l\in\iota}\in\mathbb C_p^\iota`$, where the supremum is taken in $`\mathbb R_{\ge0}`$ (so $`\|\theta\circ x\|_\infty=0`$ when $`\iota=\emptyset`$). Choose $`s\in\mathbb N`$ with
```math
p^s>\sum_{l\in\iota}|\theta(x_l)|+\|\theta\circ x\|_\infty.
```
Fix $`g\in\Gamma`$. Since $`j(g)`$ fixes $`K`$ and $`\overline{\mathbb Q}_p\to B_{\mathrm{dR}}`$ is equivariant, $`j(g)w(a)=w(a)`$. By Claim 1 and (H2),
```math
N\bigl(\iota_B(D(y)(g))\bigr)=u(D(y)(g))=j(g)\bigl(N(x)+w(a)\bigr)-N(x)-w(a)=N(g\star x)-N(x)=N(g\star x-x),
```
so, $`N`$ being injective, $`\iota_B(D(y)(g))=g\star x-x\in(B_{\mathrm{dR}}^+)^\iota`$. Moreover $`\varphi(D(y)(g))=D(\varphi y)(g)=D(y)(g)`$ by Claim 1, since $`\varphi y-y\in\ker D`$. For each $`i`$, [the kernel of the fundamental sequence](grh_bcris_exists_padic_eq_of_frob_end_fixed.md) for $`B_{\max}`$ gives $`c_{g,i}\in\mathbb Q_p`$ with $`D(y)(g)_i=c_{g,i}`$. Applying the $`\mathbb Q_p`$-algebra map $`\theta`$, which is $`G_p`$-equivariant, and using the triangle inequality, the fact that $`G_p`$ acts on $`\mathbb C_p`$ by isometries, $`|M(g)_{il}|\le1`$, and $`|\theta(x_i)|\le\|\theta\circ x\|_\infty`$, we obtain
```math
|c_{g,i}|=\Bigl|\sum_{l\in\iota}M(g)_{il}\,j(g)\bigl(\theta(x_l)\bigr)-\theta(x_i)\Bigr|\le\sum_{l\in\iota}|\theta(x_l)|+\|\theta\circ x\|_\infty< p^s.
```
Hence $`p^sc_{g,i}\in\mathbb Z_p`$. Let $`c'(g)=\sum_ip^sc_{g,i}e_i\in T`$. Then $`D(p^sy)=p^sD(y)=E(c')`$, so $`p^sy\in X_1`$. Thus every element of $`X_2/X_1`$ is killed by $`p^s\ne0`$ for some $`s`$, so $`\mathrm{rk}(X_2/X_1)=0`$ and, by (R1) and Step 1,
```math
\mathrm{rk}X_1=\mathrm{rk}X_2.
```

**Step 3 (rank of $`X_1`$).** By (R3) with $`e=D`$ and $`P=E(T^\Gamma)`$, $`\mathrm{rk}X_1=\mathrm{rk}(E(T^\Gamma)\cap D(V))+\mathrm{rk}\ker D`$. Since $`E`$ is injective, it maps $`E^{-1}(D(V))=Z^1_f(T)`$ isomorphically onto $`E(T^\Gamma)\cap D(V)`$. Hence
```math
\mathrm{rk}X_1=\mathrm{rk}Z^1_f(T)+\mathrm{rk}\ker D.
```

**Step 4 (rank of $`X_2`$).** Define $`\mathbb Z_p`$-linear maps $`\Phi\colon V\to V\times Q`$, $`\Phi(y)=(\varphi(y)-y,\ \pi(u(y)))`$, and $`\Psi\colon\ker D\times K^\iota\to V\times Q`$, $`\Psi(z,a)=(z,\pi(w(a)))`$. Then $`X_2=\Phi^{-1}(\Psi(\ker D\times K^\iota))`$.

(a) *$`\ker\Phi`$ is the image of $`\mathbb Q_p^\iota`$.* If $`y\in\ker\Phi`$, then $`\varphi(y_i)=y_i`$ and $`N(\iota_By)\in L`$, so $`\iota_By\in(B_{\mathrm{dR}}^+)^\iota`$ since $`N`$ is bijective. By [the kernel of the fundamental sequence](grh_bcris_exists_padic_eq_of_frob_end_fixed.md) each $`y_i`$ lies in $`\mathbb Q_p`$. Conversely, elements of $`\mathbb Q_p`$ are fixed by $`\varphi`$ and map into $`B_{\mathrm{dR}}^+`$. Since $`\mathbb Q_p^\iota\to V`$ is injective, (R1) and (R2) give $`\mathrm{rk}\ker\Phi=n`$.

(b) *$`\Psi(\ker D\times K^\iota)\subseteq\Phi(V)`$.* Let $`z\in\ker D`$ and $`a\in K^\iota`$, and put $`\beta=N^{-1}(w(a))`$. For each $`i`$, [surjectivity in the fundamental sequence](grh_bcris_fundamental_sequence_surjective.md) for $`B_{\max}`$ gives $`y_i\in B`$ and $`x_i\in B_{\mathrm{dR}}^+`$ with $`\varphi(y_i)-y_i=z_i`$ and $`x_i=\iota_B(y_i)-\beta_i`$. Then $`u(y)-w(a)=N(\iota_By-\beta)=N(x)\in L`$, so $`\Phi(y)=(z,\pi(w(a)))=\Psi(z,a)`$.

By (R3) and (b), $`\mathrm{rk}X_2=\mathrm{rk}\Psi(\ker D\times K^\iota)+\mathrm{rk}\ker\Phi`$.

(c) *Rank of the image of $`\Psi`$.* $`\Psi(z,a)=0`$ iff $`z=0`$ and $`w(a)\in L`$, iff (by (H3)) $`z=0`$ and $`a_i\in\mathrm{Fil}^{-k_i}`$ for all $`i`$, iff (by Claim 3) $`z=0`$ and $`a_i=0`$ for $`i\in I_-`$. So $`\ker\Psi`$ is the kernel of the surjection $`(z,a)\mapsto(z,a|_{I_-})`$ onto $`\ker D\times K^{I_-}`$, and $`\Psi(\ker D\times K^\iota)\cong\ker D\times K^{I_-}`$. By (R1) and (R2),
```math
\mathrm{rk}X_2=\mathrm{rk}\ker D+|I_-|\,[K:\mathbb Q_p]+n.
```

**Step 5 ($`\ker D`$ has finite rank).** Let $`y\in\ker D`$. By Claim 1, $`j(g)u(y)_i-u(y)_i=u(D(y)(g))_i=0`$ for all $`g`$ and $`i`$, so by Claim 2 (with $`S=\{0\}`$) $`u(y)\in w(K^\iota)`$. As $`u`$ is injective, $`\ker D`$ is isomorphic to a $`\mathbb Z_p`$-submodule of $`w(K^\iota)\cong K^\iota`$, so $`\mathrm{rk}\ker D\le n[K:\mathbb Q_p]<\infty`$ by (R1) and (R2).

**Step 6 (the rank).** Steps 2 to 4 give $`\mathrm{rk}Z^1_f(T)+\mathrm{rk}\ker D=\mathrm{rk}\ker D+|I_-|[K:\mathbb Q_p]+n`$. By Step 5 and (R4),
```math
\mathrm{rk}Z^1_f(T)=n+|I_-|\,[K:\mathbb Q_p]=\mathrm{rk}T+[G_p:j(\Gamma)]\,\#\{u\in J:u<0\},
```
using Step 0 for $`[K:\mathbb Q_p]`$ and $`|I_-|`$. In particular $`r:=\mathrm{rk}Z^1_f(T)`$ is finite.

**Step 7 (finite generation).** Let $`Z=Z^1_f(T)`$, a $`\mathbb Z_p`$-submodule of $`T^\Gamma`$. It is torsion-free, and $`\bigcap_kp^kZ\subseteq\bigcap_kp^kT^\Gamma=0`$ because $`T\cong\mathbb Z_p^n`$ and the intersection is computed in each coordinate.

(a) *$`\dim_{\mathbb F_p}Z/pZ\le r`$.* Let $`m_1,\dots,m_q\in Z`$ have $`\mathbb F_p`$-independent images in $`Z/pZ`$. Suppose $`\sum_\ell\alpha_\ell m_\ell=0`$ with $`\alpha_\ell\in\mathbb Z_p`$ not all zero. Let $`v`$ be the least $`p`$-adic valuation among the $`\alpha_\ell`$ and write $`\alpha_\ell=p^v\alpha'_\ell`$. Torsion-freeness gives $`\sum_\ell\alpha'_\ell m_\ell=0`$, and some $`\alpha'_\ell`$ is a unit, so reducing modulo $`p`$ contradicts the independence. Hence the $`m_\ell`$ are $`\mathbb Z_p`$-independent. Since $`Z`$ is torsion-free, $`Z\to\mathbb Q_p\otimes Z`$ is injective, and clearing denominators shows that the $`1\otimes m_\ell`$ are $`\mathbb Q_p`$-independent. So $`q\le r`$.

(b) *$`Z`$ is finitely generated.* Choose $`m_1,\dots,m_q\in Z`$ lifting an $`\mathbb F_p`$-basis of $`Z/pZ`$, and let $`F=\sum_\ell\mathbb Z_pm_\ell`$. Then $`Z=F+pZ`$. Let $`x\in Z`$. Inductively write $`x_0=x`$ and $`x_{k-1}=\sum_\ell\alpha_{k,\ell}m_\ell+px_k`$ with $`\alpha_{k,\ell}\in\mathbb Z_p`$ and $`x_k\in Z`$. Put $`\alpha_\ell=\sum_{k\ge1}p^{k-1}\alpha_{k,\ell}\in\mathbb Z_p`$, a convergent series, and $`f=\sum_\ell\alpha_\ell m_\ell\in F`$. For every $`h\ge1`$,
```math
x-f=p^{h}x_{h}-\sum_\ell\Bigl(\sum_{k>h}p^{k-1}\alpha_{k,\ell}\Bigr)m_\ell\in p^{h}Z,
```
because the inner sums lie in $`p^{h}\mathbb Z_p`$. Hence $`x-f\in\bigcap_kp^kZ=0`$, so $`Z=F`$.

Thus $`Z^1_f(T)`$ is finitely generated over $`\mathbb Z_p`$, and by Step 6 its rank is $`\mathrm{rk}_{\mathbb Z_p}T+[G_p:j(\Gamma)]\,\#\{u\in J:u<0\}`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/BlochKato/BlochKato.lean#L37-L90)

```lean
/-- Bloch–Kato rank formula: if T is finite free over Z_p and potentially crystalline with
multiset of jumps J over Z_p, then Z_f(T) is finitely generated over Z_p of rank rk T + [G_p
: j(Γ)]·#{negative jumps in J}, counted with multiplicity.

Known result: Bloch–Kato finite local condition: rank formula. -/
lemma crysCocycles.finrank_eq (h : IsPotCrys ρ) {J} (hJ : HasJumps (overZp ρ) (ofId ..) J) :
  Module.Finite ℤ_[p] (crysCocycles ρ) ∧ finrank ℤ_[p] (crysCocycles ρ) =
  finrank ℤ_[p] T + 𝒥.toGp.range.index * J.countP (· < 0) := (fun H ↦ ⟨(free_finite_of_rank_le
  (maximalIdeal_eq_span_p.trans span_insert_zero.symm) (isHausdorff_of_injective_pi _ (crysCocycles
  (overZp ρ)).subtype) (by simp) _ H.le).2, finrank_eq_of_rank_eq H⟩) (let ε := finBasis ℤ_[p] T
  (h.exists_hodge_basis ε).elim fun k ⟨N, hk, A, h₀, _⟩ ↦ by
  simp at A
  let D := d0 (coordAction (B := Bcris) ρ ε)
  let u := N.1 ∘ₗ (toAlgHom _ Bcris _).toLinearMap.compLeft _
  let w := ((toAlgHom _ _ BdR).comp ((localFieldOf Γ).val.restrictScalars ℤ_[p])).toLinearMap
  have h₁ y (S : _ → _) (h : ∀ g i, u (D y g) i ∈ S i) := skolem.1 fun i ↦
    BdR.exists_sub_mem_of_smul_sub_mem Γ _ (by simpa [D, u, LinearMap.compLeft,
    ← smul_algebraMap_eq_algebraMap_smul, A, ← Pi.sub_def] using h · i)
  have F y : frobEnd ∘ y - y ∈ D.ker ↔ (frobEnd ∘ D y ·) = D y := by simp [D]; simp [frobEnd]
  have H := rank_quotient_add_rank (((((Algebra.linearMap ..).compLeft _ ∘ₗ ε.equivFun.1).compLeft
    Γ).range.comap D).comap ((D.ker.prod ((N.1 ∘ₗ (toAlgHom _ BdRPlus _).toLinearMap.compLeft
    _).range.mkQ ∘ₗ w.compLeft _).range).comap (.prod (actionRep _ _ (.id FrobGal)
    ⟨.ofAdd 1, 1⟩ - 1) (mkQ _ ∘ₗ u))).subtype)
  rw [rank_eq_zero_iff.2 ?_, zero_add, (comapSubtypeEquivOfLe (by use fun y ⟨c, E⟩ ↦ ⟨(F y).2 (by
    simp [← E, frobEnd]), (h₁ y _ fun g ↦ (h₀ _).1 ⟨(ε.1 (c g) ·), by simp [← E, u]⟩).imp fun _ ↦
    .symm ∘ eq_iff_sub_mem.2 ∘ (h₀ _).2⟩)).rank_eq, ← D.ker.range_subtype, ← range_prodMap,
    rank_comap_eq_add,
    rank_comap_eq_add, show ker (.prod ..) = ((toAlgHom _ ℚ_[p] _).toLinearMap.compLeft _).range by
    ext; simp [u, range_comp, range_compLeft, ← forall_and]; peel 1 using ⟨fun ⟨h, x, e⟩ ↦
    exists_padic_eq_of_frobEnd_fixed h e.symm, fun ⟨c, e⟩ ↦ e ▸ ⟨by simp, c, by simp⟩⟩,
    ← map_comap_eq, inf_of_le_left (by rintro _ ⟨c, rfl⟩; simpa [u, Submodule.Quotient.eq, skolem,
    range_comp, forall_and] using! fun x ↦ fundamental_sequence_surjective _ _),
    ← (quotKerEquivRange _).rank_eq, show ker _ = (id.prodMap (funLeft _ _ ((↑) : {i // k i < 0} →
    _))).ker by ext; simpa [w, qpBar_mem_hodgeFil_iff] using!
    (fun _ ↦ h₀ (w ∘ _)), (quotKerEquivOfSurjective _ (by simp [surjective_id, coe_prodMap,
    funLeft_surjective_of_injective])).rank_eq, rank_map_eq fun _ ↦ by simp [ε.ext_elem_iff],
    rank_range_of_injective _ fun _ ↦ by simp, rank_eq_of_surjective (M := _ × _) fst_surjective, ←
    show (crysCocycles ρ).restrictScalars _ =
    .comap _ _ by ext; simp [crysCocycles, D, -coordAction, reindex_equiv (ε.baseChange
    _).equivFun, ↓← equivFun_tensorAction, (ε.baseChange _).ext_elem_iff, eq_comm,
    smul_def'], ker_fst, rank_range_of_injective _ inr_injective, add_rotate] at H
  erw [Cardinal.eq_of_add_eq_add_right H (by grw [← rank_map_eq (f := u) fun _ ↦ by simp [u],
    (rank_mono (by rintro _ ⟨y, e, rfl⟩; simpa [@eq_comm _ (N _ _)] using! h₁ y ⊥ (e ▸ by
    simp))).trans (rank_range_le (w.compLeft _)), ← rank_right_eq _ ℚ_[p], rank_lt_aleph0])]
  cases ext' (hJ · ▸ hk _); simp [↓countP_map, ← rank_right_eq _ ℚ_[p], finrank_fixedFieldOf,
    ← finrank_eq_rank, Fintype.card_subtype]; ring!
  rintro ⟨y, hz, a, hy⟩
  refine (eq_iff_sub_mem.1 hy.symm).elim fun x hx ↦ (pow_unbounded_of_one_lt (∑ i, ‖thetaBdR (x i)‖
    + ‖thetaBdR ∘ x‖) (p.one_lt_cast.2 Fact.out)).elim fun s h ↦ ⟨p ^ s, out, (ker_mkQ _).ge ?_⟩
  simp [range_compLeft]; intro g i
  have E := congrFun (N.injective (by simpa [D, u, w, A, ← smul_algebraMap_eq_algebraMap_smul,
    LinearMap.compLeft, mem_localFieldOf.1, ← Pi.sub_def] using (congr(toGp g • $hx - $hx).symm) :
    u (D y g) = N ((↑) ∘ d0 (coordAction ρ ε) x g))) i
  have ⟨c, hc⟩ := exists_padic_eq_of_frobEnd_fixed congr($((F y).1 hz) g i) E
  rw [← hc, ← coe_smul]; use ⟨p ^ s * c, ?_⟩, algebraMap_apply ..
  have E := congr(‖thetaBdR $((coe_inj.1 (.trans (by simp [← hc]) E) : ↑c = _))‖)
  have := pos p; simp [field] at E ⊢
  grw [← h, E, norm_sub_le, norm_sum_le, ← norm_le_pi_norm _ i]
  gcongr <;> simp [mul_le_of_le_one_left, algebraMap_apply _ ℚ_[p] ℂ_[p], norm_le_one])
```
