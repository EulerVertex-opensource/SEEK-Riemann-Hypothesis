---
type: definition
title: "The Adelic Heisenberg Representation on the Vacuum Model"
status: draft
depends_on: [grh_adelic_heis, grh_u1d4ae, grh_is_vacuum_heis_rep, grh_weil_data, grh_std_form_2, grh_space_2, grh_vacuum_measure, grh_adelic_sum, grh_scale_idele, grh_vacuum_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.heisRep"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "92-92"
  statement_hash: "46787bd16a5c"
  proof_hash: "f50f085b35a7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for the element and finite idele in these data. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and put $`W=\mathbb A_E^n`$, where $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$. Let $`J_{s,\mathbb A}`$ be the [standard form](grh_std_form_2.md), the adelic matrix with infinite component $`\mathrm{diag}(s)`$ at each infinite place and finite component the identity. Take a [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ for $`E`$, $`n`$ and $`s`$, consisting of a matrix $`J\in M_n(E)`$, a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$, and the identity $`g^*\iota(J)g=J_{s,\mathbb A}`$. Here $`\iota`$ is the diagonal embedding into the adeles using the chosen $`\Phi_w`$ at infinity, applied entrywise to matrices, and $`*`$ denotes conjugate transpose.

The bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ is

```math
\beta(x,y)=\psi_E\!\left(\iota(j/2)\,y^*J_{s,\mathbb A} x\right)\qquad(x,y\in W).
```

For $`a=((a_w)_w,a_f)\in\mathbb A_E`$, the standard additive character is $`\psi_E(a)=\exp(-2\pi i\sum_{w\mid\infty}2\mathrm{Re}a_w)\,\psi_f(a_f)`$. The finite character is $`\psi_f(b)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(a_0))`$ for any $`a_0\in E`$ such that $`b-a_0`$ is integral at every finite place, using the diagonal embedding at the finite places.

Use the additive Haar measure $`\mu=\mu_{\mathbb A}`$ on $`W`$, the [vacuum Haar measure](grh_vacuum_measure.md). It is the pushforward under the [orthogonal-sum coordinates](grh_adelic_sum.md) $`\Sigma_{\mathbf 1}`$ for the all-positive sign function $`\mathbf 1`$ of the product of Lebesgue measure on $`\mathbb C^{\{w\mid\infty\}\times n}`$ divided by $`\pi`$ to the power of the number of complex coordinates and the finite Haar measure giving $`\widehat{\mathcal O}_E^{\,n}`$ mass one. Here $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. The isomorphism sends $`(u,z)`$ to the vector with $`i`$th coordinate $`\xi_{\mathcal W}((u_{w,i})_w,z_i)`$, where the [scaling idele](grh_scale_idele.md) $`\xi_{\mathcal W}`$ acts by adelic multiplication. Put $`c_0=(1-j^{-1})/2`$. The [adelic vacuum function](grh_vacuum_fn.md) $`e=\varphi^\circ_{\mathbb A}`$, for $`x\in W`$ with components $`x_{i,w}`$ and $`x_{i,f}`$, is

```math
e(x)=\exp\!\left(-\sum_{i\in n}\sum_{w\mid\infty}\pi\,\mathrm{Im}\Phi_w(j)\,|x_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in n}\overline{x_{i,f}}x_{i,f}\right), & x_{i,f}\in\alpha\widehat{\mathcal O}_E\ \text{for every }i\in n,\\
0, & \text{otherwise}.
\end{cases}
```

The bar on finite adeles denotes the involution induced by CM conjugation. The Banach space $`\mathcal S(V)`$ consists of the $`\mu`$-integrable functions $`f\colon W\to\mathbb C`$ satisfying

```math
f(x)=\int_W f(t)\,\beta(t,x)\,e(x-t)\,d\mu(t)\qquad\text{for every }x\in W.
```

It has pointwise complex vector space operations and norm $`\|f\|_1=\int_W|f(x)|\,d\mu(x)`$. For fixed $`E`$ and Weil data, this model depends on $`n`$ and $`s`$.

We write $`\varrho_V`$ for the Heisenberg representation on $`\mathcal S(V)`$; by definition it is the [Heisenberg representation on the vacuum reproducing space](grh_is_vacuum_heis_rep.md) of this model. It assigns to each $`y\in W`$ the continuous complex-linear endomorphism $`\varrho_V(y)`$ of $`\mathcal S(V)`$ defined by

```math
(\varrho_V(y)f)(x)=\beta(y,x)\,f(x-y)\qquad(f\in\mathcal S(V),\ x\in W).
```

It satisfies the multiplication law and preserves norms: for all $`y,z\in W`$ and $`f\in\mathcal S(V)`$,

```math
\varrho_V(y)(\varrho_V(z)f)=\beta(y,z)\,\varrho_V(y+z)f,\qquad
\|\varrho_V(y)f\|_1=\|f\|_1.
```

Moreover $`(y,f)\mapsto\varrho_V(y)f`$ is jointly continuous from $`W\times\mathcal S(V)`$, with the adelic and norm topologies, to $`\mathcal S(V)`$ with its norm topology.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L92-L92)

```lean
/-- The Heisenberg representation y ↦ ϱ(y) of (𝔸^n, β) on the Banach space 𝒮(V). -/
def heisRep : (adelicHeis E s).Rep (𝒮 V) := IsVacuum.heisRep
```
