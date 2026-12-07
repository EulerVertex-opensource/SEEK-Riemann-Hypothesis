---
type: definition
title: "Full and Cut Bessel Functions with Schur Bounds and Band Limits"
status: draft
depends_on: [grh_is_cut_pair, grh_has_schur_bound, grh_shape_r, grh_has_band_limits, lib_unitary_group_volume, grh_bessel_quot_measure, grh_bessel_u, grh_simple_root_sum, grh_embed_h, grh_wave, grh_in_cut, grh_bessel_size, grh_schur_le, grh_sieve_system, grh_band_const, grh_real_frame_gram, grh_norm_correlation, grh_open_cell_const, grh_bessel_correlation, grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BesselSystem"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "102-109"
  statement_hash: "858127771cea"
  proof_hash: "61f0847caccd"
uses_definitions: []
---

## Statement

Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set and $`k_0\in\kappa`$. Put $`k=|\kappa|`$ and $`n=\varrho+1`$. Let $`I_{\mathrm{Bessel}}`$ be the basis index set of the Hermitian space with $`\varrho`$ hyperbolic planes and middle summand $`X_0\oplus\mathbb Cz`$, with Gram matrix the identity on $`X_0=\mathbb C^\kappa`$ and $`-1`$ on $`z`$. Write $`r=|I_{\mathrm{Bessel}}|=2\varrho+k+1`$ for the [rank](grh_shape_r.md) and let $`G_1`$ be the complex unitary group of this space. Let $`b\in\mathbb R`$ and $`f\in\mathbb N`$.

A Bessel system $`\mathcal B`$ for $`(\mathfrak s,b,f)`$ consists of a finite nonempty index set $`I`$, two continuous maps $`W_{\mathrm{full}},W_{\mathrm{cut}}:G_1\to\mathbb C^I`$ with Euclidean target, a real number $`d>0`$ (the degree), a unitary representation $`\pi:U(1_\kappa)\to U(I)`$ given as a monoid homomorphism, and a function $`J_{\mathcal B}:\mathbb N\times Q\times Q\to\mathbb C`$, the band-limit form, where $`Q=(\mathbb C^\times)^{\mathbb N}`$ and $`U(1_\kappa)`$ is the unitary group of the identity form on $`X_0`$. It is required that these data satisfy the cut-pair, irreducibility, Schur-bound, rank and band-limit conditions below.

Write $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](grh_bessel_quot_measure.md), the measure on $`G_1`$ used to compute integrals over $`\mathsf U\backslash G_1`$, where $`\mathsf U`$ is the [Bessel unipotent subgroup](grh_bessel_u.md). Write $`\mu`$, or $`dy`$, for the default Haar measure on $`G_1`$. In nonnegative integrals $`\int^+`$, norms and products take values in $`[0,+\infty]`$. Write $`[x]_+`$ for $`\max(x,0)`$ regarded as an extended nonnegative real. Field inverses at zero are zero, real square roots at negative arguments are zero, and natural-number subtraction truncates at zero. An ordinary integral of a nonintegrable integrand is zero.

It is required that $`(W_{\mathrm{full}},W_{\mathrm{cut}})`$ is a [cut pair](grh_is_cut_pair.md) for $`(b,f,\pi)`$. That is, each $`W_t`$, for $`t\in\{\mathrm{full},\mathrm{cut}\}`$, is a Bessel function for $`\pi`$. This means it is bounded and measurable, and for every $`u\in\mathsf U`$ and $`y\in G_1`$, and for every $`h\in U(1_\kappa)`$ and $`y\in G_1`$, respectively, it obeys
```math
W_t(uy)=\mathrm{wave}(\sigma_{T_1}(u))W_t(y),\qquad W_t(\iota_{\mathfrak s,1}(h)y)=\pi(h)W_t(y),\qquad \mathrm{wave}(c)=\exp(c-\overline c),
```
where $`\sigma_{T_1}`$ is the [sum of the superdiagonal entries on the frame](grh_simple_root_sum.md) for the middle Gram matrix $`T_1=\mathrm{diag}(I_\kappa,-1)`$, $`\iota_{\mathfrak s,1}`$ is the [embedding of the unitary group](grh_embed_h.md) of $`X_0`$, and $`\mathrm{wave}`$ is the [wave function](grh_wave.md). The full function is integrable for $`d\dot g_{\mathfrak s}`$. Recall that $`y`$ [lies in the cut](grh_in_cut.md) for $`b`$ when its [Bessel size](grh_bessel_size.md) satisfies $`\lVert y\rVert_{\mathsf S}\le b^{6n+2}`$. The remaining norm and cutoff conditions are
```math
\begin{aligned}
\int^+_{G_1}\|W_{\mathrm{full}}(y)\|^2\,d\dot g_{\mathfrak s}(y)&=|I|,\\
\int^+_{G_1}\|W_{\mathrm{cut}}(y)\|^2\,d\dot g_{\mathfrak s}(y)&\le |I|,\\
W_{\mathrm{cut}}(y)\ne 0&\Longrightarrow \lVert y\rVert_{\mathsf S}\le b^{6n+2}\qquad(y\in G_1),\\
\int^+_{G_1}\|W_{\mathrm{cut}}(y)-W_{\mathrm{full}}(y)\|^2\,d\dot g_{\mathfrak s}(y)&\le [ (b^{-1})^{5r^2}]_+^2|I|.
\end{aligned}
```
There exist a measurable function $`A:G_1\to[0,+\infty]`$ and a finite measure $`m`$ on $`G_1`$ such that $`A(uy)=A(y)`$ for every $`u\in\mathsf U`$ and $`y\in G_1`$. Define $`a(y)=1`$ when $`W_{\mathrm{full}}(y)=W_{\mathrm{cut}}(y)`$ and $`a(y)=[b^{3r^3f}]_+`$ otherwise. For every side $`t`$ and every $`y\in G_1`$ the first inequality below holds, and the second holds for every $`y\in G_1`$.
```math
a(y)\|W_t(y)\|\le A(y),\qquad A(y)\le m\bigl(\{g\in G_1:\lVert yg\rVert_{\mathsf S}\le b^{6n+2}\}\bigr).
```
The same $`A`$ and $`m`$ satisfy
```math
m(G_1)\int^+_{G_1}A(y)\,d\dot g_{\mathfrak s}(y)\le [b^{2r^3}]_+|I|.
```

