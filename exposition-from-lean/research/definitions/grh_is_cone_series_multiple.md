---
type: definition
title: "Multiples of a Laurent polynomial by a normalized formal series with root-cone support"
status: draft
depends_on: [grh_root_cone, grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.IsConeSeriesMultiple"
  module: "Lib.DiscreteSeries.Character.FormalDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/FormalDegree.lean"
  lines: "28-29"
  statement_hash: "0c09f3396fdb"
  proof_hash: "55d543874cdb"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a sign assignment, and let $`l`$ be a [doubled Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$, so $`l`$ is an integer vector indexed by $`n`$. Write $`L=\mathbb Z^n`$ with pointwise addition. For $`\alpha\in L`$ and $`D,P\in\mathbb C[L]`$, write $`D_\beta`$ and $`P_\gamma`$ for their coefficients. We say that $`P`$ is a cone-series multiple of $`D`$ at $`\alpha`$ (for $`l`$) if there exists a coefficient function $`t\colon L\to\mathbb C`$ satisfying all three conditions below. The function $`t`$ may have infinite support.

1. For every $`\gamma\in L`$, the coefficient of $`P`$ is given by the finite convolution

   $`\displaystyle P_\gamma=\sum_{\beta\in\mathrm{supp}(D)}D_\beta\,t(\gamma-\beta),`$

   where $`\mathrm{supp}(D)=\{\beta\in L:D_\beta\ne0\}`$.
2. The coefficient at $`\alpha`$ is $`t(\alpha)=1`$.
3. For every $`\gamma\in L`$ with $`t(\gamma)\ne0`$, there exists $`\mu\in L`$ such that the coefficient of $`x^\gamma`$ in $`a_{\varepsilon,\mu}`$ is nonzero and $`\mu-\alpha\in C_l`$.

Here the alternant $`a_{\varepsilon,\mu}`$ is the Laurent polynomial
```math
a_{\varepsilon,\mu}=\sum_{\substack{w\in\mathrm{Sym}(n)\\\varepsilon\circ w=\varepsilon}}\mathrm{sgn}(w)\,x^{\mu\circ w}.
```
The coefficient in condition 3 is taken after summing the signed monomials, including any cancellation among terms with the same exponent. The set $`C_l`$ is the [root cone](grh_root_cone.md) of $`l`$, defined by
```math
C_l=\left\{\delta\in L:\ \forall o\in L,\ \bigl(\forall i,j\in n,\ l_j< l_i\Rightarrow o_i< o_j\bigr)\Rightarrow\sum_{i\in n}o_i\delta_i\le0\right\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/FormalDegree.lean#L28-L29)

```lean
/-- P is D times a formal series with coefficient 1 at x^a, each of whose exponents occurs in
the alternant `Orbital.alternant` of some μ in a + `HCParam.rootCone` l. -/
def Orbital.IsConeSeriesMultiple a (D P : ℂ[_]) := ∃ t : _ → ℂ, (∀ γ, P.1 γ = D.1.sum fun β c ↦
  c * t (-β + γ)) ∧ t a = 1 ∧ ∀ γ, t γ ≠ 0 → ∃ μ, (alternant ε μ).1 γ ≠ 0 ∧ μ - a ∈ l.rootCone
```
