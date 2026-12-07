---
type: lemma
title: "Scaled cup bounds from safe Galois and Frobenius differences of lifts"
status: draft
source:
  kind: note
depends_on: [grh_in_class_is_pot_crys, grh_crys_cocycles_eventually_eq_pow_smul, lib_tilt_cp_valuation_ring_alg_closed, lib_witt_frobenius_linear_equation, lib_witt_vectors_finite_field, lib_continuity_galois_action_cp_cyclotomic, lib_corestriction_restriction_index, lib_continuity_galois_action_tilt, lib_witt_vectors_char_p_components]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_pairing_side, grh_lift_pairing, grh_mod_pairing, grh_cup_bounds, grh_crys_cocycles, grh_ext_lattice, grh_triv_lattice, grh_ambient, grh_proj_triv, grh_gal_monoid, grh_semilinear_act, grh_frob_group_phi, grh_frob_group, grh_in_class, grh_is_pot_crys, grh_kummer_chart_coeffs, grh_zmod_pow_to_units, grh_root_pow_hom, lib_tilt_oc]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Pairing.ScaledCupBounds.of_isSafe"
  module: "New.Lift.CupProductBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CupProductBound.lean"
  lines: "83-120"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with kernel lattices $`Y,Y'`$, class sets $`C_S,C_{S'}`$ and class maps $`\alpha_S,\alpha_{S'}`$ into the [crystalline cocycles](../definitions/grh_crys_cocycles.md), and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of $`Y`$ and $`Y'`$ with modulus exponent $`m`$. For $`H\in\mathbb N`$, $`c\in C_S`$ and $`c'\in C_{S'}`$, say that the *scaled cup bound $`(H,c,c')`$ holds for $`P`$&#8203;* if for every topology on $`\Gamma`$ making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_S(c)`$ and $`p^H\alpha_{S'}(c')`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md).

