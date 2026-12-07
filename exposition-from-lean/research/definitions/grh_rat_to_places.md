---
type: definition
title: "ratToPlaces: diagonal map from E to the product of completions at S"
status: draft
source:
  kind: note
  location: "Appendix A, item A.176 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "ratToPlaces"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "27-27"
---

## Statement

**Description.** For a number field $`E`$ and a finite set $`S`$ of finite places of $`E`$, $`\mathrm{rat\,to\,places}_S`$ is the diagonal ring homomorphism from $`E`$ to the product of the completions $`E_w`$ for $`w \in S`$.

**Definition.** Let $`E`$ be a number field, and let $`S`$ be a finite set of finite places of $`E`$ (a finite subset of $`\Sigma_f(E)`$). The natural-number parameter $`\mu`$ is not used. For $`w \in S`$, let $`E_w`$ denote the completion of $`E`$ at $`w`$, and let

```math
R^{\mathrm{loc}}(S) = \prod_{w \in S} E_w .
```

Let $`\mathbb{A}_{E,f}`$ be the ring of finite adeles of $`E`$, that is, the restricted product of the $`E_w`$ over all finite places, with respect to their rings of integers. Let $`\mathrm{eval\,places}_S`$ be the ring homomorphism

```math
\mathrm{eval\,places}_S : \mathbb{A}_{E,f} \to R^{\mathrm{loc}}(S), \qquad x \mapsto (x_w)_{w \in S},
```

where $`x_w`$ is the $`w`$-component of $`x`$. Let

```math
\iota : E \to \mathbb{A}_{E,f}
```

be the canonical algebra map, which sends $`a \in E`$ to the finite adele whose $`w`$-component is the image of $`a`$ in $`E_w`$ at every finite place $`w`$. Then $`\mathrm{rat\,to\,places}_S`$ is the ring homomorphism

```math
\mathrm{rat\,to\,places}_S = \mathrm{eval\,places}_S \circ \iota : E \to \prod_{w \in S} E_w ,
```

so that $`\mathrm{rat\,to\,places}_S(a) = (\iota_w(a))_{w \in S}`$, where $`\iota_w : E \to E_w`$ is the canonical embedding into the completion at $`w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L27-L27)

```lean
noncomputable abbrev ratToPlaces := (evalPlaces S).comp (algebraMap E _)
```
