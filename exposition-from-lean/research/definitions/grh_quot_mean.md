---
type: definition
title: "Haar mean over chosen coset representatives"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "quotMean"
  module: "Lib.Adelic.QuotientMeasure.PeriodicMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/PeriodicMean.lean"
  lines: "29-29"
  statement_hash: "f9d444da566f"
  proof_hash: "3444d4407e8e"
---

## Statement

Let $`B`$ be a topological abelian group, let $`B_0`$ be an additive subgroup such that $`Q=B/B_0`$ is compact in the quotient topology, and let $`F\colon B\to\mathbb C`$ be any function. Equip $`Q`$ with its Borel $`\sigma`$-algebra and the normalized translation-invariant probability measure $`\mu`$ (additive Haar measure with $`\mu(Q)=1`$), constructed without assuming $`Q`$ is Hausdorff as follows. Let $`\overline{B_0}`$ be the closure of $`B_0`$ in $`B`$, let $`K=B/\overline{B_0}`$ be the resulting compact Hausdorff topological abelian group with its normalized Haar probability measure $`\lambda`$, and let $`p\colon Q\to K`$ be the continuous surjective group homomorphism $`x+B_0\mapsto x+\overline{B_0}`$. Every $`B_0`$-invariant open subset $`U\subseteq B`$ is also $`\overline{B_0}`$-invariant: for $`x\in U`$ and $`h\in\overline{B_0}`$, the open neighborhood $`x+h-U`$ of $`h`$ meets $`B_0`$ at some $`b_0=x+h-u`$ ($`u\in U`$), giving $`x+h=u+b_0\in U`$. Hence the open sets of $`Q`$ are precisely the inverse images $`p^{-1}(V)`$ of open sets $`V\subseteq K`$, and therefore the Borel sets of $`Q`$ are precisely the inverse images $`p^{-1}(A)`$ of Borel sets $`A\subseteq K`$. Because $`p`$ is surjective, setting $`\mu(p^{-1}(A))=\lambda(A)`$ for every Borel $`A\subseteq K`$ gives a well-defined Borel probability measure on $`Q`$, which is translation-invariant by equivariance of $`p`$ and reduces to the ordinary Haar probability measure when $`Q`$ is Hausdorff. For each $`q\in Q`$, let $`\tilde q\in B`$ be a fixed representative of $`q`$, so that $`\tilde q+B_0=q`$. We write

```math
\int_{B/B_0}F(\tilde q)\,dq=\int_Q F(\tilde q)\,d\mu(q).
```

The integral is the complex-valued Bochner integral, with the convention that it equals $`0`$ if $`q\mapsto F(\tilde q)`$ is not integrable with respect to $`\mu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/PeriodicMean.lean#L29-L29)

```lean
/-- For a subgroup B₀ with B/B₀ compact and F : B → ℂ, the integral of F at chosen coset
representatives against the Haar probability measure of B/B₀. -/
noncomputable def quotMean := ∫ q : B ⧸ B₀, F q.out ∂.addHaarMeasure ⊤
```