*Notation.* For a pairing side $`T`$ with kernel lattice $`Y_T`$ and class set $`C_T`$: $`L^{\mathrm{ext}}_T`$ is its [extension jump lattice](../definitions/grh_ext_lattice.md) (carrier $`Y_T\oplus C_T`$), $`X_T=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_T`$ its [ambient module](../definitions/grh_ambient.md) with the [semilinear action](../definitions/grh_semilinear_act.md) of [the Frobenius group](../definitions/grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$, $`\varphi`$ the [distinguished Frobenius element](../definitions/grh_frob_group_phi.md), $`\pi_W\colon X_T\to W(C^\flat)\otimes_{\mathbb Z_p}C_T`$ the scalar extension of the [projection](../definitions/grh_proj_triv.md) onto the [trivial lattice](../definitions/grh_triv_lattice.md) $`C_T`$, and $`\mathrm{pr}^{(1)}\colon X_T\to W(C^\flat)\otimes_{\mathbb Z_p}Y_T`$ the $`W(C^\flat)`$-linear map induced by the first projection $`Y_T\oplus C_T\to Y_T`$.

*Safe pairs.* Let $`\langle\cdot,\cdot\rangle_W`$ be the $`W(C^\flat)`$-bilinear extension $`(W(C^\flat)\otimes Y)\times(W(C^\flat)\otimes Y')\to W(C^\flat)\otimes_{\mathbb Z_p}(\mathbb Z_p/p^m)(1)`$ of the [reduction](../definitions/grh_mod_pairing.md) of $`P`$ modulo $`p^m`$, write $`\mathfrak m^\flat`$ for the maximal ideal of $`\mathcal O^\flat`$, and let $`N_m`$ be the image of the ideal $`W(\mathfrak m^\flat)=\ker(A_{\inf}\to W(k^\flat))`$ under $`a\mapsto a\cdot(1\otimes1)`$, where $`k^\flat`$ is the residue field of $`\mathcal O^\flat`$. For $`\kappa\in\mathbb N`$, $`x\in X_S`$, $`y\in X_{S'}`$, the pair $`(x,y)`$ is *$`\kappa`$-safe for $`P`$&#8203;* if $`p^\kappa\langle\mathrm{pr}^{(1)}x,\mathrm{pr}^{(1)}y\rangle_W\in N_m`$.

Let $`e,e_1,e_2,e_3\in\mathbb N`$ with $`e_1+e_2+e_3\le e`$, let $`c\in C_S`$ and $`c'\in C_{S'}`$, and let $`x,w\in X_S`$ and $`x'\in X_{S'}`$ with

```math
\pi_W(x)=p^{e_1}(1\otimes c),\qquad \pi_W(w)=p^{e_1}(1\otimes c),\qquad \pi_W(x')=p^{e_2}(1\otimes c').
```

Assume that for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$:

- for every $`h`$ in the Galois monoid $`\Gamma'`$, the pair $`\bigl(g\cdot x-x,\ g\cdot(h\cdot x'-x')\bigr)`$ is $`e_3`$-safe for $`P`$;
- the pair $`\bigl(w-x,\ g\cdot x'-x'\bigr)`$ is $`e_3`$-safe for $`P`$;
- the pair $`\bigl(g\cdot w-w,\ g\cdot(\varphi\cdot x'-x')\bigr)`$ is $`e_3`$-safe for $`P`$;
- the pair $`\bigl(\varphi\cdot x-w,\ g\cdot\varphi\cdot x'-\varphi\cdot x'\bigr)`$ is $`e_3`$-safe for $`P`$.

Then the scaled cup bound $`(e,c,c')`$ holds for $`P`$.

## Proof

Throughout, $`Y,Y'`$ are the kernel lattices of $`S,S'`$ with representations $`\rho,\rho'`$, and

```math
a=\alpha_S(c)\colon\Gamma\to Y,\qquad b=\alpha_{S'}(c')\colon\Gamma\to Y'
```

are the two crystalline cocycles. Write $`\langle\cdot,\cdot\rangle_P`$ for the [reduced pairing](../definitions/grh_mod_pairing.md) $`Y\times Y'\to\mathbb Z_p/p^m`$, $`\chi`$ for the cyclotomic character pulled back along $`j`$, $`W=W(C^\flat)`$, $`A_{\inf}=W(\mathcal O^\flat)`$, $`\mathfrak m^\flat`$ the maximal ideal of $`\mathcal O^\flat`$ and $`k^\flat=\mathcal O^\flat/\mathfrak m^\flat`$. Put $`M=W\otimes_{\mathbb Z_p}(\mathbb Z_p/p^m)(1)`$ and $`S_m=N_m\subseteq M`$. For $`n=(\varphi^{\ell},g)\in\varphi^{\mathbb Z}\times\Gamma`$ with $`\ell\in\mathbb Z`$, $`n`$ acts on $`W`$ by the ring automorphism $`\sigma_n=\varphi^{\ell}\circ j(g)`$ (applied componentwise to Witt vectors) and on $`M`$ by $`\sigma_n\otimes\chi(g)`$. Since $`e_1+e_2+e_3\le e`$, put $`r=p^{e-e_1-e_2-e_3}\in\mathbb N`$, so $`p^e=p^{e_1+e_2+e_3}r`$. Define the $`W`$-bilinear map

```math
\Lambda(s,t)=p^{e_3}\langle s,t\rangle_W\in M\qquad(s\in W\otimes Y,\ t\in W\otimes Y'),
```

so a pair $`(z,z')`$ is $`e_3`$-safe exactly when $`\Lambda(\mathrm{pr}^{(1)}z,\mathrm{pr}^{(1)}z')\in S_m`$. Witt-vector facts are from [componentwise structure of Witt vectors of perfect rings](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md), cited as W1 to W5 for its items 1 to 5. By [the tilt is a valuation ring with algebraically closed fraction field](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md), $`\mathcal O^\flat`$ is a perfect valuation ring of characteristic $`p`$ (valuation $`v^\flat`$) whose fraction field $`C^\flat`$ is algebraically closed; its residue field $`k^\flat`$ is then a perfect field ($`x\mapsto x^p`$ is onto as a quotient of a perfect ring, and injective in a field).

**Step 0 (topology and the case $`m=0`$).** Fix a topology on $`\Gamma`$ for which $`j`$ is an open embedding. We must show that the cup product of $`a`$ and $`p^eb`$ under $`P`$ is a continuous coboundary. If $`m=0`$, then the [reduced pairing](../definitions/grh_mod_pairing.md) takes values in the zero quotient $`\mathbb Z_p/p^0\mathbb Z_p=0`$, whose sole element maps to $`1\in\overline{\mathbb Q}_p^\times`$ under the [chosen embedding](../definitions/grh_zmod_pow_to_units.md). The constant map $`u_0\colon\Gamma\to\overline{\mathbb Q}_p^\times`$, $`u_0(g)=1`$, is continuous for the discrete topology on $`\overline{\mathbb Q}_p^\times`$ and has coboundary $`j(g)(u_0(h))\,u_0(gh)^{-1}\,u_0(g)=1`$ for all $`g,h\in\Gamma`$, matching the constant value $`1`$ of the cup product; thus the cup product is a [continuous coboundary](../definitions/grh_cup_bounds.md), and since the topology was arbitrary, the scaled cup bound $`(e,c,c')`$ holds for $`P`$. Assume henceforth that $`m\ge 1`$.

*Claim 0.* (i) The sets $`j^{-1}(U)`$, $`U`$ a neighbourhood of $`1`$ in $`G_p`$, form a neighbourhood base of $`1`$ in $`\Gamma`$. (ii) $`\Gamma`$ is a profinite group. (iii) $`\Gamma'`$ is an open subgroup of finite index, and $`\gcd([\Gamma:\Gamma'],p)=1`$.

*Proof.* (i) $`j`$ is continuous, so $`j^{-1}(U)`$ is a neighbourhood of $`1`$; conversely, for an open neighbourhood $`V`$ of $`1`$ in $`\Gamma`$, $`j(V)`$ is open in $`G_p`$ and $`j^{-1}(j(V))=V`$ by injectivity. (ii) $`j(\Gamma)`$ is an open subgroup of the profinite group $`G_p`$, hence closed, hence a profinite group, and $`j\colon\Gamma\to j(\Gamma)`$ is a group isomorphism and a homeomorphism. (iii) By the [Kummer chart](../definitions/grh_kummer_chart.md) axioms there is a neighbourhood $`V_0`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V_0)\subseteq\Gamma'`$, so $`\Gamma'`$ is a union of translates $`\gamma j^{-1}(V_0)`$ ($`\gamma\in\Gamma'`$) of a neighbourhood of $`1`$, hence open. The chart also requires $`\gcd([\Gamma:\Gamma'],p)=1`$ with the index read as $`0`$ when infinite; since $`\gcd(0,p)=p\ne1`$, the index is finite and prime to $`p`$. $`\square`$

In what follows, "for $`q`$ near $`1`$" means "for all $`q\in\Gamma`$ with $`j(q)`$ in some neighbourhood of $`1`$ in $`G_p`$". Finitely many such conditions hold simultaneously, and by Claim 0(i) the set of such $`q`$ is a neighbourhood of $`1`$ in $`\Gamma`$.

**Step 1 (the module $`M`$ and the subgroup $`S_m`$).** For $`I\in\{\mathcal O^\flat,\mathfrak m^\flat\}`$ let $`T(I)=\{x\in W:x_i\in I\text{ for }0\le i< m\}`$ and $`W_I=\{z\in A_{\inf}:z_i\in I\text{ for all }i\}`$, viewed inside $`W`$ by W2 (componentwise inclusion). Thus $`W_{\mathcal O^\flat}=A_{\inf}`$, and $`W_{\mathfrak m^\flat}=W(\mathfrak m^\flat)`$ because by W2 the components of the image of $`z`$ in $`W(k^\flat)`$ are the residues of the $`z_i`$.

*Claim 1.* (a) For $`x,x'\in W`$: $`x_i=x'_i`$ for all $`i< m`$ if and only if $`x-x'\in p^mW=V^mW`$; the same holds in $`W(k^\flat)`$. (b) $`T(I)=W_I+p^mW`$. In particular $`T(I)`$ is an additive subgroup, $`T(\mathfrak m^\flat)\subseteq T(\mathcal O^\flat)`$ and $`T(I)+p^mW=T(I)`$. (c) $`\varphi(T(I))\subseteq T(I)`$, $`\sigma(T(I))\subseteq T(I)`$ for every $`\sigma\in G_p`$, and $`\mathbb Z_p\cdot T(\mathfrak m^\flat)\subseteq T(\mathfrak m^\flat)`$.

