---
type: lemma
title: "Bound for the low columns at the even places of a marked set"
status: draft
source:
  kind: note
depends_on: [grh_card_infinite_place_e, grh_chi_k_eq_one_of_dvd, grh_induced_place_mul, grh_p_mem_induced_place, lib_galois_group_finite_field_zhat, grh_frob_iff_eq_frob_elem_pow, grh_place_class_of_thick, grh_pow_d_ne_neg_one, grh_le_loss]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_phi, grh_is_marked, grh_ceil_log_m, grh_data_f, grh_data_n, grh_data_kappa, grh_data_loss, grh_tops, grh_data_a, grh_data_x1, grh_data_x_2, grh_data_b, grh_data_n1, grh_data_k, grh_data_t, grh_data_h2, grh_data_h, grh_round_up, grh_data_place_of_int, grh_place_mul_equiv, grh_parameters_place_class, grh_data_o0, grh_gal_of_place_int, grh_parameters_c, grh_is_small_nonsplit, grh_data_w, grh_is_served, grh_frob_elem]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsMarked.sum_lowColumns_le"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "208-221"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts, CM field $`E`$ and group $`\Phi`$ of [infinite places](../definitions/grh_data_phi.md) of $`E`$. Let $`p`$ be a prime number, fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$, and for $`\sigma\in\Phi`$ let $`\mathfrak P_\sigma`$ be the prime of $`E`$ above $`p`$ induced by $`\iota_p\circ\Phi_\sigma`$. Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$, and put $`\mathrm{ev}=\{\sigma\in\Phi:\mathfrak P_\sigma\in\Lambda\}`$. Let $`j< m`$ be a natural number. Write $`r_p`$ for the [ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$, $`f`$ for the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, $`n_j`$ for the [rank at stage](../definitions/grh_data_n.md) $`j`$, $`\kappa_\sigma(h)`$ for the [number of columns](../definitions/grh_data_kappa.md) of height $`h`$ at $`\sigma`$, $`\delta_p=r_p\,f\,(n_m+r_p)\in\mathbb N`$, and

```math
r_j(\sigma)=\sum_{\substack{h< n_{j+1}\\ h\ne1}}\kappa_\sigma(h).
```

Then, in $`\mathbb R`$,

```math
\#\Lambda\,\delta_p+r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)\le\frac{\mathrm{loss}_D(p)}{m}+\#(\mathrm{Tops}\cap\mathrm{ev})\,\frac{a}{x_1},
```

where $`\mathrm{loss}_D(p)`$ is the [loss](../definitions/grh_data_loss.md), $`\mathrm{Tops}`$ the set of [tops](../definitions/grh_tops.md), $`a`$ the [rounded weight scale](../definitions/grh_data_a.md) and $`x_1`$ the [scale](../definitions/grh_data_x1.md) $`x_1`$.

## Proof

