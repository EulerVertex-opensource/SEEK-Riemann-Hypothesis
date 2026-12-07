---
type: lemma
title: "Lower bound for the jet exponent by the gain and the collision sum"
status: draft
source:
  kind: note
depends_on: [grh_card_infinite_place_e, grh_place_class_of_thick, grh_ne_d_of_place_class_eq]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_phi, grh_is_small_nonsplit, grh_gain, grh_collision_sum, grh_tops, grh_data_a, grh_data_x1, grh_data_f, grh_data_n, grh_data_kappa, grh_boxes, grh_data_place_of_int, grh_data_loss, grh_nominal_weight, grh_local_ask, grh_forced_part, grh_is_collision, grh_data_k, grh_data_t, grh_data_h, grh_data_h2, grh_data_w, grh_data_x_2, grh_data_b, grh_data_n1, grh_tower_deg, grh_round_up, grh_parameters_c, grh_parameters_place_class]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.le_jetExponent"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "168-204"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) with prime $`d`$ and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts and group $`\Phi`$ of [infinite places](../definitions/grh_data_phi.md) of its CM field. Let $`p`$ be a prime number that is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), let $`j< m`$ be a natural number, and let $`\mathrm{ev}\subseteq\Phi`$ be a finite set. Write $`f`$ for the [number of infinite places](../definitions/grh_data_f.md), $`a`$ for the [rounded weight scale](../definitions/grh_data_a.md), $`x_1`$ for the [scale](../definitions/grh_data_x1.md) $`x_1`$, $`L=\log b`$ for the stored logarithm of the scale $`b`$, $`\mathrm{Tops}`$ for the set of [tops](../definitions/grh_tops.md), $`n_j`$ for the [rank at stage](../definitions/grh_data_n.md) $`j`$, and $`\kappa_\sigma(h)`$ for the [number of columns](../definitions/grh_data_kappa.md) of height $`h`$ at $`\sigma`$. For $`\sigma\in\Phi`$ put

```math
t(\sigma)=\sum_{\substack{h< n_{j+1}\\ h=1,\ \sigma\notin\mathrm{ev}}}\kappa_\sigma(h),\qquad r_j(\sigma)=\sum_{\substack{h< n_{j+1}\\ h\ne1}}\kappa_\sigma(h),\qquad B(\sigma)=\sum_{\substack{h< n_{j+1}\\ h\ne1}}h\,\kappa_\sigma(h),
```

and for $`e\in\mathbb N`$ and $`\sigma,\sigma'\in\Phi`$

```math
c_e(\sigma,\sigma')=\min\Bigl(\frac{t(\sigma)}{p^e},\,r_j(\sigma')+t(\sigma')\Bigr)+\frac{r_j(\sigma)}{p^e}+\min\Bigl(\frac{B(\sigma)}{p^e},\,B(\sigma')\Bigr).
```

Let $`N=|\kappa|_{< n_{j+1}}`$ be the [number of boxes](../definitions/grh_boxes.md) in the columns of height below $`n_{j+1}`$, $`\lfloor\log_pN\rfloor`$ the natural-number logarithm, $`\chi_K(p)=(p/d)`$ the Legendre symbol, $`N_K(p)=p^2`$ if $`\chi_K(p)=-1`$ and $`N_K(p)=p`$ otherwise, $`w_{\mathrm{ns}}(p)=\frac{(1+\chi_K(p)^2)/2}{N_K(p)-1}`$, and $`\sigma_{-(p^e)}`$ the [place attached to the integer](../definitions/grh_data_place_of_int.md) $`-(p^e)`$. The jet exponent is

```math
J_{p,j}(\mathrm{ev})=\Bigl(\frac1{p-1}-w_{\mathrm{ns}}(p)\Bigr)N+\frac{\chi_K(p)-1}{2}\sum_{\substack{e\le\lfloor\log_pN\rfloor\\ e\text{ odd or }p=d}}\ \sum_{\sigma\in\Phi}c_e\bigl(\sigma,\sigma_{-(p^e)}\sigma\bigr)-f\,n_{j+1}^3\bigl(\lfloor\log_pN\rfloor+1\bigr).
```

