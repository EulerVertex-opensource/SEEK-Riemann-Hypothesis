---
type: definition
title: "Edge condition for a Fock vector and two kernels"
status: draft
depends_on: [grh_is_half_edge, grh_weil_data, grh_fock_space, grh_is_cusp_kernel, grh_real_inner, grh_poly_vector, grh_space_2, grh_theta_kernel, grh_integrated, grh_space_is_form, grh_space_lift, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsEdge"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "39-40"
  statement_hash: "b9257e50bbc4"
  proof_hash: "31caef799a60"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and equipped with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',\iota`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$, $`t:n'\to\{\pm1\}`$, and $`\eta:\iota\to\{\pm1\}`$. Write $`A=G_\infty(E,s)`$ and $`B=G_\infty(E,t)`$, where $`G_\infty(E,s)=\prod_{w\mid\infty}U(\mathrm{diag}(s))`$ and likewise for $`t`$. Set $`I=V_E^\infty\times\iota`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\varepsilon(w,i)=\eta(i)`$. Let $`\mathcal F_\varepsilon`$ be the [Fock space](grh_fock_space.md) with its $`L^1`$ norm. Fix a map $`\Omega:A\times B\to\mathcal L_{\mathbb C}(\mathcal F_\varepsilon,\mathcal F_\varepsilon)`$ into the continuous complex-linear operators, functions $`e:A\to\mathbb C`$ and $`e':B\to\mathbb C`$, and a vector $`\Phi\in\mathcal F_\varepsilon`$.

We say that $`\Phi`$ is an edge for $`\Omega`$ from $`e`$ to $`e'`$ if two conditions hold: $`\Phi`$ is a [half edge](grh_is_half_edge.md) for $`\Omega`$ from $`e`$ to $`e'`$, and $`\Phi`$ is a half edge for $`\Omega^{\mathrm{sw}}`$ from $`\overline{e'}`$ to $`\overline e`$, where $`\Omega^{\mathrm{sw}}(b,a)=\Omega(a,b)`$ and the bars denote pointwise complex conjugation.

For $`(\Omega,e,e',\Phi)`$, the three conditions in the half-edge property are as follows. The same conditions define the swapped condition with the group and kernel substitutions above.

1. The source kernel $`e`$ is a [cusp kernel of order](grh_is_cusp_kernel.md) $`0`$. In detail, $`e`$ is an idempotent kernel, the function $`a\mapsto |e(a)|\prod_{w\mid\infty}\|a_w\|_{2\to2}`$ is integrable on $`A`$, and $`|e|`$ is bounded. Here the norm is the operator norm of the underlying complex matrix. There is a continuous compactly supported $`\beta:A\to\mathbb C`$ such that $`\int_A\beta(a)e(a^{-1}u)\,da=e(u)`$ for every $`u\in A`$.

2. The following integral is nonzero.

   $`\displaystyle \int_A \bigl\langle\Phi,\Omega(a,1)\Phi\bigr\rangle_{\mathcal F}\,\frac{\overline{e(a)}}{e(1)}\,da\ne 0.`$

   Here the [Fock inner product](grh_real_inner.md) is $`\langle c,d\rangle_{\mathcal F}=\int_{\mathbb C^I}\overline{c(z)}d(z)\,d\mu(z)`$, with $`\mu=\pi^{-|I|}`$ times Lebesgue measure. Complex division is total, so the quotient in the integrand is zero if $`e(1)=0`$. Integrals use the convention that a nonintegrable integrand gives zero.

3. For every $`v`$ in the image of the [polynomial vector map](grh_poly_vector.md) into $`\mathcal F_\varepsilon`$ there exists $`\alpha\in C_c(B,\mathbb C)`$ with the following property. The polynomial vectors have the form $`v(z)=P(\zeta(z))\exp(-\sum_{j\in I}|z_j|^2/2)`$ for complex polynomials $`P`$ in variables indexed by $`I`$, where $`\zeta(z)_j=\overline{z_j}`$ for $`\varepsilon(j)=1`$ and $`\zeta(z)_j=z_j`$ for $`\varepsilon(j)=-1`$.

   Let $`V`$, $`S`$, $`T`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,\iota,\eta)`$, $`(E,n,s)`$, $`(E,n',t)`$, let $`y:G(E,s)\to\mathbb C`$ be a function, let $`f\in\mathcal S(V)`$, and let $`K\in\mathcal K^{S,T}(\mathcal S(V))`$ be a [theta kernel](grh_theta_kernel.md) with representation $`\omega_K`$ and functional $`\theta_K`$. Write $`I_V`$ for the [integrated Heisenberg action](grh_integrated.md). Suppose that

   $`\displaystyle \omega_K\bigl((a,1),(b,1)\bigr)\bigl(I_V(u)f_0\bigr) =I_V\bigl(\Omega(a,b)u\bigr)f_0`$

   for all $`a\in A`$, $`b\in B`$, $`u\in\mathcal F_\varepsilon`$, and $`f_0\in\mathcal S(V)`$, and that $`y`$ is a [bounded automorphic form of type](grh_space_is_form.md) $`e`$ on $`S`$. Here $`(a,1)`$ and $`(b,1)`$ have trivial finite components. The latter condition requires that $`y`$ is automorphic for $`S`$, that $`y`$ is bounded, and that $`R_\infty(e)y=y`$ if $`e`$ is integrable, where $`R_\infty`$ is the right convolution. Define, using the [theta lift](grh_space_lift.md) $`\Theta_K`$,

   $`\displaystyle F=\Theta_K\bigl(I_V(\Phi)f,\,y\bigr), \qquad \Theta_K(\phi,y)(h) =\int_{G(E,s)}\theta_K\bigl(\omega_K(g,h)\phi\bigr)y(g)\,d\mu_S(g),`$

   where $`\mu_S`$ is the [cutoff-weighted quotient measure](grh_space_quot_measure.md). Then both of the following hold.

   - For every open subgroup $`L`$ of the finite-adelic factor of $`G(E,t)`$, if $`F(h(1,k))=F(h)`$ for every $`k\in L`$ and every $`h\in G(E,t)`$, then $`F`$ is a bounded automorphic form of type $`e'`$ on $`T`$.
   - On all of $`G(E,t)`$, the lift with datum $`I_V(v)f`$ is the right convolution of $`F`$ by $`\alpha`$.

     $`\displaystyle \Theta_K\bigl(I_V(v)f,\,y\bigr)(h) =\int_B\alpha(b)F\bigl(h(b,1)\bigr)\,db.`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L39-L40)

```lean
/-- Φ is a half edge for Ω with kernels e, e', and also for Ω with its two groups exchanged with
kernels conj(e'), conj(e). -/
structure IsEdge extends IsHalfEdge Ω e e' Φ where
  swapped : IsHalfEdge (Ω ·.swap) (star e') (star e) Φ
```
