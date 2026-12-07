---
type: lemma
title: "Unfolding bound over the Bessel unipotent group when frame entries stay bounded"
status: draft
source:
  kind: note
depends_on: [grh_is_unimodular_haar_of_free_entries, grh_measure_preserving_free_entries_bessel_haar, grh_injective_free_entries_bessel_u, grh_bessel_s_le_normalizer_bessel_u, grh_measure_preserving_haar_u, grh_mem_unitri_group_of_mem_bessel_u, grh_lift_unitri_mem_bessel_u, grh_frame_matrix_mul, grh_mem_bessel_u0_iff]
uses_definitions: [grh_shape_n, grh_bessel_u, grh_bessel_haar0, grh_frame_matrix, grh_bessel_quot_measure, grh_haar_u, grh_bessel_haar, grh_lift_unitri, grh_orbit_measure, grh_has_cutoff, grh_fi_level, grh_floor_of, grh_free_entries, grh_shape_j1, grh_is_cutoff]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "lintegral_mul_le_of_frameMatrix_le"
  module: "New.RealPlace.SobolevCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/SobolevCell.lean"
  lines: "38-54"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`n=\varrho+1`$ [frame vectors](../definitions/grh_shape_n.md), let $`G_1`$ be the complex unitary group of the full Hermitian space with its Haar measure $`\mu=\mu_{J_{T_1}}`$ (the [Cayley-chart measure](../definitions/grh_haar_u.md)), and let $`d\dot g_{\mathfrak s}`$ be the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md). Let $`\mathsf U`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), $`\mathsf U^0\le\mathsf U`$ the subgroup fixing every frame vector $`e_1,\dots,e_\varrho,z`$ with its [measure](../definitions/grh_bessel_haar0.md) $`\nu_0`$, and $`\mathsf S=Q_n\le G_1`$ the Bessel subgroup (unitriangular on the frame). For $`s\in G_1`$ let $`s[f,f]`$ be its [frame submatrix](../definitions/grh_frame_matrix.md).

Let $`w,\varphi\colon G_1\to[0,\infty]`$ be measurable, let $`K\in[0,\infty]`$ and $`R\in\mathbb R`$, and assume:

- $`w(\gamma g)=w(g)`$ for every $`\gamma\in\mathsf S`$ and $`g\in G_1`$;
- $`\int_{\mathsf U^0}\varphi(uy)\,d\nu_0(u)\le K`$ for every $`y\in G_1`$;
- for every $`y\in G_1`$ with $`\varphi(y)\ne0`$ and every $`s\in\mathsf U`$ with $`\varphi(sy)\ne0`$, all entries satisfy $`|s[f,f]_{ab}|\le R`$;
- $`1\le R`$.

Then
```math
\int_{G_1}\varphi(y)\,w(y)\,d\mu(y)\le K\,(2R)^{2n^2}\int_{G_1}w(y)\,d\dot g_{\mathfrak s}(y),
```
an inequality in $`[0,\infty]`$.

## Proof

Throughout, $`\mathsf U`$, $`\mathsf U^0`$ and $`G_1`$ carry the Borel $`\sigma`$-algebras of their subspace topologies from the matrix space. $`G_1`$ is second countable, so the Borel $`\sigma`$-algebra of a product of these spaces is the product $`\sigma`$-algebra, and continuous maps between them are measurable. Let $`\nu=du_{\mathfrak s}`$ be the [measure](../definitions/grh_bessel_haar.md) on $`\mathsf U`$, $`\nu=\Psi_*(\lambda_E\otimes\nu_0)`$, where $`E=\mathbb C^{\{(a,b):0\le a< b< n\}}`$ carries the product $`\lambda_E`$ of planar Lebesgue measures and $`\Psi(x,v)=v\mathrm{lift}(x)`$, with $`\mathrm{lift}`$ the [lift of a unitriangular matrix](../definitions/grh_lift_unitri.md). Put

```math
C=K\,(2R)^{2n^2}\in[0,\infty].
```