**Notation.** Put $`X=\log x`$, $`Y=\log x_1`$ and $`L=\log b`$, the stored logarithms of the [scale](../definitions/grh_data_x_2.md) $`x`$, the [scale](../definitions/grh_data_x1.md) $`x_1`$ and the [scale](../definitions/grh_data_b.md) $`b`$. Write $`N_0,d`$ for the numbers of $`P`$, $`s,r`$ for the exponent and the row rank of $`D`$, $`N_1=N_0\,3^{\ell_3(s)+5}2^s`$ for the [cyclotomic order](../definitions/grh_data_n1.md), $`k=(r+1)\mathbin{\dot{-}} m`$ for the [rank](../definitions/grh_data_k.md), $`t=5r`$ (the [number](../definitions/grh_data_t.md) $`t`$), $`h_2=r^8`$ (the [half-gap](../definitions/grh_data_h2.md)) and $`\mathsf h=2h_2`$ (the [gap](../definitions/grh_data_h.md)). For $`y\ge0`$ let $`R(y)=N_1\lceil y/N_1\rceil_{\mathbb N}`$ be the [rounding up](../definitions/grh_round_up.md). For $`\nu\in\mathbb Z`$ let $`\sigma_\nu\in\Phi`$ be the [place attached](../definitions/grh_data_place_of_int.md) to $`\nu`$, let $`\mathrm{cyc}\colon\Phi\to(\mathbb Z/N_1\mathbb Z)^\times`$ be the [cyclotomic isomorphism](../definitions/grh_place_mul_equiv.md), and let $`\mathrm{cyc}_{N_0}\colon\Phi\to(\mathbb Z/N_0\mathbb Z)^\times`$ be its [reduction modulo](../definitions/grh_parameters_place_class.md) $`N_0`$, a group homomorphism. Put $`g_0=\mathrm{cyc}_{N_0}(\sigma_{-p})`$; by definition $`o_0(p)`$ is the [order](../definitions/grh_data_o0.md) of $`g_0`$. Throughout, $`\overline{\mathfrak q}`$ is the pullback of a finite place $`\mathfrak q`$ by complex conjugation on $`\mathcal O_E`$, and for $`v\in\Phi`$, $`v\cdot\mathfrak q`$ is the pullback of $`\mathfrak q`$ by the automorphism $`\sigma_v`$ of $`\mathcal O_E`$ attached to $`v`$ (the [Galois action](../definitions/grh_gal_of_place_int.md)). Finally put $`u=a/(pm)`$. All inequalities are in $`\mathbb R`$.

**Step 1 (magnitudes).** *Claim 1.* (i) $`X\ge10^{18}`$, $`Y\ge10^6X`$, $`L\ge10^6Y`$; in particular $`X,Y,L>0`$ and $`L-Y\ge60X+Y/2`$. (ii) $`2\le e^{X/2}\le m\le2e^{X/2}`$ and $`e^{5X}\le r\le3e^{5X}`$. (iii) $`1\le N_1\le e^{12X}`$ and $`f\le N_1`$. (iv) For $`y\ge0`$, $`y\le R(y)\le y+N_1`$; in particular $`e^{X+L}\le a\le2e^{X+L}`$. (v) $`n_m\le e^{6X}`$ and $`n_{j+1}\le n_m`$. (vi) $`r_p\le m`$. (vii) $`u\ge e^{L-Y}\ge e^{60X}`$, and $`\delta_p\le e^{19X}`$.

*Proof.* (i) By the definition of [admissible parameters](../definitions/grh_parameters_2.md), $`N_0\mid2(d+1)`$ with $`2(d+1)>0`$, so $`N_0\ne0`$, and $`18480\mid N_0`$ gives $`N_0\ge18480`$. In the [parameter constant](../definitions/grh_parameters_c.md) $`c`$, the witness $`C_P`$ is a natural number (the definition takes it to be the natural-number constant $`C`$ of the jet-conjugate generator theorem), and all other summands except $`N_0`$ are absolute values or sums of absolute values or $`2d+6>0`$. Hence $`c\ge N_0\ge18480`$. The scale conditions of [admissible data](../definitions/grh_data_2.md) give $`\log L\ge10^{12}c\ge10^{16}`$, $`X\ge100\log L\ge10^{18}`$, $`Y\ge10^6X>0`$ and $`L\ge10^6Y>0`$. Then $`L-Y\ge(10^6-1)Y\ge Y/2+60X`$.

(ii) These are the size conditions on $`m`$ and $`r`$, with $`e^{X/2}\ge2`$ by (i).

