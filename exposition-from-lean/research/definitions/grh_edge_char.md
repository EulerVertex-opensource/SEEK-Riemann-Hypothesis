---
type: definition
title: "Multiplicative character of an ordered grid edge"
status: draft
depends_on: [grh_grid_modulus, grh_grid_tame_part, grh_is_mu_edge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.edgeChar"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "34-35"
  statement_hash: "ca7decb98f4b"
  proof_hash: "80b46bb069f8"
---

## Statement

Let $`P`$ be a parameter record, let $`D'`$ be admissible data for $`P`$, and let $`\vartheta`$ be an $`m`$-fold twist of $`D'`$. Write $`E`$ for the CM field of $`D'`$, and let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$, the modulus of $`D'`$ attached to $`\vartheta`$ with the exponent $`b_1`$ of $`D'`$. The ideal underlying this modulus is the product of the chosen places above $`g`$, each raised to $`b_1`$, times the product of the places in the twist's set $`Q`$.

A node is a triple $`(z,a,b)\in\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$, representing $`V_{a,b}`$ when $`z`$ is false and $`Z_{b,a}`$ when $`z`$ is true. For every ordered pair $`e=(p,q)`$ of nodes, write $`p=(z,a,b)`$ and $`q=(z',a',b')`$. The pair is a $`\mu`$-edge [↗](grh_is_mu_edge.md) exactly when $`z`$ is true if and only if $`a\ne a'`$. Define the positive integer $`j`$ by

```math
j=\begin{cases}
b+1,&a=a',\\
a+1,&a\ne a'.
\end{cases}
```

For each finite place $`w`$ of $`E`$, let $`\omega_w`$ be the base residue-field character of $`D'`$ at $`w`$, let $`\vartheta_w`$ be the tame component of $`\vartheta`$ at $`w`$, and let $`k_w`$ be the residue field at $`w`$. Define the local character $`\chi_{e,w}:k_w\to\mathbb C`$ by

```math
\chi_{e,w}=\begin{cases}
\omega_w^{j}\vartheta_w^{j},&e\text{ is a }\mu\text{-edge},\\
\omega_w^{j},&\text{otherwise}.
\end{cases}
```

Here powers and products are taken in the monoid of multiplicative characters of $`k_w`$. Its identity character takes value $`1`$ on $`k_w^\times`$ and $`0`$ at $`0`$.

We write $`\chi_e`$ for the edge character of $`e`$, the multiplicative character on $`\mathcal O_E/\mathfrak m_\vartheta`$ defined for every residue class $`x`$ by

```math
\chi_e(x)=\prod_{w\mid\mathfrak m_\vartheta}\chi_{e,w}(x\bmod w).
```

The product ranges over the finite places whose prime ideals contain the ideal underlying $`\mathfrak m_\vartheta`$. Each place occurs once, and $`x\bmod w`$ is the image of $`x`$ under the induced reduction map to $`k_w`$. The empty product is $`1`$. The resulting character preserves $`1`$ and multiplication and vanishes on every nonunit of $`\mathcal O_E/\mathfrak m_\vartheta`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L34-L35)

```lean
/-- The character modulo 𝔪 of an edge: local components (ω_wϑ_w)^l on μ-edges (`Data.IsMuEdge`),
else ω_w^l; l − 1 is the source's second index if the first indices agree, else its first. -/
def edgeChar (e : _ × _) := (gridModulus ϑ).charOfTamePart
  (gridTamePart ϑ (IsMuEdge e.1 e.2) (ite (e.1.2.1 = e.2.2.1) e.1.2.2 e.1.2.1))
```
