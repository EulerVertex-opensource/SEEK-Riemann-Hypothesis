---
type: definition
title: "The quadratic character modulo a prime d (Legendre symbol as an integer-valued Dirichlet character)"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "chiK"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "20-20"
  statement_hash: "8d15ebb1d74c"
  proof_hash: "f2e43ee40ede"
---

## Statement

For a prime $`d`$, $`\chi_K`$ is the quadratic (Legendre) character of the finite field $`\mathbb{Z}/d\mathbb{Z}`$, viewed as an integer-valued Dirichlet character modulo $`d`$.

**Scope and conventions.** Let $`d \in \mathbb{N}`$ be prime. The finite field $`\mathbb{Z}/d\mathbb{Z}`$ has decidable equality. A Dirichlet character modulo $`d`$ with values in $`\mathbb{Z}`$ is a multiplicative character of the monoid $`\mathbb{Z}/d\mathbb{Z}`$ with values in $`\mathbb{Z}`$. It sends $`1`$ to $`1`$ and non-units to $`0`$.

**Definition.** The underlying function $`\chi_K\colon \mathbb{Z}/d\mathbb{Z} \to \mathbb{Z}`$ is the Legendre-symbol function, given by

```math
\chi_K(a) = \begin{cases}
0 & a = 0,\\
1 & a \ne 0 \text{ and } a \text{ is a square},\\
-1 & \text{otherwise.}
\end{cases}
```

So $`\chi_K(a)=0`$ if $`a\equiv 0 \pmod d`$, $`\chi_K(a)=1`$ if $`a`$ is a nonzero square mod $`d`$, and $`\chi_K(a)=-1`$ if $`a`$ is a non-square mod $`d`$. This includes $`d=2`$, where $`\chi_K(0)=0`$ and $`\chi_K(1)=1`$.

For $`d \equiv 3 \pmod 4`$, this is the character $`\chi_K`$ of the [quadratic field](./grh_quad_field_2.md) $`K=\mathbb{Q}(\sqrt{-d})`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L20-L20)

```lean
def chiK : DirichletCharacter ℤ d := open Calc in quadraticChar _
```
