---
type: definition
title: "Galois-twisted embedding of a coefficient ring into the completed algebraic closure"
status: draft
depends_on: [grh_coeff_ring]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "coeffEmb"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "34-35"
  statement_hash: "a69977ea80c7"
  proof_hash: "6230b3031ef7"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime natural number, and let $`\overline{\mathbb Q}_\ell`$ be the chosen algebraic closure of $`\mathbb Q_\ell`$, with completion $`\mathbb C_\ell`$. Let $`O'`$ be a [coefficient ring](grh_coeff_ring.md) at $`\ell`$, meaning the ring of integers $`\{x\in K : |x|_\ell\le 1\}`$ of a finite Galois intermediate field $`K`$ of $`\overline{\mathbb Q}_\ell/\mathbb Q_\ell`$, viewed as a $`\mathbb Z_\ell`$-subalgebra of $`\overline{\mathbb Q}_\ell`$. For each $`g\in\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, we write $`\gamma_g:O'\to\mathbb C_\ell`$ for the $`\mathbb Z_\ell`$-algebra homomorphism defined by

```math
\gamma_g(x)=\iota\bigl(g(j(x))\bigr)\qquad(x\in O'),
```

where $`j:O'\hookrightarrow\overline{\mathbb Q}_\ell`$ is the subalgebra inclusion and $`\iota:\overline{\mathbb Q}_\ell\hookrightarrow\mathbb C_\ell`$ is the canonical completion embedding. The automorphism $`g`$ fixes $`\mathbb Q_\ell`$ and thus acts as a $`\mathbb Z_\ell`$-algebra map after restriction of scalars. The composite preserves zero, one, addition, multiplication, and the structure map from $`\mathbb Z_\ell`$. It is injective because both inclusions are injective and $`g`$ is an automorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L34-L35)

```lean
/-- For g in Gal(ℚ̄_ℓ over ℚ_ℓ), the embedding of the coefficient ring O in ℂ_ℓ sending x to
g(x). -/
def coeffEmb :=
  ((IsScalarTower.toAlgHom _ _ ℂ_[ℓ]).comp (g.toAlgHom.restrictScalars _)).comp O'.1.val
```