*Proof.* (a) $`p^mW=V^mW=\{z:z_i=0\ (i< m)\}`$ by W4, since $`C^\flat`$ is perfect. If $`x_i=x'_i`$ for $`i< m`$, then by W1 $`(x-x')_i=D_i(x_{\le i},x'_{\le i})=D_i(x'_{\le i},x'_{\le i})=(x'-x')_i=0`$. Conversely, if $`z=x-x'`$ has $`z_i=0`$ for $`i< m`$, then $`x_i=(x'+z)_i=S_i(x'_{\le i},0)=(x'+0)_i=x'_i`$. The same argument works over the perfect field $`k^\flat`$. (b) If $`z\in W_I`$ and $`y\in p^mW`$, then $`z+y`$ and $`z`$ have the same first $`m`$ components by (a), so $`z+y\in T(I)`$. Conversely, by W3, $`x=(x_0,\dots,x_{m-1},0,\dots)+V^m(x_m,x_{m+1},\dots)`$, and the first summand lies in $`W_I`$ when $`x\in T(I)`$, as $`0\in I`$. $`W_{\mathcal O^\flat}`$ is a subring and $`W_{\mathfrak m^\flat}`$ an ideal of $`A_{\inf}`$ (a kernel), so both are additive subgroups, and so is their sum with $`p^mW`$. (c) $`\varphi`$ raises components to the $`p`$-th power (W4) and $`I^p\subseteq I`$. The element $`\sigma`$ acts componentwise by an automorphism of $`C^\flat`$ preserving $`\mathcal O^\flat`$ and $`\mathfrak m^\flat`$, by part 1 of [continuity of the Galois action on the tilt](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_tilt.md). Finally, $`\mathbb Z_p\subseteq A_{\inf}`$ (W5), $`W(\mathfrak m^\flat)`$ is an ideal of $`A_{\inf}`$, and $`\mathbb Z_p\cdot p^mW\subseteq p^mW`$. $`\square`$

*Claim 2.* Let $`\iota\colon W\to M`$, $`\iota(a)=a\otimes1`$. (a) $`\iota`$ is surjective and $`W`$-linear with kernel $`p^mW`$; hence $`p^mM=0`$. (b) $`\iota(a)\in S_m\iff a\in T(\mathfrak m^\flat)`$. (c) For $`n`$ with $`\mathrm{snd}n=g`$: $`n\cdot\iota(a)=\iota(\chi(g)\sigma_n(a))`$; in particular $`\varphi\cdot\iota(a)=\iota(\varphi a)`$ and $`g\cdot\iota(a)=\iota(\chi(g)\,j(g)a)`$ for $`g\in\Gamma`$. For $`t\in\mathbb Z_p/p^m`$ with lift $`\tilde t\in\mathbb Z_p`$, $`1\otimes t=\iota(\tilde t)`$. (d) $`S_m`$ is an additive subgroup of $`M`$, and $`g\cdot S_m\subseteq S_m`$ for every $`g\in\Gamma`$.

*Proof.* (a) Standard: $`W\otimes_{\mathbb Z_p}\mathbb Z_p/p^m\cong W/p^mW`$ via $`a\otimes\tilde t\mapsto\tilde ta`$. (b) $`S_m=\iota(W(\mathfrak m^\flat))`$ by definition, so $`\iota(a)\in S_m`$ iff $`a\in W(\mathfrak m^\flat)+\ker\iota=T(\mathfrak m^\flat)`$ (Claim 1(b)). (c) $`n\cdot(a\otimes1)=\sigma_n(a)\otimes\chi(g)=\chi(g)\sigma_n(a)\otimes1`$, as the scalar $`\chi(g)\in\mathbb Z_p`$ moves across $`\otimes_{\mathbb Z_p}`$; for $`\varphi`$, $`\mathrm{snd}\varphi=1`$ and $`\chi(1)=1`$. Similarly $`1\otimes\tilde t\cdot1=\tilde t\otimes1`$. (d) $`S_m`$ is the image of an ideal under an additive map; stability follows from (b), (c) and Claim 1(c). $`\square`$

*Claim 3 ($`\varphi-1`$ is onto $`M`$).* For every $`d\in M`$ there is $`y\in M`$ with $`\varphi y-y=d`$.