All quantities are read in $`\mathbb R`$, with division by zero equal to $`0`$. Then

```math
\frac{\mathrm{gain}(p)}{m}-C_D(p,\mathrm{ev})+\frac{1-\chi_K(p)}{2}\,\#(\mathrm{Tops}\cap\mathrm{ev})\,\frac{a}{x_1}-\frac{fL^2\,(a/p)}{m}\le J_{p,j}(\mathrm{ev}),
```

where $`\mathrm{gain}(p)`$ is the [gain](../definitions/grh_gain.md) and $`C_D(p,\mathrm{ev})`$ the [collision sum](../definitions/grh_collision_sum.md).

## Proof

**Notation.** Write $`\omega=(1-\chi_K(p))/2`$, $`\rho=w_{\mathrm{ns}}(p)`$, $`n=n_{j+1}`$, $`\lambda=\lfloor\log_pN\rfloor`$ and $`u=a/(pm)`$. For $`\sigma\in\Phi`$ write $`w(\sigma)`$ for the [nominal weight](../definitions/grh_nominal_weight.md), so $`w(\sigma)=a/x`$ if $`\sigma\in\mathrm{Thick}`$ and $`w(\sigma)=a/x_1`$ otherwise. For $`e\in\mathbb N`$ put $`\sigma_e=\sigma_{-(p^e)}\sigma`$. Call $`e`$ *live* if $`e>0`$ and ($`e`$ is odd or $`p=d`$). The [local ask](../definitions/grh_local_ask.md) is $`\mathrm{ask}(y,\sigma)=\omega\sum'_{e\text{ live}}(y/p^e-w(\sigma_e))^+`$. The [forced part](../definitions/grh_forced_part.md) is $`F(p)=\sum_\sigma\mathrm{ask}(w(\sigma),\sigma)`$, and the [gain](../definitions/grh_gain.md) is $`\mathrm{gain}(p)=m\bigl(\sum_{\tau\in\mathrm{Tops}}\mathrm{ask}(a,\tau)+kF(p)\bigr)`$, with $`k`$ the [rank](../definitions/grh_data_k.md). Write $`\mathrm{Coll}(\sigma,e)`$ for "$`(p,e)`$ gives a [collision](../definitions/grh_is_collision.md) at $`\sigma`$ outside $`\mathrm{ev}`$", so that $`C=C_D(p,\mathrm{ev})=\sum_\sigma\sum'_e[\mathrm{Coll}(\sigma,e)]\,a/p^e`$. Here $`[S]`$ is $`1`$ if $`S`$ holds and $`0`$ otherwise. All computations are in $`\mathbb R`$.

**Step 1 (magnitudes).** Put $`X=\log x`$, $`Y=\log x_1`$ and $`L=\log b`$, the stored logarithms of the [scale](../definitions/grh_data_x_2.md) $`x`$, the [scale](../definitions/grh_data_x1.md) $`x_1`$ and the [scale](../definitions/grh_data_b.md) $`b`$. Write $`\mathsf h`$ for the [gap](../definitions/grh_data_h.md).

*Claim 1.* (i) $`c\ge\max(N_0,d)`$, $`X\ge10^{18}`$, $`Y\ge10^6X`$, $`L\ge10^{12}X`$, and $`x\le x_1`$. (ii) $`e^{X/2}\le m\le2e^{X/2}`$ and $`2\le e^{5X}\le r\le3e^{5X}`$. (iii) $`1\le N_1\le e^{12X}`$ and $`f\le N_1`$. (iv) For every real $`y\ge0`$, the [rounding up](../definitions/grh_round_up.md) $`R(y)=N_1\lceil y/N_1\rceil`$ satisfies $`y\le R(y)\le y+N_1`$. In particular $`0< e^{X+L}=xb\le a\le2e^{X+L}`$. (v) $`2\le k\le e^{6X}`$ and $`1< k< n\le e^{6X}`$. (vi) $`\mathsf h,h_2\le e^{41X}`$ and $`\lfloor(k+t+1)/2\rfloor\le h_2`$. (vii) $`0\le a/x_1\le w(\sigma)\le a/x\le2e^L`$ for every $`\sigma`$.

