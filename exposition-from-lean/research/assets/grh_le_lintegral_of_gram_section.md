---
type: lemma
title: "A Haar integral lower bound from the Gram-section open cell"
status: draft
source:
  kind: note
depends_on: [grh_open_cell_chart_jacobian, grh_is_open_open_cell, grh_open_cell_chart_inj_on, grh_is_haar_measure_haar_u, grh_compact_dual_haar_measure]
uses_definitions: [lib_unitary_group_volume, grh_shape_2, grh_shape_open_cell, grh_open_cell_const, grh_gram_disc_real, grh_shape_k, grh_embed_h, grh_gram_section, grh_bessel_haar0, grh_cayley_denom, grh_cayley_chart, grh_skew_column_equiv, grh_open_cell_chart, grh_unipotent_params, grh_haar_u, grh_unipotent_of, grh_cayley_density, grh_skew_of_real, grh_skew_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "le_lintegral_of_gramSection"
  module: "New.RealPlace.SobolevCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/SobolevCell.lean"
  lines: "19-33"
  statement_hash: "37a89b97e020"
  proof_hash: "1511c45866bf"
---

## Statement

Fix a [shape](../definitions/grh_shape_2.md) $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`k=|\kappa|`$ and $`r=2\varrho+k+1`$. Let $`G_1=U(J_1)`$ be the complex unitary group of the form with $`\varrho`$ hyperbolic planes, the identity form on $`X_0=\mathbb C^\kappa`$, and the form $`-1`$ on the line spanned by $`z`$. Let $`H=U(I_\kappa)`$ and let $`\iota=\iota_{\mathfrak s,1}:H\to G_1`$ be the [embedding](../definitions/grh_embed_h.md) that acts on $`X_0`$ by the given unitary matrix and fixes the other basis vectors. Equip $`G_1`$ and $`H`$ with the [Cayley-chart measures](../definitions/grh_haar_u.md) $`\mu_G=\mu_{J_1}`$ and $`\mu_H=\mu_{I_\kappa}`$, respectively. Let $`\mathsf U^0`$ be the subgroup of the Bessel unipotent group fixing the frame $`(e_1,\ldots,e_\varrho,z)`$. Equip it with the measure $`\nu`$, written $`du^0_{\mathfrak s}`$, the [pushforward](../definitions/grh_bessel_haar0.md) of Lebesgue measure on the [parameter space](../definitions/grh_unipotent_params.md) $`Q=\mathbb C^{\varrho\times\kappa}\times\mathbb R^{\varrho\times\varrho}`$ under the [unipotent isometry](../definitions/grh_unipotent_of.md) $`q\mapsto u(q)`$, viewed as a map into $`\mathsf U^0`$. Regard $`n,n'\in\mathsf U^0`$ as elements of $`G_1`$ in the products below.

Let $`\mathbb D_{\mathfrak s}`$ be the [open cell](../definitions/grh_shape_open_cell.md) of invertible complex $`(\varrho+1)\times(\varrho+1)`$ matrices $`Z`$ with $`|(Z^{-1})_{\mathrm{last},\mathrm{last}}|<1`$, and let $`\gamma_Z`$ be the [Gram section](../definitions/grh_gram_section.md). Write $`D_\varrho(Z)`$ for the determinant of the leading $`\varrho\times\varrho`$ block, with the empty determinant equal to $`1`$. With the [unitary volume factors](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) $`\mathrm{vol}U(j)`$, the [real Gram discriminant](../definitions/grh_gram_disc_real.md) $`\mathfrak d_1(Z)`$, and the [open-cell constant](../definitions/grh_open_cell_const.md) $`c_{G,\mathfrak s}`$, one has

```math
\mathrm{vol}U(j)=\prod_{i=0}^{j-1}\frac{2\pi^{i+1}}{i!},\qquad \mathfrak d_1(Z)=|\det Z|^2-|D_\varrho(Z)|^2,\qquad c_{G,\mathfrak s}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\frac{2\pi^k}{(k-1)!}.
```

Here $`\mathrm{vol}U(0)=1`$ and $`k\ge1`$ by the choice of $`k_0`$, so the natural-number subtraction in $`k-1`$ agrees with ordinary subtraction. For $`x\in\mathbb R`$, write $`[x]_+=\max(x,0)`$ viewed in $`[0,\infty]`$. Suppose $`f:G_1\to[0,\infty]`$ is measurable and $`L\in[0,\infty]`$. If for every $`a\in H`$ one has

```math
L\le\int_{\mathbb D_{\mathfrak s}} [c_{G,\mathfrak s}\mathfrak d_1(Z)^{k-1}]_+\left(\int_H\int_{\mathsf U^0}\int_{\mathsf U^0} f\bigl(n\,\iota(a)\,\gamma_Z\,(n'\,\iota(h))^{-1}\bigr)\,d\nu(n)\,d\nu(n')\,d\mu_H(h)\right)dZ,
```

then

```math
L\le\int_{G_1}f(\gamma)\,d\mu_G(\gamma).
```

Here $`dZ`$ is Lebesgue measure on the frame-matrix space and all integrals are extended nonnegative integrals.

## Proof

Denote the right-hand side of the hypothesis by $`B(a)`$. Put $`\kappa^\circ=\kappa\setminus\{k_0\}`$, so $`|\kappa^\circ|=k-1`$, and let $`\Theta=\mathbb R\times\mathbb C^{\kappa^\circ}`$ and $`M=\mathbb R^{\kappa\times\kappa}`$, with their product Lebesgue measures (using planar Lebesgue measure on each complex coordinate). Write $`C(y)=C_{I_\kappa}(y)`$ for the [Cayley chart](../definitions/grh_cayley_chart.md), $`D(y)=D_{I_\kappa}(y)`$ for the [Cayley density](../definitions/grh_cayley_density.md), and $`\mathrm{sk}`$ for the [skew-Hermitian matrix map](../definitions/grh_skew_of_real.md). For $`\theta\in\Theta`$, put $`y_\theta=\sigma_{k_0}(\theta,0)`$, where $`\sigma_{k_0}`$ is the [skew-column coordinate isomorphism](../definitions/grh_skew_column_equiv.md) and $`0`$ is the zero matrix on $`\kappa^\circ\times\kappa^\circ`$, and set $`a_\theta=C(y_\theta)`$. With $`S=2\pi^k/(k-1)!`$, define $`w(\theta)=[D(y_\theta)/S]_+`$ and $`b(y)=[D(y)/\mathrm{vol}U(k)]_+`$.

We compute $`\int_\Theta w(\theta)\,d\theta`$. Write $`\theta=(t,v)`$ with $`t\in\mathbb R`$ and $`v\in\mathbb C^{\kappa^\circ}`$. By definition of $`\sigma_{k_0}`$ and $`\mathrm{sk}`$, the matrix $`\mathrm{sk}(y_\theta)`$ is skew-Hermitian with $`(k_0,k_0)`$-entry $`it`$, off-diagonal entries $`\mathrm{sk}(y_\theta)_{ak_0}=v_a`$ and $`\mathrm{sk}(y_\theta)_{k_0a}=-\overline{v_a}`$ for $`a\in\kappa^\circ`$, and zero $`\kappa^\circ\times\kappa^\circ`$ block. Placing $`k_0`$ first, the [Cayley denominator](../definitions/grh_cayley_denom.md) for $`I_\kappa`$ is the block matrix

```math
I_\kappa-\tfrac12\mathrm{sk}(y_\theta)=\begin{pmatrix}1-\tfrac{it}{2}&\tfrac12 v^*\\-\tfrac12 v&I_{\kappa^\circ}\end{pmatrix}.
```

Right-multiplying by the unit lower-triangular block matrix $`\begin{pmatrix}1&0\\\tfrac12 v&I_{\kappa^\circ}\end{pmatrix}`$ clears the $`(2,1)`$-block and yields the Schur complement $`1-\tfrac{it}{2}+\tfrac14\|v\|^2`$ in the $`(1,1)`$-entry, where $`\|v\|^2=\sum_{a\in\kappa^\circ}|v_a|^2`$ (equal to $`0`$ when $`k=1`$). Hence

```math
\det\bigl(I_\kappa-\tfrac12\mathrm{sk}(y_\theta)\bigr)=1-\frac{it}{2}+\frac{\|v\|^2}{4}.
```

Put $`\alpha=1+\|v\|^2/4\ge1`$. Then $`D(y_\theta)=(\alpha^2+t^2/4)^{-k}>0`$, a continuous positive function on $`\Theta`$. Substituting $`t=2\alpha u`$ gives

```math
\int_{\mathbb R}\left(\alpha^2+\frac{t^2}{4}\right)^{-k}dt
=2\alpha^{1-2k}\int_{\mathbb R}(1+u^2)^{-k}\,du.
```

Using $`(1+u^2)^{-k}=\Gamma(k)^{-1}\int_0^\infty\tau^{k-1}e^{-\tau(1+u^2)}\,d\tau`$, Tonelli's theorem, and the Gaussian integral $`\int_{\mathbb R}e^{-\tau u^2}\,du=\sqrt{\pi/\tau}`$ yields $`\int_{\mathbb R}(1+u^2)^{-k}\,du=\sqrt\pi\,\Gamma(k-\tfrac12)/\Gamma(k)`$, so the $`t`$-integral equals $`2\sqrt\pi\,\Gamma(k-\tfrac12)\,\alpha^{1-2k}/\Gamma(k)`$. Next, since $`2k-1\ge1`$, the same Gamma representation gives

```math
\left(1+\frac{\|v\|^2}{4}\right)^{1-2k}=\frac{1}{\Gamma(2k-1)}\int_0^\infty\tau^{2k-2}e^{-\tau(1+\|v\|^2/4)}\,d\tau.
```

By Tonelli's theorem and the planar Gaussian integral $`\int_{\mathbb C}e^{-\tau|z|^2/4}\,dz=4\pi/\tau`$ applied across the $`k-1`$ coordinates of $`\kappa^\circ`$ (with empty product $`1`$ when $`k=1`$),

```math
\int_{\mathbb C^{\kappa^\circ}}\left(1+\frac{\|v\|^2}{4}\right)^{1-2k}dv
=\frac{(4\pi)^{k-1}}{\Gamma(2k-1)}\int_0^\infty\tau^{k-1}e^{-\tau}\,d\tau
=\frac{(4\pi)^{k-1}\Gamma(k)}{\Gamma(2k-1)}.
```

Integrating $`D(y_\theta)`$ over $`\Theta=\mathbb R\times\mathbb C^{\kappa^\circ}`$ by Tonelli's theorem and applying the Gamma duplication identity $`\Gamma(k-\tfrac12)=\sqrt\pi\,\Gamma(2k-1)/(4^{k-1}\Gamma(k))`$ (verified by induction on $`k\ge1`$ from $`\Gamma(\tfrac12)=\sqrt\pi`$) therefore yields

```math
\int_\Theta D(y_\theta)\,d\theta
=\frac{2\sqrt\pi\,\Gamma(k-\tfrac12)}{\Gamma(k)}\cdot\frac{(4\pi)^{k-1}\Gamma(k)}{\Gamma(2k-1)}
=\frac{2\pi^k}{\Gamma(k)}=S.
```

Since $`D(y_\theta)>0`$ and $`S>0`$, we have $`w(\theta)=D(y_\theta)/S`$, and hence

```math
\int_\Theta w(\theta)\,d\theta=1.
```

On the product $`E`$ of the frame-matrix space with $`\Theta\times Q\times M\times Q`$, consider the [open-cell chart](../definitions/grh_open_cell_chart.md) $`\Phi=\varphi_{\mathfrak s}`$. At $`p=(Z,\theta,q,y,q')`$ it is given by

```math
\Phi(p)=u(q)\,\iota(a_\theta)\,\gamma_Z\,(u(q')\,\iota(C(y)))^{-1}.
```

The domain $`A=\mathbb D_{\mathfrak s}\times\Theta\times Q\times M\times Q`$ is open by [openness of the open cell](grh_is_open_open_cell.md), hence Borel, and $`\Phi`$ is injective on $`A`$ by [injectivity of the chart over the open Gram cell](grh_open_cell_chart_inj_on.md). Let $`\mathcal M_{\mathbb R}`$ and $`\mathcal M_{\mathbb C}`$ denote the spaces of real and complex matrices indexed by the $`r`$-element basis of $`G_1`$, and let $`\mathrm{sc}:\mathcal M_{\mathbb C}\to\mathcal M_{\mathbb R}`$ be the [real-linear coordinate map](../definitions/grh_skew_coords.md). The [Jacobian of the real-place open-cell chart](grh_open_cell_chart_jacobian.md) supplies a measure-preserving real-linear equivalence $`e:E\to\mathcal M_{\mathbb R}`$, real Fréchet differentiability of the matrix-valued map $`\Phi`$ at each point $`p\in A`$, and the identity $`|\det_{\mathbb R}(e^{-1}\circ\mathrm{sc}\circ L_\Phi(p))|=J_\Phi(p)`$, where $`L_\Phi(p)v=\Phi(p)^*J_1\,d\Phi_p(v)`$ and

```math
J_\Phi(p)=\mathfrak d_1(Z)^{k-1}D(y_\theta)D(y).
```

The form $`J_1`$ is a Hermitian involution by its hyperbolic, identity, and negative line blocks, so $`J_1^*=J_1`$, $`J_1^{-1}=J_1`$, and $`|\det J_1|=1`$. Put $`s_t=\exp(it)I\in G_1`$ and write $`dp`$ for product Lebesgue measure on $`E`$. For each $`p\in A`$, the angles $`t`$ with $`\det(s_t\Phi(p)+I)=0`$ form a null set, since each eigenvalue of $`\Phi(p)`$ excludes at most one angle per period. The determinant is continuous in $`(t,p)`$ on $`\mathbb R\times A`$ by differentiability of $`\Phi`$ on $`A`$. Tonelli therefore gives, for almost every $`t`$, an open subset $`A_t=\{p\in A:\det(s_t\Phi(p)+I)\ne0\}`$ of full measure in $`A`$.

Fix such a $`t`$. Let $`\mathfrak h=\{S\in\mathcal M_{\mathbb C}:S^*=-S\}`$ be the space of skew-Hermitian matrices. From the defining entrywise formulas, $`\mathrm{sc}(\mathrm{sk}(y))=y`$ for all $`y\in\mathcal M_{\mathbb R}`$; since $`\mathrm{sk}(\mathcal M_{\mathbb R})\subseteq\mathfrak h`$ and $`\dim_{\mathbb R}\mathcal M_{\mathbb R}=\dim_{\mathbb R}\mathfrak h=r^2`$, the maps $`\mathrm{sk}:\mathcal M_{\mathbb R}\to\mathfrak h`$ and $`\mathrm{sc}|_{\mathfrak h}:\mathfrak h\to\mathcal M_{\mathbb R}`$ are mutually inverse real-linear isomorphisms. Put $`B_{J_1}(y)=I-\tfrac12 J_1^{-1}\mathrm{sk}(y)`$ for the [Cayley denominator](../definitions/grh_cayley_denom.md) and $`\Omega_{J_1}=\{y\in\mathcal M_{\mathbb R}:\det B_{J_1}(y)\ne0\}`$. On $`\Omega_{J_1}`$, the [Cayley chart](../definitions/grh_cayley_chart.md) $`C_{J_1}(y)=2B_{J_1}(y)^{-1}-I`$ satisfies $`C_{J_1}(y)+I=2B_{J_1}(y)^{-1}`$, so $`C_{J_1}(\Omega_{J_1})`$ lies in $`U_{J_1}^0=\{g\in G_1:\det(g+I)\ne0\}`$. Define $`\Psi(g)=\mathrm{sc}(K(g))`$ on $`\{g\in\mathcal M_{\mathbb C}:\det(g+I)\ne0\}`$, where

```math
K(g)=2J_1(g-I)(g+I)^{-1}=2J_1\bigl(I-2(g+I)^{-1}\bigr).
```

For $`y\in\Omega_{J_1}`$ and $`g=C_{J_1}(y)`$, we have $`(g+I)^{-1}=\tfrac12 B_{J_1}(y)`$, so $`K(g)=2J_1(I-B_{J_1}(y))=\mathrm{sk}(y)`$ and $`\Psi(C_{J_1}(y))=y`$. Conversely, for any $`g\in U_{J_1}^0`$, using $`g^*J_1g=J_1`$ and $`J_1^*=J_1`$ gives

```math
(g+I)^*\bigl(K(g)^*+K(g)\bigr)(g+I)=2(g^*-I)J_1(g+I)+2(g^*+I)J_1(g-I)=0,
```

so $`K(g)\in\mathfrak h`$ and $`\mathrm{sk}(\Psi(g))=K(g)`$. Hence $`B_{J_1}(\Psi(g))=I-\tfrac12 J_1^{-1}K(g)=2(g+I)^{-1}`$ is invertible, so $`\Psi(g)\in\Omega_{J_1}`$ and $`C_{J_1}(\Psi(g))=2B_{J_1}(\Psi(g))^{-1}-I=g`$. Thus $`C_{J_1}:\Omega_{J_1}\to U_{J_1}^0`$ is a bijection with inverse $`\Psi`$, which is smooth on the open set $`\{g\in\mathcal M_{\mathbb C}:\det(g+I)\ne0\}`$.

Next we compute the logarithmic derivative and Jacobian of $`C_{J_1}`$ at $`y\in\Omega_{J_1}`$. Write $`B_0=B_{J_1}(y)`$ and $`A_0=B_0^{-1}=(I-\tfrac12 J_1^{-1}\mathrm{sk}(y))^{-1}`$. Differentiating $`C_{J_1}(y)=2B_0^{-1}-I`$ in direction $`\delta y\in\mathcal M_{\mathbb R}`$ gives $`d(C_{J_1})_y(\delta y)=A_0J_1^{-1}\mathrm{sk}(\delta y)A_0`$. Since $`J_1^*=J_1`$, $`J_1^2=I`$, and $`\mathrm{sk}(y)^*=-\mathrm{sk}(y)`$, we have $`B_0^*J_1+J_1B_0=2J_1`$; multiplying on the left by $`A_0^*`$ and on the right by $`A_0`$ yields $`(2A_0^*-I)J_1A_0=A_0^*J_1`$. Since $`C_{J_1}(y)^*=2A_0^*-I`$, the logarithmic derivative of $`C_{J_1}`$ at $`y`$ is

```math
C_{J_1}(y)^*J_1\,d(C_{J_1})_y(\delta y)=A_0^*\mathrm{sk}(\delta y)A_0.
```

On $`\mathcal M_{\mathbb C}`$, the $`\mathbb C`$-linear congruence $`T_{A_0}(U)=A_0^*UA_0`$ is the composition of left multiplication by $`A_0^*`$ (complex determinant $`(\overline{\det A_0})^r`$) and right multiplication by $`A_0`$ (complex determinant $`(\det A_0)^r`$), so $`\det_{\mathbb C}T_{A_0}=|\det A_0|^{2r}`$ and hence $`\det_{\mathbb R}T_{A_0}=|\det_{\mathbb C}T_{A_0}|^2=|\det A_0|^{4r}`$. Every $`U\in\mathcal M_{\mathbb C}`$ decomposes uniquely as $`U=S_1+iS_2`$ with $`S_1,S_2\in\mathfrak h`$, and $`T_{A_0}`$ preserves $`\mathfrak h`$ and acts identically on $`\mathfrak h`$ and $`i\mathfrak h`$. Therefore $`(\det_{\mathbb R}T_{A_0}|_{\mathfrak h})^2=|\det A_0|^{4r}`$, so $`|\det_{\mathbb R}T_{A_0}|_{\mathfrak h}|=|\det A_0|^{2r}`$. Conjugating by the isomorphism $`\mathrm{sk}:\mathcal M_{\mathbb R}\to\mathfrak h`$ (with inverse $`\mathrm{sc}|_{\mathfrak h}`$) and using $`|\det J_1|=1`$, the real-linear endomorphism $`\delta y\mapsto\mathrm{sc}(A_0^*\mathrm{sk}(\delta y)A_0)`$ of $`\mathcal M_{\mathbb R}`$ has absolute determinant

```math
|\det A_0|^{2r}=|\det B_{J_1}(y)|^{-2r}=\Bigl(\bigl(|\det J_1|\,|\det B_{J_1}(y)|^2\bigr)^r\Bigr)^{-1}=D_{J_1}(y),
```

the [Cayley density](../definitions/grh_cayley_density.md) for $`J_1`$.

Now define $`Y_t=\Psi\circ(s_t\Phi):A_t\to\Omega_{J_1}`$. Because $`s_t\Phi`$ is injective and real Fréchet differentiable on the open set $`A_t`$ with values in $`U_{J_1}^0`$, and $`\Psi`$ is smooth on $`\{g\in\mathcal M_{\mathbb C}:\det(g+I)\ne0\}`$ and injective on $`U_{J_1}^0`$, the map $`Y_t`$ is injective and real Fréchet differentiable on $`A_t`$. Its image $`Y_t(A_t)`$ is Borel because $`Y_t`$ is continuous and injective on the Borel subset $`A_t`$ of the Euclidean space $`E`$. On $`A_t`$ we have $`s_t\Phi=C_{J_1}\circ Y_t`$. Left translation by $`s_t=\exp(it)I`$ leaves the logarithmic derivative unchanged, since $`(s_t\Phi(p))^*J_1\,d(s_t\Phi)_p(v)=\Phi(p)^*s_t^*J_1s_t\,d\Phi_p(v)=L_\Phi(p)v`$. Applying the chain rule at $`p\in A_t`$ with $`A_0=B_{J_1}(Y_t(p))^{-1}`$ gives

```math
e^{-1}\circ\mathrm{sc}\circ L_\Phi(p)=\bigl(e^{-1}\circ(\mathrm{sc}\circ T_{A_0}\circ\mathrm{sk})\circ e\bigr)\circ\bigl(e^{-1}\circ d(Y_t)_p\bigr),
```

and taking the absolute value of the real determinant yields

```math
J_\Phi(p)=D_{J_1}(Y_t(p))\,\bigl|\det_{\mathbb R}(e^{-1}\circ d(Y_t)_p)\bigr|\qquad(p\in A_t).
```

For measurable $`F:G_1\to[0,\infty]`$, the map $`y\mapsto[D_{J_1}(y)/\mathrm{vol}U(r)]_+\,F(C_{J_1}(y))`$ is measurable on $`\mathcal M_{\mathbb R}`$ by part 4 of [Cayley-chart facts for the compact-dual Haar measure](grh_compact_dual_haar_measure.md). Applying the injective change-of-variables (area) formula on $`E`$ to the injective Fréchet-differentiable map $`g_t=e^{-1}\circ Y_t:A_t\to E`$ together with the measure-preserving linear isomorphism $`e:E\to\mathcal M_{\mathbb R}`$ and the Jacobian identity above gives

```math
\int_A [J_\Phi(p)/\mathrm{vol}U(r)]_+\,F(s_t\Phi(p))\,dp
=\int_{Y_t(A_t)} [D_{J_1}(y)/\mathrm{vol}U(r)]_+\,F(C_{J_1}(y))\,dy
\le\int_{G_1}F\,d\mu_G.
```

The equality uses that $`A_t`$ has full measure in $`A`$ and that $`D_{J_1}(Y_t(p))>0`$ and $`\mathrm{vol}U(r)>0`$; the inequality enlarges the domain from $`Y_t(A_t)\subseteq\Omega_{J_1}`$ to $`\Omega_{J_1}`$ and uses part 1 of [Cayley-chart facts for the compact-dual Haar measure](grh_compact_dual_haar_measure.md). Take the measurable function $`F(x)=f(s_t^{-1}x)`$, since left translation is continuous. Its value at $`s_t\Phi(p)`$ is $`f(\Phi(p))`$. By [left invariance of the Cayley-chart measure, part 3](grh_is_haar_measure_haar_u.md), applied to $`J_1`$ and $`s_t^{-1}\in G_1`$, its integral equals that of $`f`$. It follows that

```math
\int_A [J_\Phi(p)/\mathrm{vol}U(r)]_+ f(\Phi(p))\,dp\le\int_{G_1} f(\gamma)\,d\mu_G(\gamma).
```

For $`Z\in\mathbb D_{\mathfrak s}`$, the cofactor formula gives $`D_\varrho(Z)=\det Z\,(Z^{-1})_{\mathrm{last},\mathrm{last}}`$, and hence $`\mathfrak d_1(Z)=|\det Z|^2(1-|(Z^{-1})_{\mathrm{last},\mathrm{last}}|^2)>0`$. The Cayley densities are nonnegative, and $`S,\mathrm{vol}U(k),\mathrm{vol}U(r)`$ are positive. Since $`c_{G,\mathfrak s}=\mathrm{vol}U(k)\,S/\mathrm{vol}U(r)`$ and $`[\cdot]_+`$ preserves products of nonnegative reals, on $`A`$ we have

```math
[J_\Phi(p)/\mathrm{vol}U(r)]_+=[c_{G,\mathfrak s}\mathfrak d_1(Z)^{k-1}]_+\,w(\theta)\,b(y).
```

The integrand is jointly measurable on $`A`$ by the density formulas, the continuity of $`\mathfrak d_1`$, the continuity of $`\Phi`$ on $`A`$ (from differentiability), and the measurability of $`f`$. The Euclidean parameter measures, including the frame measure restricted to $`\mathbb D_{\mathfrak s}`$, are sigma-finite. Tonelli's theorem therefore gives the following order, with $`q`$ innermost and $`q'`$ next:

```math
\int_A [J_\Phi(p)/\mathrm{vol}U(r)]_+ f(\Phi(p))\,dp
=\int_\Theta w(\theta)\int_{\mathbb D_{\mathfrak s}} [c_{G,\mathfrak s}\mathfrak d_1(Z)^{k-1}]_+\int_M b(y)\int_Q\int_Q f(\Phi(Z,\theta,q,y,q'))\,dq\,dq'\,dy\,dZ\,d\theta.
```

For fixed $`Z,\theta,y`$, the map $`(n,n')\mapsto f(n\,\iota(a_\theta)\,\gamma_Z\,(n'\,\iota(C(y)))^{-1})`$ is measurable on $`\mathsf U^0\times\mathsf U^0`$ by continuity of the group operations and measurability of $`f`$, and $`q\mapsto u(q)`$ is continuous from $`Q`$ to $`\mathsf U^0`$. The change-of-variables formula for pushforward measures therefore turns the $`q`$-integral into the integral over $`n\in\mathsf U^0`$ against $`\nu`$. The resulting function of $`n'\in\mathsf U^0`$ equals $`\int_Q f(u(q)\,\iota(a_\theta)\,\gamma_Z\,(n'\,\iota(C(y)))^{-1})\,dq`$, hence is measurable by Tonelli's theorem for the sigma-finite Lebesgue measure on $`Q`$, so the pushforward formula also turns the $`q'`$-integral into the integral over $`n'\in\mathsf U^0`$ against $`\nu`$. Similarly, the function of $`h\in H`$ obtained by integrating the resulting expression with $`C(y)`$ replaced by $`h`$ is measurable, since it can be written as the successive integrals in $`q,q'`$ of a jointly measurable function with respect to sigma-finite parameter measures. By parts 1, 3, and 4 of [Cayley-chart facts for the compact-dual Haar measure](grh_compact_dual_haar_measure.md), $`\mu_H`$ is the pushforward of $`b(y)\,dy`$ by the measurable map $`C`$ on all of $`M`$, since the Cayley denominator for the identity form is nonsingular at every $`y\in M`$. Thus integrating this function at $`C(y)`$ against $`b(y)\,dy`$ is precisely integration against $`\mu_H`$. The displayed iterated integral thus equals $`\int_\Theta w(\theta)B(a_\theta)\,d\theta`$. Measurability of $`\theta\mapsto B(a_\theta)`$ also follows from its iterated parameter integral. The hypothesis applies to every $`a_\theta`$, so monotonicity and the mass-one identity give

