---
type: lemma
title: "Harish–Chandra parameter at the decreasing position"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hc_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHCParam.eq_hcParameter"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "40-43"
  statement_hash: "22698c01336c"
  proof_hash: "404dd20de0a7"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, and put $`N=|n|`$. Let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$ and $`e\colon\Phi\to\mathbb Z`$, and let $`l_w\colon n\to\mathbb Z`$ be an integer vector for each $`w\in\Phi`$. For $`p\in\mathbb N`$, let $`l_{\kappa,e}(w,p)`$ be the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) in rank $`N`$,

```math
l_{\kappa,e}(w,p)=2\left(e(w)+\sum_{p< h< N}\kappa(w,h)\right)+N-1-2p,
```

where the sum is over natural numbers and the arithmetic outside the sum is in $`\mathbb Z`$. Assume that for every $`w\in\Phi`$, the map $`l_w`$ is injective and for every $`i\in n`$ there exists $`p\in\mathbb N`$ with $`p< N`$ and $`l_w(i)=l_{\kappa,e}(w,p)`$. Then for every $`w\in\Phi`$ and $`i\in n`$,

```math
l_w(i)=l_{\kappa,e}\bigl(w,|\{j\in n\mid l_w(j)>l_w(i)\}|\bigr).
```

## Proof

Fix $`w\in\Phi`$ and $`i\in n`$. By hypothesis, for each $`j\in n`$ we may choose $`p_j\in\{0,\dots,N-1\}`$ with $`l_w(j)=l_{\kappa,e}(w,p_j)`$. The map $`j\mapsto p_j`$ from $`n`$ to $`\{0,\dots,N-1\}`$ is injective because $`p_j=p_{j'}`$ implies $`l_w(j)=l_{\kappa,e}(w,p_j)=l_{\kappa,e}(w,p_{j'})=l_w(j')`$ and hence $`j=j'`$ by injectivity of $`l_w`$. Since $`n`$ and $`\{0,\dots,N-1\}`$ are finite sets of the same cardinality $`N`$, this map is a bijection.

Next, $`p\mapsto l_{\kappa,e}(w,p)`$ is strictly decreasing on $`\{0,\dots,N-1\}`$: for $`0\le p< q< N`$, the index set $`\{h\in\mathbb N\mid p< h< N\}`$ is the disjoint union of $`\{h\in\mathbb N\mid p< h\le q\}`$ and $`\{h\in\mathbb N\mid q< h< N\}`$, so subtracting the defining formulas gives

```math
l_{\kappa,e}(w,p)-l_{\kappa,e}(w,q)=2\sum_{p< h\le q}\kappa(w,h)+2(q-p)\ge 2(q-p)>0,
```

since $`\kappa(w,h)\ge 0`$ for all $`h\in\mathbb N`$. Hence for every $`j\in n`$, we have $`l_w(j)>l_w(i)`$ if and only if $`l_{\kappa,e}(w,p_j)>l_{\kappa,e}(w,p_i)`$, which holds if and only if $`p_j< p_i`$. Because $`j\mapsto p_j`$ is a bijection from $`n`$ onto $`\{0,\dots,N-1\}`$ and $`p_i< N`$, it maps $`\{j\in n\mid l_w(j)>l_w(i)\}`$ bijectively onto $`\{p\in\mathbb N\mid p< p_i\}`$, which has cardinality $`p_i`$. Therefore $`|\{j\in n\mid l_w(j)>l_w(i)\}|=p_i`$, and hence $`l_w(i)=l_{\kappa,e}(w,p_i)=l_{\kappa,e}\bigl(w,|\{j\in n\mid l_w(j)>l_w(i)\}|\bigr)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L40-L43)

```lean
lemma IsHCParam.eq_hcParameter i : l w i = hcParameter κ e (card n) w (decrPosition (l w) i) := by
  choose u b H using
    (h w).2; rw [decrPosition, card_bijective (Fin.mk _ <| b ·) (t := Iio ⟨_, b i⟩)] <;> simp [H,
    hcParameter_strictAnti.lt_iff_gt, ↓bijective_iff_injective_and_card]; intro; grind
```