*Proof.* Write $`d=\iota(\delta)`$. By [Artin–Schreier–Witt surjectivity](../library/demazure_p_divisible_groups/assets/lib_witt_frobenius_linear_equation.md) applied to the algebraically closed field $`C^\flat`$ with $`s=1`$, there is $`\eta\in W`$ with $`\varphi\eta-\eta=\delta`$. Take $`y=\iota(\eta)`$ and use Claim 2(c). $`\square`$

*Claim 4.* If $`k\in\mathbb Z_p/p^m`$ and $`1\otimes k\in S_m`$, then $`k=0`$.

*Proof.* Let $`\tilde k\in\mathbb Z_p=W(\mathbb F_p)`$ lift $`k`$ (W5 and [Witt vectors of finite fields](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md)). Inside $`W`$ its components lie in $`\mathbb F_p\subseteq\mathcal O^\flat`$ (W2, W5). By Claim 2(b),(c), $`\tilde k\in T(\mathfrak m^\flat)`$, so $`\tilde k_i\in\mathbb F_p\cap\mathfrak m^\flat=\{0\}`$ for $`i< m`$, as nonzero elements of $`\mathbb F_p`$ are units. By W4 for the perfect field $`\mathbb F_p`$, $`\tilde k\in V^mW(\mathbb F_p)=p^m\mathbb Z_p`$, so $`k=0`$. $`\square`$

*Claim 5.* If $`d\in M`$ and $`\varphi d-d\in S_m`$, then there is $`k\in\mathbb Z_p/p^m`$ with $`d-1\otimes k\in S_m`$.

*Proof.* Write $`d=\iota(\delta)`$. By Claim 2, $`\varphi\delta-\delta\in T(\mathfrak m^\flat)\subseteq T(\mathcal O^\flat)`$.

(i) $`\delta_i\in\mathcal O^\flat`$ for $`i< m`$. Induct on $`i< m`$, assuming $`\delta_0,\dots,\delta_{i-1}\in\mathcal O^\flat`$. By W3, $`\delta=x'+V^iy`$ with $`x'=(\delta_0,\dots,\delta_{i-1},0,\dots)\in A_{\inf}`$ and $`y=(\delta_i,\delta_{i+1},\dots)`$. Since $`\varphi`$ and $`V`$ are additive and commute (W3, W4), $`V^i(\varphi y-y)=(\varphi\delta-\delta)-(\varphi x'-x')\in T(\mathcal O^\flat)`$ by Claim 1(b). The $`i`$-th component of $`V^iz`$ is $`z_0`$, and $`(\varphi y-y)_0=\delta_i^p-\delta_i`$ (W1, W4). So $`\delta_i^p-\delta_i\in\mathcal O^\flat`$. If $`\delta_i\notin\mathcal O^\flat`$, then $`v^\flat(\delta_i)<0`$ and $`v^\flat(\delta_i^p-\delta_i)=pv^\flat(\delta_i)<0`$, a contradiction.

(ii) Let $`\delta'=(\delta_0,\dots,\delta_{m-1},0,\dots)\in A_{\inf}`$. By Claim 1(a), $`\delta-\delta'\in p^mW`$, so $`\varphi\delta'-\delta'=(\varphi\delta-\delta)-(\varphi-1)(\delta-\delta')\in T(\mathfrak m^\flat)+p^mW=T(\mathfrak m^\flat)`$, since $`\varphi`$ preserves $`p^mW`$. Let $`\pi\colon A_{\inf}\to W(k^\flat)`$ be the reduction (W2), a ring homomorphism commuting with $`\varphi`$ (both act componentwise). The first $`m`$ components of $`\pi(\varphi\delta'-\delta')=\varphi\pi(\delta')-\pi(\delta')`$ are residues of elements of $`\mathfrak m^\flat`$, hence zero. By Claim 1(a) in $`W(k^\flat)`$, $`\varphi\pi(\delta')`$ and $`\pi(\delta')`$ have equal first $`m`$ components: $`\bar\delta_i^p=\bar\delta_i`$ for $`i< m`$. The roots of $`X^p-X`$ in the field $`k^\flat`$ are the elements of $`\mathbb F_p`$, so $`\bar\delta_i=\bar t_i`$ for some $`t_i\in\mathbb F_p\subseteq\mathcal O^\flat`$. Let $`\tilde k=(t_0,\dots,t_{m-1},0,\dots)\in W(\mathbb F_p)=\mathbb Z_p`$. Then $`\pi(\delta')`$ and $`\pi(\tilde k)`$ have the same first $`m`$ components, so $`\pi(\delta'-\tilde k)\in V^mW(k^\flat)`$ by Claim 1(a). Thus $`\delta'-\tilde k\in A_{\inf}`$ has its first $`m`$ components in $`\mathfrak m^\flat`$, i.e. $`\delta'-\tilde k\in T(\mathfrak m^\flat)`$. Hence $`\delta-\tilde k\in p^mW+T(\mathfrak m^\flat)=T(\mathfrak m^\flat)`$, and with $`k=\tilde k\bmod p^m`$, $`d-1\otimes k=\iota(\delta-\tilde k)\in S_m`$. $`\square`$

*Claim 6 (continuity).* For $`a,d\in W`$ there is a neighbourhood $`V`$ of $`1`$ in $`G_p`$ with $`(\sigma a-a)d\in T(\mathfrak m^\flat)`$ for all $`\sigma\in V`$. Consequently, for $`\delta\in W`$, $`g\cdot\iota(\delta)-\iota(\delta)\in S_m`$ for $`g`$ near $`1`$.

