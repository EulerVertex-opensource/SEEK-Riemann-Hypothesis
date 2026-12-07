---
type: definition
title: "Theta kernel for a pair of Hermitian spaces"
status: draft
depends_on: [grh_space_theta, grh_pair_weil, grh_weil_data, grh_space_2, grh_aut_char, grh_space_hom, grh_space_omega, grh_hom_signs, grh_raw_theta, grh_heis_rep]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "pairTheta"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "301-301"
  statement_hash: "7848d19bb1fd"
  proof_hash: "770975f974e1"
uses_definitions: []
---

## Statement

Let $`E`$ be a field equipped with a CM type and [Weil data](grh_weil_data.md), let $`n,n'`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$ respectively, and let $`a,b\in\widehat{[U(1)]}`$ be [automorphic characters](grh_aut_char.md) of $`E`$. We write $`\theta^{S,T}_{a,b}`$ for the pair theta kernel, which assigns to each $`f\in\mathcal S(V)`$, where $`V=\mathrm{Hom}(S,T)`$ is the [Hom space](grh_space_hom.md), with index set $`n'\times n`$ and signs $`(i,j)\mapsto s'(i)s(j)`$, the following complex-valued function on $`G(E,s)\times G(E,s')`$:
```math
\theta^{S,T}_{a,b}(f)(g,h)
:=\theta_V\!\left(\omega_{a,b}(g,h)f\right)
=\theta_V\!\left(a(\det h)b(\det g)^{-1}\,\omega_V\bigl(\rho_{\mathrm{Hom}}(g,h)\bigr)f\right).
```
Here $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](grh_pair_weil.md) on the Hom space, $`\omega_V`$ is the [adelic Weil representation](grh_space_omega.md), and $`\rho_{\mathrm{Hom}}(g,h)`$ is the induced element of $`G(E,s'\otimes s)`$, where $`s'\otimes s`$ is the [product sign vector](grh_hom_signs.md), acting on matrices by $`X\mapsto hXg^{-1}`$; character values lie in the unit circle and are viewed in $`\mathbb C`$. The functional is the continuous complex-linear [theta functional](grh_space_theta.md)
```math
\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0):\mathcal S(V)\longrightarrow\mathbb C,
```
where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](grh_raw_theta.md) and $`\varrho_V(0)`$ is the operator at $`0`$ of the [Heisenberg representation](grh_heis_rep.md) $`\varrho_V`$, with $`0`$ the zero adelic vector indexed by $`n'\times n`$. Thus the theta functional used is the one of the space $`V=\mathrm{Hom}(S,T)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L301-L301)

```lean
def pairTheta f p := Space.θ _ (pairWeil S T a b p f)
```
