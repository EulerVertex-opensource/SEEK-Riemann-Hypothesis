---
type: lemma
title: "Realization of each decreasing position in a Harish–Chandra parameter"
status: draft
source:
  kind: note
depends_on: [grh_eq_hc_parameter]
uses_definitions: [grh_hc_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHCParam.exists_decrPosition_eq"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "45-48"
  statement_hash: "58ae54d42e8e"
  proof_hash: "deefbbc901c9"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$ and $`e\colon\Phi\to\mathbb Z`$, and let $`l_w\colon n\to\mathbb Z`$ be given for each $`w\in\Phi`$. Put $`N=|n|`$. For $`w\in\Phi`$ and $`p\in\mathbb N`$, let $`l_{\kappa,e}(w,p)`$ be the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) in rank $`N`$,
```math
l_{\kappa,e}(w,p)=2\left(e(w)+\sum_{\substack{r\in\mathbb N\\p< r< N}}\kappa(w,r)\right)+N-1-2p,
```
with the arithmetic in this formula taken in $`\mathbb Z`$. Assume that for every $`w\in\Phi`$, the function $`l_w`$ is injective and, for each $`i\in n`$, there exists $`p\in\mathbb N`$ with $`p< N`$ and $`l_w(i)=l_{\kappa,e}(w,p)`$.

For every $`w\in\Phi`$ and every $`q\in\mathbb N`$ with $`q< N`$, there exists $`i\in n`$ such that
```math
\bigl|\{j\in n\mid l_w(i)< l_w(j)\}\bigr|=q
\qquad\text{and}\qquad
l_w(i)=l_{\kappa,e}(w,q),
```
and for every $`x\in\mathbb Z`$ with $`x< l_w(i)`$,
```math
q<\bigl|\{k\in n\mid x< l_w(k)\}\bigr|.
```

## Proof

Since $`l_w`$ is injective, $`i\mapsto|\{j\in n\mid l_w(i)< l_w(j)\}|`$ is a bijection $`n\to\{0,\dots,N-1\}`$, so some $`i`$ has this count equal to $`q`$, and then $`l_w(i)=l_{\kappa,e}(w,q)`$ by the [Harish–Chandra parameter at the decreasing position](./grh_eq_hc_parameter.md). If $`x< l_w(i)`$, the set $`\{k\in n\mid x< l_w(k)\}`$ contains $`\{j\in n\mid l_w(i)< l_w(j)\}`$ and also $`i`$, so its cardinality exceeds $`q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L45-L48)

```lean
lemma IsHCParam.exists_decrPosition_eq {q} (hq : q < card n) : ∃ i, decrPosition (l w) i = q ∧
  l w i = hcParameter κ e (card n) w q ∧ ∀ x <
  l w i, q < #{k | x < l w k} := ((exists_equiv_decrPosition (h w).1).choose.surjective ⟨q, hq⟩).imp
  (by grind [eq_hcParameter, card_lt_card, ssubset_iff.2 ⟨·, _⟩])
```