*Proof.* By W1 there are integer polynomials $`\Phi_i`$ ($`i< m`$) with $`((x-a)d)_i=\Phi_i(x_{\le i},a_{\le i},d_{\le i})`$ for all $`x\in W`$. The map $`\sigma\mapsto\Phi_i(\sigma(a_0),\dots,\sigma(a_i),a_{\le i},d_{\le i})`$ is continuous $`G_p\to C^\flat`$: $`(\sigma a)_k=\sigma(a_k)`$, orbit maps are continuous by part 2 of [continuity of the Galois action on the tilt](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_tilt.md), and polynomials are continuous on the valued field $`C^\flat`$. At $`\sigma=1`$ its value is $`((a-a)d)_i=0`$. Since $`\mathfrak m^\flat`$ is an open neighbourhood of $`0`$, its preimage $`V_i`$ is a neighbourhood of $`1`$; take $`V=\bigcap_{i< m}V_i`$. For the consequence, write $`g\cdot\iota(\delta)-\iota(\delta)=\iota\bigl((\chi(g)-1)j(g)\delta\bigr)+\iota(j(g)\delta-\delta)`$. The cyclotomic character is continuous by part 2 of [continuity of the Galois action](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_cp_cyclotomic.md) on $`\mathbb C_p`$ and of the cyclotomic character, so $`\chi(g)\in1+p^m\mathbb Z_p`$ for $`g`$ near $`1`$, and then the first term is $`0`$. The second lies in $`S_m`$ for $`g`$ near $`1`$, by the first part with $`d=1`$ and Claim 2(b). $`\square`$

**Step 2 (equivariance and the first projection).**

*Claim 7.* (a) $`\langle\rho(g)y,\rho'(g)y'\rangle_P=\chi(g)\langle y,y'\rangle_P`$ for $`g\in\Gamma`$, $`y\in Y`$, $`y'\in Y'`$. (b) $`n\cdot\Lambda(s,t)=\Lambda(n s,n t)`$ for $`n\in\varphi^{\mathbb Z}\times\Gamma`$. (c) $`\Lambda(1\otimes y,1\otimes y')=p^{e_3}(1\otimes\langle y,y'\rangle_P)`$.

*Proof.* (a) Let $`\psi`$, $`f_0`$, $`c_P`$ be the form, the functional and the cocycle of the [pairing](../definitions/grh_lift_pairing.md) $`P`$. By definition of the action on $`T=\mathrm{Hom}_O(Y\otimes Y',O(1))`$, $`(g\psi)(gv)=\chi(g)\psi(v)`$ for $`v=y\otimes y'`$, and $`g\psi=\psi+p^mc_P(g)`$. Hence $`\psi(gv)=\chi(g)\psi(v)-p^mc_P(g)(gv)`$. Applying the $`\mathbb Z_p`$-linear map $`f_0`$ and reducing mod $`p^m`$ gives (a). (b) On pure tensors $`s=a\otimes y`$, $`t=a'\otimes y'`$ with $`g=\mathrm{snd}n`$: $`n\cdot(aa'\otimes p^{e_3}\langle y,y'\rangle_P)=\sigma_n(a)\sigma_n(a')\otimes p^{e_3}\chi(g)\langle y,y'\rangle_P=\Lambda(ns,nt)`$ by (a); both sides are biadditive in $`(s,t)`$. (c) is the definition of the bilinear extension. $`\square`$

For $`g\in\Gamma`$ let $`A_g\colon W\otimes C_S\to W\otimes Y`$ be the $`W`$-linear map $`a\otimes\gamma\mapsto a\otimes\alpha_S(\gamma)(g)`$, and similarly for $`S'`$.

*Claim 8.* (a) For $`z\in X_S`$ and $`n`$ with $`\mathrm{snd}n=g`$: $`\mathrm{pr}^{(1)}(nz)=n\mathrm{pr}^{(1)}z+A_g(n\pi_W z)`$ and $`\pi_W(nz)=n\pi_W(z)`$, where $`n(a\otimes\gamma)=\sigma_n(a)\otimes\gamma`$ on $`W\otimes C_S`$. The same holds for $`S'`$. (b) $`a(gh)=a(g)+\rho(g)a(h)`$, $`b(gh)=b(g)+\rho'(g)b(h)`$, and $`a(1)=b(1)=0`$.

*Proof.* (a) On a pure tensor $`z=a\otimes(y,\gamma)`$, the action on the [extension lattice](../definitions/grh_ext_lattice.md) gives $`nz=\sigma_n(a)\otimes(\rho(g)y+\alpha_S(\gamma)(g),\gamma)`$. So $`\mathrm{pr}^{(1)}(nz)=n(a\otimes y)+A_g(\sigma_n(a)\otimes\gamma)`$, and $`\pi_W(nz)=\sigma_n(a)\otimes\gamma`$ because the [trivial lattice](../definitions/grh_triv_lattice.md) has trivial action. Both sides are additive in $`z`$. (b) $`\rho_E(gh)(0,c)=\rho_E(g)\rho_E(h)(0,c)`$ reads $`(a(gh),c)=(\rho(g)a(h)+a(g),c)`$; then $`a(1)=2a(1)`$. The same holds for $`b`$. $`\square`$

Put $`u=\mathrm{pr}^{(1)}x`$, $`u_w=\mathrm{pr}^{(1)}w`$, $`v=\mathrm{pr}^{(1)}x'`$ and, for $`g\in\Gamma`$,

```math
A(g)=p^{e_1}(1\otimes a(g))\in W\otimes Y,\qquad B(g)=p^{e_2}(1\otimes b(g))\in W\otimes Y'.
```

Since $`n(1\otimes\gamma)=1\otimes\gamma`$, Claim 8 and the hypotheses on $`\pi_W(x)`$, $`\pi_W(w)`$, $`\pi_W(x')`$ give, for $`g,h\in\Gamma`$ and $`z\in X_S\cup X_{S'}`$:

