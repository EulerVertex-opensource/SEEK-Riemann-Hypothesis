---
type: lemma
title: "A peaked Bessel function yields a cut pair"
status: draft
source:
  kind: note
depends_on: [grh_formal_degree_pos, grh_gap_integral_tail_le, grh_norm_ds_coeff_le_pow, grh_is_idempotent_kernel_psi_in_frame, grh_measure_preserving_haar_u, grh_lintegral_decay_le, grh_bessel_size_bessel_s_mul, grh_mem_unitri_group_of_mem_bessel_u, grh_to_bessel_h_mem, grh_mem_unitri_group_of_mem_floor_group, grh_exists_bessel_u_mul_to_bessel_h, grh_continuous_convolve, grh_lintegral_unfold_bessel_graph_measure, grh_bessel_graph_measure_is_mul_right_invariant, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u, grh_continuous_bessel_size]
uses_definitions: [grh_shape_2, grh_shape_r, grh_shape_n, grh_frame_2, grh_hc_param_2, grh_has_large_gap, grh_has_peak_at, grh_bessel_size, grh_formal_degree, grh_psi_in_frame, grh_is_cut_pair, grh_haar_u, grh_bessel_graph, grh_bessel_graph_measure, grh_bessel_quot_measure, grh_frame_equiv_2, grh_bessel_u, grh_embed_h, grh_is_bessel_function, grh_wave, grh_shape_j1, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HasPeakAt.exists_cut_isCutPair"
  module: "New.RealPlace.BesselCut"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/BesselCut.lean"
  lines: "72-157"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md) with [rank](../definitions/grh_shape_r.md) $`r`$ and [number of frame vectors](../definitions/grh_shape_n.md) $`n=\varrho+1`$, let $`G_1`$ be its complex unitary group, let $`\varepsilon`$ be a sign function on the basis index set, and fix a [unitary sign frame](../definitions/grh_frame_2.md) $`p`$ for $`(\mathfrak s,\varepsilon)`$. Let $`I`$ be a finite index set and $`\pi\colon U(1_\kappa)\to U(\mathbb C^I)`$ a group homomorphism. Let $`A,L\in\mathbb N`$ and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that [has a large gap](../definitions/grh_has_large_gap.md) relative to $`A`$, with $`|l_a|\le L`$ for every index $`a`$. Let $`f\in\mathbb N`$ with $`f\ge1`$, $`m\in\mathbb N`$, $`b\in\mathbb R`$, $`x\in G_1`$, and let $`Y\colon G_1\to\mathbb C^I`$ [have a peak](../definitions/grh_has_peak_at.md) at $`x`$ with constant $`b^m`$ (for $`l`$ and $`\pi`$). Assume

```math
\lVert x\rVert_{\mathsf S}\le b^{5n},\qquad 2000\le b,\qquad m+99r^2\le r^3,\qquad r+L+1\le b^4,\qquad 3r^3f\le A,
```

where $`\lVert x\rVert_{\mathsf S}`$ is the [Bessel size](../definitions/grh_bessel_size.md). Then there are continuous maps $`F,V\colon G_1\to\mathbb C^I`$ such that $`F`$ is reproduced by convolution with $`\deg_\lambda\psi_l^p`$,

```math
F*\bigl(\deg_\lambda\,\psi_l^p\bigr)=F,
```

where $`\deg_\lambda`$ is the [formal degree](../definitions/grh_formal_degree.md) and $`\psi_l^p`$ the [discrete-series coefficient in the frame](../definitions/grh_psi_in_frame.md) $`p`$, and such that $`(F,V)`$ is a [cut pair](../definitions/grh_is_cut_pair.md) for $`(b,f,\pi)`$, with $`F`$ as the full and $`V`$ as the cut function.

## Proof

