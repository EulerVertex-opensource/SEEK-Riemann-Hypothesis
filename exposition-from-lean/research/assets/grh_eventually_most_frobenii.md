---
type: lemma
title: "Cofinite conditions on the place hold along the filter of most Frobenius elements"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frobenius_datum, grh_most_frobenii, grh_embedded_number_field]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "eventually_mostFrobenii"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "67-68"
  statement_hash: "185c4d39dd02"
  proof_hash: "abe740377f9d"
---

## Statement

Let $`E`$ be an [embedded number field](../definitions/grh_embedded_number_field.md), i.e. a number field with a fixed $`E`$-algebra structure on the ambient field $`\Omega`$. Write $`\Sigma_f`$ for the set of finite places of $`E`$, the nonzero prime ideals of $`\mathcal O_E`$. Let $`\mathsf{Frob}(E)`$ be the set of [Frobenius data](../definitions/grh_frobenius_datum.md) $`x=(w,A,s)`$ with $`w\in\Sigma_f`$, $`A`$ a valuation subring of $`\Omega`$, and $`s\in\mathrm{Gal}(\Omega/E)`$, where it is required that $`q_w`$ is prime, that $`A`$ lies over $`w`$, and that $`s^{-1}`$ is a Frobenius at $`A`$ for $`q_w`$. Here $`q_w=\mathrm N(\mathfrak p_w)`$ is the absolute norm of the prime ideal $`\mathfrak p_w`$ of $`w`$.

Let $`p`$ be a predicate on $`\Sigma_f`$ and $`q`$ a predicate on $`\mathsf{Frob}(E)`$. Assume:

1. $`h`$: $`p`$ holds eventually along the cofinite filter on $`\Sigma_f`$. Equivalently, $`\{w\mid p(w)\}`$ has finite complement.
2. $`H`$: for every $`x=(w,A,s)\in\mathsf{Frob}(E)`$, $`p(w)\Rightarrow q(x)`$.

Then $`q`$ holds eventually along the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ of most Frobenius elements on $`\mathsf{Frob}(E)`$:

```math
\{x\in \mathsf{Frob}(E)\mid q(x)\}\in \mathcal F_E.
```

## Proof

Given a nonempty open $`V`$, take $`O=V`$. Outside the finite set of places where $`p`$ fails, every datum $`(w,A,s)`$ satisfies $`q`$ by $`H`$, which is the membership condition for $`\mathcal F_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L67-L68)

```lean
lemma eventually_mostFrobenii {p q : _ → _} (h : cofinite.Eventually p) (H : ∀ x : FrobeniusDatum E,
  p x.w → q x := by exact fun _ ↦ id) : ∀ᶠ x in mostFrobenii E, q x := fun _ ↦ by grind [h.mono]
```
