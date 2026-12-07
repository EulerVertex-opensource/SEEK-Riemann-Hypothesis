---
type: lemma
title: "Averaging finite Heisenberg operators preserves a constant image"
status: draft
source:
  kind: note
depends_on: [grh_map_proj_on]
uses_definitions: [grh_fin_heis_op, grh_proj_on, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.map_projOn_eq_const"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "119-120"
  statement_hash: "82173c79675d"
  proof_hash: "8311cec9059a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`n`$ be a finite index type, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ has a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Let $`S`$ be any subset of the finite places of $`E`$, and let $`e_S`$ be the finite adele with component $`1`$ on the conjugation closure $`S\cup\overline S`$ and $`0`$ elsewhere, where $`\overline S`$ consists of the conjugates of the places in $`S`$.

Let $`Y`$ be a complex Banach space and $`L\colon\mathcal S(V)\to Y`$ a continuous complex-linear map, where $`\mathcal S(V)`$ is the Banach Heisenberg model attached to $`V`$. Write $`\varrho_f(z)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`z`$ on $`\mathcal S(V)`$ and $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong integral of $`y\mapsto \varrho_f(e_S y)`$ over the standard lattice $`\Lambda=\widehat{\mathcal O}_E^{\,n}\subseteq\mathbb A_{E,f}^n`$ with respect to the additive Haar measure giving $`\Lambda`$ mass one. Here multiplication by $`e_S`$ is coordinatewise. For any $`f\in\mathcal S(V)`$ and $`c\in Y`$, if $`L(\varrho_f(e_S y)f)=c`$ for every $`y\in\Lambda`$, then $`L(P^S_V f)=c`$.

## Proof

By the formula for a continuous linear map applied to $`P^S_Vf`$, $`L(P^S_Vf)`$ is the integral of the constant $`c`$ over $`\Lambda`$ against a Haar measure giving $`\Lambda`$ mass one, which is $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L119-L120)

```lean
lemma map_projOn_eq_const {f c} : (∀ y ∈ stdLattice E n, L (V.finHeisOp (idem S.conjClosure • y)
  f) = c) → L (V.projOn S f) = c := (by simp [V.map_projOn L ·])
```