*Proof.* (i) $`N_0\mid2(d+1)`$ with $`2(d+1)>0`$ gives $`N_0\ne0`$, so $`18480\mid N_0`$ gives $`N_0\ge18480`$. In the [parameter constant](../definitions/grh_parameters_c.md) $`c`$, the witness $`C_P`$ is a natural number chosen from the [jet-conjugate generator theorem](grh_exists_is_jet_conjugate_generator.md), and the absolute values and the sum of absolute values are $`\ge0`$. So $`c\ge2d+6+N_0\ge\max(N_0,d)`$. The scale conditions of [admissible data](../definitions/grh_data_2.md) give $`\log L\ge10^{12}c>0`$, $`X\ge100\log L\ge10^{14}c\ge10^{18}`$, $`Y\ge10^6X>0`$ and $`L\ge10^6Y\ge10^{12}X`$. Hence $`x=e^X\le e^Y=x_1`$.

(ii) These are the size conditions on $`m`$ and $`r`$, together with $`e^{5X}\ge2`$.

(iii) By the power condition, $`m=2^{\epsilon+1}`$ and $`s=22(\epsilon+1)`$ for some $`\epsilon\in\mathbb N`$. So $`s\ge22`$ and $`2^s=m^{22}\le2^{22}e^{11X}`$. Since $`s\ge1`$, $`3^{\lfloor\log_3s\rfloor}\le s\le32X`$, and $`N_0\le c\le X`$ by (i). Hence $`N_1=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s\le243\cdot32\cdot2^{22}X^2e^{11X}\le e^{25}X^2e^{11X}\le e^{12X}`$, using $`243\cdot32\cdot2^{22}< e^{25}`$, $`X^2\le e^{X/2}`$ and $`25\le X/2`$. Clearly $`N_1\ge1`$. By [the count of infinite places](grh_card_infinite_place_e.md), $`f=\#\Phi=t_s\varphi(N_0)\le t_sN_0=N_1`$.

(iv) Since $`N_1>0`$ and $`y/N_1\ge0`$, the natural ceiling $`\lceil y/N_1\rceil`$ lies in $`[y/N_1,y/N_1+1)`$. Multiplying by $`N_1`$ gives the bounds. By the definition of $`a`$ [↗](../definitions/grh_data_a.md), $`a=R(xb)`$, so $`xb\le a\le e^{X+L}+e^{12X}\le2e^{X+L}`$.

(v) $`r+1-m\ge e^{5X}+1-2e^{X/2}\ge2`$. So $`k=r+1-m\in[2,r+1]`$, and $`r+1\le4e^{5X}\le e^{6X}`$. The rank $`n_i=k+i(t+1)`$ with $`t=5r`$ is nondecreasing in $`i`$, and $`j+1\le m`$. Hence $`n\le n_m=k+m(5r+1)\le4e^{5X}+2e^{X/2}\cdot16e^{5X}\le36e^{11X/2}\le e^{6X}`$. Also $`n\ge k+t+1>k\ge2`$.

(vi) $`h_2=r^8\le3^8e^{40X}`$ and $`\mathsf h=2h_2\le2\cdot3^8e^{40X}\le e^{41X}`$. Further $`\lfloor(k+t+1)/2\rfloor\le(r+1+5r+1)/2=3r+1\le r^8=h_2`$, since $`r\ge2`$.

(vii) This follows from $`x\le x_1`$ and $`0< a\le2e^{X+L}`$. $`\square`$

**Step 2 (columns).** Recall $`t(\sigma),r_j(\sigma),B(\sigma)`$ from the statement, and write $`\kappa_\sigma(h)`$ for the [number of columns](../definitions/grh_data_kappa.md).

