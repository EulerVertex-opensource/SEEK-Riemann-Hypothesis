---
type: lemma
title: "The quadratic character modulo a prime agrees with the Legendre symbol on natural numbers"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "chiK_eq_legendreSym"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "22-22"
  statement_hash: "efa7e8647819"
  proof_hash: "356e54e56315"
---

## Statement

Let $`d`$ be a prime natural number. Let $`\chi_K`$ be the [quadratic character](../definitions/grh_chi_k_2.md) of $`\mathbb{Z}/d\mathbb{Z}`$, viewed as a Dirichlet character modulo $`d`$ with values in $`\mathbb{Z}`$. Then for every $`n\in\mathbb{N}`$,

```math
\chi_K(n) = \left(\frac{n}{d}\right),
```

where the right side is the Legendre symbol evaluated at the integer $`n`$, and on the left $`n`$ denotes its residue class in $`\mathbb{Z}/d\mathbb{Z}`$.

## Proof

**Definitions.** Write $`\eta_{\mathbb{Z}/d\mathbb{Z}}`$ for the quadratic character of the finite field $`\mathbb{Z}/d\mathbb{Z}`$. A Dirichlet character modulo $`d`$ with values in $`\mathbb{Z}`$ is by definition a multiplicative character of $`\mathbb{Z}/d\mathbb{Z}`$ with values in $`\mathbb{Z}`$. Thus $`\chi_K`$ is $`\eta_{\mathbb{Z}/d\mathbb{Z}}`$ viewed as a Dirichlet character.

For a prime $`p`$, the Legendre symbol $`\left(\frac{a}{p}\right)`$ is $`\eta_{\mathbb{Z}/p\mathbb{Z}}`$ evaluated at the residue class of the integer $`a`$. Here $`p=d`$.

**Argument.** Fix $`n\in\mathbb{N}`$. On the left, $`\chi_K`$ is evaluated at the image of the natural number $`n`$ in $`\mathbb{Z}/d\mathbb{Z}`$. On the right, the definition of the Legendre symbol gives $`\eta_{\mathbb{Z}/d\mathbb{Z}}`$ evaluated at the residue class of the integer $`n`$.

The composite $`\mathbb{N}\to\mathbb{Z}\to\mathbb{Z}/d\mathbb{Z}`$ agrees with the natural map $`\mathbb{N}\to\mathbb{Z}/d\mathbb{Z}`$ because reduction modulo $`d`$ is a ring homomorphism that sends $`1`$ to $`1`$.

Both sides therefore evaluate $`\eta_{\mathbb{Z}/d\mathbb{Z}}`$ at the same residue class and are equal. By the defining formula for the quadratic character, their common value is $`0`$ if $`d\mid n`$, $`1`$ if $`n`$ is a nonzero square modulo $`d`$, and $`-1`$ otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L22-L22)

```lean
lemma chiK_eq_legendreSym (n : ℕ) : chiK d n = legendreSym d n := by simp [chiK, legendreSym]
```
