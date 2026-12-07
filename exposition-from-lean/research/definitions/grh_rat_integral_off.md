---
type: definition
title: "Ring of S-integers of a number field (rational points of the finite adeles integral outside S)"
status: draft
depends_on: [grh_integral_off, grh_loc_int_2]
uses_definitions: [grh_integral_off]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Filling.ratIntegralOff"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "30-30"
  statement_hash: "1458adc148df"
  proof_hash: "f7e3179be514"
---

## Statement

Let $`E`$ be a number field and $`S`$ a finite set of [finite places](grh_fin_place.md) of $`E`$. The ring $`\mathcal O_{E,S}`$ is the subring of $`E`$ consisting of the elements that are integral at every finite place outside $`S`$. It is the pullback of the [subring of finite adeles integral outside](grh_integral_off.md) $`S`$, denoted by $`\mathcal{O}_{\mathbb{A}_{f,E},S}`$, along the diagonal embedding $`E \to \mathbb{A}_{f,E}`$. Here $`\mathbb{A}_{f,E}`$ is the [ring of finite adeles](grh_af.md) of $`E`$.

**Context.** For a finite place $`w`$, write $`E_w`$ for the completion of $`E`$ at $`w`$ and $`\mathcal{O}_w`$ for its [valuation ring](grh_loc_int_2.md). The evaluation at $`w`$ is the $`w`$-th coordinate ring homomorphism $`\mathrm{ev}_w \colon \mathbb{A}_{f,E} \to E_w`$.

**Definition.**

```math
\mathcal{O}_{\mathbb{A}_{f,E},S} \;=\; \bigcap_{w \notin S} \mathrm{ev}_w^{-1}(\mathcal{O}_w) \;=\; \{\, a \in \mathbb{A}_{f,E} : a_w \in \mathcal{O}_w \text{ for all finite places } w \notin S \,\}
```

This is a subring of $`\mathbb{A}_{f,E}`$. It is the infimum in the lattice of subrings of the preimages of the valuation rings $`\mathcal{O}_w`$ under $`\mathrm{ev}_w`$, over the finite places $`w`$ outside $`S`$.

```math
\mathcal O_{E,S} \;=\; \iota^{-1}\big(\mathcal{O}_{\mathbb{A}_{f,E},S}\big) \;=\; \{\, x \in E : \iota(x)_w \in \mathcal{O}_w \text{ for all finite places } w \notin S \,\}
```

Here $`\iota`$ is the diagonal embedding $`E \hookrightarrow \mathbb{A}_{f,E}`$, so $`\iota(x)_w`$ is the image of $`x`$ in $`E_w`$. The result is a subring of $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L30-L30)

```lean
noncomputable abbrev Filling.ratIntegralOff := (integralOff S).comap (algebraMap E _)
```
