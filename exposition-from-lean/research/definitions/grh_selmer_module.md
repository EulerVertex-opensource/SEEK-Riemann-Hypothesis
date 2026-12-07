---
type: definition
title: "The Selmer module of locally constant cocycles with prescribed relations"
status: draft
depends_on: [grh_obeying, grh_cocycle_rels]
uses_definitions: [grh_inertia_above]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "selmerModule"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "76-76"
  statement_hash: "ca305e284be2"
  proof_hash: "02916a613565"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`E`$ be a number field with a chosen embedding into $`\Omega`$, and put $`\Gamma=\mathrm{Gal}(\Omega/E)`$. Let $`O`$ be a commutative ring, $`I`$ a finite index set, and $`M=\mathrm{Mat}_{I\times I}(O)`$. Take a function $`\rho\colon\Gamma\to M`$, a set $`S`$ of finite places of $`E`$ (nonzero prime ideals of $`\mathcal O_E`$), a set $`L`$ of finitely supported functions $`f\colon\Gamma\to M`$, and an $`O`$-module $`B`$. A matrix $`A\in M`$ acts on $`b\in B^I`$ by $`(Ab)_i=\sum_{j\in I}A_{ij}\cdot b_j`$.

For each valuation subring $`V`$ of $`\Omega`$, write $`\mathfrak m_V`$ for its maximal ideal. The subring $`V`$ lies over a finite place $`v`$ when $`\mathfrak m_V\cap\mathcal O_E=v`$ under the chosen embedding. Its inertia group $`I_V\subseteq\Gamma`$ consists of the $`g`$ that stabilize $`V`$ and satisfy $`g(x)-x\in\mathfrak m_V`$ for every $`x\in V`$.

We write $`\mathrm{Sel}`$ for the Selmer module of $`\rho`$, $`S`$, $`L`$ and $`B`$: the $`O`$-submodule of the function module $`\Gamma\to B^I`$, with pointwise operations, consisting of the functions $`c`$ that are locally constant on $`\Gamma`$, that is, lie in the submodule $`C_{\mathrm{lc}}(\Gamma,B^I)`$ of locally constant functions, and satisfy all three conditions

```math
\begin{aligned}
c(gh)&=c(g)+\rho(g)c(h) &&\text{for every }g,h\in\Gamma,\\
c(g)&=0 &&\text{for every finite place }v\notin S,\ \text{every }V\text{ over }v,\ \text{and every }g\in I_V,\\
\sum_{\gamma\in\mathrm{supp}(f)} f(\gamma)c(\gamma)&=0 &&\text{for every }f\in L.
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L76-L76)

```lean
/-- The Selmer module: locally constant cocycles for ρ with values in B^n, unramified outside S
and obeying the relations L. -/
def selmerModule := obeying (cocycleRels ρ ∪ (.single · 1) '' inertiaAbove Sᶜ ∪ L) B ⊓ locConst _
```