**Notation.** Write $`\mathcal B`$ for the basis index set, so $`|\mathcal B|=r`$. Write $`\mathrm{vol}`$ for the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_{J_1}`$ on $`G_1`$, which is the measure used in the convolution. Write $`\nu=\nu_{\mathfrak s}`$ for the [Bessel graph measure](../definitions/grh_bessel_graph_measure.md) on the [Bessel graph](../definitions/grh_bessel_graph.md) $`\mathrm{Gr}=\mathrm{Gr}_{\mathfrak s}`$, and $`d\dot g`$ for the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md). For $`s=(g,h)\in\mathrm{Gr}`$ put $`g_s=g`$. Norms of group elements are operator norms of the underlying matrices, and $`\int^-`$ denotes an extended nonnegative integral. Let $`\pi_p(g)=p^{-1}gp`$ be the [frame isomorphism](../definitions/grh_frame_equiv_2.md) $`G_1\to U(J_\varepsilon)`$, where $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, and put $`e=\deg_\lambda\psi_l^p`$, so that $`\psi_l^p=\psi_\lambda\circ\pi_p`$. Set

```math
M=8r^2+1,\quad R=b^{6n+2},\quad C=16^M,\quad B=\{g\in G_1:\|g-1\|\le1\},\quad \omega_c(g)=\Bigl(\frac{2}{\|g\|}\Bigr)^{c},\quad \varphi=\omega_{2M}.
```

For $`y\in G_1`$ and $`s\in\mathrm{Gr}`$ put $`t_s(y)=x^{-1}g_sy`$ and

```math
\Phi(y)=\int^-_{\mathrm{Gr}}\varphi\bigl(t_s(y)\bigr)\,d\nu(s).
```

Since $`b\ge2000>0`$, the peak constant satisfies $`\max(b^m,0)=b^m`$.

**Step 0 (elementary facts).**

(a) *Numerics.* From $`b\ge2000`$ we get $`b\ge16\ge8\ge4\ge2\ge1`$. The basis contains $`z`$, so $`r\ge1`$. Then $`99r^2\le m+99r^2\le r^3`$ gives $`r\ge99`$.

(b) *Norms.* $`J_1`$ and $`J_\varepsilon`$ are Hermitian with square $`1`$, hence unitary of norm $`1`$. For $`g\in U(J)`$ with $`J\in\{J_1,J_\varepsilon\}`$, $`J=g^*Jg`$ gives $`1\le\|g\|^2`$, so $`\|g\|\ge1`$. Moreover $`g^{-1}=Jg^*J`$, so $`\|g^{-1}\|=\|g^*\|=\|g\|`$. The [frame](../definitions/grh_frame_2.md) $`p`$ is unitary, so $`\|\pi_p(g)\|=\|g\|`$. In particular every $`\omega_c(g)`$ with $`c\ge0`$ is a real number in $`(0,2^c]`$.

(c) *Haar measure.* The [split Gram matrix](../definitions/grh_shape_j1.md) $`J_1`$ interchanges the two vectors of each hyperbolic pair and acts on the middle block by $`\mathrm{diag}(I_\kappa,-1)`$. Thus $`J_1^*=J_1`$ and $`J_1^2=1`$. By [part 1 of the Cayley-chart measure facts](grh_compact_dual_haar_measure.md), the designated volume on $`G_1=U(J_1)`$ is $`\mu_{J_1}`$. By [the Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md), this volume is left invariant, positive on nonempty open sets and finite on compact sets. For $`y\in G_1`$, right multiplication by $`y`$ is a bijection and $`y^*J_1y=J_1`$, so [Haar measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with $`(a,b,\text{scalar})=(1,y,1)`$ gives right invariance. Applied with $`(p^{-1},p,1)`$, using $`p^*J_1p=J_\varepsilon`$, it shows that $`\pi_p`$ carries $`\mathrm{vol}`$ to $`\mu_{J_\varepsilon}`$. The equation $`g^*J_1g=J_1`$ defines a closed set of matrices and forces $`g`$ to be invertible. Thus $`G_1`$ is closed in finite-dimensional matrix space, hence locally compact and Polish. Every point therefore has a compact neighborhood of finite volume. The locally finite Borel measure $`\mathrm{vol}`$ on this locally compact Polish space is Radon. Its intersection $`B`$ with the closed unit ball about $`1`$ is compact, and $`B`$ contains the nonempty relatively open set $`\{g\in G_1:\|g-1\|<1\}`$. The two Haar measure bounds therefore give $`0<\mathrm{vol}(B)<\infty`$.

(d) *Bessel subgroup.* The Bessel subgroup is $`\mathsf S=Q_n`$. The [Bessel unipotent group](../definitions/grh_bessel_u.md) satisfies $`\mathsf U\subseteq\mathsf S`$, by [membership of the unipotent group in the unitriangular groups](grh_mem_unitri_group_of_mem_bessel_u.md) with $`l=n`$. For $`h\in U(\kappa)`$, the [embedded element](../definitions/grh_embed_h.md) $`\iota(h)`$ fixes every $`e_j,e_j^*`$ and $`z`$, by [membership of the block embedding in the Bessel subgroup](grh_to_bessel_h_mem.md) $`\mathsf H`$. So it lies in the floor group $`H_n`$, and hence $`\iota(h)\in Q_n=\mathsf S`$ by [the floor group lies in the unitriangular group](grh_mem_unitri_group_of_mem_floor_group.md). For $`s=(g,h)\in\mathrm{Gr}`$, the factorization $`g=\iota(h)\cdot\iota(h)^{-1}g`$ writes $`g`$ as a product of two elements of $`\mathsf S`$, so $`g_s\in\mathsf S`$.

(e) *Norm invariance of Bessel functions.* Let $`W`$ be a [Bessel function](../definitions/grh_is_bessel_function.md) for $`\pi`$, let $`s\in\mathsf S`$ and let $`y\in G_1`$. By [the decomposition of the Bessel subgroup](grh_exists_bessel_u_mul_to_bessel_h.md), we can write $`s=u\,\iota(h)`$ with $`u\in\mathsf U`$ and $`h\in U(\kappa)`$. That lemma applies over $`\mathbb C`$ with trace-one element $`\tfrac12`$ and $`N=1`$, and $`J_1`$ is Hermitian and invertible. Then $`W(sy)=\mathrm{wave}(\sigma(u))\,\pi(h)W(y)`$. Here $`|\mathrm{wave}(\sigma(u))|=1`$ by definition of [wave](../definitions/grh_wave.md), and $`\pi(h)`$ is unitary. Hence $`\|W(sy)\|=\|W(y)\|`$.

(f) *Bessel size.* Every term $`\|sy\|+1`$ in the infimum is at least $`2`$, so $`\lVert y\rVert_{\mathsf S}\ge1`$. For $`x',y'\in G_1`$ and $`s\in\mathsf S`$, we have $`\|x'^{-1}y'\|\ge1`$ by (b). Therefore

```math
\lVert y'\rVert_{\mathsf S}\le\|sx'\,x'^{-1}y'\|+1\le\|sx'\|\,\|x'^{-1}y'\|+\|x'^{-1}y'\|=(\|sx'\|+1)\,\|x'^{-1}y'\|.
```

Taking the infimum over $`s`$ gives $`\lVert y'\rVert_{\mathsf S}\le\|x'^{-1}y'\|\,\lVert x'\rVert_{\mathsf S}`$. Applying this in both directions gives $`\lVert y\rVert_{\mathsf S}/\|y'^{-1}y\|\le\lVert y'\rVert_{\mathsf S}\le\|y^{-1}y'\|\,\lVert y\rVert_{\mathsf S}`$. Both norms tend to $`1`$ as $`y'\to y`$, so $`y\mapsto\lVert y\rVert_{\mathsf S}`$ is continuous.

(g) *Coefficient decay.* $`l`$ has gap $`500r^3+A`$ in the sense of [large gap](../definitions/grh_has_large_gap.md), and $`\mathcal B\neq\emptyset`$. Let $`k\in\mathbb N`$ with $`k\le A`$. Then $`2M+k\le18r^2+A\le500r^3+A`$, so [the operator-norm decay of the coefficient](grh_norm_ds_coeff_le_pow.md), applied at $`\pi_p(g)`$ together with (b), gives $`|\psi_l^p(g)|\le\omega_{2M+k}(g)`$ for all $`g\in G_1`$.

(h) *Kernel.* $`\deg_\lambda>0`$ by [positivity of the formal degree](grh_formal_degree_pos.md). By [idempotence of the framed kernel](grh_is_idempotent_kernel_psi_in_frame.md), $`e`$ is continuous and integrable on $`G_1`$.

**Step 1 (mass of $`\varphi`$).** We claim

```math
\deg_\lambda\Bigl(\int^-_{G_1}\varphi\,d\mathrm{vol}\Bigr)C^2\le b^{99r^2}.
```

By (b) and (c), $`\int^-_{G_1}\varphi\,d\mathrm{vol}=\int^-_{G_1}\omega_{2M}(\pi_p g)\,d\mathrm{vol}(g)=\int^-_{U(J_\varepsilon)}\omega_{2M}\,d\mu_{J_\varepsilon}`$. Here $`2M>8r^2`$. By [the tail integral bound](grh_gap_integral_tail_le.md), applied with the nonempty index set $`\mathcal B`$, gap parameter $`A`$ and bound $`L`$, the function $`\deg_\lambda\omega_{2M}`$ is integrable on $`U(J_\varepsilon)`$ with integral at most $`8(2000(r+L+1)^6)^{2r^2}2^{2M}`$. For a nonnegative integrable function the lower integral equals the Bochner integral, so $`\deg_\lambda\int^-\varphi`$ obeys the same bound. Multiplying by $`C^2=16^{2M}`$ and using $`8\le b`$, $`2000\le b`$, $`r+L+1\le b^4`$, $`2\le b`$ and $`16\le b`$:

```math
\deg_\lambda\Bigl(\int^-\varphi\Bigr)C^2\le b\cdot b^{2r^2}\cdot b^{48r^2}\cdot b^{2M}\cdot b^{2M}=b^{82r^2+5}\le b^{99r^2}.
```

The last inequality holds because $`17r^2\ge5`$ and $`b\ge1`$. In particular $`\int^-\varphi<\infty`$.

**Step 2 (localisation).** If $`s\in\mathrm{Gr}`$, $`y\in G_1`$ and $`\|t_s(y)\|\le2b`$, then $`\lVert y\rVert_{\mathsf S}+1\le R`$. Indeed, $`g_s\in\mathsf S`$ by (d). So [invariance of Bessel size](grh_bessel_size_bessel_s_mul.md) and (f) give

```math
\lVert y\rVert_{\mathsf S}=\lVert g_sy\rVert_{\mathsf S}\le\|x^{-1}g_sy\|\,\lVert x\rVert_{\mathsf S}\le2b\cdot b^{5n}.
```

By (f), $`\lVert y\rVert_{\mathsf S}+1\le2\lVert y\rVert_{\mathsf S}\le4b^{5n+1}\le b^{5n+2}\le b^{6n+2}=R`$.

**Step 3 (an auxiliary finite measure).** Let $`\eta=K\cdot(\omega_M\,d\mathrm{vol})`$, where $`K=C\,b^m\,\|Y(x)\|/\mathrm{vol}(B)`$. Apply [the decay integral bound](grh_lintegral_decay_le.md) to the group $`G_1`$ itself with $`j=\mathrm{id}`$, which is proper. The measure $`\mathrm{vol}`$ is right invariant and finite on compacts by (c), and $`c=M>8r^2`$. At $`y=1`$ this gives $`\int^-\omega_M\,d\mathrm{vol}\le C\mathrm{vol}(B)`$. Since $`0<\mathrm{vol}(B)<\infty`$,

```math
\eta(G_1)\le C^2\,b^m\,\|Y(x)\|<\infty.
```

**Step 4 (the key comparison).** For $`y\in G_1`$ let $`O_y=\{g\in G_1:\lVert yg\rVert_{\mathsf S}\le R\}`$, which is closed by [continuity of Bessel size, part 3](grh_continuous_bessel_size.md), since left translation by $`y`$ is continuous. We claim $`\Phi(y)\le\eta(O_y)`$, and in particular $`\Phi(y)\le\eta(G_1)`$.

Fix $`s\in\mathrm{Gr}`$ and put $`t=t_s(y)`$. Let $`g`$ satisfy $`tg\in B`$. Then $`\|tg\|\le\|tg-1\|+1\le2`$, and two facts follow.

- We have $`t_s(yg)=tg`$ and $`\|tg\|\le2\le2b`$, so Step 2 gives $`\lVert yg\rVert_{\mathsf S}\le R`$, that is, $`g\in O_y`$.
- By (b), $`\|g\|=\|t^{-1}\,tg\|\le2\|t\|\le16\|t\|`$, so $`\omega_M(g)\ge\omega_M(t)/16^M`$.

The set $`\{g:tg\in B\}=t^{-1}B`$ has measure $`\mathrm{vol}(B)`$ by left invariance. Hence

```math
\int_{O_y}\omega_M\,d\mathrm{vol}\ge\int_{t^{-1}B}\omega_M\,d\mathrm{vol}\ge\frac{\omega_M(t)\mathrm{vol}(B)}{C},
\qquad\text{so}\qquad
\frac{C}{\mathrm{vol}(B)}\,\omega_M(t)\int_{O_y}\omega_M\,d\mathrm{vol}\ge\omega_M(t)^2=\varphi(t).
```

By (b), condition 5 of the [peak](../definitions/grh_has_peak_at.md) reads $`\int^-\omega_M(t_s(y))\,d\nu(s)\le b^m\|Y(x)\|`$. Therefore

```math
\eta(O_y)=\frac{C\,b^m\|Y(x)\|}{\mathrm{vol}(B)}\int_{O_y}\omega_M\ge\int^-_{\mathrm{Gr}}\frac{C}{\mathrm{vol}(B)}\,\omega_M(t_s(y))\Bigl(\int_{O_y}\omega_M\Bigr)d\nu(s)\ge\int^-_{\mathrm{Gr}}\varphi(t_s(y))\,d\nu(s)=\Phi(y).
```

**Step 5 (regularity of $`Y`$).** By peak condition 1, $`Y`$ is boundedly strongly measurable, say $`\|Y\|\le K_0`$. By peak condition 2, $`Y=Y*e`$. Since $`e`$ is integrable by (h) and $`G_1`$ with $`\mathrm{vol}`$ satisfies the hypotheses by (c), [continuity of convolutions](grh_continuous_convolve.md) shows that $`Y`$ is continuous.

Next, apply peak condition 4 and [unfolding along the Bessel graph](grh_lintegral_unfold_bessel_graph_measure.md) with base point $`x^{-1}`$ to the continuous function $`|\psi_l^p|`$:

```math
\int^-\|Y\|\,d\dot g\le\int^-\!\!\int^-|\psi_l^p(x^{-1}g_sy)|\,d\nu(s)\,d\dot g(y)=\int^-_{G_1}|\psi_l^p|\,d\mathrm{vol}=\deg_\lambda^{-1}\int|e|\,d\mathrm{vol}<\infty.
```

So $`Y`$ is integrable for $`d\dot g`$, and $`q:=\int^-\|Y\|^2\,d\dot g\le K_0\int^-\|Y\|\,d\dot g<\infty`$.

**Step 6 (the peak bound).** By peak condition 2 at $`x`$, $`Y(x)=\int e(a^{-1})Y(xa)\,d\mathrm{vol}(a)`$. The norm of a Bochner integral is bounded by the lower integral of the norm. In the nonintegrable case the left side vanishes by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). So $`\|Y(x)\|\le\int^-h`$ with $`h(a)=|e(a^{-1})|\,\|Y(xa)\|`$. By (g) with $`k=0`$ and (b), $`|e(a^{-1})|=\deg_\lambda|\psi_l^p(a^{-1})|\le\deg_\lambda\varphi(a^{-1})=\deg_\lambda\varphi(a)`$. Hence $`h(a)^2\le\bigl(\deg_\lambda^2\varphi(a)\bigr)\bigl(\|Y(xa)\|^2\varphi(a)\bigr)`$. The Cauchy–Schwarz inequality for lower integrals (both factors are measurable) gives

```math
\|Y(x)\|^2\le\deg_\lambda^2\Bigl(\int^-\varphi\Bigr)\int^-_{G_1}\|Y(xa)\|^2\varphi(a)\,d\mathrm{vol}(a).
```

Unfold the last integral with base point $`x^{-1}`$. Then use (d) and (e), which give $`\|Y(g_sy)\|=\|Y(y)\|`$, and Step 4:

```math
\int^-\|Y(xa)\|^2\varphi(a)\,da=\int^-\!\!\int^-\|Y(g_sy)\|^2\varphi(t_s(y))\,d\nu\,d\dot g=\int^-\|Y(y)\|^2\Phi(y)\,d\dot g(y)\le\eta(G_1)\,q\le C^2b^m\|Y(x)\|\,q.
```

By peak condition 3, $`0<\|Y(x)\|<\infty`$. Dividing by $`\|Y(x)\|`$ gives

```math
\|Y(x)\|\le\deg_\lambda^2\Bigl(\int^-\varphi\Bigr)C^2\,b^m\,q.\qquad(\star)
```

In particular $`q>0`$.

**Step 7 (the pair).** Since $`Y(x)\ne0`$ in $`\mathbb C^I`$, $`I`$ is nonempty. Let $`c=\sqrt{|I|/q}>0`$, so that $`c^2q=|I|`$. Let $`\chi(t)=\max(0,\min(1,R-t))`$. This function is continuous with values in $`[0,1]`$, satisfies $`\chi(t)=1`$ for $`t\le R-1`$, and satisfies $`\chi(t)=0`$ for $`t\ge R`$. Define

```math
F=cY,\qquad V(y)=\chi\bigl(\lVert y\rVert_{\mathsf S}\bigr)F(y).
```

Both maps are continuous by Step 5 and (f). Linearity of the Bochner integral gives $`F*(\deg_\lambda\psi_l^p)=c\,(Y*e)=cY=F`$. Pointwise we have $`\|V(y)\|\le\|F(y)\|`$, and $`V(y)-F(y)=(\chi(\lVert y\rVert_{\mathsf S})-1)F(y)`$ has norm at most $`\|F(y)\|`$.

**Step 8 (pointwise majorant).** For $`y\in G_1`$ let $`\theta(y)=1`$ if $`F(y)=V(y)`$ and $`\theta(y)=b^{3r^3f}`$ otherwise. We claim $`\theta(y)\|F(y)\|\le c\,\Phi(y)`$. By peak condition 4, $`\theta(y)\|F(y)\|\le c\int^-\theta(y)|\psi_l^p(t_s(y))|\,d\nu(s)`$, so it suffices to show $`\theta(y)|\psi_l^p(t)|\le\varphi(t)`$ for $`t=t_s(y)`$.

- If $`F(y)=V(y)`$, this is (g) with $`k=0`$.
- Otherwise $`\chi(\lVert y\rVert_{\mathsf S})\ne1`$. If $`\|t\|\le2b`$, Step 2 would give $`\lVert y\rVert_{\mathsf S}\le R-1`$ and hence $`\chi=1`$, a contradiction. So $`\|t\|>2b`$. Since $`3r^3f\le A`$, (g) with $`k=3r^3f`$ gives

  $`\displaystyle b^{3r^3f}|\psi_l^p(t)|\le\varphi(t)\Bigl(\frac{2b}{\|t\|}\Bigr)^{3r^3f}\le\varphi(t).`$

**Step 9 (the cut-pair conditions).** We check the conditions of a [cut pair](../definitions/grh_is_cut_pair.md) with $`W_{\mathrm{full}}=F`$ and $`W_{\mathrm{cut}}=V`$.

1. *Bessel functions.* $`G_1`$ is second countable and metrizable, so the continuous maps $`F`$ and $`V`$ are strongly measurable. They are bounded by $`cK_0`$. $`F`$ inherits the $`\mathsf U`$- and $`U(\kappa)`$-transformation laws of $`Y`$ by linearity. For $`u\in\mathsf U`$ and $`h\in U(\kappa)`$, both $`u`$ and $`\iota(h)`$ lie in $`\mathsf S`$ by (d). So $`\lVert uy\rVert_{\mathsf S}=\lVert\iota(h)y\rVert_{\mathsf S}=\lVert y\rVert_{\mathsf S}`$ by [invariance of Bessel size](grh_bessel_size_bessel_s_mul.md). Hence $`V(uy)=\chi(\lVert y\rVert_{\mathsf S})\mathrm{wave}(\sigma(u))F(y)=\mathrm{wave}(\sigma(u))V(y)`$, and $`V(\iota(h)y)=\chi(\lVert y\rVert_{\mathsf S})\pi(h)F(y)=\pi(h)V(y)`$ by linearity of $`\pi(h)`$.
2. $`F=cY`$ is integrable for $`d\dot g`$ by Step 5.
3. $`\int^-\|F\|^2\,d\dot g=c^2q=|I|`$.
4. $`\int^-\|V\|^2\,d\dot g\le\int^-\|F\|^2\,d\dot g=|I|`$.
5. If $`V(y)\ne0`$, then $`\chi(\lVert y\rVert_{\mathsf S})\neq0`$, so $`\lVert y\rVert_{\mathsf S}< R=b^{6n+2}`$ and $`y\in C_b`$.
7. *Majorant.* Take $`A=c\,\Phi`$ and $`\mu_{\mathrm{maj}}=c\,\eta`$.
   - *Measurability.* $`(y,s)\mapsto\varphi(x^{-1}g_sy)`$ is continuous on the second countable space $`G_1\times\mathrm{Gr}`$. The measure $`\nu`$ is s-finite, because it is a pushforward of a product of pushforwards of Lebesgue measures and Haar measure. So $`A`$ is measurable by Tonelli's theorem.
   - *Left $`\mathsf U`$-invariance.* For $`u\in\mathsf U`$ we have $`(u,1)\in\mathrm{Gr}`$, since $`\iota(1)^{-1}u=u\in\mathsf U`$, and $`g_{s(u,1)}=g_su`$. By [right invariance of the Bessel graph measure](grh_bessel_graph_measure_is_mul_right_invariant.md), $`\Phi(uy)=\int^-\varphi(x^{-1}g_{s(u,1)}y)\,d\nu(s)=\int^-\varphi(x^{-1}g_sy)\,d\nu(s)=\Phi(y)`$.
   - *The majorant inequality.* For $`t=\mathrm{full}`$ it is Step 8. For $`t=\mathrm{cut}`$ it follows from $`\|V(y)\|\le\|F(y)\|`$ and Step 8.
   - *The bound by $`\mu_{\mathrm{maj}}`$.* We have $`yg\in C_b`$ exactly when $`g\in O_y`$, so $`A(y)\le c\,\eta(O_y)=\mu_{\mathrm{maj}}(\{g:yg\in C_b\})`$ by Step 4.
   - *Finiteness.* $`\mu_{\mathrm{maj}}`$ is finite by Step 3.
   - *Total mass.* By unfolding with base point $`x^{-1}`$ and $`f=\varphi`$, $`\int^-\Phi\,d\dot g=\int^-\varphi\,d\mathrm{vol}`$. So Step 3, $`(\star)`$, Step 1 and $`m+99r^2\le r^3`$ give

   $`\displaystyle \mu_{\mathrm{maj}}(G_1)\int^-A\,d\dot g\le c^2C^2b^m\|Y(x)\|\int^-\varphi\le(c^2q)\,b^{2m}\Bigl(\deg_\lambda\Bigl(\int^-\varphi\Bigr)C^2\Bigr)^2\le|I|\,b^{2m+198r^2}\le b^{2r^3}|I|.`$

6. *Difference.* We first show $`b^{3r^3f}\|V(y)-F(y)\|\le A(y)`$ for every $`y`$. If $`V(y)=F(y)`$ the left side is $`0`$. Otherwise $`\|V(y)-F(y)\|\le\|F(y)\|`$ by Step 7, and $`b^{3r^3f}\|F(y)\|\le A(y)`$ by Step 8. Since $`\Phi(y)\le\eta(G_1)`$ by Step 4, we get $`b^{6r^3f}\|V(y)-F(y)\|^2\le A(y)^2\le A(y)\,\mu_{\mathrm{maj}}(G_1)`$. Integrating and using item 7,

   $`\displaystyle b^{6r^3f}\int^-\|V-F\|^2\,d\dot g\le \mu_{\mathrm{maj}}(G_1)\int^-A\,d\dot g\le b^{2r^3}|I|.`$

   Since $`f\ge1`$ and $`r\ge99`$, we have $`6r^3f\ge2r^3+10r^2`$. Together with $`b\ge1`$, dividing by $`b^{6r^3f}\in(0,\infty)`$ gives $`\int^-\|V-F\|^2\,d\dot g\le b^{-10r^2}|I|=\bigl[\max((b^{-1})^{5r^2},0)\bigr]^2|I|`$.

Hence $`F`$ and $`V`$ are continuous, $`F*(\deg_\lambda\psi_l^p)=F`$, and $`(F,V)`$ is a cut pair for $`(b,f,\pi)`$. $`\square`$

## Formalization

```lean
lemma HasPeakAt.exists_cut_isCutPair (hg : l.HasLargeGap A) {L : ℕ} (hL : ∀ a, |l a| ≤
  L) f [NeZero f] {n Y b x}
  (H : HasPeakAt (I := I) l rep Y x (b ^ n)) (hR : besselSize x ≤ b ^ (5 * 𝔰.n)) (b2 : 2000 ≤ b)
  (hM : n + 99 * 𝔰.r ^ 2 ≤ 𝔰.r ^ 3) (hb : 𝔰.r + L + 1 ≤ b ^ 4) (hf : 3 * 𝔰.r ^ 3 * f ≤ A) : ∃ F V :
  C(_, _), convolve F (l.formalDegree * l.psiInFrame ·) = F ∧ IsCutPair b f rep (·.rec F V) :=
```
