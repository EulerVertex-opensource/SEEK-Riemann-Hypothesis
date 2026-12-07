---
type: lemma
title: "Unfolding an integral over the unitary group along the Bessel graph"
status: draft
source:
  kind: note
depends_on: [grh_is_unimodular_haar_of_free_entries, grh_measure_preserving_free_entries_bessel_haar, grh_injective_free_entries_bessel_u, grh_mem_bessel_u, grh_bessel_s_le_normalizer_bessel_u, grh_measure_preserving_haar_u, grh_is_probability_measure_haar_u]
uses_definitions: [grh_shape_2, grh_bessel_graph, grh_bessel_graph_measure, grh_bessel_quot_measure, grh_haar_u, grh_shape_j1, grh_bessel_graph_chart, grh_bessel_haar, grh_bessel_u, grh_embed_h, grh_orbit_measure, grh_has_cutoff, grh_fi_level, grh_floor_of, grh_free_entries]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "lintegral_unfold_besselGraphMeasure"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "73-77"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), let $`G_1`$ be its complex unitary group with the [Cayley-chart measure](../definitions/grh_haar_u.md) $`d\mu_{J_1}`$, let $`\mathrm{Gr}_{\mathfrak s}\subseteq G_1\times U(\kappa)`$ be the [Bessel graph](../definitions/grh_bessel_graph.md) with its [measure](../definitions/grh_bessel_graph_measure.md) $`\nu_{\mathfrak s}`$, and let $`d\dot g_{\mathfrak s}`$ be the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md) on $`G_1`$. For $`s=(g,h)\in\mathrm{Gr}_{\mathfrak s}`$ write $`g_s=g`$. Then for every $`x\in G_1`$ and every measurable $`f\colon G_1\to[0,\infty]`$,

```math
\int_{G_1}f(g)\,d\mu_{J_1}(g)=\int_{G_1}\int_{\mathrm{Gr}_{\mathfrak s}}f\bigl(x\,g_s\,y\bigr)\,d\nu_{\mathfrak s}(s)\,d\dot g_{\mathfrak s}(y).
```

All integrals are extended nonnegative Lebesgue integrals.

## Proof

Throughout, $`\iota=\iota_{\mathfrak s,1}`$ is the [embedding](../definitions/grh_embed_h.md) of $`U(\kappa)=U(I_\kappa)`$ into $`G_1`$, $`h\mapsto\mathrm{diag}(I_\varrho,h,1,I_\varrho)`$. It is a group homomorphism with values in $`G_1`$. Write $`J_1=J_{T_1}`$ for the [Gram matrix](../definitions/grh_shape_j1.md) of $`G_1`$, $`\mu=\mu_{J_1}`$ for the [Cayley-chart measure](../definitions/grh_haar_u.md) on $`G_1`$, and $`\mu_0=\mu_{I_\kappa}`$ for the Cayley-chart measure on $`U(\kappa)`$. Let $`\mathsf U\le G_1`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) and $`du=du_{\mathfrak s}`$ the [measure on it](../definitions/grh_bessel_haar.md). Let $`\phi_{\mathfrak s}(u,h)=(\iota(h)u,h)`$ be the [chart](../definitions/grh_bessel_graph_chart.md) of $`\mathrm{Gr}_{\mathfrak s}`$, so that $`\nu_{\mathfrak s}=(\phi_{\mathfrak s})_*(du\otimes\mu_0)`$ by the [definition of the Bessel graph measure](../definitions/grh_bessel_graph_measure.md). Write $`\mathrm{lev}`$ for the [level](../definitions/grh_fi_level.md), $`\mathrm{fl}`$ for the [floor](../definitions/grh_floor_of.md), and $`n=\varrho+1`$. Fix $`x\in G_1`$ and a measurable $`f\colon G_1\to[0,\infty]`$.

**Step 1 (measurability conventions).** All groups here are subspaces of finite-dimensional complex matrix spaces, so they are second countable and metrizable. Each carries its Borel $`\sigma`$-algebra. Products carry the product $`\sigma`$-algebra, which equals the Borel $`\sigma`$-algebra of the product topology by second countability. $`\mathrm{Gr}_{\mathfrak s}`$ carries the trace $`\sigma`$-algebra, which is the Borel $`\sigma`$-algebra of its subspace topology. Hence every continuous map between these spaces is measurable. Matrix multiplication and inversion are continuous on invertible matrices, so multiplication and inversion of $`G_1`$, $`\mathsf U`$ and $`U(\kappa)`$ are continuous. The map $`\iota`$ is continuous, since each entry of $`\iota(h)`$ is an entry of $`h`$ or a constant. The chart $`\phi_{\mathfrak s}`$ is continuous, and so is $`s\mapsto g_s`$ on $`\mathrm{Gr}_{\mathfrak s}`$, the restriction of the first projection. Consequently every map below of the form "$`f`$ or $`\beta`$ composed with a product of such maps" is measurable on the relevant product space.