It is required that $`\pi`$ is irreducible in the following sense: for every $`M\in\mathrm{Mat}_{I\times I}(\mathbb C)`$, if $`M\pi(h)=\pi(h)M`$ for every $`h\in U(1_\kappa)`$, then $`M=\lambda\mathrm{Id}_I`$ for some $`\lambda\in\mathbb C`$.

It is required that for every $`P\in\mathbb R`$ with $`P\ge b^5`$, the map $`W_{\mathrm{full}}`$ [has Schur bounds](grh_has_schur_bound.md) with constants $`P`$ and $`D=[d^{-1}]_+|I|`$ for $`\pi`$. Explicitly, there exists a family of continuous maps $`V_w:G_1\to\mathbb C^I`$, indexed by finite words $`w`$ in $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$, with $`V_{\varnothing}=W_{\mathrm{full}}`$. Every $`V_w`$ is a Bessel function for $`\pi`$ in the sense above. For every word $`w`$, every curve $`\gamma:\mathbb R\to G_1`$, every $`X\in\mathrm{Mat}_{I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}}(\mathbb C)`$ and every $`t\in\mathbb R`$, if the ambient matrix-valued curve $`\gamma`$ has derivative $`\gamma(t)X`$ at $`t`$, then $`V_w\circ\gamma`$ has derivative
```math
\sum_{a\in I_{\mathrm{Bessel}}}\sum_{j\in I_{\mathrm{Bessel}}} X_{aj}V_{(a,j)w}(\gamma(t))
```
at $`t`$, where $`(a,j)w`$ is the word obtained by prepending the letter $`(a,j)`$ to $`w`$. For each $`w`$ with $`|w|\le 2n^2`$ and every Haar-integrable $`\phi:G_1\to\mathbb C`$, the [Schur bound](grh_schur_le.md) inequality is
```math
\int^+_{G_1}\left\|\int_{G_1}\phi(y)V_w(\gamma y)\,dy\right\|^2 d\dot g_{\mathfrak s}(\gamma)
\le [P^{2|w|}]_+D\int^+_{G_1}|\phi(y)|^2\,dy.
```
It is required that $`8r\le b`$, with the rank viewed as a real number in the inequality.

Finally, it is required that the band-limit form $`J_{\mathcal B}`$ [satisfies the band limits](grh_has_band_limits.md) for $`(b,W_{\mathrm{cut}},d)`$. The first condition is that the data form a [sieve system](grh_sieve_system.md) over $`\mathbb C`$ at level $`\varrho`$, with character $`\mathrm{wave}`$, the map $`u:\mathbb C\to\mathbb C^\times`$ sending nonzero $`c`$ to the unit $`c`$ and zero to $`1`$, and the map $`\iota:\mathbb C^\times\to\mathbb C`$ taking a unit to the complex value of its inverse. Its bounds and weights are
```math
\begin{aligned}
E&=\frac{1+(b^{-1})^{10}}{d},\qquad L_j(x)=x^j\min(1,x)^6,\\
\Lambda_i(p)&=\prod_{\ell=0}^{i-1}L_{n^6}\!\left(\left|\prod_{a=0}^{\ell}p_a\right|^{-1}\right),\\
\beta(\xi)&=\Theta_{\mathfrak s} b^{2000n^9}L_{\max(k-n^7,0)}(|\xi|^{-1}),\qquad
\Theta_{\mathfrak s}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\pi_{\mathrm{circ}}^{(2\varrho+1)k},
\end{aligned}
```
where $`\Theta_{\mathfrak s}`$ is the [band constant](grh_band_const.md), $`\mathrm{vol}U(j)`$ is the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md), $`\pi_{\mathrm{circ}}`$ is the circle constant, the $`p_a`$ in absolute values and products are viewed as complex numbers, and the empty product is $`1`$.

