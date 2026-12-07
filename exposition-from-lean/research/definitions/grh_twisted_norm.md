---
type: definition
title: "Twisted norm in a monoid"
status: draft
depends_on: [lib_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "twistedNorm"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "349-349"
  statement_hash: "c0f6beb090a8"
  proof_hash: "070fedf14662"
---

## Statement

Let $`M`$ be a monoid. For any map $`\tau\colon M\to M`$, any $`p\in\mathbb N`$, and any $`\delta\in M`$, we write $`\mathrm{N}_{\tau,p}(\delta)`$ for the twisted norm

```math
\mathrm{N}_{\tau,p}(\delta)=\prod_{i=0}^{p-1}\tau^{\circ i}(\delta),
```

where $`\tau^{\circ i}`$ denotes $`i`$-fold iteration and $`\tau^{\circ 0}=\mathrm{id}_M`$. The factors are multiplied in increasing order of $`i`$, from left to right, so $`\mathrm{N}_{\tau,p}(\delta)=\delta\,\tau(\delta)\cdots\tau^{\circ(p-1)}(\delta)`$. For $`p=0`$ the index set is empty and the product is the identity $`1_M`$. The map $`\tau`$ is arbitrary, and $`M`$ may be noncommutative.

## Relation to the standard definition

For a group $`M=\Gamma`$, an automorphism $`\tau=\sigma`$ with $`\sigma^\ell=\mathrm{id}`$, and $`p=\ell`$, this is the norm $`N\delta=\delta\,\sigma(\delta)\cdots\sigma^{\ell-1}(\delta)`$ of [Twisted conjugacy and the norm](../library/arthur_simple_algebras_base/definitions/lib_twisted_norm.md) $`\delta\,\sigma(\delta)\cdots\sigma^{\ell-1}(\delta)`$. Here $`\tau`$ is any self-map of a monoid and $`p`$ is arbitrary, so the $`\sigma`$-conjugacy identities of that definition hold only under its hypotheses.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L349-L349)

```lean
/-- The twisted norm δ · τ(δ) ⋯ τ^{p−1}(δ) of δ in the monoid M, for a map τ : M → M. -/
@[local simp] def twistedNorm (τ : M → M) p δ := ((List.range p).map (τ^[·] δ)).prod
```
