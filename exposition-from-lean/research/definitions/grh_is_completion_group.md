---
type: definition
title: "Completion-group predicate for a Galois representation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCompletionGroup"
  module: "Lib.ClassField.Places.PadicDecomposition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/PadicDecomposition.lean"
  lines: "100-100"
  statement_hash: "e9b0c6271612"
  proof_hash: "9cc2d7783f08"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`K`$ be a field, and let $`\Gamma`$ be a group equipped with a topology. Write $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ for the absolute Galois group of $`\mathbb Q_p`$, where $`\overline{\mathbb Q}_p`$ is the algebraic closure of $`\mathbb Q_p`$. Let $`e\colon K\to\overline{\mathbb Q}_p`$ be a unital ring homomorphism and $`j\colon\Gamma\to G_p`$ a group homomorphism. We say that $`j`$ identifies $`\Gamma`$ with the open subgroup of $`G_p`$ fixing $`e(K)`$ if $`j`$ is an open embedding and

```math
\forall g\in G_p,\qquad g\in j(\Gamma)\ \Longleftrightarrow\ \bigl(\forall x\in K,\ g(e(x))=e(x)\bigr).
```

The open-embedding condition means that $`j`$ is a homeomorphism onto its image with the subspace topology and that this image is open in $`G_p`$. The displayed equivalence identifies the image with the subgroup fixing $`e(K)`$ pointwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/PadicDecomposition.lean#L100-L100)

```lean
/-- The homomorphism j : Γ → Gal(Q̄_p over ℚ_p) is an open embedding whose image consists of the
elements fixing e(K) pointwise. -/
def IsCompletionGroup := IsOpenEmbedding j ∧ ∀ g, g ∈ j.range ↔ ∀ x, g (e x) = e x
```
