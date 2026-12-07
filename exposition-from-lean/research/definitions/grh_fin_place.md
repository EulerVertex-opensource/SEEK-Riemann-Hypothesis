---
type: definition
title: "Finite places of a number field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "FinPlace"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "32-32"
  statement_hash: "e8658c953f61"
  proof_hash: "3e6e8cc9c81f"
---

## Statement

Let $`E`$ be a field. Write $`\mathcal{O}_E`$ for the ring of integers of $`E`$, the integral closure of $`\mathbb{Z}`$ in $`E`$ with respect to the canonical map $`\mathbb{Z} \to E`$. Define
```math
\Sigma_f(E) := \{\mathfrak{p} \subseteq \mathcal{O}_E \mid \mathfrak{p}\ \text{is prime},\ \mathfrak{p} \neq (0)\}.
```

An element $`v`$ is specified by its underlying ideal $`\mathfrak{p}_v`$, which is prime and nonzero. This definition requires only that $`E`$ be a field.

For a number field $`E`$, $`\Sigma_f(E)`$ is the set of finite places of $`E`$. The ring $`\mathcal{O}_E`$ is a Dedekind domain, so nonzero prime ideals are exactly the height-one prime ideals. Thus
```math
\Sigma_f(E) = \mathrm{Spec}^{(1)}(\mathcal{O}_E).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L32-L32)

```lean
abbrev FinPlace (E : Type*) [Field E] := HeightOneSpectrum (𝓞 E)
```
