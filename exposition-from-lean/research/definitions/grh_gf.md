---
type: definition
title: "The finite adelic unitary group of a CM field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Gf"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "83-85"
---

## Statement

Let $`E`$ be a CM number field and let $`n`$ be a finite index set. The finite adelic unitary group $`G_f(E, n)`$ (`Gf E n`) is defined as the unitary group $`U(I_n)`$ over the [finite adele ring](../definitions/grh_af.md) $`\mathbb{A}_{E,f}`$, consisting of all matrices $`g \in \mathrm{GL}_n(\mathbb{A}_{E,f})`$ satisfying $`g^\dagger g = I_n`$, where $`g^\dagger = \bar{g}^T`$ is the conjugate transpose for the involution on $`\mathbb{A}_{E,f}`$ induced by complex conjugation on $`E`$. It inherits its group, topological, measurable, Polish, and second-countable structures from $`U(I_n)`$.

The group acts distributively on the additive group of vectors $`v \in (n \to \mathbb{A}_{E,f})`$ by matrix–vector multiplication, $`g \cdot v = gv`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L83-L85)

```lean
@[instance_reducible] def Gf := ↥(U (1 : Matrix n n (𝔸f E)))
  deriving Group, TopologicalSpace, MeasurableSpace, DistribMulAction _ (n → 𝔸f E), PolishSpace,
  CoeOut _ (GL n (𝔸f E)), CoeOut _ (Matrix n n (𝔸f E)), SecondCountableTopology
```
