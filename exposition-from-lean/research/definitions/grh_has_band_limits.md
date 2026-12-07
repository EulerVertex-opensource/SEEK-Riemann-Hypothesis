---
type: definition
title: "Band limits for a family of complex kernels"
status: draft
depends_on: [grh_sieve_system, grh_unit_or_one, grh_wave, grh_head_weight, grh_shape_n, grh_band_const, grh_damped_power, grh_shape_k, grh_real_frame_gram, grh_shape_top, grh_norm_correlation, lib_unitary_group_volume, grh_shape_r, grh_weyl_elem, grh_haar_u, grh_open_cell_const]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasBandLimits"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "74-77"
  statement_hash: "a1a71840f57c"
  proof_hash: "fbd1f2ee1903"
uses_definitions: []
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`k=|\kappa|`$ (the [number of indices](grh_shape_k.md)), $`n=\varrho+1`$ (the [number of frame vectors](grh_shape_n.md)), and $`r=2\varrho+k+1`$ (the [rank](grh_shape_r.md)). Let $`h`$ be the Hermitian form on the space with $`\varrho`$ hyperbolic pairs $`(e_j,e_j^*)`$, an orthonormal summand $`X_0`$ indexed by $`\kappa`$, and a line $`\mathbb Cz`$ with $`h(z,z)=-1`$. Write $`G_1`$ for its unitary group and $`H_{\varrho}`$ for the subgroup fixing every $`e_j`$ and $`e_j^*`$, for $`1\le j\le\varrho`$. Let $`I`$ be a finite index set, $`b,d\in\mathbb R`$ (the number $`d`$ playing the role of a degree), and $`W:G_1\to\mathbb C^I`$ an arbitrary map into complex Euclidean space. Set $`P=(\mathbb C^\times)^{\mathbb N}`$ and let $`J:\mathbb N\to(P\to P\to\mathbb C)`$, writing $`J_i(p,q)`$ for its values.

For $`c\in\mathbb C`$, let $`u(c)`$ be the [unit lift](grh_unit_or_one.md) of $`c`$: $`c`$ regarded as a unit if $`c\ne0`$, and $`1`$ if $`c=0`$. For $`v\in\mathbb C^\times`$, let $`\iota(v)`$ be the complex value of the inverse unit $`v^{-1}`$. Write $`p[i\leftarrow v]`$ for the sequence obtained by replacing coordinate $`i`$ of $`p`$ with $`v`$. For $`m\in\mathbb N`$ and $`t\in\mathbb R`$, put $`D_m(t)=t^m\min(1,t)^6`$, the [damped power](grh_damped_power.md). Using the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md), the [band constant](grh_band_const.md) $`\Theta_{\mathfrak s}`$, the [wave function](grh_wave.md), and the [head weight](grh_head_weight.md) $`\Lambda_i(p)`$, define

```math
\begin{aligned}
\mathrm{vol}U(j)&=\prod_{a=0}^{j-1}\frac{2\pi^{a+1}}{a!}, &
\Theta_{\mathfrak s}&=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\pi^{(2\varrho+1)k},\\
\mathrm{wave}(c)&=\exp(c-\overline c), &
E&=\frac{1+(b^{-1})^{10}}{d},\\
\Lambda_i(p)&=\prod_{\ell=0}^{i-1}D_{n^6}\!\left(\left|\prod_{a=0}^{\ell}p(a)\right|^{-1}\right), &
\beta(\xi)&=\Theta_{\mathfrak s} b^{2000n^9}D_{\max(k-n^7,0)}\!\left(|\xi|^{-1}\right).
\end{aligned}
```

Empty products are $`1`$. Inverses at zero and division by zero are valued at zero, including in $`E`$ and in the argument of $`D_m`$ at $`\xi=0`$. The subtraction in the subscript of $`D`$ is truncated because it is over $`\mathbb N`$.

We say that $`J`$ satisfies the band limits for $`(b,W,d)`$ if both the following [sieve-system](grh_sieve_system.md) conditions and the terminal correlation identity hold. The sieve-system conditions are:

- $`\mathrm{wave}(0)=1`$.
- For every $`i\in\mathbb N`$, $`p,q\in P`$, and $`\xi\in\mathbb C`$, if $`i\le\varrho`$, then the function

  $`\displaystyle F(c)=\mathrm{wave}(\xi c)J_{i+1}\bigl(p[i\leftarrow u(c)],q[i\leftarrow u(c)]\bigr)`$

  is integrable for Lebesgue measure on $`\mathbb C`$. If $`\xi=0`$, then $`\int_{\mathbb C} F(c)\,dc=J_i(p,q)`$. If $`\xi\ne0`$, then $`\left|\int_{\mathbb C}F(c)\,dc\right|\le\beta(\xi)\Lambda_i(p)\Lambda_i(q)`$.
