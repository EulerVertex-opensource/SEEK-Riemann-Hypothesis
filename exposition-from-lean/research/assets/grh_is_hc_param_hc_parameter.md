---
type: lemma
title: "The Harish-Chandra parameter indexed by a finite type"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_hc_param_2, grh_hc_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isHCParam_hcParameter"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "19-21"
  statement_hash: "9f8909be17f7"
  proof_hash: "f1ebfff36b96"
---

## Statement

Let $`\Phi`$ be a finite set. For every finite set $`n`$, every $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, and every $`e\colon\Phi\to\mathbb Z`$, set $`N=|n|`$. Let $`b\colon n\to\{0,\ldots,N-1\}`$ be a fixed bijection. For $`w\in\Phi`$ and $`p\in\mathbb N`$, let $`l_{\kappa,e}(w,p)`$ be the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) in rank $`N`$,
```math
l_{\kappa,e}(w,p)=2\left(e(w)+\sum_{\substack{h\in\mathbb N\\p< h< N}}\kappa(w)(h)\right)+N-1-2p,
```
with the natural numbers in the outer expression viewed as integers and an empty sum equal to zero. Define $`\ell(w,i)=l_{\kappa,e}(w,b(i))`$. Then for every $`w\in\Phi`$, the map $`i\mapsto\ell(w,i)`$ from $`n`$ to $`\mathbb Z`$ is injective, and for every $`i\in n`$ there exists a natural number $`p< N`$ with $`\ell(w,i)=l_{\kappa,e}(w,p)`$.

## Proof

The map $`p\mapsto l_{\kappa,e}(w,p)`$ is strictly decreasing, since the sum decreases weakly in $`p`$ while $`-2p`$ decreases strictly, so $`i\mapsto\ell(w,i)=l_{\kappa,e}(w,b(i))`$ is injective as a composite of injective maps. For each $`i`$, the number $`p=b(i)< N`$ witnesses the second condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L19-L21)

```lean
lemma isHCParam_hcParameter n [Fintype n] κ e : IsHCParam κ e fun (w : Φ) i ↦
  hcParameter κ e (card n) w (equivFin n i) :=
  by simp [IsHCParam, Function.Injective, hcParameter_strictAnti.injective.eq_iff, Fin.val_inj]
```