- $`\mathrm{pr}^{(1)}(gx)=gu+A(g)`$, $`\mathrm{pr}^{(1)}(gw)=gu_w+A(g)`$, $`\mathrm{pr}^{(1)}(gx')=gv+B(g)`$, and $`\mathrm{pr}^{(1)}(\varphi z)=\varphi\mathrm{pr}^{(1)}z`$, since $`A_1=0`$;
- $`\pi_W(\varphi x')=\pi_W(hx')=\pi_W(x')`$; hence $`\mathrm{pr}^{(1)}(g(\varphi x'-x'))=g(\varphi v-v)`$, $`\mathrm{pr}^{(1)}(g(hx'-x'))=g(hv-v+B(h))`$ and $`\mathrm{pr}^{(1)}(g\varphi x')=g\varphi v+B(g)`$;
- $`\varphi A(g)=A(g)`$, $`\varphi B(g)=B(g)`$, $`A(gh)=A(g)+gA(h)`$ and $`B(gh)=B(g)+gB(h)`$, by Claim 8(b) and $`g(1\otimes y)=1\otimes\rho(g)y`$. Also $`\varphi`$ commutes with every $`g`$, as $`\varphi^{\mathbb Z}\times\Gamma`$ is a direct product.

With these, the hypotheses say that for all $`g,h\in\Gamma'`$ the following elements lie in $`S_m`$ (first, second, third and fourth safety condition, in this order $`Q_0,Q_1,Q_2,Q_3`$):

```math
\begin{aligned}
Q_0&=\Lambda\bigl(gu-u+A(g),\ g(hv-v+B(h))\bigr), & Q_1&=\Lambda\bigl(u_w-u,\ gv-v+B(g)\bigr),\\
Q_2&=\Lambda\bigl(gu_w-u_w+A(g),\ g(\varphi v-v)\bigr), & Q_3&=\Lambda\bigl(\varphi u-u_w,\ g\varphi v-\varphi v+B(g)\bigr).
\end{aligned}
```

**Step 3 (near-identity facts).** *Claim 9.* (a) For each $`y'\in Y'`$, $`\rho'(q)y'-y'\in p^mY'`$ for $`q`$ near $`1`$; likewise in $`Y`$. (b) $`a(q)\in p^mY`$ and $`b(q)\in p^mY'`$ for $`q`$ near $`1`$. (c) $`\Lambda(u,qv-v)\in S_m`$ for $`q`$ near $`1`$.

*Proof.* $`Y`$ and $`Y'`$ are finite free over $`O`$, which is finite free over $`\mathbb Z_p`$ ([coefficient data](../definitions/grh_kummer_chart_coeffs.md)), so they are finite free over $`\mathbb Z_p`$. They lie in their classes ([pairing side](../definitions/grh_pairing_side.md), condition 1), so $`\rho`$ and $`\rho'`$ are potentially crystalline by [potential crystallinity of lattices in the class](../assets/grh_in_class_is_pot_crys.md). (b) is [eventual divisibility of crystalline cocycles](../assets/grh_crys_cocycles_eventually_eq_pow_smul.md) for $`a\in Z^1_f(Y)`$ and $`b\in Z^1_f(Y')`$. (a) is the same result for the coboundary $`g\mapsto\rho'(g)y'-y'`$, which lies in $`Z^1_f(Y')`$ with witness $`1\otimes y'`$. (c) Write $`v=\sum_i a_i\otimes y_i`$ (a finite sum). For $`q`$ near $`1`$, (a) gives $`\rho'(q)y_i=y_i+p^mw_i`$, so $`qv-v=\sum_i(j(q)a_i-a_i)\otimes y_i+p^m\sum_ij(q)a_i\otimes w_i`$. The map $`\Lambda(u,\cdot)`$ is $`W`$-linear and $`p^mM=0`$. Writing $`\Lambda(u,1\otimes y_i)=\iota(d_i)`$ (Claim 2(a)), we get $`\Lambda(u,qv-v)=\sum_i\iota\bigl((j(q)a_i-a_i)d_i\bigr)`$, which lies in $`S_m`$ for $`q`$ near $`1`$ by Claim 6 and Claim 2(b),(d). $`\square`$

**Step 4 (the cochain $`\kappa`$).** By Claim 3 choose $`\tilde y\in M`$ with $`\varphi\tilde y-\tilde y=\Lambda(u_w,\varphi v-v)`$. For $`g\in\Gamma'`$ put

```math
D(g)=\Lambda(A(g),gv)-\Lambda\bigl(u,\ gv-v+B(g)\bigr)+g\tilde y-\tilde y\in M.
```

In terms of the lifts, $`D(g)=\Lambda(\mathrm{pr}^{(1)}(gx),gv)-g(\Lambda(u,v)-\tilde y)-\Lambda(u,\mathrm{pr}^{(1)}(gx'-x'))-\tilde y`$, using $`\Lambda(gu,gv)=g\Lambda(u,v)`$.

*Claim 10.* $`\varphi D(g)-D(g)=Q_2-Q_3-Q_1\in S_m`$.

*Proof.* By Claim 7(b) for $`\varphi`$, $`\varphi A(g)=A(g)`$, $`\varphi B(g)=B(g)`$ and $`\varphi g=g\varphi`$:

- $`(\varphi-1)\Lambda(A(g),gv)=\Lambda(A(g),g\varphi v-gv)`$;
- $`(\varphi-1)\Lambda(u,gv-v+B(g))=\Lambda(\varphi u,g\varphi v-\varphi v+B(g))-\Lambda(u,gv-v+B(g))`$;
- $`(\varphi-1)(g\tilde y-\tilde y)=(g-1)\Lambda(u_w,\varphi v-v)=\Lambda(gu_w,g\varphi v-gv)-\Lambda(u_w,\varphi v-v)`$.

Expanding $`Q_2-Q_3-Q_1`$ bilinearly, the terms $`\Lambda(gu_w,g\varphi v-gv)`$, $`\Lambda(A(g),g\varphi v-gv)`$, $`-\Lambda(\varphi u,g\varphi v-\varphi v+B(g))`$ and $`\Lambda(u,gv-v+B(g))`$ appear on both sides. The remaining terms of $`Q_2-Q_3-Q_1`$, those with first argument $`u_w`$, add up to $`\Lambda\bigl(u_w,-(g\varphi v-gv)+(g\varphi v-\varphi v+B(g))-(gv-v+B(g))\bigr)=-\Lambda(u_w,\varphi v-v)`$. This proves the identity; membership in $`S_m`$ follows from Claim 2(d). $`\square`$

By Claims 10 and 5, choose for each $`g\in\Gamma'`$ an element $`\kappa(g)\in\mathbb Z_p/p^m`$ with

```math
D(g)-1\otimes\kappa(g)\in S_m.
```

**Step 5 (key identity).** Let $`F(g,h)=p^e\langle a(g),\rho'(g)b(h)\rangle_P\in\mathbb Z_p/p^m`$ for $`g,h\in\Gamma`$.

*Claim 11.* For $`g,h\in\Gamma'`$: $`F(g,h)=r\bigl(\chi(g)\kappa(h)-\kappa(gh)+\kappa(g)\bigr)`$.

*Proof.* First, $`Q_0+gD(h)-D(gh)+D(g)=\Lambda(A(g),gB(h))`$. Indeed, by Claim 7(b), $`gD(h)=\Lambda(gA(h),ghv)-\Lambda(gu,ghv-gv+gB(h))+gh\tilde y-g\tilde y`$. With $`A(gh)=A(g)+gA(h)`$ and $`B(gh)=B(g)+gB(h)`$, the $`\tilde y`$-terms of $`gD(h)-D(gh)+D(g)`$ cancel and

```math
gD(h)-D(gh)+D(g)=-\Lambda(gu,X)-\Lambda(A(g),ghv)+\Lambda(A(g),gv)+\Lambda(u,X),\qquad X=ghv-gv+gB(h).
```

Adding $`Q_0=\Lambda(gu,X)-\Lambda(u,X)+\Lambda(A(g),X)`$ leaves $`\Lambda(A(g),X-ghv+gv)=\Lambda(A(g),gB(h))`$. By Claim 7(c), $`\Lambda(A(g),gB(h))=p^{e_1+e_2+e_3}(1\otimes\langle a(g),\rho'(g)b(h)\rangle_P)`$. Now consider

```math
Z=r\Bigl(Q_0+g\bigl(D(h)-1\otimes\kappa(h)\bigr)-\bigl(D(gh)-1\otimes\kappa(gh)\bigr)+\bigl(D(g)-1\otimes\kappa(g)\bigr)\Bigr).
```

Each bracket lies in $`S_m`$: $`Q_0`$ by hypothesis, the others by the choice of $`\kappa`$ and Claim 2(d). So $`Z\in S_m`$. Since $`g(1\otimes t)=1\otimes\chi(g)t`$ and $`rp^{e_1+e_2+e_3}=p^e`$, $`Z=1\otimes\bigl(F(g,h)-r(\chi(g)\kappa(h)-\kappa(gh)+\kappa(g))\bigr)`$. Claim 4 gives the identity. $`\square`$

**Step 6 ($`r\kappa`$ is locally constant on $`\Gamma'`$).** Let $`U_1`$ be a neighbourhood of $`1`$ in $`\Gamma`$ on which Claim 9(b),(c) hold and $`q\tilde y-\tilde y\in S_m`$ (Claim 6, with Claim 0(i)). Let $`q\in U_1\cap\Gamma'`$. Then $`a(q)\in p^mY`$ and $`b(q)\in p^mY'`$, so $`\Lambda(A(q),qv)=\Lambda(u,B(q))=0`$ because $`p^mM=0`$. Hence $`D(q)=-\Lambda(u,qv-v)+(q\tilde y-\tilde y)\in S_m`$, so $`1\otimes\kappa(q)=D(q)-(D(q)-1\otimes\kappa(q))\in S_m`$, and $`\kappa(q)=0`$ by Claim 4. Also $`F(h,q)=p^e\langle a(h),\rho'(h)b(q)\rangle_P=0`$ for every $`h\in\Gamma`$, since $`b(q)\in p^mY'`$. Claim 11 for $`(h,q)`$ with $`h\in\Gamma'`$ now gives $`r\kappa(hq)=r\kappa(h)`$. So $`r\kappa`$ is constant on $`h(U_1\cap\Gamma')`$, a neighbourhood of $`h`$ in $`\Gamma'`$; thus $`r\kappa\colon\Gamma'\to\mathbb Z_p/p^m`$ is locally constant.