*Claim 2.* For every $`\sigma\in\Phi`$: (a) $`k\,w(\sigma)\le B(\sigma)\le k\,w(\sigma)+x^{60}`$; (b) $`r_j(\sigma)\le w(\sigma)+x^{60}`$; (c) $`t(\sigma)=a\,[\sigma\in\mathrm{Tops}\setminus\mathrm{ev}]`$; (d) $`N=\#\mathrm{Tops}\cdot a+\sum_{\sigma\in\Phi}B(\sigma)`$.

*Proof.* Put $`w=w(\sigma)`$. By the definition of the [weight](../definitions/grh_data_w.md) at $`j=1`$, $`w_1(\sigma)=b_i+\mathsf h+h_2`$ with $`b_1=R(a/x)`$ (thick) or $`b_2=R(a/x_1)`$ (nonthick). So $`w_1(\sigma)=R(w)+\mathsf h+h_2`$, and Claim 1(iv) gives $`w\le R(w)\le w+N_1`$.

(a, lower bound) Each summand $`h\,\kappa_\sigma(h)`$ of $`B(\sigma)`$ is $`\ge0`$, and $`h=k`$ occurs since $`k\ne1`$ and $`k< n`$ (Claim 1(v)). So $`B(\sigma)\ge k\,\kappa_\sigma(k)`$. By the case $`q\ne1`$, $`q=k`$ of the definition, $`\kappa_\sigma(k)=w_1(\sigma)\mathbin{\dot{-}}\lfloor(k+t+1)/2\rfloor`$. By Claim 1(vi), $`w_1(\sigma)\ge h_2\ge\lfloor(k+t+1)/2\rfloor`$. Hence $`\kappa_\sigma(k)\ge w_1(\sigma)-h_2=R(w)+\mathsf h\ge w`$, and so $`B(\sigma)\ge kw`$.

(Upper bounds) For $`h\ne1`$ the definition gives $`\kappa_\sigma(h)\le w_1(\sigma)[h=k]+\mathsf h`$. The three cases give $`w_1\mathbin{\dot{-}}(\cdot)\le w_1`$, $`\mathsf h\mathbin{\dot{-}}(t+1)\le\mathsf h`$ and $`0`$. Summing over $`h< n`$, $`h\ne1`$, the term $`h=k`$ appears at most once. This gives $`r_j(\sigma)\le w_1(\sigma)+n\mathsf h`$ and $`B(\sigma)\le k\,w_1(\sigma)+\mathsf h\sum_{h< n}h\le k\,w_1(\sigma)+\mathsf hn^2`$. Now $`w_1(\sigma)\le w+N_1+\mathsf h+h_2\le w+3e^{41X}`$ by Claim 1(iii),(vi). Claim 1(v) then gives $`r_j(\sigma)\le w+3e^{41X}+e^{47X}\le w+e^{60X}`$ and $`B(\sigma)\le kw+3e^{47X}+e^{53X}\le kw+e^{60X}`$. Finally $`e^{60X}=x^{60}`$.

(c) Since $`1< n`$, the only term of $`t(\sigma)`$ is $`h=1`$, which gives $`[\sigma\notin\mathrm{ev}]\kappa_\sigma(1)`$. Also $`\kappa_\sigma(1)=a[\sigma\in\mathrm{Tops}]`$.

(d) By the definition of the [number of boxes](../definitions/grh_boxes.md), $`N=\sum_\sigma\sum_{h< n}h\,\kappa_\sigma(h)=\sum_\sigma\bigl(\kappa_\sigma(1)+B(\sigma)\bigr)`$, splitting off $`h=1< n`$. Then apply $`\kappa_\sigma(1)=a[\sigma\in\mathrm{Tops}]`$. $`\square`$

**Step 3 (the unit $`u`$).** *Claim 3.* (a) $`u>0`$ and $`x^{60}\le u`$. (b) $`n^3\le u`$. (c) For every $`\sigma`$ and every $`\ell\ge1`$, $`r_j(\sigma)/p^\ell\le u`$. (d) If $`p=d`$, then $`r_j(\sigma)\le u`$ for every $`\sigma`$, and $`B(\sigma)\le u`$ for every $`\sigma\notin\mathrm{Thick}`$. (e) $`5\lambda+5\le L^2`$.