The sieve conditions require $`\mathrm{wave}(0)=1`$ and the following properties. For every $`i\in\mathbb N`$, $`p,q\in Q`$ and $`\xi\in\mathbb C`$ with $`i\le\varrho`$, put
```math
F(c)=\mathrm{wave}(\xi c)J_{\mathcal B,i+1}\bigl(p[i\mapsto u(c)],q[i\mapsto u(c)]\bigr),
```
where $`p[i\mapsto v]`$ replaces coordinate $`i`$ by $`v`$. Then $`F`$ is integrable for Lebesgue measure on $`\mathbb C`$. If $`\xi=0`$, its integral equals $`J_{\mathcal B,i}(p,q)`$. If $`\xi\ne0`$, its integral satisfies
```math
\left|\int_{\mathbb C}F(c)\,dc\right|\le\beta(\xi)\Lambda_i(p)\Lambda_i(q).
```
For every finite index set $`T`$, family $`(p_j)_{j\in T}`$ in $`Q`$ and unit $`v\in\mathbb C^\times`$, if $`(p_j)_\varrho=v`$ for all $`j\in T`$, then the matrix $`(J_{\mathcal B,\varrho+1}(p_j,p_\ell))_{j,\ell\in T}`$ is positive semidefinite. The map $`(p,q)\mapsto J_{\mathcal B,\varrho+1}(p,q)`$ is jointly continuous, and $`|J_{\mathcal B,0}(p,q)|\le E`$ for all $`p,q\in Q`$. For every $`i\in\mathbb N`$ and $`p,q\in Q`$ with $`i<\varrho`$, if $`\xi=\iota(p_i)-\iota(q_i)`$ is nonzero, then
```math
|J_{\mathcal B,i+1}(p,q)|\le\beta(\xi)\Lambda_{i+1}(p)\Lambda_{i+1}(q).
```

The second band-limit condition identifies the top kernel with a correlation inner product. Let $`H_\varrho`$ be the subgroup of $`G_1`$ fixing the hyperbolic basis vectors, and let $`z`$ be the last vector of the frame $`(e_1,\ldots,e_\varrho,z)`$. For every $`\sigma\in H_\varrho`$ and then every $`p,q\in Q`$, if the last diagonal entry of the [frame Gram matrix](grh_real_frame_gram.md) $`Z_{\mathfrak s}(\sigma)`$, namely $`h(z,\sigma z)`$, equals the complex value of $`p_\varrho`$, and $`q_\varrho=p_\varrho`$ as units, then
```math
J_{\mathcal B,n}(p,q)=\langle C_\sigma(p),C_\sigma(q)\rangle_{\mathbb C^{I\times I}},
```
with the inner product conjugate-linear in its first argument. Here $`C_\sigma(p)=\mathcal C_{\mathfrak s,I}(\sigma,W_{\mathrm{cut}},p)`$ is the [normalized Bessel correlation](grh_norm_correlation.md), the vector
```math
C_\sigma(p)=\left(\frac{\sqrt{c_{G,\mathfrak s}}\,\bigl(\sqrt{|p_\varrho|^2-1}\bigr)^{\max(k-1,0)}}{|I|}\prod_{a=0}^{\varrho-1}|p_a|^{k+1+2(\varrho-(a+1))}\right)\mathcal C_{\mu}\bigl(W_{\mathrm{cut}},w_{T_1,\varrho}(p)\,\sigma\bigr),
```
where $`c_{G,\mathfrak s}`$ is the [open-cell constant](grh_open_cell_const.md), $`\mathcal C_\mu`$ is the [Bessel correlation](grh_bessel_correlation.md) for the Haar measure $`\mu`$, and $`w_{T_1,\varrho}(p)`$ is the [Weyl element exchanging the hyperbolic pairs](grh_weyl_elem.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L102-L109)

```lean
/-- A full and a cut Bessel function on G₁ for an irreducible rep, with `IsCutPair`, Schur
bounds |I|/deg for derivatives (`HasSchurBound`), 8·rank ≤ b, and band limits `HasBandLimits`. -/
structure BesselSystem where
  (I) [fintype : Fintype I] [nonempty : Nonempty I]
  W : _ → C(𝔰.G₁, EuclideanSpace ℂ I)
  (deg : ℝ) (deg_pos : 0 < deg) (rep) tail : IsCutPair b f rep W
  irreducible M : (∀ h, Commute M (rep h).1) → M ∈ range (scalar I)
  hasSchurBound : ∀ P ≥ b ^ 5, HasSchurBound (W .full) rep P (.ofReal deg⁻¹ * card I)
  eight_mul_rank_le : 8 * 𝔰.r ≤ b
  (bandLimit) band_limits : HasBandLimits b (W .cut) deg bandLimit
```
