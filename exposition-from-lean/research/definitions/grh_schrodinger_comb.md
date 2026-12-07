---
type: definition
title: "Linear combinations of Schrödinger translates of the integral-box indicator"
status: draft
depends_on: [grh_weil_data, grh_schrodinger_act]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schrodingerComb"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "95-95"
  statement_hash: "b5ad742618e6"
  proof_hash: "b5ba93634bb0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set, let $`S`$ be any subset of the finite places of $`E`$, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$.

The Weil data consist of a primitive-root existence condition of order $`5040`$, a splitting character $`\upsilon`$, an element $`j\in E`$, and a finite idele $`\alpha\in (\mathbb A_{E,f})^\times`$. The splitting character is a continuous unitary Hecke character satisfying $`\upsilon(a^*)=\upsilon(a)^{-1}`$ for every idele $`a`$. If the finite part of $`a`$ is a unit in the ring of integral finite adeles, then $`\upsilon(a)=\prod_{w\mid\infty}a_w/|a_w|`$. At every finite place fixed by conjugation, its value on the local idele of the chosen uniformizer is $`-1`$. The element $`j`$ satisfies $`j^*=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. At each finite place $`w`$, the multiplicative valuation of $`(j\alpha\alpha^*)_w`$ is $`\exp(m_w)`$, where $`m_w`$ is the multiplicity of $`w`$ in the different ideal $`\mathfrak D_{E/\mathbb Q}`$ and the value group is written multiplicatively.

Write $`V=(\mathbb A_{E,f})^n`$, with $`\mathbb A_{E,f}`$ the ring of finite adeles of $`E`$. Let $`e_S\in\mathbb A_{E,f}`$ have component $`1`$ at places in $`S`$ and $`0`$ elsewhere, and let $`\Lambda_S\subseteq V`$ be the integral box, consisting of the vectors whose every coordinate is integral at every place in $`S`$. Write $`\mathbf 1_{\Lambda_S}`$ for its complex-valued indicator, with value $`1`$ on $`\Lambda_S`$ and $`0`$ elsewhere. Set $`\chi(u)=\psi_f(j\alpha\alpha^*u)`$, viewed as a complex number, where $`\psi_f`$ is the finite adelic additive character of $`E`$. Here $`j`$ and $`1/2`$ are embedded diagonally into the finite adeles, and $`*`$ denotes the involution induced by CM conjugation, applied coordinatewise to vectors.

We write $`C^{\mathrm{Sch}}_S`$ for the $`\mathbb C`$-linear map from finitely supported families $`c\colon V\to\mathbb C`$ to all functions $`V\to\mathbb C`$ defined, for every such $`c`$ and every $`x\in V`$, by
```math
\bigl(C^{\mathrm{Sch}}_S(c)\bigr)(x)
=\sum_{y\in\mathrm{supp}(c)}c(y)\,\chi\!\left(\tfrac12\sum_{i\in n}y_i^* e_S(2x_i+y_i)\right)\mathbf 1_{\Lambda_S}(x+y).
```
Thus the coefficient family supported at $`y`$ with value $`1`$ there maps to the [Schrödinger operator](grh_schrodinger_act.md) $`\sigma_S(y)`$ applied to $`\mathbf 1_{\Lambda_S}`$. Empty sums are zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L95-L95)

```lean
/-- The linear map sending finitely supported coefficients c_y to the function ∑ c_y
`schrodingerAct` S y applied to the indicator of vectors integral on S. -/
abbrev schrodingerComb [WeilData E] := Finsupp.lift _ ℂ _ (schrodingerAct S · (boxIndicator n S))
```