- For every finite index set $`A`$, every family $`(p_a)_{a\in A}`$ in $`P`$, and every $`t\in\mathbb C^\times`$, if $`p_a(\varrho)=t`$ for all $`a\in A`$, then the matrix $`(J_n(p_a,p_{a'}))_{a,a'\in A}`$ is Hermitian positive semidefinite.
- The map $`(p,q)\mapsto J_n(p,q)`$ is continuous for the product topology on $`P\times P`$, where $`\mathbb C^\times`$ has its usual topology.
- For all $`p,q\in P`$, $`|J_0(p,q)|\le E`$.
- For every $`i\in\mathbb N`$ and $`p,q\in P`$ with $`i<\varrho`$, put $`\xi=\iota(p(i))-\iota(q(i))`$. If $`\xi\ne0`$, then $`|J_{i+1}(p,q)|\le\beta(\xi)\Lambda_{i+1}(p)\Lambda_{i+1}(q)`$.

For the terminal correlation identity, let $`w_p=w_{T_1,\varrho}(p)`$ be the [Weyl element](grh_weyl_elem.md) in $`G_1`$ sending $`e_{a+1}`$ to $`p(a)e_{a+1}^*`$ and $`e_{a+1}^*`$ to $`e_{a+1}/\overline{p(a)}`$ for $`0\le a<\varrho`$, and fixing $`X_0`$ and $`z`$; here $`T_1=\mathrm{diag}(I_\kappa,-1)`$ is the Gram matrix of $`h`$ on $`X_0\oplus\mathbb Cz`$. Let $`\mu=\mu_{M_h}`$ be the designated [Cayley-chart Haar measure](grh_haar_u.md) for the Gram matrix $`M_h`$ of $`h`$. With the [open-cell constant](grh_open_cell_const.md) $`c_{G,\mathfrak s}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\frac{2\pi^k}{(k-1)!}`$, define the vector $`N_\sigma(p)=\mathcal C_{\mathfrak s,I}(\sigma,W,p)\in\mathbb C^{I\times I}`$, the [normalized Bessel correlation](grh_norm_correlation.md), by its coordinates, for $`i,j\in I`$:

```math
[N_\sigma(p)]_{ij}=
\frac{\sqrt{c_{G,\mathfrak s}}\,\bigl(\sqrt{|p(\varrho)|^2-1}\bigr)^{k-1}}{|I|}
\left(\prod_{a=0}^{\varrho-1}|p(a)|^{k+1+2(\varrho-a-1)}\right)
\int_{G_1}W_i(y)\overline{W_j((w_p\sigma)^{-1}y)}\,d\mu(y).
```

The square roots are real square roots extended by zero to negative inputs. A coordinate integral whose integrand is not integrable is zero. The factor obtained by dividing by $`|I|`$ uses the same division convention if $`I`$ is empty. For every $`\sigma\in H_{\varrho}`$ and every $`p,q\in P`$, if $`h(z,\sigma z)=p(\varrho)`$ as complex numbers and $`q(\varrho)=p(\varrho)`$ as units, then

```math
J_n(p,q)=\langle N_\sigma(p),N_\sigma(q)\rangle_{\mathbb C},
```

where the Euclidean inner product is conjugate-linear in its first argument.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L74-L77)

```lean
/-- Band limits: the forms J are a `SieveSystem` on ℂ with bottom bound (1 + b⁻¹⁰)/deg and explicit
weights, and J_{ϱ+1}(p,q) = ⟨`normCorrelation` σ W p, `normCorrelation` σ W q⟩ whenever σ ∈ U(X₀ ⊕
ℂz), p_ϱ = q_ϱ = h(z, σz). -/
def HasBandLimits J := SieveSystem unitOrOne (·⁻¹.1) 𝔰.ϱ J wave ((1 + b⁻¹ ^ 10) / deg) (headWeight
  (𝔰.n ^ 6)) (fun ξ ↦ 𝔰.bandConst * b ^ (2000 * 𝔰.n ^ 9) * dampedPower (𝔰.k - 𝔰.n ^ 7) ‖ξ‖⁻¹) ∧
  ∀ σ ∈ GT 𝔰.ϱ, ∀ p q, realFrameGram σ 𝔰.top 𝔰.top = p 𝔰.ϱ →
  q 𝔰.ϱ = p 𝔰.ϱ → J 𝔰.n p q = inner ℂ (normCorrelation σ W p) (normCorrelation σ W q)
```