*Proof.* (a) $`a>0`$, $`p\ge2`$ and $`m\ge1`$, so $`u>0`$. Since $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), $`p< x_1=e^Y`$. So $`u\ge e^{X+L}/(e^Y\cdot2e^{X/2})\ge e^{L-Y-1}\ge e^{60X}`$, because $`L-Y-1\ge(10^6-1)Y-1\ge60X`$.

(b) $`n^3\le e^{18X}\le x^{60}\le u`$ by Claim 1(v) and (a).

(c) By Claim 1(vii) and $`60X\le L`$, $`w(\sigma)+x^{60}\le2e^L+e^{60X}\le3e^L`$. Also $`a/m\ge e^{X+L}/(2e^{X/2})=e^{L+X/2}/2\ge3e^L`$. With Claim 2(b) and $`p^\ell\ge p`$, this gives $`r_j(\sigma)/p^\ell\le(w(\sigma)+x^{60})/p\le(a/m)/p=u`$.

(d) Now $`d\le c\le X`$, so $`u=a/(dm)\ge e^{L+X/2}/(2X)\ge3e^L`$, since $`e^{X/2}\ge6X`$. Hence $`r_j(\sigma)\le w(\sigma)+x^{60}\le3e^L\le u`$. For $`\sigma\notin\mathrm{Thick}`$, $`w(\sigma)=a/x_1`$, so $`k\,w(\sigma)\le e^{6X}\cdot2e^{X+L-Y}\le e^L`$ because $`Y\ge7X+1`$. Then Claim 2(a) gives $`B(\sigma)\le e^L+e^{60X}\le2e^L\le u`$.

(e) By Claim 2(a) and Claim 1(v),(vii), $`B(\sigma)\le e^{6X}\cdot2e^L+e^{60X}\le3e^{L+6X}`$. By Claim 2(d), $`\#\mathrm{Tops}\le f`$ and Claim 1(iii),(iv), $`N\le f\bigl(a+\max_\sigma B(\sigma)\bigr)\le e^{12X}(2e^{X+L}+3e^{L+6X})\le5e^{L+18X}\le e^{2L}`$. If $`N=0`$, then $`\lambda=0`$. Otherwise $`p^\lambda\le N`$, so $`\lambda\log p\le\log N\le2L`$. Since $`\log p\ge\log2\ge1/2`$, this gives $`\lambda\le4L`$. Hence $`5\lambda+5\le20L+5\le L^2`$, as $`L\ge21`$. $`\square`$

**Step 4 (the character and the series).** *Claim 4.* (a) Either $`p\ne d`$, $`\chi_K(p)=-1`$, $`\omega=1`$, $`\rho=1/(p^2-1)`$, and live means odd; or $`p=d`$, $`\chi_K(p)=0`$, $`\omega=1/2`$, $`\rho=1/(2(p-1))`$, and live means $`e\ge1`$. (b) $`\omega\sum_{e\text{ live}}p^{-e}=\frac1{p-1}-\rho`$. (c) For every $`y\in\mathbb R`$ and $`\sigma`$, the family $`\beta^y_e(\sigma)=[e\text{ live}](y/p^e-w(\sigma_e))^+`$ satisfies $`0\le\beta^y_e(\sigma)\le|y|p^{-e}`$, so it is absolutely summable and $`\mathrm{ask}(y,\sigma)=\omega\sum_e\beta^y_e(\sigma)`$. The family $`[\mathrm{Coll}(\sigma,e)]a/p^e`$ is summable, with nonnegative sum.

