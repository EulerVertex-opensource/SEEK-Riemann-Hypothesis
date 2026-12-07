---
type: definition
title: "Idempotent e_c in the group algebra of GL_n(k) attached to a label c"
status: draft
depends_on: [grh_green_tau, grh_hall]
uses_definitions: [grh_faithful_char, grh_label_char]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "labelIdem"
  module: "Lib.LocalGL.Green.FrobeniusOrbits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/FrobeniusOrbits.lean"
  lines: "61-63"
  statement_hash: "a167ceca4c61"
  proof_hash: "8c5f14c2bd3c"
---

## Statement

**Description.** For a finite field $`k`$, a finite index set $`n`$ and a polynomial $`c\in k[X]`$, the label idempotent is the element $`e_c`$ of the complex group algebra $`\mathbb{C}[\mathrm{GL}_n(k)]`$ defined below.

**Setting and conventions.** Let $`G=\mathrm{GL}_n(k)`$ be the general linear group of invertible matrices over $`k`$ with rows and columns indexed by $`n`$. The group is finite, and its order $`|G|`$ is regarded as a complex number. Write $`|n|`$ for the cardinality of $`n`$.

**Definition.** Let $`\omega_k`$ be the [multiplicative character chosen](grh_faithful_char.md) for $`k`$ on the algebraic closure $`\overline{k}`$ with values in $`\mathbb{C}`$. Its restriction to $`\overline{k}^{\times}`$ takes values in $`\mathbb{C}^{\times}`$. The choice is injective if an injective character exists and arbitrary otherwise.

Let $`\Xi_c`$ be the [label character](grh_label_char.md) of $`c`$ associated with $`\omega_k`$. It belongs to $`\mathrm{Hall}(k)`$, the [space of complex-valued functions](grh_hall.md) on similarity classes of endomorphisms of finite-dimensional $`k`$-vector spaces. If $`c=0`$, then $`\Xi_c=0`$. Otherwise, $`\Xi_c=\prod_{P\in\mathcal P(c)}\tau_P`$, where $`\mathcal P(c)`$ is the multiset of monic irreducible factors of $`c`$, counted with multiplicity. The product of the [Green class functions](grh_green_tau.md) $`\tau_P`$ is taken using the parabolic-induction product on $`\mathrm{Hall}(k)`$. Let $`\Xi`$ be the evaluation of $`\Xi_c`$ on $`G`$, so $`\Xi(g)=\Xi_c([g])`$ for $`g\in G`$, where $`[g]`$ is the similarity class of $`g`$.

Call $`c`$ a *label of degree $`r`$&#8203;* if $`c`$ is monic, squarefree, $`\deg c=r`$, and $`c(0)\ne0`$, meaning its constant coefficient is nonzero. Then

```math
e_c=\begin{cases}
\displaystyle\sum_{g\in G}\frac{\Xi(1)}{|G|}\,\overline{\Xi(g)}\;g, & c\text{ is a label of degree }|n|,\\[2mm]
0, & \text{otherwise},
\end{cases}
```

where $`\overline{\,\cdot\,}`$ denotes complex conjugation. In the label case, the [group-algebra construction](grh_group_alg_elem.md) assigns to each basis element $`g`$ the coefficient displayed in the sum.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/FrobeniusOrbits.lean#L61-L63)

```lean
def labelIdem n [Fintype n] (c : k[X]) := let Ξ := (labelChar (faithfulChar k) c).evalGL (n := n)
  ite (IsLabel (Fintype.card n) c) (groupAlgElem fun g ↦
    Ξ 1 / Nat.card (GL n k) * starRingEnd ℂ (Ξ g)) 0
```
