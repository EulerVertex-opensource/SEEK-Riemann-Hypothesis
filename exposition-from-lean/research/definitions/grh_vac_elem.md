---
type: definition
title: "The vacuum element of the adelic reproducing model"
status: draft
depends_on: [grh_u1d4ae, grh_is_vacuum_vac_elem, grh_weil_data, grh_space_2, grh_std_form_2, grh_vacuum_fn, grh_adelic_sum, grh_scale_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.vacElem"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "107-107"
  statement_hash: "71b661453ab6"
  proof_hash: "0679c2ab5927"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for its vacuum parameters, and set $`c_0=(1-j^{-1})/2`$. Here $`\mathbb A_{E,f}`$ is the finite adele ring and $`\widehat{\mathcal O}_E`$ is its subring of adeles integral at every finite place. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V=(J,X)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`X\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`X^*\iota(J)X=J_{s,\mathbb A}`$, where $`\iota:E\to\mathbb A_E`$ uses the chosen embeddings at infinity and the diagonal map at finite places. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places.

Put $`W=\mathbb A_E^n`$, with $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and write $`z_{i,w}`$ and $`z_{i,f}`$ for the infinite and finite coordinates of $`z\in W`$. The underlying function of the vacuum element is the [adelic vacuum function](grh_vacuum_fn.md), the complex-valued function

```math
\varphi^\circ_{\mathbb A}(z)=\exp\!\left(-\pi\sum_{i\in n}\sum_{w\mid\infty}\mathrm{Im}(\Phi_w(j))|z_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in n}\overline{z_{i,f}}\,z_{i,f}\right), & \alpha^{-1}z_{i,f}\in\widehat{\mathcal O}_E\text{ for every }i\in n,\\
0, & \text{otherwise}.
\end{cases}
```

The bar on finite adeles denotes the involution induced by CM conjugation, the scalar $`c_0j/2`$ is mapped into the finite adeles, and the real Gaussian factor is viewed in $`\mathbb C`$. The finite additive character $`\psi_f`$ has value $`\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a))`$ at $`t\in\mathbb A_{E,f}`$ for any $`a\in E`$ such that $`t-a\in\widehat{\mathcal O}_E`$. The model uses the bicharacter $`\beta(u,v)=\psi_E(\iota(j/2)\,v^*J_{s,\mathbb A}u)`$, where $`v^*`$ is the conjugate transpose and $`\psi_E(t)=\exp(-2\pi i\sum_{w\mid\infty}2\mathrm{Re}(t_w))\psi_f(t_f)`$ is the standard additive character. Its measure $`\mu_{\mathbb A}`$ is the pushforward under the all-positive [orthogonal-sum coordinate isomorphism](grh_adelic_sum.md) $`\Sigma_{\mathbf 1}`$ of the product of Lebesgue measure on $`\mathbb C^{\{w\mid\infty\}\times n}`$ divided by $`\pi`$ to the power of the number of complex coordinates and the additive Haar measure on $`\mathbb A_{E,f}^n`$ giving $`\widehat{\mathcal O}_E^n`$ mass one. This isomorphism assembles the infinite and finite coordinates and multiplies each assembled coordinate by the [scaling idele](grh_scale_idele.md) $`\xi_{\mathcal W}`$.

We write $`\varphi^\circ_V\in\mathcal S(V)`$ for the vacuum element of the [adelic Banach space](grh_u1d4ae.md) $`\mathcal S(V)`$: it consists of $`\varphi^\circ_{\mathbb A}`$ together with its $`\mu_{\mathbb A}`$-integrability and the pointwise reproducing identity

```math
\int_W \varphi^\circ_{\mathbb A}(y)\,\beta(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y)=\varphi^\circ_{\mathbb A}(x)\qquad\text{for every }x\in W.
```

These are the membership conditions in the $`L^1`$-normed model of functions. Both hold because $`\varphi^\circ_{\mathbb A}`$ is a vacuum for $`\beta`$ and $`\mu_{\mathbb A}`$: integrability is part of that property, and the identity is its twisted convolution law with the translation parameter set to $`0`$, using $`\varphi^\circ_{\mathbb A}(0)=1`$ and $`\beta(y,0)=1`$. The latter follows from multiplicativity in the second argument and the unit modulus of $`\beta`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L107-L107)

```lean
/-- The vacuum: the function e (Gaussian times twisted lattice indicator) as an element of 𝒮(V). -/
def vacElem : 𝒮 V := IsVacuum.vacElem
```