*Proof.* (a) The Legendre symbol $`(p/d)`$ takes values in $`\{-1,0,1\}`$, and it vanishes exactly when $`d\mid p`$, that is, $`p=d`$ since both are prime. As $`\chi_K(p)\ne1`$, the two cases follow, with $`N_K(p)=p^2`$, respectively $`N_K(p)=p`$, in $`w_{\mathrm{ns}}(p)=\frac{(1+\chi_K(p)^2)/2}{N_K(p)-1}`$. (b) In the first case $`\sum_{i\ge0}p^{-(2i+1)}=p/(p^2-1)=\frac1{p-1}-\frac1{p^2-1}`$. In the second case $`\frac12\sum_{e\ge1}p^{-e}=\frac1{2(p-1)}=\frac1{p-1}-\frac1{2(p-1)}`$. (c) Since $`w\ge0`$ (Claim 1(vii)), the bound holds. Domination by the convergent geometric series $`|y|\sum p^{-e}`$ gives absolute summability, so the series in the definition of the ask is a genuine sum. The collision family is the same with $`0\le[\mathrm{Coll}]a/p^e\le a\,p^{-e}`$. $`\square`$

**Step 5 (termwise comparison).** Fix $`\sigma\in\Phi`$. For $`e\in\mathbb N`$ write $`q=p^e`$, $`\sigma'=\sigma_e`$, $`w=w(\sigma)`$, $`w'=w(\sigma')`$, $`t,r,B`$ for $`t(\sigma),r_j(\sigma),B(\sigma)`$, and $`t',r',B'`$ for the same at $`\sigma'`$. Then $`c_e=c_e(\sigma,\sigma')=M+r/q+\min(B/q,B')`$ with $`M=\min(t/q,\,r'+t')`$, and all of $`t,r,B,t',r',B'`$ are $`\ge0`$. Define

```math
\mathrm{LHS}_e=[e\le\lambda]\bigl([e\text{ odd or }p=d]\,c_e-4u\bigr)+[\sigma\in\mathrm{Tops}]\,\beta^a_e(\sigma)+k\,\beta^{w}_e(\sigma)+[e=1][\sigma\in\mathrm{Tops}\cap\mathrm{ev}]\frac{a}{x_1},
```

```math
\mathrm{RHS}_e=[e\text{ live}]\frac{\kappa_\sigma(1)+B}{q}+[\mathrm{Coll}(\sigma,e)]\frac aq.
```

*Claim 5.* $`\mathrm{LHS}_e\le\mathrm{RHS}_e`$ for every $`e\in\mathbb N`$.

*Proof.* *Case 1: $`e`$ is not live, and neither $`e`$ is odd nor $`p=d`$.* Then $`e\ne1`$, the $`\beta`$ terms vanish, and $`\mathrm{Coll}(\sigma,e)`$ fails (a collision requires $`e`$ live). So $`\mathrm{LHS}_e=-4u[e\le\lambda]\le0=\mathrm{RHS}_e`$.

*Case 2: $`e`$ is not live, but $`e`$ is odd or $`p=d`$.* An odd $`e`$ is $`\ge1`$ and hence live, so here $`e=0`$ and $`p=d`$. Then $`q=1`$, $`\sigma'=\sigma_{-1}\sigma`$, $`e=0\le\lambda`$, $`\mathrm{RHS}_0=0`$ and $`\mathrm{LHS}_0=c_0-4u`$. Since $`p=d`$, [the place-class lemma](grh_ne_d_of_place_class_eq.md) (applied to $`\sigma`$ with $`e=0`$) gives $`\mathrm{cyc}_{N_0}(\sigma')\ne\mathrm{cyc}_{N_0}(\sigma)`$. Hence $`\sigma,\sigma'`$ are not both thick, since thick places have class $`-1`$ by [the class of thick places](grh_place_class_of_thick.md). Nor are they both [tops](../definitions/grh_tops.md), which have class $`1`$. By Claim 3(d), $`r\le u`$. Also $`\min(B,B')\le u`$, because one of $`\sigma,\sigma'`$ is nonthick. If $`\sigma\in\mathrm{Tops}\setminus\mathrm{ev}`$, then $`\sigma'\notin\mathrm{Tops}`$, so $`t'=0`$ by Claim 2(c) and $`M\le r'\le u`$. Otherwise $`t=0`$ and $`M=\min(0,r'+t')=0`$. So $`c_0\le3u`$ and $`\mathrm{LHS}_0\le-u<0=\mathrm{RHS}_0`$.

