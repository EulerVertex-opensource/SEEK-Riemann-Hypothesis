---
type: definition
title: "Restriction of a Heisenberg representation to the right summand"
status: draft
depends_on: [grh_heisenberg_rep, grh_heisenberg_is_vacuum, grh_orthogonal_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.Rep.right"
  module: "Lib.Weil.Construction.OrthogonalSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/OrthogonalSum.lean"
  lines: "69-69"
  statement_hash: "6c9912a32ea3"
  proof_hash: "618901c8f381"
uses_definitions: []
---

## Statement

Let $`W,W_1,W_2`$ be abelian groups equipped with topologies, and let $`H,H_1,H_2`$ be Heisenberg structures on them, with bicharacters $`\beta,\beta_1,\beta_2`$, respectively. Fix a function $`e\colon W\to\mathbb C`$. For $`i=1,2`$, equip $`W_i`$ with a measurable structure and fix a measure $`\mu_i`$ and a function $`e_i\colon W_i\to\mathbb C`$. Let $`X`$ be a complex normed space and let $`R`$ be a [representation](grh_heisenberg_rep.md) of $`H`$ on $`X`$, with operator family $`\rho_R`$. Assume that $`e_i`$ is a [vacuum](grh_heisenberg_is_vacuum.md) for $`(H_i,\mu_i)`$ for $`i=1,2`$. Let $`S`$ be an [orthogonal-sum decomposition](grh_orthogonal_sum.md) of $`H`$ with factors $`H_1,H_2`$ and function $`e`$. Its continuous additive isomorphism $`\phi\colon W_1\times W_2\to W`$ satisfies, for all $`(a,b),(a',b')\in W_1\times W_2`$,

```math
\beta\bigl(\phi(a,b),\phi(a',b')\bigr)=\beta_1(a,a')\beta_2(b,b'),\qquad e\bigl(\phi(a,b)\bigr)=e_1(a)e_2(b).
```

We write $`R|_{H_2}`$ for the right restriction along $`S`$, the representation of $`H_2`$ on $`X`$ whose continuous complex-linear operator at $`b\in W_2`$ is

```math
\rho_{\mathrm{right}}(b)=\rho_R\bigl(\phi(0_{W_1},b)\bigr)\colon X\to X.
```

As a representation it satisfies twisted multiplication, norm preservation, and joint continuity. For all $`b,c\in W_2`$ and $`v\in X`$,

```math
\rho_{\mathrm{right}}(b)\bigl(\rho_{\mathrm{right}}(c)v\bigr)=\beta_2(b,c)\,\rho_{\mathrm{right}}(b+c)v.
```

For all $`b\in W_2`$ and $`v\in X`$, one has $`\|\rho_{\mathrm{right}}(b)v\|=\|v\|`$. The map $`W_2\times X\to X`$ given by $`(b,v)\mapsto\rho_{\mathrm{right}}(b)v`$ is continuous for the product topology.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/OrthogonalSum.lean#L69-L69)

```lean
/-- From a Heisenberg representation R of H and a decomposition φ, the representation of H₂ on
the same space sending x to R(φ(0,x)). -/
@[local simp] def Rep.right : H₂.Rep X := ⟨(R.ρ <| S.equiv ⟨0, ·⟩), by simp, by simp, by fun_prop⟩
```