(iii) By the power condition, $`m=2^{\epsilon+1}`$ and $`s=22(\epsilon+1)`$ for some $`\epsilon\in\mathbb N`$, so $`s\ge1`$ and $`2^s=m^{22}\le2^{22}e^{11X}`$. Since $`s\ge1`$, $`3^{\ell_3(s)}\le s\le32X`$ (the exponent condition). Also $`N_0\le c\le10^{-12}\log L\le X`$. Hence $`N_1\le X\cdot243\cdot32X\cdot2^{22}e^{11X}\le e^{12X}`$, because $`243\cdot32\cdot2^{22}X^2\le e^X`$ for $`X\ge10^{18}`$. Clearly $`N_1\ge1`$. By [the count of infinite places](grh_card_infinite_place_e.md), $`f=\#\Phi=t_s\varphi(N_0)\le t_sN_0=N_1`$, where $`t_s=3^{\ell_3(s)+5}2^s`$ and $`\varphi`$ is Euler's function (the [number of infinite places](../definitions/grh_data_f.md)).

(iv) Since $`N_1>0`$ and $`y/N_1\ge0`$, the natural ceiling of $`y/N_1`$ lies in $`[y/N_1,y/N_1+1)`$; multiply by $`N_1`$. By the definition of $`a`$ [↗](../definitions/grh_data_a.md), $`a=R(xb)`$ with $`xb=e^{X+L}`$, so $`e^{X+L}\le a\le e^{X+L}+e^{12X}\le2e^{X+L}`$.

(v) The [rank at stage](../definitions/grh_data_n.md) $`i`$ is $`n_i=k+i(t+1)`$, nondecreasing in $`i`$, and $`j+1\le m`$, so $`n_{j+1}\le n_m`$. Since $`k\le r+1`$ (truncated subtraction), $`n_m\le r+1+m(5r+1)\le4e^{5X}+2e^{X/2}\cdot16e^{5X}\le36e^{11X/2}\le e^{6X}`$.

(vi) The prime $`p`$ satisfies $`p\ge2`$, and $`m\le2^m\le p^m`$. By the definition of the [ceiling logarithm](../definitions/grh_ceil_log_m.md), $`r_p`$ is the least $`\ell`$ with $`m\le p^\ell`$, so $`r_p\le m`$.

(vii) Condition 4 of [marked](../definitions/grh_is_marked.md) says that $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), so $`p< x_1=e^Y`$. With (ii) and (iv), $`u=a/(pm)\ge e^{X+L}/(e^Y\cdot2e^{X/2})=e^{L-Y+X/2}/2\ge e^{L-Y}\ge e^{60X}`$ by (i). By (ii), (iii), (v), (vi), $`\delta_p=r_pf(n_m+r_p)\le2e^{X/2}\cdot e^{12X}\cdot(e^{6X}+2e^{X/2})\le2e^{X/2}\cdot e^{12X}\cdot2e^{6X}\le e^{19X}`$. $`\square`$

**Step 2 (low columns).** *Claim 2.* If $`\sigma\in\Phi\setminus\mathrm{Thick}`$, then $`r_j(\sigma)\le a/x_1+e^{60X}`$.

*Proof.* By the definition of the [number of columns](../definitions/grh_data_kappa.md), for $`h\ne1`$ the value $`\kappa_\sigma(h)`$ is one of $`w_1(\sigma)\mathbin{\dot{-}}\lfloor(k+t+1)/2\rfloor`$ (only when $`h=k`$), $`\mathsf h\mathbin{\dot{-}}(t+1)`$, or $`0`$. Hence $`\kappa_\sigma(h)\le[h=k]\,w_1(\sigma)+\mathsf h`$. Summing over the at most $`n_{j+1}`$ heights $`h< n_{j+1}`$ with $`h\ne1`$, in which $`h=k`$ occurs at most once, gives $`r_j(\sigma)\le w_1(\sigma)+n_{j+1}\mathsf h`$. Since $`\sigma\notin\mathrm{Thick}`$, the [weight](../definitions/grh_data_w.md) is $`w_1(\sigma)=b_2+\mathsf h+h_2`$ with $`b_2=R(a/x_1)\le a/x_1+N_1`$ by Claim 1(iv). Using Claim 1(ii),(iii),(v), $`h_2=r^8\le3^8e^{40X}`$, $`\mathsf h\le2\cdot3^8e^{40X}`$, so