```math
L=L\int_\Theta w(\theta)\,d\theta\le\int_\Theta w(\theta)B(a_\theta)\,d\theta\le\int_{G_1}f(\gamma)\,d\mu_G(\gamma).
```

These inequalities use extended nonnegative multiplication, including $`0\cdot\infty=0`$, and apply also when $`L=\infty`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/SobolevCell.lean#L19-L33)

```lean
/-- Let f ≥ 0 be measurable on G₁ and g = `gramDiscReal`, Ω = `Shape.openCell`, c_G =
`Shape.openCellConst`. If L ≤ ∫_Ω c_G g(Z)^{|κ|−1}
∫_H∫_{𝖴⁰}∫_{𝖴⁰} f(u k γ_Z (v h)⁻¹) du dv dh dZ for every k in H, then L ≤ ∫_{G₁} f. -/
lemma le_lintegral_of_gramSection {𝔰 : Shape} {f L} (hf : Measurable f) (h : ∀ k,
  L ≤ ∫⁻ Z in openCell, .ofReal (𝔰.openCellConst * gramDiscReal Z ^ (𝔰.k - 1)) * ∫⁻ h, ∫⁻ v, ∫⁻ u,
  f (u.1 * (embedH k * (gramSection Z * (v.1 * embedH h)⁻¹))) ∂besselHaar₀ ∂𝔰.besselHaar₀) :
  L ≤ ∫⁻ γ, f γ := have ⟨e, he, h_jac⟩ := @openCellChart_jacobian 𝔰
  (Haar.lintegral_chart_rotate_le e he
  (isOpen_openCell.measurableSet.prod .univ) (@openCellChart_injOn 𝔰) h_jac).exists.elim fun t e ↦
    by
  grw [← lintegral_mul_left_eq_self f (circleScalar t)⁻¹, ← e, ← one_mul L,
    ← (by simpa [cayleyDenom] using (lintegral_cayleyDensity_skewColumnEquiv 𝔰.k₀ 0 one_pos) :),
    ← lintegral_mul_const, h (cayleyChart 1 (skewColumnEquiv _ (‹_›, 0)))]
  simp (disch := first | finiteness | with_unfolding_all fun_prop) [volume_eq_prod _ (_ × _),
    openCellChart, ← prod_restrict, lintegral_prod, @lintegral_prod_symm 𝔰.UnipotentParams,
    lintegral_eq_cayleyChart, besselHaar₀, volU,
    lintegral_map, ← lintegral_const_mul, ← mul_assoc, ← ofReal_mul, ← ofReal_mul', openCellConst]
  rw [lintegral_lintegral_swap]; gcongr; simp [field]; repeat fun_prop
```