**Step 7 (the 2-cocycle).** Let $`\mathcal A=\overline{\mathbb Q}_p^\times`$ with the discrete topology and $`\Gamma`$ acting through $`j`$. It is a discrete $`\Gamma`$-module: an element lies in a finite extension $`K`$ of $`\mathbb Q_p`$, its stabilizer in $`G_p`$ contains the open subgroup $`\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$, and $`j`$ is continuous. Write $`t\mapsto\zeta^t`$ for the [embedding](../definitions/grh_zmod_pow_to_units.md) $`\mathbb Z_p/p^m\to\mathcal A`$, a homomorphism from the additive group onto the $`p^m`$-th roots of unity. Since $`m\ge 1`$ and $`\zeta^t`$ is a $`p^m`$-th root of unity, the characterization of the cyclotomic character (part 2 of the cited continuity result) gives $`j(g)(\zeta^t)=(\zeta^t)^{\chi(g)\bmod p^m}=\zeta^{\chi(g)t}`$, because $`t\mapsto\zeta^t`$ is a homomorphism from $`\mathbb Z_p/p^m`$ to $`\mathcal A`$. Put $`f(g,h)=\zeta^{F(g,h)}`$. By bilinearity, $`\zeta^{\langle a(g),\rho'(g)(p^eb(h))\rangle_P}=f(g,h)`$.

*Claim 12.* $`f`$ is a continuous inhomogeneous 2-cocycle $`\Gamma\times\Gamma\to\mathcal A`$.

*Proof.* Cocycle: in additive notation we need $`\chi(g)F(h,l)-F(gh,l)+F(g,hl)-F(g,h)=0`$. With $`b'=p^eb`$, Claim 7(a) gives $`\chi(g)F(h,l)=\langle\rho(g)a(h),\rho'(gh)b'(l)\rangle_P`$, and Claim 8(b) gives $`F(gh,l)=\langle a(g)+\rho(g)a(h),\rho'(gh)b'(l)\rangle_P`$ and $`F(g,hl)=\langle a(g),\rho'(g)b'(h)+\rho'(gh)b'(l)\rangle_P`$; the alternating sum vanishes by bilinearity. Continuity: fix $`(q_1,q_2)\in\Gamma\times\Gamma`$. By Claim 9(a),(b) there is a neighbourhood $`U_2`$ of $`1`$ such that for $`s,t\in U_2`$: $`a(s)\in p^mY`$, $`b(t)\in p^mY'`$ and $`\rho'(s)b(q_2)-b(q_2)\in p^mY'`$. Then $`a(q_1s)=a(q_1)+\rho(q_1)a(s)\in a(q_1)+p^mY`$, and $`\rho'(q_1s)b(q_2t)=\rho'(q_1)\rho'(s)\bigl(b(q_2)+\rho'(q_2)b(t)\bigr)\in\rho'(q_1)b(q_2)+p^mY'`$. Since $`\langle\cdot,\cdot\rangle_P`$ is $`\mathbb Z_p`$-bilinear with values killed by $`p^m`$, $`F(q_1s,q_2t)=F(q_1,q_2)`$. So $`f`$ is constant on the neighbourhood $`(q_1,q_2)(U_2\times U_2)`$ of $`(q_1,q_2)`$; hence it is locally constant and continuous. $`\square`$

**Step 8 (conclusion).** Let $`[f]\in H^2(\Gamma,\mathcal A)`$ be its class in continuous cochain cohomology. On $`\Gamma'\times\Gamma'`$, $`f=du`$ for $`u=\zeta^{r\kappa}\colon\Gamma'\to\mathcal A`$: by Claim 11,

```math
j(g)(u(h))\,u(gh)^{-1}\,u(g)=\zeta^{r(\chi(g)\kappa(h)-\kappa(gh)+\kappa(g))}=f(g,h)\qquad(g,h\in\Gamma'),
```

and $`u`$ is continuous by Step 6. So $`\mathrm{res}^\Gamma_{\Gamma'}[f]=0`$. Since $`\Gamma`$ is profinite and $`\Gamma'`$ is open (Claim 0), [corestriction after restriction is the index](../library/serre_galois_cohomology/assets/lib_corestriction_restriction_index.md) gives $`[\Gamma:\Gamma']\,[f]=0`$. Also $`p^m[f]=0`$, since $`f^{p^m}=\zeta^{p^mF}=1=d(1)`$. As $`\gcd([\Gamma:\Gamma'],p^m)=1`$ (Claim 0(iii)), choose integers $`s,t`$ with $`s[\Gamma:\Gamma']+tp^m=1`$; then $`[f]=0`$. Hence there is a continuous $`u_0\colon\Gamma\to\mathcal A`$ with

```math
\zeta^{\langle a(g),\rho'(g)(p^eb(h))\rangle_P}=f(g,h)=j(g)(u_0(h))\,u_0(gh)^{-1}\,u_0(g)\qquad(g,h\in\Gamma),
```

that is, the cup product of $`\alpha_S(c)`$ and $`p^e\alpha_{S'}(c')`$ under $`P`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md). The topology was arbitrary among those making $`j`$ an open embedding, so the scaled cup bound $`(e,c,c')`$ holds for $`P`$. $`\blacksquare`$

## Formalization

```lean
lemma Pairing.ScaledCupBounds.of_isSafe {e₁ e₂ e₃ c c'} x w x' (he : e₁ + e₂ + e₃ ≤ e) (hx :
  S.projTriv.wittMap x = p ^ e₁ • .mk 1 c) (hw : S.projTriv.wittMap w = p ^ e₁ • .mk 1 c) (hx' :
  S'.projTriv.wittMap x' = p ^ e₂ • .mk 1 c') (H : ∀ g : k.galMonoid, (∀ h :
  k.galMonoid, P.IsSafe e₃ (g • x - x) (g • (h • x' - x'))) ∧ P.IsSafe e₃ (w - x) (g • x' - x') ∧
  P.IsSafe e₃ (g • w - w) (g • (φ • x' - x')) ∧ P.IsSafe e₃ (φ • x - w) (g • φ • x' - φ • x')) :
  P.ScaledCupBounds e c c' := by
```