*Case 3: $`e`$ is live.* Then $`e\ge1`$, $`q\ge p`$, and $`e`$ is odd or $`p=d`$. We use the following bounds.
- (P1) $`r/q\le u`$, by Claim 3(c).
- (P2) $`\min(B/q,B')+k(w/q-w')^+\le B/q+u`$. If $`w/q\le w'`$, the second term is $`0`$ and $`\min\le B/q`$. Otherwise, Claim 2(a) and Claim 3(a) give $`B'\le kw'+u`$. So the left side is at most $`kw'+u+kw/q-kw'=kw/q+u\le B/q+u`$, again by Claim 2(a).
- (P3) $`[\sigma\in\mathrm{Tops}](a/q-w')^++[e=1][\sigma\in\mathrm{Tops}\cap\mathrm{ev}]\,a/x_1\le[\sigma\in\mathrm{Tops}]\,a/q`$. If $`\sigma\notin\mathrm{Tops}`$, both terms vanish. If the second term vanishes, use $`(a/q-w')^+\le a/q`$, which holds as $`w'\ge0`$. If $`e=1`$ and $`\sigma\in\mathrm{Tops}\cap\mathrm{ev}`$, then $`q=p< x_1`$ gives $`a/x_1\le a/q`$, and $`w'\ge a/x_1`$ by Claim 1(vii). Then $`(a/q-w')^++a/x_1=\max(a/q-w'+a/x_1,\,a/x_1)\le a/q`$.
- (P4) $`k(w/q-w')^+\le kw/q\le B/q`$.

Recall $`\kappa_\sigma(1)=a[\sigma\in\mathrm{Tops}]`$.

*Case 3a: $`e>\lambda`$.* By (P3) and (P4), $`\mathrm{LHS}_e\le[\sigma\in\mathrm{Tops}]a/q+B/q\le\mathrm{RHS}_e`$.

*Case 3b: $`e\le\lambda`$.* Then $`\mathrm{LHS}_e=c_e-4u+[\sigma\in\mathrm{Tops}](a/q-w')^++k(w/q-w')^++[e=1][\sigma\in\mathrm{Tops}\cap\mathrm{ev}]a/x_1`$. First we show (P5):

```math
M+[\sigma\in\mathrm{Tops}](a/q-w')^++[e=1][\sigma\in\mathrm{Tops}\cap\mathrm{ev}]\frac a{x_1}\le[\sigma\in\mathrm{Tops}]\frac aq+[\mathrm{Coll}(\sigma,e)]\frac aq+u.
```

If $`\sigma\notin\mathrm{Tops}\setminus\mathrm{ev}`$, then $`t=0`$ by Claim 2(c), so $`M=0`$, and (P3) gives (P5). If $`\sigma\in\mathrm{Tops}\setminus\mathrm{ev}`$, then the last term on the left vanishes, $`t=a`$ and $`M\le a/q`$. If moreover $`\sigma'\in\mathrm{Tops}\setminus\mathrm{ev}`$, then $`\mathrm{Coll}(\sigma,e)`$ holds, since $`e`$ is live and both places lie in $`\mathrm{Tops}\setminus\mathrm{ev}`$. So the left side is at most $`a/q+a/q`$. If $`\sigma'\notin\mathrm{Tops}\setminus\mathrm{ev}`$, then $`t'=0`$ and $`M\le\min(a/q,r')`$. When $`a/q\le w'`$, the left side is at most $`a/q`$. When $`a/q>w'`$, it is at most $`r'+a/q-w'\le a/q+x^{60}\le a/q+u`$, by Claim 2(b) and Claim 3(a). This proves (P5).

Adding (P5), (P1) and (P2):

```math
\mathrm{LHS}_e\le[\sigma\in\mathrm{Tops}]\frac aq+[\mathrm{Coll}(\sigma,e)]\frac aq+u+u+\frac Bq+u-4u=\mathrm{RHS}_e-u\le\mathrm{RHS}_e. \qquad\square
```

