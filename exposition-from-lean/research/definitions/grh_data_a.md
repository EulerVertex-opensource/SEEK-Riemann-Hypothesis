---
type: definition
title: "The natural number a of admissible data: rounding xb up to a multiple of N₁"
status: draft
depends_on: [grh_data_x_2, grh_data_b, grh_round_up, grh_data_2, grh_data_n1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.a"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "101-101"
  statement_hash: "7a63b6f7f82f"
  proof_hash: "8a9fb144d6f3"
uses_definitions: []
---

## Statement

For admissible data $`D`$ (over parameters $`P`$), the natural number $`a`$ is the least multiple of $`N_1`$ that is at least $`xb`$, where $`x`$ and $`b`$ are the scales of $`D`$.

**Definition.** Let $`D`$ be an admissible datum over the given parameters, with exponent $`s = s_D`$ and $`N_1 = N_1(s) \in \mathbb{N}`$. Put $`x=\exp(\log x^{(D)})\in\mathbb R`$ and $`b=\exp(\log b_D)\in\mathbb R`$, where $`\log x^{(D)}`$ and $`\log b_D`$ are the real logarithms of the scales stored in $`D`$. For a real number $`y`$, define

```math
\mathrm{round\,up}_D(y) = N_1 \cdot \lceil y / N_1 \rceil_{\mathbb{N}} \in \mathbb{N},
```

where the division is in $`\mathbb R`$ and for any real $`t`$, its natural-number ceiling $`\lceil t\rceil_{\mathbb N}`$ is the least natural number $`n`$ with $`n\ge t`$. It equals $`0`$ when $`t\le0`$. Then

```math
a = \mathrm{round\,up}_D(x \cdot b) = N_1 \cdot \left\lceil \frac{xb}{N_1} \right\rceil_{\mathbb{N}} \in \mathbb{N}.
```

The definition depends only on $`D`$.

The following rounding operation is a direct dependency of the formal definition.

- Rounding up to a natural multiple of the data modulus

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L101-L101)

```lean
def a := D.roundUp (D.x * D.b)
```