```math
r_j(\sigma)\le\frac a{x_1}+e^{12X}+3^9e^{40X}+2\cdot3^8e^{46X}\le\frac a{x_1}+e^{60X}. \qquad\square
```

**Step 3 (places inducing the same prime).** *Claim 3.* Assume $`\chi_K(p)=-1`$. If $`\sigma,\tau\in\Phi`$ satisfy $`\mathfrak P_\sigma=\mathfrak P_\tau`$ or $`\mathfrak P_\sigma=\overline{\mathfrak P_\tau}`$, then $`\sigma=\sigma_{-p}^{\,n}\tau`$ for some $`n\in\mathbb N`$.

*Proof.* First, $`p\nmid N_1d`$. Indeed, if $`p\mid N_1`$, then $`\chi_K(p)=1`$ [↗](grh_chi_k_eq_one_of_dvd.md), a contradiction. If $`p\mid d`$, then $`p=d`$ (both are prime) and $`\chi_K(p)=(d/d)=0`$, a contradiction. As $`p`$ is prime, $`p\nmid N_1d`$.

Put $`v=\tau^{-1}\sigma\in\Phi`$, so $`\sigma=\tau v`$ ($`\Phi`$ is commutative). By [equivariance of the induced place](grh_induced_place_mul.md), $`\mathfrak P_\sigma=\mathfrak P_{\tau v}=v\cdot\mathfrak P_\tau`$. Put $`\mathfrak w=\mathfrak P_\tau`$, and let $`(c,e)=(\mathrm{id},1)`$ if $`v\cdot\mathfrak w=\mathfrak w`$, and $`(c,e)=(\text{complex conjugation},-1)`$ otherwise, in which case $`v\cdot\mathfrak w=\overline{\mathfrak w}`$. In both cases $`v\cdot\mathfrak w=c^{-1}(\mathfrak w)`$, that is, for $`x\in\mathcal O_E`$: $`\sigma_v(x)\in\mathfrak w\iff c(x)\in\mathfrak w`$. Let $`\alpha=\sigma_v\circ c^{-1}`$, a ring automorphism of $`\mathcal O_E`$. Substituting $`x=c^{-1}(y)`$ gives $`\alpha(y)\in\mathfrak w\iff y\in\mathfrak w`$, so $`\alpha(\mathfrak w)=\mathfrak w`$, and $`\alpha`$ induces a ring automorphism $`\bar\alpha`$ of $`\kappa=\mathcal O_E/\mathfrak w`$ (with inverse induced by $`\alpha^{-1}`$), satisfying $`\bar\alpha\circ\pi=\pi\circ\alpha`$ for the quotient map $`\pi\colon\mathcal O_E\to\kappa`$.

The ring $`\kappa`$ is a finite field of characteristic $`p`$. Indeed, $`\mathfrak w`$ is a proper prime ideal, and [it contains](grh_p_mem_induced_place.md) $`p`$. So $`\kappa`$ is an integral domain in which $`p=0`$ and $`1\ne0`$, hence of characteristic $`p`$. It is a quotient of $`\mathcal O_E/p\mathcal O_E`$, which is finite because $`\mathcal O_E`$ is a free $`\mathbb Z`$-module of finite rank $`[E:\mathbb Q]`$. A finite integral domain is a field. The automorphism $`\bar\alpha`$ fixes the prime field $`\mathbb F_p`$, so it lies in $`\mathrm{Gal}(\kappa/\mathbb F_p)`$. By [the Galois theory of finite fields](../library/neukirch_algebraic_number_theory/assets/lib_galois_group_finite_field_zhat.md) (with $`\mathbb F=\mathbb F_p`$, $`q=p`$, and $`\kappa`$ the extension of degree $`[\kappa:\mathbb F_p]`$), this group is cyclic, generated by $`y\mapsto y^p`$. Hence $`\bar\alpha(y)=y^{p^n}`$ for some $`n\in\mathbb N`$ and all $`y\in\kappa`$. For $`x\in\mathcal O_E`$,

