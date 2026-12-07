---
type: definition
title: "Restriction of a Heisenberg representation to the first orthogonal summand"
status: draft
depends_on: [grh_heisenberg_rep, grh_heisenberg_is_vacuum, grh_orthogonal_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.Rep.left"
  module: "Lib.Weil.Construction.OrthogonalSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/OrthogonalSum.lean"
  lines: "65-65"
  statement_hash: "720cf47f4d6a"
  proof_hash: "d9e73d74df16"
uses_definitions: []
---

## Statement

Let $`W,W_1,W_2`$ be abelian groups equipped with topologies, and let $`H,H_1,H_2`$ be Heisenberg structures on them with bicharacters $`\beta,\beta_1,\beta_2`$, respectively. Let $`e\colon W\to\mathbb C`$. For $`i=1,2`$, equip $`W_i`$ with a measurable structure, let $`\mu_i`$ be a measure on $`W_i`$, and let $`e_i\colon W_i\to\mathbb C`$ be a [vacuum](grh_heisenberg_is_vacuum.md) for $`(H_i,\mu_i)`$. Thus $`e_i`$ is continuous, integrable with respect to $`\mu_i`$, even, real-valued, and satisfies $`e_i(0)=1`$ and, for all $`y,x\in W_i`$,

```math
\int_{W_i} e_i(z)\,\beta_i(z,y)\,\beta_i(z+y,x)\,e_i(x-(z+y))\,d\mu_i(z)=e_i(y)e_i(x).
```

Here the integral follows the convention that a nonintegrable integrand has integral zero.

Let $`X`$ be a complex normed space and let $`R`$ be a [representation](grh_heisenberg_rep.md) of $`H`$ on $`X`$, with operator family $`\rho_R`$. Let $`S`$ be an [orthogonal sum decomposition](grh_orthogonal_sum.md) of $`H`$ into $`H_1`$ and $`H_2`$ with respect to $`e`$. Its map $`\phi\colon W_1\times W_2\to W`$ is an additive isomorphism and a homeomorphism, and for all $`a=(a_1,a_2), b=(b_1,b_2)\in W_1\times W_2`$ it satisfies

```math
\beta(\phi(a),\phi(b))=\beta_1(a_1,b_1)\beta_2(a_2,b_2),\qquad e(\phi(a))=e_1(a_1)e_2(a_2).
```

We write $`R|_{H_1}`$ for the left restriction, the representation of $`H_1`$ on the same space $`X`$ that assigns to each $`x\in W_1`$ the continuous complex-linear map

```math
\rho_{\mathrm{left}}(x)=\rho_R(\phi(x,0)),
```

where $`0`$ is the additive identity of $`W_2`$. It satisfies the multiplication law: for all $`x,y\in W_1`$ and $`v\in X`$,

```math
\rho_{\mathrm{left}}(x)\bigl(\rho_{\mathrm{left}}(y)v\bigr)=\beta_1(x,y)\,\rho_{\mathrm{left}}(x+y)v.
```

This follows from the multiplication law for $`R`$, additivity of $`\phi`$, and $`\beta_2(0,0)=1`$. It preserves norms, $`\|\rho_{\mathrm{left}}(x)v\|=\|v\|`$ for all $`x\in W_1`$ and $`v\in X`$, because $`R`$ does. Finally, $`(x,v)\mapsto\rho_{\mathrm{left}}(x)v`$ is jointly continuous on $`W_1\times X`$, by precomposing the jointly continuous evaluation map of $`R`$ with the continuous map $`(x,v)\mapsto(\phi(x,0),v)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/OrthogonalSum.lean#L65-L65)

```lean
/-- From a Heisenberg representation R of H and a decomposition φ, the representation of H₁ on
the same space sending x to R(φ(x,0)). -/
@[local simp] def Rep.left : H₁.Rep X := ⟨(R.ρ <| S.equiv ⟨·, 0⟩), by simp, by simp, by fun_prop⟩
```
