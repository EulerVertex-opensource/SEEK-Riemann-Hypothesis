---
type: lemma
title: "Jacobian of the real-place open-cell chart"
status: draft
source:
  kind: note
depends_on: [grh_differentiable_at_section_matrix, grh_log_deriv_u_unipotent_of_mul_embed_h, grh_gram_section_eventually_eq, grh_corner_defect_pos, grh_coe_gram_section, grh_diag_last_sqrt_mul_inv, grh_gram_disc_real_eq, grh_frame_cols_gram_section_matrix, grh_compact_dual_haar_measure]
uses_definitions: [grh_shape_2, grh_shape_open_cell, grh_differentiable_at_u, grh_open_cell_chart, grh_skew_coords, grh_gram_disc_real, grh_shape_k, grh_cayley_density, grh_skew_column_equiv, grh_diag_last, grh_corner_defect, grh_dual_frame_cols, grh_frame_cols, grh_section_coeff, grh_gram_section, grh_bessel_tangent, grh_chart_coords, grh_cayley_chart, grh_bessel_index, grh_skew_of_real, grh_unipotent_of, grh_embed_h, grh_section_matrix, grh_incl_matrix, grh_has_gaussian_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "openCellChart_jacobian"
  module: "New.RealPlace.CellNeighbourhood"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/CellNeighbourhood.lean"
  lines: "67-114"
  statement_hash: "48b4f6821f66"
  proof_hash: "b93ff64482b2"
---

## Statement

Let $`\varrho\in\mathbb N`$, let $`\kappa`$ be a finite set, and choose $`k_0\in\kappa`$, forming the shape $`\mathfrak s=(\varrho,\kappa,k_0)`$. Put $`k=|\kappa|`$, $`n=\varrho+1`$, and $`\kappa^\circ=\kappa\setminus\{k_0\}`$. Write $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ for the full basis index set. The Hermitian matrix $`J_1`$ pairs the first and last copies of $`\{0,\ldots,\varrho-1\}`$ by identity blocks, is the identity on the $`\kappa`$-summand, and has entry $`-1`$ at $`z`$. Let $`G_1=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_1g=J_1\}`$, where $`*`$ denotes conjugate transpose.

Set $`\Theta=\mathbb R\times\mathbb C^{\kappa^\circ}`$, $`\mathcal U=\mathrm{Mat}_{\varrho\times\kappa}(\mathbb C)\times\mathrm{Mat}_{\varrho}(\mathbb R)`$, and $`E=\mathrm{Mat}_n(\mathbb C)\times\bigl(\Theta\times(\mathcal U\times(\mathrm{Mat}_\kappa(\mathbb R)\times\mathcal U))\bigr)`$. Write $`p=(Z,\theta,q,y,r)\in E`$ in this order. The [open cell](../definitions/grh_shape_open_cell.md) $`\mathbb D_{\mathfrak s}`$ consists of the invertible $`Z`$ for which the last diagonal entry $`\xi(Z)`$ of $`Z^{-1}`$ satisfies $`|\xi(Z)|<1`$. For $`Z\in\mathbb D_{\mathfrak s}`$ let $`\mathfrak d_1(Z)`$ be the [real Gram discriminant](../definitions/grh_gram_disc_real.md), $`\mathfrak d_1(Z)=|\det Z|^2-|\Delta_{<\varrho}(Z)|^2`$, where $`\Delta_{<\varrho}(Z)`$ is the determinant of the leading $`\varrho\times\varrho`$ block, with the empty determinant equal to $`1`$.

Write $`\mathrm{sk}`$ for the [skew-Hermitian matrix of a real matrix](../definitions/grh_skew_of_real.md) and $`\mathrm{sc}`$ for the [real coordinate map](../definitions/grh_skew_coords.md). On any of the square index sets, $`\mathrm{sk}(m)`$ has diagonal entries $`i m_{aa}`$ and off-diagonal entries $`((1+i)m_{ab}-(1-i)m_{ba})/\sqrt2`$. The real coordinates $`\mathrm{sc}(S)_{ab}`$ are $`\Re S_{ab}+\Im S_{ab}`$ on the diagonal and this quantity divided by $`\sqrt2`$ off the diagonal. Let $`\sigma=\sigma_{k_0}`$ be the [skew-column equivalence](../definitions/grh_skew_column_equiv.md). Its inverse sends a real $`\kappa\times\kappa`$ matrix $`m`$ to $`((m_{k_0k_0},(\mathrm{sk}(m)_{j k_0})_{j\in\kappa^\circ}),m|_{\kappa^\circ\times\kappa^\circ})`$. Define the compact Cayley matrix $`C=C_{I_\kappa}`$ (the [Cayley chart](../definitions/grh_cayley_chart.md) for the identity form) and its [Cayley density](../definitions/grh_cayley_density.md) $`d`$ by

```math
C(m)=(1+\tfrac12\mathrm{sk}(m))(1-\tfrac12\mathrm{sk}(m))^{-1},\qquad d(m)=|\det(1-\tfrac12\mathrm{sk}(m))|^{-2k}.
```

Let $`X,W,D`$ have as columns the standard basis vectors in the first, $`\kappa`$, and last summands, respectively. For $`(a,b)\in\mathcal U`$ the [unipotent isometry](../definitions/grh_unipotent_of.md) is $`u(a,b)=1+XaW^*-Wa^*D^*+X(\mathrm{sk}(b)-\tfrac12aa^*)D^*`$. Let $`\iota=\iota_{\mathfrak s,1}`$ be the [embedding](../definitions/grh_embed_h.md) of the compact unitary group, acting on the $`\kappa`$-summand and fixing the other basis vectors. The [open-cell chart](../definitions/grh_open_cell_chart.md) $`\Phi=\varphi_{\mathfrak s}`$ is

```math
\Phi(Z,\theta,q,y,r)=u(q)\,\iota(C(\sigma(\theta,0)))\,\gamma_Z\,\bigl(u(r)\,\iota(C(y))\bigr)^{-1}.
```

Here $`\gamma_Z`$ is the [Gram section](../definitions/grh_gram_section.md). To specify its matrix, let $`P=[e_1,\ldots,e_\varrho,z]`$ be the [frame columns](../definitions/grh_frame_cols.md) and $`Q=[e_1^*,\ldots,e_\varrho^*,x_{k_0}]`$ the [dual frame columns](../definitions/grh_dual_frame_cols.md), that is, $`P=[X,z]`$ and $`Q=[D,x_{k_0}]`$, where $`z`$ and $`x_{k_0}`$ denote the indicated standard basis vectors, and write $`D_t=\mathrm{diag}(1,\ldots,1,t)`$ of size $`n`$. For $`Z\in\mathbb D_{\mathfrak s}`$ put $`s=\sqrt{1-|\xi(Z)|^2}`$, $`\Upsilon(Z,H)=D_0-1-D_0H^{-1}(1-D_{1/2})Z^{-1}D_2`$, and $`S_Z=(P \Upsilon(Z,Z^*)+Q D_s)Z`$. Then

```math
\gamma_Z=1+(S_Z-P)P^*+\bigl((P(Z^*)^{-1}-S_Z\Upsilon(Z^*,Z))D_{s^{-1}}-Q\bigr)Q^*.
```

For $`Z\notin\mathbb D_{\mathfrak s}`$ the section is the identity.

There exists a real-linear isomorphism $`e:E\to\mathrm{Mat}_I(\mathbb R)`$ preserving the given volume measures such that, for every $`p=(Z,\theta,q,y,r)\in E`$ with $`Z\in\mathbb D_{\mathfrak s}`$, the matrix-valued map $`\Phi`$ is real Fréchet differentiable at $`p`$ and

```math
\left|\det_{\mathbb R}\bigl(e^{-1}\circ\mathrm{sc}\circ L_\Phi(p)\bigr)\right|
=\mathfrak d_1(Z)^{k-1}\,d(\sigma(\theta,0))\,d(y),
\qquad L_\Phi(p)v=(\mathrm{dlog}_{J_1}\Phi)_p(v)=\Phi(p)^*J_1\,\Phi'(p)(v).
```

Since $`k_0\in\kappa`$, the natural-number exponent $`k-1`$ is ordinary subtraction. The other four coordinates of $`p`$ are unrestricted.

## Proof

Let $`V`$ be the matrix of basis columns indexed by $`\kappa`$ obtained from $`W`$ by replacing $`x_{k_0}`$ by $`z`$. Write $`\pi_\Theta`$ for projection onto the first factor of $`\Theta\times\mathrm{Mat}_{\kappa^\circ}(\mathbb R)`$. The [chart coordinate map](../definitions/grh_chart_coords.md) $`\mathrm{coords}_{\mathfrak s}`$ reads the following five coordinates from a matrix $`S`$:

```math
\mathrm{coords}_{\mathfrak s}(S)=\Bigl(Q^*SP,\ \pi_\Theta\sigma^{-1}\mathrm{sc}(V^*SV),\ (X^*SV,\mathrm{sc}(X^*SX)),\ -\mathrm{sc}(W^*SW),\ (-D^*SW,-\mathrm{sc}(D^*SD))\Bigr).
```

Each column matrix used in a square compression is a basis inclusion, so applying $`\mathrm{sc}`$ after compression gives the corresponding submatrix of $`\mathrm{sc}(S)`$. Put $`f=\mathrm{coords}_{\mathfrak s}\circ\mathrm{sk}`$. The three square blocks indexed by $`X,W,D`$ read all the real entries internal to each block, up to sign. The $`\Theta`$ component reads the $`z`$ diagonal and the pairs between $`z`$ and $`\kappa^\circ`$. The block $`Q^*SP`$ reads the pairs between $`D`$ and $`X`$, $`D`$ and $`z`$, $`k_0`$ and $`X`$, and $`k_0`$ and $`z`$. The rectangular blocks read the pairs between $`X`$ and $`z`$, $`X`$ and $`\kappa^\circ`$, and $`D`$ and $`W`$. This accounts for each diagonal and each unordered pair exactly once. For a pair read as a complex entry, the two real inputs $`(a,b)`$ give real and imaginary parts $`((a-b)/\sqrt2,(a+b)/\sqrt2)`$ in the chosen order, up to the indicated sign. Their squared sum is $`a^2+b^2`$.

Let $`q_E`$ be the sum of the squares of the real entries and squared moduli of the complex entries in $`E`$. The preceding count gives $`q_E(f(m))=\sum_{i,j}m_{ij}^2`$, so $`f`$ is injective. Since $`k\ge1`$, the real dimension of $`E`$ is
```math
2n^2+1+2(k-1)+2(2\varrho k+\varrho^2)+k^2=(2\varrho+k+1)^2=|I|^2.
```
Thus $`e=f^{-1}`$ exists. Both product volumes have [Gaussian normalization](../definitions/grh_has_gaussian_integral.md): at $`t=\pi`$ the one-coordinate integrals of $`\exp(-\pi x^2)`$ on $`\mathbb R`$ and $`\exp(-\pi |z|^2)`$ on $`\mathbb C`$ are $`1`$, so their finite products are $`1`$. The pushforward by $`f`$ and the given volume on $`E`$ are additive Haar measures integrating $`\exp(-\pi q_E)`$ to $`1`$. Uniqueness up to scale makes them equal, so $`e`$ preserves volume and depends only on the shape. For every skew-Hermitian $`S`$, the reconstruction of a skew-Hermitian matrix from its real coordinates gives $`e^{-1}\mathrm{sc}(S)=\mathrm{coords}_{\mathfrak s}(S)`$.

Fix $`p`$ with $`Z\in\mathbb D_{\mathfrak s}`$. Write $`q=(a,b)`$, $`r=(a',b')`$, and denote the two chart factors by $`A=u(q)\iota(C(\sigma(\theta,0)))`$ and $`B=u(r)\iota(C(y))`$, viewed as functions on $`E`$. The linear coordinate projections and the map $`\theta\mapsto\sigma(\theta,0)`$ are differentiable. Thus [the logarithmic derivative of a unipotent factor times an embedded Cayley factor](grh_log_deriv_u_unipotent_of_mul_embed_h.md) gives differentiability of $`A`$ and $`B`$. By [the local agreement of the Gram section with the section matrix](grh_gram_section_eventually_eq.md), the section agrees locally with the [section matrix](../definitions/grh_section_matrix.md) $`\gamma_{Z,Z^*,s}`$ at $`Z`$, and [the differentiability of the section matrix on the open cell](grh_differentiable_at_section_matrix.md) gives its differentiability there. Composing with the projection to $`Z`$ gives differentiability on $`E`$ at $`p`$. Matrix products are differentiable, and matrix inversion is differentiable at the invertible matrix $`B(p)`$. Hence $`\Phi=A\gamma B^{-1}`$ is differentiable at $`p`$.

In the rest of the proof undifferentiated factors are evaluated at $`p`$. Put $`\delta=1-|\xi(Z)|^2>0`$, $`\Delta=D_{s^{-1}}`$, $`Y=\Upsilon(Z,Z^*)`$, and $`Y'=\Upsilon(Z^*,Z)`$. Set

```math
K=1+P\bigl((Z^{-1}\Delta-1)P^*+Y'\Delta Q^*\bigr),\qquad R=1+Q(P-Q)^*.
```

The columns of $`P`$ and $`Q`$ are disjoint standard basis vectors. Thus $`KP=PZ^{-1}\Delta`$, $`KQ=Q+PY'\Delta`$, and $`K`$ fixes their common orthogonal complement. The section formula gives $`\gamma P=(PY+QD_s)Z`$ and $`\gamma Q=(P(Z^*)^{-1}-\gamma P Y')\Delta`$. Since $`D_s\Delta=1`$, it follows that

```math
\gamma KP=Q+PY\Delta,\qquad \gamma KQ=P(Z^*)^{-1}\Delta.
```

The section fixes the common orthogonal complement as well. The formula for $`R`$ gives $`RP=P+Q`$ and $`RQ=0`$, and $`R`$ fixes the common orthogonal complement. These identities show that both $`K-1`$ and $`\gamma K-R`$ have image in the column span of $`P`$.

For a tangent vector $`v`$, use $`L_A(v)`$, $`L_B(v)`$, and $`L_\gamma(v)`$ for the logarithmic derivatives at $`p`$. The formula in the logarithmic derivative lemma for a unipotent factor times an embedded Cayley factor expresses $`L_A(v)`$ and $`L_B(v)`$ as values of the [Bessel tangent map](../definitions/grh_bessel_tangent.md) $`\mathfrak b_{\mathfrak s}`$, whose image and adjoint image lie in the span of the columns of $`W,D`$. This span is orthogonal to $`P`$. In particular both matrices annihilate $`P`$ on the right and are annihilated by $`P^*`$ on the left. The product rule for the logarithmic derivative, applied also to $`B^{-1}B=1`$, now gives

```math
\begin{aligned}
S(v)&=(BK)^*L_\Phi(p)v\,(BK)\\
&=(\gamma K)^*L_A(v)(\gamma K)+K^*L_\gamma(v)K-K^*L_B(v)K\\
&=R^*L_A(v)R+K^*L_\gamma(v)K-L_B(v).
\end{aligned}
```

Since the logarithmic derivative is skew-Hermitian, $`L_\Phi(p)v`$ is skew-Hermitian, so $`S(v)`$ is also skew-Hermitian. Set $`T=e^{-1}\circ\mathrm{sc}\circ L_\Phi(p)`$ and $`\widetilde T(v)=\mathrm{coords}_{\mathfrak s}(S(v))`$. For complex $`h\times\ell`$ matrices, the complex matrix of $`U\mapsto A_0 U B_0`$ in the entry basis is the Kronecker product $`A_0\otimes B_0^{\mathsf T}`$ in row order. Its complex determinant is $`(\det A_0)^\ell(\det B_0)^h`$, and restriction to real scalars gives $`|\det A_0|^{2\ell}|\det B_0|^{2h}`$. In particular, on all complex $`h\times h`$ matrices, $`U\mapsto M^*UM`$ has real determinant $`|\det M|^{4h}`$. Every complex matrix decomposes uniquely as $`S_1+iS_2`$ with $`S_1,S_2`$ skew-Hermitian. Congruence acts identically on the two copies, so its determinant on the full space is the square of its real determinant on one copy. Thus on skew-Hermitian matrices its absolute determinant is $`|\det M|^{2h}`$, also after conjugation by the coordinate isomorphism $`e^{-1}\circ\mathrm{sc}`$. Taking $`M=BK`$ and using $`e^{-1}\mathrm{sc}(S(v))=\mathrm{coords}_{\mathfrak s}(S(v))`$ gives

```math
|\det_{\mathbb R}\widetilde T|=|\det(BK)|^{2|I|}|\det_{\mathbb R}T|.
```

We compute the diagonal blocks of $`\widetilde T`$. Write $`v=(\dot Z,\dot\theta,(\dot a,\dot b),\dot y,(\dot a',\dot b'))`$. In the first coordinate $`Q^*S(v)P`$, the $`A`$ term vanishes because $`RQ=0`$, and the $`B`$ term vanishes because $`L_B(v)P=0`$. Using $`L_\gamma(v)=\gamma^*J_1d\gamma_p(v)`$ and the formulas for $`\gamma KQ`$ and $`KP`$, the remaining term is

```math
\bigl((Z^*)^{-1}\Delta\bigr)^*\,P^*J_1d\gamma_p(v)P\,Z^{-1}\Delta.
```

[The mixed Gram matrix of the frame and its section image](grh_frame_cols_gram_section_matrix.md) reads $`P^*J_1\gamma_{Z,Z^*,s}P=Z`$. Differentiating it and using the local agreement of the section with that matrix gives $`P^*J_1d\gamma_p(v)P=\dot Z`$. The first coordinate therefore depends only on $`\dot Z`$. Each of the two multiplying matrices in the resulting first block has determinant of modulus $`|\det Z|^{-1}\delta^{-1/2}=\mathfrak d_1(Z)^{-1/2}`$, by [the factorization of the real Gram discriminant by the inverse corner](grh_gram_disc_real_eq.md). The real determinant of two-sided multiplication on complex matrices gives absolute determinant $`\mathfrak d_1(Z)^{-2n}`$ for this block, since each multiplier contributes the $`2n`$-th power of its determinant modulus.

For the remaining diagonal blocks we may set $`\dot Z=0`$, which makes $`L_\gamma(v)=0`$. Put $`m=\sigma(\theta,0)`$, $`\dot m=\sigma(\dot\theta,0)`$, and let $`L_C(m)`$ denote the compact Cayley logarithmic derivative with Gram matrix $`1`$. The tangent formula of the logarithmic derivative lemma gives

```math
\begin{aligned}
W^*L_A(v)W&=L_C(m)\dot m,\\
D^*L_A(v)W&=\dot a\,C(m),\\
D^*L_A(v)D&=\mathrm{sk}\bigl(\dot b+\mathrm{sc}(\tfrac12(a\dot a^*-\dot a a^*))\bigr).
\end{aligned}
```

Indeed these three compressions of $`\mathfrak b_{\mathfrak s}`$ select, respectively, its $`W,W`$ term, its $`D,W`$ term, and its $`D,D`$ term, since $`W^*W=D^*D=1`$ and $`W^*D=0`$. The same formulas for $`B`$ use $`(y,\dot y,a',\dot a',\dot b')`$ in place of $`(m,\dot m,a,\dot a,\dot b)`$.

For the $`\Theta`$ and first $`\mathcal U`$ coordinates, $`RX-D=X`$ and $`RV-W`$ has only one nonzero column, namely $`z`$ at $`k_0`$. Both differences have image in the span of $`P`$, so they drop out on either side of $`L_A(v)`$. The $`B`$ term vanishes in the blocks with $`X^*`$ on the left. Also $`V^*L_B(v)V`$ has zero $`k_0`$ row and column because the corresponding column of $`V`$ is $`z`$ in the span of $`P`$. By the inverse formula for the skew-column equivalence, its contribution to the $`\Theta`$ coordinate is zero. The three diagonal maps in the order $`\Theta`$, complex rectangular matrices, real square matrices are consequently

```math
\dot\theta\mapsto\pi_\Theta\sigma^{-1}\mathrm{sc}\bigl(L_C(m)\sigma(\dot\theta,0)\bigr),\qquad
\dot a\mapsto\dot a C(m),\qquad \dot b\mapsto\dot b.
```

The extra term in the real square coordinate depends only on $`\dot a`$, so this block is lower triangular. To compute the first determinant, put $`H_t=1-\tfrac12\mathrm{sk}(t)`$. For the identity form and every real $`\kappa\times\kappa`$ matrix $`t`$, this denominator is invertible by [the compact-dual Cayley-chart facts, part 3](grh_compact_dual_haar_measure.md). Differentiating $`C(t)=2H_t^{-1}-1`$ and multiplying on the left by $`C(t)^*`$ gives
```math
L_C(t)\dot t=(H_t^{-1})^*\mathrm{sk}(\dot t)H_t^{-1},
```
since $`C(t)^*H_t^{-1}=(H_t^{-1})^*`$. At $`m=\sigma(\theta,0)`$ the $`\kappa^\circ`$ square block of $`\mathrm{sk}(m)`$ is zero, so the corresponding block of $`H_m`$ is the identity. Extend the column map to all skew-Hermitian coordinates by sending $`(\dot\theta,N)`$ to
```math
L_C(m)\sigma(\dot\theta,0)+\mathrm{diag}(0,N),
```
where $`N`$ is skew-Hermitian on $`\kappa^\circ`$ and $`k_0`$ is placed first. In column and complementary-block coordinates this map is lower triangular, with the displayed $`\Theta`$ map and the identity on its diagonal. After congruence by $`H_m`$, the first summand becomes $`\mathrm{sk}(\sigma(\dot\theta,0))`$, with column coordinate $`\dot\theta`$ and zero complementary block. The second summand acquires complementary block $`N`$, since the complementary block of $`H_m`$ is the identity. The composite is therefore upper triangular with both diagonal blocks equal to the identity. Congruence has absolute determinant $`|\det H_m|^{2k}`$, so the $`\Theta`$ map has absolute determinant $`|\det H_m|^{-2k}=d(m)`$. The second has real determinant $`|\det C(m)|^{2\varrho}=1`$ by the real determinant of two-sided multiplication and the fact that unitary matrices have determinant of modulus $`1`$. The last map is the identity, using $`\mathrm{sc}\circ\mathrm{sk}=1`$, which follows entrywise from the displayed coordinate formulas. Thus the absolute determinant of this block is $`d(m)`$.

For the last two chart coordinates, restrict to variations of $`(y,r)`$. The $`A`$ term then vanishes, and the minus signs in $`\mathrm{coords}_{\mathfrak s}`$ cancel the minus sign on $`L_B(v)`$. The block is lower triangular in the order $`\dot y,\dot a',\dot b'`$. Its diagonal maps are $`\mathrm{sc}\circ L_C(y)`$, right multiplication by $`C(y)`$, and the identity, by the three compressions for $`B`$ above. The first map is congruence by $`H_y^{-1}`$ in the full skew-Hermitian coordinates, by the derivative formula above. Its absolute determinant is $`|\det H_y|^{-2k}=d(y)`$. The other two have determinant $`1`$ by the same unitary determinant and coordinate identities.

The first block depends only on $`\dot Z`$, and the next block receives no contribution from $`(\dot y,\dot r)`$. Hence the determinant of a block lower triangular endomorphism, applied in the three groups of coordinates just computed, gives

```math
|\det_{\mathbb R}\widetilde T|=\mathfrak d_1(Z)^{-2n}d(m)d(y).
```

Finally, in the decomposition into the span of $`P`$, the span of $`Q`$, and their common orthogonal complement, $`K`$ is upper triangular by blocks with diagonal $`Z^{-1}\Delta,1,1`$. Thus $`|\det K|=\mathfrak d_1(Z)^{-1/2}`$. Also $`|\det B|=1`$, since $`B`$ preserves $`J_1`$ and so has determinant of modulus $`1`$. Since $`\mathfrak d_1(Z)=|\det Z|^2\delta>0`$, we may divide by the congruence factor $`|\det(BK)|^{2|I|}=\mathfrak d_1(Z)^{-|I|}`$. This gives $`|\det_{\mathbb R}T|=\mathfrak d_1(Z)^{|I|-2n}d(m)d(y)`$. The count $`|I|=2\varrho+k+1`$ gives $`|I|-2n=k-1`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/CellNeighbourhood.lean#L67-L114)

```lean
/-- For some measure-preserving real-linear identification e of the parameter space, at every p
with Z in Ω the chart `openCellChart` is differentiable and its logarithmic derivative has
|det| equal to g(Z)^{|κ|−1} times two Cayley weights `cayleyDensity`; g(Z) = |det Z|² − |D_ϱ|²
(`gramDiscReal`), D_ϱ the leading principal minor of order ϱ of Z. -/
lemma openCellChart_jacobian {𝔰 : Shape} : ∃ e : _ ≃ₗ[ℝ] _, MeasurePreserving e ∧
  ∀ p ∈ 𝔰.openCell ×ˢ Set.univ, DifferentiableAtU (@openCellChart 𝔰) p ∧
  |(e.symm.1 ∘ₗ skewCoords ∘ₗ logDerivU openCellChart p).det| = gramDiscReal p.1 ^ (𝔰.k - 1) *
  (cayleyDensity 1 (skewColumnEquiv 𝔰.k₀ (p.2.1, 0)) * cayleyDensity 1 p.2.2.2.1) := by
  cases Nat.exists_eq_add_of_lt (@Fintype.card_pos _ _ ⟨𝔰.k₀⟩)
  refine exists_symm_eq_chartCoords_skewOfReal.imp fun e ↦ .imp_right fun _ p ⟨hp@⟨_, _⟩, _⟩ ↦ ?_
  obtain ⟨⟨_, hγ⟩, s⟩ := differentiableAt_sectionMatrix hp, hasStrictFDerivAt_snd (𝕜 := ℝ) (p := p)
  obtain ⟨⟨a⟩, b, γ, d⟩ :=
    logDerivU_unipotentOf_mul_embedH (((skewColumnEquiv _).hasStrictFDerivAt.comp p (s.fst.prodMk
    (hasStrictFDerivAt_const ..))).prodMk s.snd.fst).hasFDerivAt,
    logDerivU_unipotentOf_mul_embedH s.snd.snd.hasFDerivAt, (hγ.congr_of_eventuallyEq
    (gramSection_eventuallyEq hp)).comp p hasFDerivAt_fst, cornerDefect_pos hp; extract_lets F at b
  have h : DifferentiableAtU openCellChart p := (a.mul ⟨_, γ⟩).mul
    (by simpa only [Ring.inverse_unit] using! b.1.inverse ⟨_, rfl⟩)
  let Δ := @diagLast 𝔰 (√(cornerDefect p.1))⁻¹; let R := 1 + 𝔰.dualFrameCols * (𝔰.frameCols -
    𝔰.dualFrameCols)ᴴ
  let M A B := 𝔰.frameCols * ((A * Δ - 1) * 𝔰.frameColsᴴ + B * Δ * 𝔰.dualFrameColsᴴ)
  let K := 1 + M p.1⁻¹ (sectionCoeff p.1ᴴ)
  have : (gramSection p.1).1.1 * K = R + M (sectionCoeff p.1) p.1ᴴ⁻¹ := by
    simp +zetaDelta [coe_gramSection, *, mul_mul_eq_of_mul_eq (diagLast_sqrt_mul_inv _)]; abel
  have q v A B : besselTangent v * M A B = 0 ∧
    (M A B)ᴴ * besselTangent v = 0 := by simp [M, besselTangent]
  have t := abs_det_skew_congruence e.symm (F p * K) (skewCoords ∘ₗ logDerivU openCellChart p)
  generalize hT : (e.symm.1 ∘ₗ _ : End ..) = T at t
  have hT w : T w = _ := .trans (by simp [← hT, conjTranspose_logDerivU, *])
    congr(chartCoords (Kᴴ * $(sub_eq_of_eq_add (logDerivU_mul h b.1 w)) * K)).symm
  simp [openCellChart, logDerivU_mul a ⟨_, γ⟩, *, F,
    (logDerivU.eq_1 ..).trans congr(_ ∘ₗ $γ.fderiv.1),
    mul_mul_eq_of_mul_eq (conjTranspose_mul _ K).symm, mul_mul_eq_of_mul_eq (q ..).2] at hT
  rw [det_mul, det_one_add_mul_comm, det_eq_mul_of_block_triangular, det_eq_mul_of_block_triangular,
    abs_mul, abs_mul, det_mulLeft_mulRight_real (p.1ᴴ⁻¹ *
    Δ)ᴴ (p.1⁻¹ * Δ), abs_det_logDerivU_col_eq_cayleyDensity, ← LinearMap.det_conj _ (.prodAssoc ..),
    det_eq_mul_of_block_triangular, det_mulLeft_mulRight_real 1 (cayleyChart 1 (skewColumnEquiv _
    (p.2.1, 0))).1.1, det_eq_mul_of_block_triangular 1, det_eq_mul_of_block_triangular
    (skewCoords ∘ₗ logDerivU (cayleyChart 1) p.2.2.2.1), det_eq_mul_of_block_triangular _ _
    (LinearMap.id.ext _), det_mulLeft_mulRight_real 1 (cayleyChart 1 p.2.2.2.1).1.1] at t
  simpa [abs_det_logDerivU_cayleyChart, mul_pow, pow_mul, Δ, diagLast, d.le, abs_of_pos, *,
    gramDiscReal_eq, prod_univ_castSucc, pow_add, field] using t.symm
  all_goals simp [*, K, chartCoords, Prod.mk_zero_zero, LinearEquiv.prodAssoc]
  rotate_right; exact fun _ ↦ .trans (by simp [R, M, besselTangent]) congr(_ * (_ *
    ($(((mulLeftLinearMap .. ∘ₗ mulRightLinearMap ..).toContinuousLinearMap.hasFDerivAt.comp _ hγ
    ).unique ((hasFDerivAt_id _).congr_of_eventuallyEq
    (.of_forall (@frameCols_gram_sectionMatrix _)))) _ * _)))
  all_goals simp [entrywise, @skewCoords.eq_1 𝔰.BesselIndex, inclMatrix, -re_sum, -im_sum, R,
    skewOfReal,
    sum_univ_castSucc, -Matrix.mul_sub, -Matrix.add_mul]; clear * -; simp [besselTangent,
    inclMatrix, mul_apply, -map_add] <;> first | (intros; simp [skewOfReal]; grind) |
    aesop (add simp skewCoords)
```