**Step 6 (summation).** For fixed $`\sigma`$, both families $`(\mathrm{LHS}_e)_e`$ and $`(\mathrm{RHS}_e)_e`$ are summable. The first term of $`\mathrm{LHS}_e`$ is supported on $`e\le\lambda`$, the last on $`e=1`$, and the others are summable by Claim 4(c). $`\mathrm{RHS}_e`$ is summable by Claim 4(b),(c). So Claim 5 and comparison of convergent series give $`\sum_e\mathrm{LHS}_e\le\sum_e\mathrm{RHS}_e`$. By Claim 4, after multiplying by $`\omega>0`$, this reads

```math
\omega\!\!\sum_{\substack{e\le\lambda\\ e\text{ odd or }p=d}}\!\!c_e(\sigma,\sigma_e)-4\omega u(\lambda+1)+[\sigma\in\mathrm{Tops}]\mathrm{ask}(a,\sigma)+k\mathrm{ask}(w(\sigma),\sigma)+\omega[\sigma\in\mathrm{Tops}\cap\mathrm{ev}]\frac a{x_1}
\le\Bigl(\frac1{p-1}-\rho\Bigr)\bigl(\kappa_\sigma(1)+B(\sigma)\bigr)+\omega\sum_e[\mathrm{Coll}(\sigma,e)]\frac a{p^e}.
```

Sum over the $`f=\#\Phi`$ places $`\sigma`$. Put $`\Sigma_c=\sum_{e\le\lambda,\ e\text{ odd or }p=d}\sum_\sigma c_e(\sigma,\sigma_e)`$. The ask terms give $`\sum_{\tau\in\mathrm{Tops}}\mathrm{ask}(a,\tau)+kF(p)=\mathrm{gain}(p)/m`$, since $`m>0`$. Claim 2(d) gives $`\sum_\sigma(\kappa_\sigma(1)+B(\sigma))=N`$. Hence

```math
\frac{\mathrm{gain}(p)}m+\omega\,\#(\mathrm{Tops}\cap\mathrm{ev})\frac a{x_1}\le\Bigl(\frac1{p-1}-\rho\Bigr)N-\omega\Sigma_c+4\omega fu(\lambda+1)+\omega C.\qquad(\star)
```

**Step 7 (conclusion).** Since $`(\chi_K(p)-1)/2=-\omega`$, the jet exponent is $`J_{p,j}(\mathrm{ev})=\bigl(\frac1{p-1}-\rho\bigr)N-\omega\Sigma_c-fn^3(\lambda+1)`$. The statement writes $`(1-\chi_K(p))/2=\omega`$ and $`fL^2(a/p)/m=fL^2u`$. By $`(\star)`$,

```math
\frac{\mathrm{gain}(p)}m-C+\omega\,\#(\mathrm{Tops}\cap\mathrm{ev})\frac a{x_1}-fL^2u\le J_{p,j}(\mathrm{ev})+\bigl[fn^3(\lambda+1)+4\omega fu(\lambda+1)-fL^2u\bigr]+(\omega-1)C.
```

Here $`(\omega-1)C\le0`$, because $`\omega\le1`$ and $`C\ge0`$ by Claim 4(c). Since $`f\ge0`$ and $`\lambda+1>0`$, Claim 3(b) gives $`fn^3(\lambda+1)\le fu(\lambda+1)`$, and $`\omega\le1`$ gives $`4\omega fu(\lambda+1)\le4fu(\lambda+1)`$. So the bracket is at most $`fu(5\lambda+5-L^2)\le0`$ by Claim 3(e), using $`fu\ge0`$. This is the asserted inequality. $`\blacksquare`$

## Formalization

```lean
lemma Data.le_jetExponent (hj : j < D.m) (H : D.IsSmallNonsplit p) ev :
  D.gain p / D.m - D.collisionSum p ev + (1 - chiK P.d p) / 2 * #(D.tops ∩ ev) * (D.a / D.x₁) -
  D.f * D.logB ^ 2 * (D.a / p) / D.m ≤ D.jetExponent p j ev :=
```
