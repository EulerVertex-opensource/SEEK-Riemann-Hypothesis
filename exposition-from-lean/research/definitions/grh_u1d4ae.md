---
type: definition
title: "The adelic Banach space attached to a Hermitian space with a point"
status: draft
depends_on: [grh_space_2, grh_adelic_heis, grh_weil_data, grh_std_form_2, grh_vacuum_fn, grh_vacuum_measure, grh_adelic_sum, grh_scale_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "𝒮"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "23-24"
  statement_hash: "33c03861d631"
  proof_hash: "441856fe1253"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with chosen embeddings $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing its infinite places $`w`$, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J\in M_n(E)`$ and a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`g^*\iota(J)g=J_{s,\mathbb A}`$, where $`\iota`$ is the diagonal embedding into the adeles, applied entrywise, and $`J_{s,\mathbb A}`$ is the [standard form](grh_std_form_2.md), diagonal with entries $`s(i)`$ at every infinite place and $`1`$ at every finite place. Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$.

Put $`W=(\mathbb A_E)^n`$. We write $`\mathcal S(V)`$ for the adelic Banach space attached to $`V`$: it consists of the functions $`c:W\to\mathbb C`$ that are integrable with respect to the vacuum measure $`\mu_{\mathbb A}`$ and satisfy, for every $`x\in W`$,

```math
c(x)=\int_W c(y)\,\beta_s(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y).
```

The bicharacter is that of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, namely $`\beta_s(u,v)=\psi_E\bigl(\iota(j/2)\,v^*J_{s,\mathbb A}u\bigr)`$, where $`j\in E`$ is part of the Weil datum and $`\psi_E`$ is the standard adelic additive character. For $`a=((a_w)_w,a_f)\in\mathbb A_E`$, it is given by $`\psi_E(a)=\exp(-2\pi i\sum_w 2\mathrm{Re}a_w)\,\psi_f(a_f)`$. The finite character is $`\psi_f(b)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(r))`$ for any $`r\in E`$ such that $`b-r`$ is integral at every finite place.

Write $`x_{i,w}`$ and $`x_{i,f}`$ for the infinite and finite components of $`x_i`$, respectively. Let $`\widehat{\mathcal O}_E`$ be the ring of everywhere-integral finite adeles, let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the finite idele in the Weil datum, and put $`c_0=(1-j^{-1})/2`$. The [adelic vacuum function](grh_vacuum_fn.md) is

```math
\varphi^\circ_{\mathbb A}(x)=\exp\!\left(-\pi\sum_{i\in n}\sum_{w\in V_E^\infty}\mathrm{Im}\Phi_w(j)\,|x_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in n}\overline{x_{i,f}}\,x_{i,f}\right), & \alpha^{-1}x_{i,f}\in\widehat{\mathcal O}_E\text{ for every }i\in n,\\
0, & \text{otherwise}.
\end{cases}
```

The bar on the finite adeles denotes the involution induced by CM conjugation, and $`c_0j/2`$ in the finite character is embedded diagonally in $`\mathbb A_{E,f}`$. For $`I=V_E^\infty\times n`$, the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ is the pushforward under the all-positive [orthogonal-sum coordinate isomorphism](grh_adelic_sum.md) $`\Sigma_{\mathbf 1}`$ of the product of $`\pi^{-|I|}`$ times Lebesgue measure on $`\mathbb C^I`$ and additive Haar measure on $`(\mathbb A_{E,f})^n`$ giving $`(\widehat{\mathcal O}_E)^n`$ mass one. This isomorphism sends $`(u,z)`$ to the vector with $`i`$th entry $`\xi_{\mathcal W}\,((u_{w,i})_w,z_i)`$, where $`\xi_{\mathcal W}`$ is the [scaling idele](grh_scale_idele.md) of the Weil datum.

The space has pointwise addition and complex scalar multiplication and is complete for the norm $`\|c\|=\int_W |c(y)|\,d\mu_{\mathbb A}(y)`$. The reproducing identity is imposed at every point. For fixed $`E`$, its CM type and Weil datum, and $`n`$, the definition depends on $`s`$ alone.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L23-L24)

```lean
/-- The Banach space 𝒮(V) of integrable functions c on 𝔸^n with c(x) = ∫ c(y)β(y,x)e(x−y) dy,
under the L¹ norm; it depends only on the signs of V. -/
def 𝒮 (_ : Space E n s) := Model (adelicHeis E s) deriving NormedAddCommGroup, NormedSpace ℂ,
  CompleteSpace
```
