---
type: lemma
title: "Continuity of the standard additive character on the finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_psi_f]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "continuous_ψf"
  module: "Lib.Adelic.Adeles.AdditiveCharBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdditiveCharBasic.lean"
  lines: "18-19"
---

## Statement

Let $`E`$ be a number field. The [standard additive character](../definitions/grh_psi_f.md) $`\psi_f \colon \mathbb{A}_{E,f} \to \mathbb{T}`$ on the [finite adele ring](../definitions/grh_af.md) is continuous.

## Proof

Because $`\psi_f`$ is a group homomorphism from the topological additive group $`\mathbb{A}_{E,f}`$ to the topological multiplicative group $`\mathbb{T}`$, it suffices to show continuity at $`0`$. The open subring $`\widehat{\mathcal{O}}_E`$ is a neighbourhood of $`0`$ in $`\mathbb{A}_{E,f}`$ (the basic open set with empty exceptional set in the [restricted-product topology](../definitions/grh_af.md)), and $`\psi_f(x) = 1 = \psi_f(0)`$ for every $`x \in \widehat{\mathcal{O}}_E`$. Thus $`\psi_f`$ is locally constant at $`0`$, hence continuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdditiveCharBasic.lean#L18-L19)

```lean
@[fun_prop] lemma continuous_ψf : Continuous (ψf E) := continuous_of_continuousAt_zero (ψf
  E).toAddMonoidHom (tendsto_nhds_of_eventually_eq (mem_nhds_zero_finAdele_iff.2 ⟨1, by aesop⟩))
```