```math
\pi(\sigma_v(x))=\pi(\alpha(c(x)))=\bar\alpha(\pi(c(x)))=\pi(c(x))^{p^n}.
```

Now [the characterization of Frobenius powers](grh_frob_iff_eq_frob_elem_pow.md) applies, with $`R=\kappa`$ (a domain of characteristic $`p`$), $`\varphi=\pi`$, this $`c,e`$, and $`p\nmid N_1d`$. It gives $`(v,e)=\mathrm{Frob}_p^{\,n}`$. By the definition of the [Frobenius pair](../definitions/grh_frob_elem.md), with $`\varepsilon=\chi_K(p)=-1`$, the class of $`\varepsilon p=-p`$ modulo $`N_1`$ is a unit (as $`p\nmid N_1`$), so $`\mathrm{Frob}_p=(\mathrm{cyc}^{-1}(-p),-1)=(\sigma_{-p},-1)`$. Comparing first components, $`v=\sigma_{-p}^{\,n}`$, so $`\sigma=\tau v=\sigma_{-p}^{\,n}\tau`$. $`\square`$

**Step 4 (the even places).** *Claim 4.* Let $`\sigma\in\mathrm{ev}`$. Then: (a) $`\Lambda\ne\varnothing`$ and $`p`$ is [served](../definitions/grh_is_served.md); in particular $`\chi_K(p)=-1`$, and $`o_0(p)`$ is odd with $`o_0(p)\le r_p`$. (b) There is $`n\in\mathbb N`$ with $`\mathrm{cyc}_{N_0}(\sigma)=g_0^{\,n}`$. (c) $`\sigma\notin\mathrm{Thick}`$. (d) If $`m\le p`$, then $`r_p=1`$ and $`\sigma\in\mathrm{Tops}`$.

*Proof.* (a) $`\mathfrak P_\sigma\in\Lambda`$, so $`\Lambda\ne\varnothing`$, and condition 2 of [marked](../definitions/grh_is_marked.md) makes $`p`$ served.

(b) By condition 3 of marked, there is $`\tau\in\mathrm{Tops}`$ with $`\mathfrak P_\tau=\mathfrak P_\sigma`$. By Claim 3 (applicable by (a)), $`\sigma=\sigma_{-p}^{\,n}\tau`$ for some $`n\in\mathbb N`$. Since $`\mathrm{cyc}_{N_0}`$ is a homomorphism and $`\mathrm{cyc}_{N_0}(\tau)=1`$ by the definition of [tops](../definitions/grh_tops.md), $`\mathrm{cyc}_{N_0}(\sigma)=g_0^{\,n}`$.

(c) Suppose $`\sigma\in\mathrm{Thick}`$. By [the class of thick places](grh_place_class_of_thick.md), $`\mathrm{cyc}_{N_0}(\sigma)=-1`$, so $`g_0^{\,n}=-1`$ by (b). Put $`o=o_0(p)`$; it is the order of $`g_0`$ in the finite group $`(\mathbb Z/N_0\mathbb Z)^\times`$, so $`o\ge1`$ and $`g_0^{\,o}=1`$, and $`o`$ is odd by (a). Then $`1=(g_0^{\,o})^n=(g_0^{\,n})^o=(-1)^o=-1`$ in $`\mathbb Z/N_0\mathbb Z`$. So $`\bar d^{\,0}=1=-1`$, contradicting [the nonvanishing lemma](grh_pow_d_ne_neg_one.md) with exponent $`0`$.