**Step 1 (properties of $`\nu`$).** We apply [the unimodularity criterion via free entries](grh_is_unimodular_haar_of_free_entries.md) with $`S=\mathsf U`$. Let $`P(i,j)`$ be the relation $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ for the [levels](../definitions/grh_fi_level.md); by the definition of $`\mathsf U`$, $`u\in\mathsf U`$ if and only if $`u_{ij}=\delta_{ij}`$ whenever $`P(i,j)`$. Let $`p(a,i)`$ be the predicate $`a<\mathrm{lev}(i)<2\varrho-a`$, so $`p(a,i)\iff\neg P(e_{a+1},i)\wedge\mathrm{lev}(i)<2\varrho-a`$ because $`\mathrm{lev}(e_{a+1})=a`$. For $`0\le a<\varrho`$ the pairs with $`p(a,i)`$ are exactly the pairs of the free-entry set of [the free-entry measure preservation](grh_measure_preserving_free_entries_bessel_haar.md):

- $`i`$ in the middle block: $`\mathrm{lev}(i)=\varrho`$, and $`a<\varrho<2\varrho-a`$ always holds;
- $`i=e_{b+1}`$: $`\mathrm{lev}(i)=b`$, and $`b<2\varrho-a`$ always holds since $`a+b\le2\varrho-2`$, so $`p(a,i)\iff a< b`$;
- $`i`$ the last-block index with label $`b\in\{0,\ldots,\varrho-1\}`$: $`\mathrm{lev}(i)=2\varrho-b`$, and $`a<2\varrho-b`$ always holds, so $`p(a,i)\iff a< b`$.

