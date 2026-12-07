---
type: definition
title: "Generalised index: the multiplicative character on a ring inverse to the Haar scaling character"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "genIndex"
  module: "Lib.General.Measure.HaarModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/HaarModulus.lean"
  lines: "72-73"
  statement_hash: "07187da0b390"
  proof_hash: "f6e77291570e"
---

## Statement

The generalised index is the multiplicative character of $`R`$ with real values that sends each unit to the inverse of its Haar-scaling factor and every non-unit to $`0`$.

**Scope and conventions.** $`R`$ is a commutative ring with a topology making it a topological ring, and it is locally compact. $`R`$ is regarded as an additive locally compact group, on which $`R^\times`$ acts by multiplication. A multiplicative character of $`R`$ with values in $`\mathbb R`$ is a monoid homomorphism $`\chi : R \to \mathbb{R}`$ with $`\chi(a)=0`$ for every non-unit $`a`$. Write $`\Delta_R : R^\times \to \mathbb{R}_{\ge 0}`$ for the modulus character of this action: $`\Delta_R(g)`$ is the positive scalar factor $`c`$ with $`g \cdot \mu = c\,\mu`$, where $`g \cdot \mu`$ is the pushforward of a regular additive Haar measure $`\mu`$ on $`R`$ under multiplication by $`g^{-1}`$.

**Definition.** Let $`h\colon R^\times\to\mathbb R^\times`$ be the homomorphism obtained by viewing each positive real value $`\Delta_R(a)`$ as a unit of $`\mathbb R`$. Thus the underlying real value of $`h(a)`$ is $`\Delta_R(a)`$. We write $`\mathrm{ind}_R`$ for the multiplicative character of $`R`$ with values in $`\mathbb R`$ determined by

```math
\mathrm{ind}_R|_{R^\times} \;=\; h^{-1} \;:\; R^\times \to \mathbb{R}^\times,
```

where $`h^{-1}`$ is the pointwise inverse $`a \mapsto (h(a))^{-1}`$ in the commutative group $`\mathbb{R}^\times`$.

Explicitly, for $`a \in R`$:

```math
\mathrm{ind}_R(a)=\begin{cases}\Delta_R(u)^{-1} & \text{if } a=u \text{ for some } u\in R^\times,\\[2pt] 0 & \text{if } a \notin R^\times.\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/HaarModulus.lean#L72-L73)

```lean
noncomputable def genIndex : MulChar R ℝ :=
  .ofUnitHom (NNReal.toRealHom.1.comp (distribHaarChar R)).toHomUnits⁻¹
```
