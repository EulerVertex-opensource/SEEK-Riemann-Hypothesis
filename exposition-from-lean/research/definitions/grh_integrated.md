---
type: definition
title: "Integrated Archimedean Heisenberg action on the adelic vacuum model"
status: draft
depends_on: [grh_real_heis, grh_real_signs, grh_u1d4ae, grh_heis_rep, grh_adelic_sum, grh_weil_data, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.integrated"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "136-137"
  statement_hash: "451072d98464"
  proof_hash: "f4615f3b725c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with chosen complex embeddings $`\Phi_w`$ inducing its infinite places $`w`$, and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for the element and finite idele in those data. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`g^*\iota(J)g=J_{s,\mathbb A}`$, where $`\iota`$ is the diagonal adelic embedding applied entrywise and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

For a bicharacter $`\beta`$, vacuum $`e`$, and measure $`\mu`$ on an additive group $`W`$, the vacuum model consists of the integrable functions $`u\colon W\to\mathbb C`$ satisfying
```math
u(x)=\int_W u(y)\beta(y,x)e(x-y)\,d\mu(y)\qquad\text{for every }x\in W.
```
It has the $`L^1(\mu)`$ norm. For the Archimedean model $`M_\infty`$, put $`Q=V_E^\infty\times n`$ and $`W_\infty=\mathbb C^Q`$, viewed as a real vector space. With $`D_\infty=\mathrm{diag}(s_i)_{(w,i)\in Q}`$, the diagonal matrix of the [sign function](grh_real_signs.md) $`s_\infty(w,i)=s_i`$, its bicharacter is that of the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_{s_\infty}`$, and its data are
```math
\beta_\infty(a,b)=\exp\!\left(\frac{b^*D_\infty a-a^*D_\infty b}{2}\right),\qquad e_\infty(a)=\exp\!\left(-\frac12\sum_{p\in Q}|a_p|^2\right),\qquad d\mu_\infty=\pi^{-|Q|}\,d\lambda,
```
where $`\lambda`$ is Lebesgue measure in the real and imaginary coordinates.

The target Banach space $`\mathcal S(V)`$ is the [vacuum model](grh_u1d4ae.md) on $`W_{\mathbb A}=(\mathbb A_E)^n`$. Its bicharacter is $`\beta_{\mathbb A}(a,b)=\psi_E(\iota(j/2)b^*J_{s,\mathbb A}a)`$, where $`\psi_E`$ is the standard adelic additive character and $`\psi_{f,E}`$ is its finite part. Its vacuum has the Archimedean factor $`\exp(-\pi\sum_{i,w}\mathrm{Im}\Phi_w(j)|x_{i,w}|^2)`$. The finite factor is zero unless $`\alpha^{-1}x_{i,f}`$ is integral at every finite place for every $`i`$. When this condition holds, the finite factor is $`\psi_{f,E}((c_0j/2)\sum_i\overline{x_{i,f}}x_{i,f})`$, with $`c_0=(1-j^{-1})/2`$ and the bar denoting CM conjugation on finite adeles.

Let $`\Sigma_s\colon W_\infty\times(\mathbb A_{E,f})^n\to W_{\mathbb A}`$ be the additive isomorphism of [orthogonal-sum coordinates](grh_adelic_sum.md), given by
```math
\Sigma_s(y,z)_i=\kappa\bigl((y_{w,i})_w,z_i\bigr),\qquad \kappa_w=(2\pi\mathrm{Im}\Phi_w(j))^{-1/2},\qquad \kappa_f=\alpha.
```
The measure on $`W_{\mathbb A}`$ is the pushforward under $`\Sigma_s`$ of $`\mu_\infty`$ times the additive Haar measure giving the lattice of integral finite adelic vectors mass one. The adelic action is the [Heisenberg representation](grh_heis_rep.md) $`(\varrho_V(a)f)(x)=\beta_{\mathbb A}(a,x)f(x-a)`$.

We write $`I_V`$ for the integrated Archimedean Heisenberg action, the continuous complex-linear map from $`M_\infty`$ to the space of bounded complex-linear operators on $`\mathcal S(V)`$, equipped with the operator norm. For $`v\in M_\infty`$ and $`f\in\mathcal S(V)`$ it is defined by the $`\mathcal S(V)`$-valued Bochner integral
```math
\bigl(I_V(v)\bigr)(f)=\int_{W_\infty} v(y)\,\varrho_V\bigl(\Sigma_s(y,0)\bigr)f\,d\mu_\infty(y).
```
Here $`0`$ is the zero finite adelic vector. The action is isometric, so the integrand has norm $`|v(y)|\,\|f\|_{\mathcal S(V)}`$. The resulting bilinear map satisfies $`\|I_V(v)(f)\|_{\mathcal S(V)}\leq\|v\|_{L^1(\mu_\infty)}\|f\|_{\mathcal S(V)}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L136-L137)

```lean
/-- The bounded bilinear map (v, f) ↦ v ⊗ f = ∫ v(y) ϱ(y)f dy, for v in the Fock space, f in
𝒮(V), y over real vectors in Fock coordinates. -/
def integrated : Model (realHeis (realSigns E s)) →L[ℂ] 𝒮 V →L[ℂ] 𝒮 V :=
  (V.heisRep.left (adelicSum ..)).integrated
```