**Step 2 (properties of $`du`$ and of the cutoff).** Apply [the unimodularity criterion via free entries](grh_is_unimodular_haar_of_free_entries.md) with $`S=\mathsf U`$, $`\nu=du`$, and the relation $`P(i,j)\iff\mathrm{lev}(j)\le\mathrm{lev}(i)`$. Its hypotheses hold for the following reasons.

- *Entrywise description.* By [the membership criterion](grh_mem_bessel_u.md) for $`\mathsf U`$, with middle block $`T=T_1=\mathrm{diag}(I_\kappa,-1)`$, we have $`u\in\mathsf U`$ if and only if $`u_{ij}=\delta_{ij}`$ for all $`i,j`$ with $`P(i,j)`$.
- *The predicate $`p`$.* Since $`\mathrm{lev}(e_a)=a`$, the required predicate is $`p(a,i)\iff a<\mathrm{lev}(i)<2\varrho-a`$. It is exactly the index set $`P'`$ of the free coordinates in [the free-coordinate measure lemma](grh_measure_preserving_free_entries_bessel_haar.md), namely the pairs $`(a,j)`$ with $`j`$ a middle index, or $`j=e_b`$ or $`j=e_b^*`$ with $`a< b`$. Fix $`a<\varrho`$.
  - For a middle index, $`\mathrm{lev}=\varrho`$ and $`a<\varrho<2\varrho-a`$, so $`p`$ holds.
  - For $`j=e_b`$ ($`b<\varrho`$), $`\mathrm{lev}=b`$. Then $`p`$ holds iff $`a< b<2\varrho-a`$, which is equivalent to $`a< b`$ because $`b<\varrho<2\varrho-a`$.
  - For $`j=e_b^*`$, $`\mathrm{lev}=2\varrho-b`$. Here $`a<2\varrho-b`$ always holds (as $`a,b<\varrho`$), and $`2\varrho-b<2\varrho-a`$ iff $`a< b`$.

  So $`p`$ defines $`P'`$, and the [free-entry map](../definitions/grh_free_entries.md) $`\mathrm{ent}_p`$ restricted to $`\mathsf U`$ is the map $`F`$ of that lemma.
- *Normalizer and inclusion.* By [the normalizer lemma](grh_bessel_s_le_normalizer_bessel_u.md) with $`T=T_1`$, the Bessel subgroup $`\mathsf S=Q_n`$ is contained in the normalizer of $`\mathsf U`$ in $`G_1`$. Trivially $`S=\mathsf U\le\mathsf U`$.
- *Injectivity and measure preservation.* The map $`u\mapsto\mathrm{ent}_p(u)`$ is injective on $`\mathsf U`$ by [injectivity of the free-entry coordinates](grh_injective_free_entries_bessel_u.md). It sends $`du`$ to Lebesgue measure on $`\mathbb C^{P'}\times\mathbb R^{\{0,\dots,\varrho-1\}}`$ by [the free-coordinate measure lemma](grh_measure_preserving_free_entries_bessel_haar.md).

The criterion yields three facts that we use.

- (U1) $`du`$ is $`\sigma`$-finite.
- (U2) $`du`$ is invariant under inversion: $`\int_{\mathsf U}\psi(u^{-1})\,du(u)=\int_{\mathsf U}\psi(u)\,du(u)`$ for every measurable $`\psi\colon\mathsf U\to[0,\infty]`$. Inversion is continuous, hence measurable, and the pushforward of $`du`$ under it is $`du`$.
- (U3) The action of $`\mathsf U`$ on $`G_1`$ by left multiplication [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`du`$.

By the definition of the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md), which is the [orbit measure](../definitions/grh_orbit_measure.md) for this action, $`d\dot g_{\mathfrak s}=\beta\,d\mu`$, where $`\beta`$ is chosen by Hilbert's $`\varepsilon`$ for the cutoff predicate. By (U3) the predicate has a witness, so the chosen $`\beta`$ satisfies it. Thus $`\beta\colon G_1\to[0,\infty]`$ is measurable and

```math
\int_{\mathsf U}\beta(ug)\,du(u)=1\qquad\text{for every }g\in G_1. \qquad\text{(C)}
```

**Step 3 (properties of $`\mu`$ and $`\mu_0`$).**