Hence the map $`F`$ of that result is the [free-entry map](../definitions/grh_free_entries.md) $`\mathrm{ent}_p`$ restricted to $`\mathsf U`$. The hypotheses of the criterion hold. The Bessel subgroup $`\mathsf S=Q_n`$ normalizes $`\mathsf U`$ by [the normalizer inclusion](grh_bessel_s_le_normalizer_bessel_u.md) (with $`T=T_1`$; the clause "$`n< n`$" there is false, so its $`Q_n`$ is the $`\mathsf S`$ of the criterion, with the [floor](../definitions/grh_floor_of.md) $`n=\varrho+1`$ on $`\kappa`$). Trivially $`\mathsf U\le\mathsf U`$. The map $`u\mapsto\mathrm{ent}_p(u)`$ is injective on $`\mathsf U`$ by [injectivity of the free entries](grh_injective_free_entries_bessel_u.md). It carries $`\nu`$ to Lebesgue measure by [the free-entry measure preservation](grh_measure_preserving_free_entries_bessel_haar.md). The criterion therefore gives: $`\nu`$ is invariant under right translations and under inversion, $`\nu`$ is $`\sigma`$-finite (hence s-finite), and the action of $`\mathsf U`$ on $`G_1`$ by left multiplication [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\nu`$.

**Step 2 (properties of $`\mu`$).** The [Gram matrix](../definitions/grh_shape_j1.md) $`J_{T_1}`$ is real symmetric with $`J_{T_1}^2=I`$ (its outer blocks are identity pairings and its middle block is $`\mathrm{diag}(I_\kappa,-1)`$). So it is a Hermitian involution. For $`u\in G_1`$, apply [measure preservation for Cayley-chart measures](grh_measure_preserving_haar_u.md) with $`J=J'=J_{T_1}`$, $`a=u`$, $`b=I`$, $`\varepsilon=1`$ and the bijection $`\phi(g)=ug`$ of $`G_1`$. Its hypothesis $`b^*(\varepsilon J)b=J'`$ holds trivially, so $`\phi_*\mu=\mu`$, that is, $`\mu(\{g:ug\in A\})=\mu(A)`$ for every measurable $`A`$. Moreover $`\mu`$ is s-finite. It is the pushforward along the Cayley chart of the restriction to $`\Omega_J`$ of $`w_J\,d\lambda`$ (definition of the [Cayley-chart measure](../definitions/grh_haar_u.md)). A measure with a measurable density with respect to the $`\sigma`$-finite Lebesgue measure is s-finite, and restrictions (pullbacks along a measurable embedding) and pushforwards of s-finite measures are s-finite (standard facts on s-finite measures, e.g. Mathlib's `SFinite` instances for `withDensity`, `comap` along measurable embeddings and `map`).

**Step 3 (unfolding).** The group $`\mathsf U`$ has continuous, hence measurable, inversion. It acts on $`G_1`$ by left multiplication, and $`(u,g)\mapsto ug`$ is continuous, hence measurable for the product $`\sigma`$-algebra; so is $`(g,u)\mapsto u^{-1}g`$. By definition, the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md) $`d\dot g_{\mathfrak s}`$ is the [orbit measure](../definitions/grh_orbit_measure.md) $`\beta_\nu\mu`$ for this action: $`d\dot g_{\mathfrak s}=\beta\,d\mu`$, where $`\beta\colon G_1\to[0,\infty]`$ is the chosen function. Since the action [admits a cutoff](../definitions/grh_has_cutoff.md) (Step 1), the chosen $`\beta`$ is a [cutoff](../definitions/grh_is_cutoff.md): it is measurable and $`\int_{\mathsf U}\beta(ug)\,d\nu(u)=1`$ for every $`g\in G_1`$.

*Claim (unfolding).* For every measurable $`f\colon G_1\to[0,\infty]`$,

```math
\int_{G_1}\int_{\mathsf U}f(uy)\,d\nu(u)\,d\dot g_{\mathfrak s}(y)=\int_{G_1}f(y)\,d\mu(y).
```

*Proof of the claim.* We use Tonelli's theorem for s-finite measures and measurable $`[0,\infty]`$-valued integrands on a product: write each measure as a countable sum of finite measures, apply Tonelli's theorem to each pair of finite summands, and interchange the countable sums with the integrals by monotone convergence. Both $`\nu`$ (Step 1) and $`\mu`$ (Step 2) are s-finite. The function $`(y,u)\mapsto f(uy)\beta(y)`$ is measurable, so $`y\mapsto\int_{\mathsf U}f(uy)\,d\nu(u)`$ is measurable, and integrating it against $`d\dot g_{\mathfrak s}=\beta\,d\mu`$ (a measure with the measurable density $`\beta`$) gives

```math
\int_{G_1}\int_{\mathsf U}f(uy)\,d\nu(u)\,d\dot g_{\mathfrak s}(y)=\int_{G_1}\beta(y)\int_{\mathsf U}f(uy)\,d\nu(u)\,d\mu(y)=\int_{\mathsf U}\int_{G_1}f(uy)\beta(y)\,d\mu(y)\,d\nu(u),
```

the second equality by Tonelli. Fix $`u\in\mathsf U`$. By Step 2 the pushforward of $`\mu`$ under $`y\mapsto uy`$ is $`\mu`$, so $`\int_{G_1}F(uy)\,d\mu(y)=\int_{G_1}F\,d\mu`$ for every measurable $`F\colon G_1\to[0,\infty]`$. Take $`F(y)=f(y)\beta(u^{-1}y)`$, which is measurable with $`F(uy)=f(uy)\beta(y)`$. Hence the inner integral equals $`\int_{G_1}f(y)\beta(u^{-1}y)\,d\mu(y)`$. The function $`(y,u)\mapsto f(y)\beta(u^{-1}y)`$ is measurable, so Tonelli again gives

```math
\int_{\mathsf U}\int_{G_1}f(y)\beta(u^{-1}y)\,d\mu(y)\,d\nu(u)=\int_{G_1}f(y)\int_{\mathsf U}\beta(u^{-1}y)\,d\nu(u)\,d\mu(y).
```

Since $`\nu`$ is invariant under inversion (Step 1) and $`u\mapsto\beta(uy)`$ is measurable, $`\int_{\mathsf U}\beta(u^{-1}y)\,d\nu(u)=\int_{\mathsf U}\beta(uy)\,d\nu(u)=1`$ by the [cutoff property](../definitions/grh_is_cutoff.md). The right side is therefore $`\int_{G_1}f\,d\mu`$, which proves the claim.

Apply the claim to the measurable function $`f=\varphi w`$:

```math
\int_{G_1}\varphi(y)w(y)\,d\mu(y)=\int_{G_1}I(y)\,d\dot g_{\mathfrak s}(y),\qquad I(y)=\int_{\mathsf U}\varphi(uy)\,w(uy)\,d\nu(u).
```

Below we show, for every $`y\in G_1`$,

```math
I(y)\le C\,w(y).\qquad(\ast)
```

Granting $`(\ast)`$, monotonicity of the integral and the identity $`\int Cw\,d\dot g_{\mathfrak s}=C\int w\,d\dot g_{\mathfrak s}`$ (valid since $`w`$ is measurable) give the claim

```math
\int_{G_1}\varphi w\,d\mu\le\int_{G_1}C\,w(y)\,d\dot g_{\mathfrak s}(y)=K\,(2R)^{2n^2}\int_{G_1}w\,d\dot g_{\mathfrak s}.
```

Here $`(2R)^{2n^2}\ge0`$ is a real number, read in $`[0,\infty]`$.

**Step 4 (reduction of $`(\ast)`$).** Fix $`y\in G_1`$. Every $`u\in\mathsf U`$ lies in $`Q_n=\mathsf S`$ by [the inclusion](grh_mem_unitri_group_of_mem_bessel_u.md) of $`\mathsf U`$ in $`Q_l`$ (with $`l=n`$, $`T=T_1`$). So the invariance hypothesis gives $`w(uy)=w(y)`$. The function $`u\mapsto\varphi(uy)`$ is measurable, so the constant $`w(y)`$ comes out of the integral:

```math
I(y)=\Phi_y\,w(y),\qquad \Phi_y=\int_{\mathsf U}\varphi(uy)\,d\nu(u).
```

It therefore suffices to prove $`\Phi_y\le C`$. If $`\varphi(uy)=0`$ for every $`u\in\mathsf U`$, then $`\Phi_y=0\le C`$. Otherwise fix $`u_0\in\mathsf U`$ with $`\varphi(u_0y)\ne0`$ and put $`y_0=u_0y`$, so $`\varphi(y_0)\ne0`$. Right translation $`u\mapsto uu_0`$ preserves $`\nu`$ (Step 1), so

```math
\Phi_y=\int_{\mathsf U}\varphi(uu_0y)\,d\nu(u)=\int_{\mathsf U}\varphi(uy_0)\,d\nu(u).
```

**Step 5 (coordinates on $`\mathsf U`$).** The map $`x\mapsto\mathrm{lift}(x)`$ is continuous: the entries of its matrix are polynomials in the $`x_{ab}`$ and their conjugates, the adjugate being polynomial. So $`\Psi`$ is continuous and $`(x,v)\mapsto\varphi(v\mathrm{lift}(x)y_0)`$ is measurable on $`E\times\mathsf U^0`$. The change of variables formula for the pushforward $`\nu=\Psi_*(\lambda_E\otimes\nu_0)`$ and Tonelli's theorem ($`\lambda_E`$ is $`\sigma`$-finite, and $`\nu_0`$, a pushforward of Lebesgue measure, is s-finite) give

```math
\Phi_y=\int_E g(x)\,d\lambda_E(x),\qquad g(x)=\int_{\mathsf U^0}\varphi\bigl(v\mathrm{lift}(x)y_0\bigr)\,d\nu_0(v).
```

Applying the second hypothesis at the point $`\mathrm{lift}(x)y_0`$ gives $`g(x)\le K`$ for every $`x\in E`$.

**Step 6 (support of $`g`$).** Let $`B=\{x\in E:|x_{ab}|\le R\text{ for all }a< b\}`$, a closed (hence measurable) box. We claim $`g(x)=0`$ for $`x\notin B`$. Suppose $`g(x)\ne0`$. The integrand of $`g(x)`$ is then not identically zero, so there is $`v\in\mathsf U^0`$ with $`\varphi(v\mathrm{lift}(x)y_0)\ne0`$. Put $`s=v\mathrm{lift}(x)`$. Then $`v\in\mathsf U^0\le\mathsf U`$, and $`\mathrm{lift}(x)\in\mathsf U`$ by [membership of the lift](grh_lift_unitri_mem_bessel_u.md) in $`\mathsf U`$, so $`s\in\mathsf U`$. Since $`\varphi(y_0)\ne0`$ and $`\varphi(sy_0)\ne0`$, the third hypothesis (at the point $`y_0`$) gives $`|s[f,f]_{ab}|\le R`$ for all $`a,b`$. Since $`\mathrm{lift}(x)\in\mathsf U`$, [multiplicativity of frame submatrices](grh_frame_matrix_mul.md) gives $`s[f,f]=v[f,f]\mathrm{lift}(x)[f,f]`$. Here $`v[f,f]=I_n`$ by [the characterization](grh_mem_bessel_u0_iff.md) of $`\mathsf U^0`$. Further, $`\mathrm{lift}(x)[f,f]`$ is read off from the explicit matrix $`M`$ in the [definition of the lift](../definitions/grh_lift_unitri.md). The rows and columns of the frame $`(e_1,\dots,e_\varrho,z)`$ cut out the block $`\begin{pmatrix}A&v_x\\0&1\end{pmatrix}=I+x`$, the upper unitriangular matrix with strict upper entries $`x`$ (here $`v_x`$ is the vector called $`v`$ in that definition). Hence $`s[f,f]=I+x`$, and $`|x_{ab}|=|s[f,f]_{ab}|\le R`$ for all $`a< b`$, that is, $`x\in B`$.

**Step 7 (volume bound).** By Steps 5 and 6, $`g`$ vanishes off $`B`$ and is bounded by $`K`$, so

```math
\Phi_y=\int_Bg\,d\lambda_E\le K\,\lambda_E(B).
```

The measure $`\lambda_E`$ is the product over the $`m=n(n-1)/2`$ pairs $`a< b`$ of planar Lebesgue measure, and $`B`$ is the product of closed discs of radius $`R`$. So $`\lambda_E(B)=(\pi R^2)^m`$. Since $`\pi\le4`$, $`\pi R^2\le(2R)^2`$. Since $`R\ge1`$, $`(2R)^2\ge1`$, and $`m\le n^2`$ (the pairs $`a< b`$ form a subset of $`\{0,\dots,n-1\}^2`$). Therefore

```math
\lambda_E(B)\le\bigl((2R)^2\bigr)^m\le\bigl((2R)^2\bigr)^{n^2}=(2R)^{2n^2}.
```

Multiplication by $`K\in[0,\infty]`$ is monotone, so $`\Phi_y\le K(2R)^{2n^2}=C`$. This proves $`(\ast)`$ and completes the proof.

## Formalization

```lean
lemma lintegral_mul_le_of_frameMatrix_le {𝔰 : Shape} {w φ : 𝔰.G₁ → _} {K R} (hw : Measurable w)
  (hφ : Measurable φ) (hwU : besselS.FixesLeft w) (h : ∀ y, ∫⁻ u, φ (u * y) ∂𝔰.besselHaar₀ ≤
  K) (hR : ∀ y, φ y ≠ 0 → ∀ s ∈ besselU, φ (s * y) ≠ 0 → ∀ a b, ‖frameMatrix s a b‖ ≤ R) (h1 : 1 ≤
  R) : ∫⁻ y, φ y * w y ≤ K * .ofReal ((2 * R) ^ (2 * 𝔰.n ^ 2)) * ∫⁻ y, w y ∂besselQuotMeasure :=
```
