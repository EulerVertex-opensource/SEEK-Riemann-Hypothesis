---
type: lemma
title: "The product of the finite Weil multiplier and its conjugate is invariant under complex ring endomorphisms"
status: draft
source:
  kind: note
depends_on: [grh_norm_fin_multiplier_sq]
uses_definitions: [grh_fin_multiplier, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "map_finMultiplier_mul_conj"
  module: "Lib.CM.Reciprocity.SemilinearWeilLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Reciprocity/SemilinearWeilLaw.lean"
  lines: "20-21"
  statement_hash: "c15a1dccffd7"
  proof_hash: "bdd7fe7ecac6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite indexing set. For every unital ring homomorphism $`\sigma\colon\mathbb C\to\mathbb C`$ and every $`g\in G_f(E,n)`$, the [finite adelic multiplier](../definitions/grh_fin_multiplier.md) $`\Delta_f(g)`$ satisfies

```math
\sigma(\Delta_f(g))\,\sigma(\overline{\Delta_f(g)})
=\Delta_f(g)\,\overline{\Delta_f(g)}.
```

Here $`G_f(E,n)`$ is the group of invertible $`n\times n`$ matrices over the finite adeles $`\mathbb A_{E,f}`$ satisfying $`g^\dagger g=I`$, where $`g^\dagger`$ is the conjugate transpose for the involution induced by CM conjugation on $`E`$.

## Proof

Since $`z\bar z=|z|^2`$ for $`z=\Delta_f(g)`$, and [the squared modulus of the finite multiplier equals a lattice index](./grh_norm_fin_multiplier_sq.md), $`\Delta_f(g)\overline{\Delta_f(g)}`$ is a natural number $`m`$ (with an infinite index counted as $`0`$). A unital ring homomorphism fixes every natural number and is multiplicative, so $`\sigma(z)\sigma(\bar z)=\sigma(m)=m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Reciprocity/SemilinearWeilLaw.lean#L20-L21)

```lean
lemma map_finMultiplier_mul_conj : σ (finMultiplier g) * σ (conj (finMultiplier g)) = finMultiplier
  g * conj (finMultiplier g) := by simp [← map_mul, mul_conj', ← ofReal_pow, norm_finMultiplier_sq]
```
