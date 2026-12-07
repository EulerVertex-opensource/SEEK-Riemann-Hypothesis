---
type: lemma
title: "Zeros of the normalized theta function"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_lattice_theta, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.θ_eq_zero_iff"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "278-278"
  statement_hash: "5068fe0907e1"
  proof_hash: "ec82fee7984f"
---

## Statement

For every $`d'\in\mathbb N`$, every [CM lattice](../definitions/grh_cm_lattice.md) $`C'`$ for $`d'`$, and every $`z\in\mathbb C`$, let $`t`$ be the distinguished point of $`C'`$ and $`\Lambda_{C'}`$ its period lattice. Then the [normalized theta function](../definitions/grh_cm_lattice_theta.md) $`\theta_{C'}`$ satisfies

```math
\theta_{C'}(z)=0\quad\Longleftrightarrow\quad z+t\in\Lambda_{C'}.
```

## Proof

By definition $`\theta_{C'}(z)=T(z)/T(0)`$, where $`T(w)`$ is a nowhere-vanishing exponential factor times $`\sigma_L(w+t)`$. The sigma function vanishes exactly on $`\Lambda_{C'}`$ and $`t\notin\Lambda_{C'}`$, so $`T(0)\ne0`$. Hence $`\theta_{C'}(z)=0`$ if and only if $`\sigma_L(z+t)=0`$, that is, $`z+t\in\Lambda_{C'}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L278-L278)

```lean
/-- The theta function θ of C vanishes at z if and only if z − t lies in Λ, with t the point of
order two of C. -/
@[simp] lemma θ_eq_zero_iff : C'.θ z = 0 ↔ z + C'.t ∈ C'.Λ := by simp
```
