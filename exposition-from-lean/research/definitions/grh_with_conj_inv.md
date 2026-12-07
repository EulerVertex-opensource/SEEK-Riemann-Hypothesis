---
type: definition
title: "Galois families on two copies of an index set"
status: draft
depends_on: [grh_id_or_conj_inv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "withConjInv"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "147-147"
  statement_hash: "c4f288365476"
  proof_hash: "824064058595"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb{Q}`$. Let $`E`$ be a CM number field equipped with an embedding into $`\Omega`$ and containing a primitive $`5040`$th root of unity. Let $`J`$ be an arbitrary index set and let $`\tau\colon J\to\mathrm{Gal}(\Omega/E)`$. Write $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb{Q})`$ for the chosen complex conjugation and $`g^{\mathsf c}=\mathsf c g\mathsf c`$ for its conjugation action on $`\mathrm{Gal}(\Omega/E)`$, viewed as a subgroup via the chosen embedding. We write $`\tau^{\pm}\colon J\times\{+,-\}\to\mathrm{Gal}(\Omega/E)`$ for the family defined by

```math
\tau^{\pm}(j,b)=
\begin{cases}
\tau(j), & b=+,\\
\bigl(\tau(j)^{\mathsf c}\bigr)^{-1}, & b=-.
\end{cases}
```

Thus $`\tau^{\pm}(j,b)`$ is the [identity-or-conjugate-inverse](grh_id_or_conj_inv.md) of $`\tau(j)`$, with $`+`$ selecting $`\tau(j)`$ and $`-`$ selecting $`(\tau(j)^{\mathsf c})^{-1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L147-L147)

```lean
/-- The family indexed by two copies of J with values τ_j on the first copy and (τ_j^c)⁻¹ on the
second. -/
noncomputable abbrev withConjInv (k : J × _) := idOrConjInv k.2 (τ k.1)
```