(d) Since $`p>1`$, $`2\le m`$ (Claim 1(ii)) and $`m\le p`$, the least $`\ell`$ with $`m\le p^\ell`$ is $`\ell=1`$, as $`p^0=1< m`$. So $`r_p=1`$. By (a), $`o_0(p)`$ is odd and $`o_0(p)\le1`$, so $`o_0(p)=1`$, which means $`g_0=1`$. By (b), $`\mathrm{cyc}_{N_0}(\sigma)=1`$, so $`\sigma\in\mathrm{Tops}`$. $`\square`$

**Step 5 (the termwise bound).** *Claim 5.* For every $`\sigma\in\mathrm{ev}`$,

```math
r_p\,r_j(\sigma)\le u+[\sigma\in\mathrm{Tops}]\,\frac a{x_1}.
```

*Proof.* By Claim 4(c) and Claim 2, $`r_j(\sigma)\le a/x_1+e^{60X}`$. By Claim 1(i),(iv), $`a/x_1\le2e^{X+L-Y}`$ and $`e^{60X}\le e^{X+L-Y}`$, so $`r_j(\sigma)\le3e^{X+L-Y}`$.

*Case $`p\le m`$.* By Claim 1(vi),(ii), $`r_p\le m\le2e^{X/2}`$, so $`r_p\,r_j(\sigma)\le6e^{3X/2+L-Y}`$. On the other hand $`u=a/(pm)\ge a/m^2\ge e^{X+L}/(4e^X)=e^L/4`$. Since $`Y\ge10^6X\ge3X/2+4`$ and $`24< e^4`$, we get $`6e^{3X/2+L-Y}\le e^L/4\le u`$. The bracket term is $`\ge0`$, so the claim holds.

*Case $`m\le p`$.* By Claim 4(d), $`r_p=1`$ and $`\sigma\in\mathrm{Tops}`$. Then $`r_p\,r_j(\sigma)\le a/x_1+e^{60X}\le a/x_1+u`$ by Claim 1(vii). $`\square`$

**Step 6 (summation).** Since $`r_p\ge0`$, Claim 5 summed over $`\sigma\in\mathrm{ev}`$ gives

```math
r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)\le\#\mathrm{ev}\cdot u+\#(\mathrm{Tops}\cap\mathrm{ev})\,\frac a{x_1}.
```

Next, $`\#\mathrm{ev}\le\#\Phi=f`$. Also $`\#\Lambda\le f`$: by condition 3 of marked, every $`\mathfrak l\in\Lambda`$ equals $`\mathfrak P_\tau`$ for some $`\tau\in\Phi`$, so $`\Lambda`$ is contained in the image of $`\Phi`$ under $`\tau\mapsto\mathfrak P_\tau`$, which has at most $`\#\Phi=f`$ elements. By [the lower bound for the loss](grh_le_loss.md), $`fL^2(a/p)\le\mathrm{loss}_D(p)`$; dividing by $`m>0`$ gives $`fL^2u\le\mathrm{loss}_D(p)/m`$. Since $`\delta_p\ge0`$, $`u\ge0`$, Claim 1(vii) and $`L^2\ge2`$ (Claim 1(i)),

```math
\#\Lambda\,\delta_p+\#\mathrm{ev}\cdot u\le f\delta_p+fu\le f(e^{19X}+u)\le2fu\le fL^2u\le\frac{\mathrm{loss}_D(p)}m.
```

Adding the two displays gives

```math
\#\Lambda\,\delta_p+r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)\le\frac{\mathrm{loss}_D(p)}m+\#(\mathrm{Tops}\cap\mathrm{ev})\,\frac a{x_1}. \qquad\blacksquare
```

## Formalization

```lean
lemma Data.IsMarked.sum_lowColumns_le (hj : j < D.m) [PadicPlace p] (H :
  IsMarked Λ) : #Λ * D.deltaP p + D.ceilLogM p * ∑ σ
  ∈ evenPlaces Λ, D.lowColumns j σ ≤ D.loss p / D.m + #(D.tops ∩ evenPlaces Λ) * (D.a / D.x₁) :=
```
