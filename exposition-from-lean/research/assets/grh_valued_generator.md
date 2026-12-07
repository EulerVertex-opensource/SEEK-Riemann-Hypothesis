---
type: lemma
title: "Local valuation of the chosen idèle generator of a modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_generator]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.valued_generator"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "102-102"
  statement_hash: "baf63c33cb7f"
  proof_hash: "248e8da67698"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. Let $`\mathfrak m`$ be a modulus of $`E`$, with underlying nonzero ideal, also written $`\mathfrak m\subseteq\mathcal O_E`$, such that $`\mathfrak m\subseteq\mathfrak p`$ implies $`\mathfrak m\nsubseteq\overline{\mathfrak p}`$ for every nonzero prime ideal $`\mathfrak p`$ of $`\mathcal O_E`$. Write $`t_{\mathfrak m}\in\mathbb A_{E,f}^{\times}`$ for the chosen finite idèle, the [idele generator](../definitions/grh_modulus_generator.md) of $`\mathfrak m`$. For every finite place $`w`$ of $`E`$, with corresponding prime ideal $`\mathfrak p_w`$, its component $`(t_{\mathfrak m})_w`$ in the completion $`E_w`$ satisfies

```math
v_w\bigl((t_{\mathfrak m})_w\bigr)=\mathrm{exp}\!\left(-\mathrm{mult}_{\mathfrak p_w}(\mathfrak m)\right).
```

Here $`v_w`$ is the multiplicative valuation on $`E_w`$, $`\mathrm{mult}_{\mathfrak p_w}(\mathfrak m)`$ is the multiplicity of $`\mathfrak p_w`$ in $`\mathfrak m`$ viewed as an integer before negation, and $`\mathrm{exp}`$ denotes the embedding of the additive group $`\mathbb Z`$ into the multiplicative value group $`\mathbb Z^{\times}\cup\{0\}`$, written multiplicatively with zero adjoined.

## Proof

By definition, $`t_{\mathfrak m}`$ is chosen from the existence of a finite idele generating the kernel of reduction modulo $`\mathfrak m`$, and this valuation formula at every finite place is part of the specification of that choice; such an idele exists, for instance with component a uniformizer raised to the power $`\mathrm{mult}_{\mathfrak p_w}(\mathfrak m)`$ at each $`w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L102-L102)

```lean
lemma valued_generator w : Valued.v (𝔪.generator.1 w) = .exp (-multiplicity w.1 𝔪.ideal) := by grind
```
