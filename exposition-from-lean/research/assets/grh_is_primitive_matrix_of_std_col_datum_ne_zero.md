---
type: lemma
title: "Primitivity from a Nonzero Standard Column Datum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_col_datum, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isPrimitiveMatrix_of_stdColDatum_ne_zero"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "76-78"
  statement_hash: "e9dca12c0885"
  proof_hash: "3d5b69a3e0fb"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished subring $`O`$, and let $`b`$ and $`n`$ be finite index sets. Fix a multiplicative character $`\chi`$ of $`F`$ with values in $`\mathbb C`$ and a matrix $`s\in F^{b\times n}`$ whose entries lie in $`O`$. For every $`y\in F^{n\times b}`$, if the [standard column datum](../definitions/grh_std_col_datum.md) satisfies $`\phi^{\mathrm{col}}_{\chi,s}(y)\ne 0`$, then $`y`$ is primitive relative to $`O`$. That is, the entries of $`y`$ lie in $`O`$ and there exists $`L\in F^{b\times n}`$ with entries in $`O`$ such that $`Ly=I_b`$. Here the standard column datum is the reciprocal of $`\chi(\det(sy))`$ when the entries of $`y`$ lie in $`O`$ and $`\det(sy)`$ is a unit of $`O`$, and is zero otherwise. Inversion in $`\mathbb C`$ sends zero to zero.

## Proof

If the datum is nonzero, then by its definition $`y`$ has entries in $`O`$ and $`\det(sy)`$ is a unit of $`O`$, so $`sy`$ has an integral left inverse $`T=(\det(sy))^{-1}\mathrm{adj}(sy)`$ by the adjugate formula. Then $`L=Ts`$ has entries in $`O`$ and $`Ly=T(sy)=I_b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L76-L78)

```lean
lemma isPrimitiveMatrix_of_stdColDatum_ne_zero (hs : IsIntMatrix O s) y : stdColDatum χ s y ≠ 0 →
  IsPrimitiveMatrix O y := .imp_right (fun ⟨_, t, k, _⟩ ↦
  ⟨_, k.mul hs, by rwa [t.mul_assoc]⟩) ∘ isIntMatrix_of_stdColDatum_ne_zero hs
```
