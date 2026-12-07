---
type: lemma
title: "The Harish–Chandra parameter is determined by its steps and one value"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hc_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hcParameter_eq_of_steps"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "25-27"
  statement_hash: "c5b9ae63702b"
  proof_hash: "a479f0fbc758"
---

## Statement

Let $`\Phi`$ be a finite set, let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`e\colon\Phi\to\mathbb Z`$, and let $`N\in\mathbb N`$. Fix $`w\in\Phi`$. For $`p\in\mathbb N`$, let $`l_{\kappa,e}(w,p)`$ be the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) in rank $`N`$,
```math
l_{\kappa,e}(w,p)=2\left(e(w)+\sum_{\substack{h\in\mathbb N\\p< h< N}}\kappa(w)(h)\right)+N-1-2p.
```
Here the natural-number quantities in the formula are viewed as integers and an empty sum is zero. Let $`L\colon\mathbb N\to\mathbb Z`$ satisfy
```math
L(p)=L(p+1)+2\kappa(w)(p+1)+2
```
for every $`p\in\mathbb N`$ with $`p+1< N`$. For every $`q\in\mathbb N`$ with $`q< N`$ and $`L(q)=l_{\kappa,e}(w,q)`$, one has $`l_{\kappa,e}(w,p)=L(p)`$ for every $`p\in\mathbb N`$ with $`p< N`$.

## Proof

Splitting off the term $`h=p+1`$ from the sum gives $`l_{\kappa,e}(w,p)=l_{\kappa,e}(w,p+1)+2\kappa(w)(p+1)+2`$ whenever $`p+1< N`$, the same recurrence that $`L`$ satisfies. Hence $`L(p)-l_{\kappa,e}(w,p)`$ is constant for $`p< N`$, by induction on $`p`$, and it vanishes at $`p=q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L25-L27)

```lean
/-- Fix w. If an integer sequence L has L(p) = L(p+1) + 2κ_w(p+1) + 2 whenever p+1 < N and
equals `hcParameter` at one index q < N, then it equals `hcParameter` at every p < N. -/
lemma hcParameter_eq_of_steps (L : ℕ → ℤ) (hs : ∀ p, p + 1 < N → L p = L (p + 1) + 2 * κ w (p + 1) +
  2) {q} (h₀ : q < N) (h : L q = hcParameter κ e N w q) : ∀ p < N, hcParameter κ e N w p = L p := by
  grind [(Nat.rec (by tauto) (by grind) : ∀ p < N, _ = L p - hcParameter κ e N w p)]
```
