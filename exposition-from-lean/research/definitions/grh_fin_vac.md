---
type: definition
title: "The finite adelic vacuum function"
status: draft
depends_on: [grh_std_lattice_2, grh_semichar, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.finVac"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "74-74"
  statement_hash: "27cd3f2d7075"
  proof_hash: "b0d6c43d92e1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Write $`\bar u`$ for the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation on $`E`$. Let $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the elements of the Weil datum, and set $`c_0=(1-j^{-1})/2\in E`$. View $`c_0`$, $`j`$, and $`1/2`$ as finite adeles via the diagonal embedding and $`\alpha`$ as its underlying adele. The standard additive character $`\psi_f`$ takes $`u\in\mathbb A_{E,f}`$ to $`\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ such that $`u-a\in\widehat{\mathcal O}_E`$, with its value viewed in $`\mathbb C`$.

We write $`\varphi^\circ_f`$ for the finite vacuum, the function $`\varphi^\circ_f\colon(\mathbb A_{E,f})^\iota\to\mathbb C`$ given by

```math
\varphi^\circ_f(x)=
\begin{cases}
\displaystyle\psi_f\!\left(\frac12 c_0 j\alpha\bar\alpha\sum_{k\in\iota}\overline{x_k}\,x_k\right),& x_k\in\widehat{\mathcal O}_E\text{ for every }k\in\iota,\\
0,&\text{otherwise}.
\end{cases}
```

The first case is the condition that $`x`$ lies in the [standard lattice](grh_std_lattice_2.md) $`\widehat{\mathcal O}_E^{\,\iota}`$. For $`\iota=\varnothing`$, the lattice condition is vacuous and the empty sum is $`0`$, so the function takes the value $`\psi_f(0)=1`$ on the unique vector.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L74-L74)

```lean
/-- The finite vacuum: the function on finite adelic vectors equal to ψ_f(½c₀ȷαᾱ x*x) for x in
Ô^ι and to 0 otherwise. -/
def finVac x := ite (x ∈ stdLattice E ι) (delta% semichar x) 0
```