*(M1) Left invariance of $`\mu`$.* The matrix $`J_1`$ is a Hermitian involution. It is real and symmetric, and $`J_1^2=I`$: the pairing block $`\left(\begin{smallmatrix}0&I_\varrho\\ I_\varrho&0\end{smallmatrix}\right)`$ squares to the identity and $`\mathrm{diag}(I_\kappa,-1)^2=I`$. Let $`a\in G_1`$. Apply [Haar preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with $`J=J'=J_1`$, the matrix $`a`$ in the role of $`a`$, $`b=I`$, $`\varepsilon=1`$, and the bijection $`L_a\colon G_1\to G_1`$, $`L_a(g)=ag`$ (inverse $`g\mapsto a^{-1}g`$). The hypothesis $`b^*(\varepsilon J)b=J_1=J'`$ holds. Hence $`L_a`$ is measurable and $`(L_a)_*\mu=\mu`$. Equivalently,

```math
\int_{G_1}\psi(ag)\,d\mu(g)=\int_{G_1}\psi(g)\,d\mu(g)\qquad\text{for every measurable }\psi\colon G_1\to[0,\infty].
```

*(M2) s-finiteness of $`\mu`$.* Let $`m`$ be the size of the index set, $`\lambda`$ Lebesgue measure on $`M_m(\mathbb R)`$, and $`w=w_{J_1}`$ the density of the [Cayley-chart measure](../definitions/grh_haar_u.md). The function $`w`$ takes values in $`[0,\infty)`$, being the maximum of a real number and $`0`$. It is measurable, since $`\det B_{J_1}(y)`$ is a polynomial in the entries of $`y`$ and the reciprocal with value $`0`$ at $`0`$ is a Borel function on $`\mathbb R`$. The sets $`A_k=\{y:\|y\|\le k,\ w(y)\le k\}`$ are measurable, increase to $`M_m(\mathbb R)`$, and satisfy $`(w\lambda)(A_k)\le k\,\lambda(A_k)<\infty`$. So $`w\lambda`$ is $`\sigma`$-finite. The set $`\Omega_{J_1}=\{y:\det B_{J_1}(y)\ne0\}`$ is open, hence measurable. The pullback along its inclusion is the restriction of $`w\lambda`$ to $`\Omega_{J_1}`$, which is $`\sigma`$-finite with the exhausting sets $`A_k\cap\Omega_{J_1}`$. A $`\sigma`$-finite measure is the countable sum of its finite restrictions to the sets $`A_k\setminus A_{k-1}`$. The chart $`C_{J_1}(y)=2B_{J_1}(y)^{-1}-I`$ is continuous on $`\Omega_{J_1}`$, by Cramer's rule, with values in $`G_1`$. So it is measurable into $`G_1`$. Pushforward along a measurable map commutes with countable sums and preserves finiteness. Hence $`\mu=(C_{J_1})_*(\cdots)`$ is a countable sum of finite measures, so it is s-finite.

*(M3) Total mass of $`\mu_0`$.* By [the total-mass lemma](grh_is_probability_measure_haar_u.md), $`\mu_0(U(\kappa))=1`$. In particular $`\mu_0`$ is finite.

Tonelli's theorem is used below in the following form. For s-finite measures $`\alpha`$ on $`A`$ and $`\gamma`$ on $`B`$ and a measurable $`\Psi\colon A\times B\to[0,\infty]`$, the function $`a\mapsto\int_B\Psi(a,b)\,d\gamma(b)`$ is measurable, and

```math
\int_{A\times B}\Psi\,d(\alpha\otimes\gamma)=\int_A\int_B\Psi(a,b)\,d\gamma(b)\,d\alpha(a)=\int_B\int_A\Psi(a,b)\,d\alpha(a)\,d\gamma(b).
```

All measures $`du`$, $`\mu`$, $`\mu_0`$ are s-finite by (U1), (M2) and (M3).

**Step 4 (pulling back through the chart).** Define

```math
F\colon G_1\to[0,\infty],\qquad F(g)=\int_{U(\kappa)}f\bigl(x\,\iota(k)\,g\bigr)\,d\mu_0(k).
```

The map $`(g,k)\mapsto f(x\iota(k)g)`$ is measurable on $`G_1\times U(\kappa)`$ by Step 1, so $`F`$ is measurable by Tonelli. Fix $`y\in G_1`$. The function $`\Phi_y(s)=f(xg_sy)`$ on $`\mathrm{Gr}_{\mathfrak s}`$ is measurable by Step 1. By the change of variables formula for a pushforward along the measurable map $`\phi_{\mathfrak s}`$, and since the first coordinate of $`\phi_{\mathfrak s}(u,h)`$ is $`\iota(h)u`$, we get

```math
\int_{\mathrm{Gr}_{\mathfrak s}}f(xg_sy)\,d\nu_{\mathfrak s}(s)=\int_{\mathsf U\times U(\kappa)}f\bigl(x\,\iota(h)\,u\,y\bigr)\,d(du\otimes\mu_0)(u,h).
```

By Tonelli (integrating first over $`h`$) and associativity $`x\iota(h)uy=x\,\iota(h)\,(uy)`$, this equals

```math
\int_{\mathsf U}\int_{U(\kappa)}f\bigl(x\,\iota(h)\,(uy)\bigr)\,d\mu_0(h)\,du(u)=\int_{\mathsf U}F(uy)\,du(u).
```

Therefore the right-hand side of the statement is

```math
R:=\int_{G_1}\int_{\mathrm{Gr}_{\mathfrak s}}f(xg_sy)\,d\nu_{\mathfrak s}(s)\,d\dot g_{\mathfrak s}(y)=\int_{G_1}G(y)\,d\dot g_{\mathfrak s}(y),\qquad G(y)=\int_{\mathsf U}F(uy)\,du(u).
```

Here $`G`$ is measurable by Tonelli, because $`(u,y)\mapsto F(uy)`$ is measurable on $`\mathsf U\times G_1`$.

**Step 5 (unfolding along $`\mathsf U`$).** We show $`\int_{G_1}G\,d\dot g_{\mathfrak s}=\int_{G_1}F\,d\mu`$. Since $`d\dot g_{\mathfrak s}=\beta\,d\mu`$ with $`\beta`$ and $`G`$ measurable, the integral against a measure with density gives

```math
\int_{G_1}G\,d\dot g_{\mathfrak s}=\int_{G_1}\beta(y)\int_{\mathsf U}F(uy)\,du(u)\,d\mu(y)=\int_{G_1}\int_{\mathsf U}\beta(y)F(uy)\,du(u)\,d\mu(y).
```

The constant $`\beta(y)`$ moves inside the inner integral, which is linear for constants in $`[0,\infty]`$. The integrand $`(u,y)\mapsto\beta(y)F(uy)`$ is measurable, so by Tonelli we may integrate over $`y`$ first:

```math
=\int_{\mathsf U}\int_{G_1}\beta(y)F(uy)\,d\mu(y)\,du(u).
```

Fix $`u\in\mathsf U\subseteq G_1`$. Apply (M1) with $`a=u^{-1}`$ to the measurable function $`\psi(g)=\beta(g)F(ug)`$. We get $`\int_{G_1}\beta(y)F(uy)\,d\mu(y)=\int_{G_1}\beta(u^{-1}y)F(y)\,d\mu(y)`$. Hence, using Tonelli again for the measurable integrand $`(u,y)\mapsto\beta(u^{-1}y)F(y)`$,

```math
=\int_{\mathsf U}\int_{G_1}\beta(u^{-1}y)F(y)\,d\mu(y)\,du(u)=\int_{G_1}F(y)\int_{\mathsf U}\beta(u^{-1}y)\,du(u)\,d\mu(y).
```

For fixed $`y`$, apply (U2) to $`\psi(u)=\beta(uy)`$, which is measurable. Then (C) gives $`\int_{\mathsf U}\beta(u^{-1}y)\,du(u)=\int_{\mathsf U}\beta(uy)\,du(u)=1`$. Hence

```math
\int_{G_1}G\,d\dot g_{\mathfrak s}=\int_{G_1}F(y)\,d\mu(y).
```

**Step 6 (conclusion).** By Steps 4 and 5 and the definition of $`F`$, we have $`R=\int_{G_1}\int_{U(\kappa)}f(x\iota(k)g)\,d\mu_0(k)\,d\mu(g)`$. The integrand $`(g,k)\mapsto f(x\iota(k)g)`$ is measurable, so Tonelli allows the order to be exchanged:

```math
R=\int_{U(\kappa)}\int_{G_1}f\bigl(x\,\iota(k)\,g\bigr)\,d\mu(g)\,d\mu_0(k).
```

For each $`k`$, the element $`a=x\iota(k)`$ lies in $`G_1`$, so (M1) gives $`\int_{G_1}f(ag)\,d\mu(g)=\int_{G_1}f\,d\mu`$. The inner integral is therefore the constant $`\int_{G_1}f\,d\mu`$, and by (M3)

```math
R=\mu_0(U(\kappa))\int_{G_1}f\,d\mu=\int_{G_1}f(g)\,d\mu_{J_1}(g).
```

This is the asserted identity. $`\blacksquare`$

## Formalization

```lean
lemma lintegral_unfold_besselGraphMeasure f (m : Measurable f) : ∫⁻ g, f g = ∫⁻ y, ∫⁻ s,
  f (x * (s.1.1 * y)) ∂𝔰.besselGraphMeasure ∂besselQuotMeasure := by
  simp (disch := fun_prop) [lintegral_map, lintegral_prod, Shape.besselGraphMeasure, mul_assoc]
  erw [lintegral_orbitMeasure_lintegral (f := fun g ↦ ∫⁻ k, f (x * (embedH k * g))),
    lintegral_lintegral_swap] <;> simp [← mul_assoc, lintegral_mul_left_eq_self] <;> fun_prop
```
