---
type: definition
title: "Componentwise residue reduction at a split prime level"
status: draft
depends_on: [grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.reduction"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "61-61"
  statement_hash: "3ca5d4212ff7"
  proof_hash: "2d5bbd880bd3"
uses_definitions: [grh_residue_at_2]
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice, at each infinite place of $`E`$, of a complex embedding inducing that place. Let $`P`$ be a finite set of finite places of $`E`$, viewed as nonzero prime ideals of $`\mathcal O_E`$, and let $`N\in\mathbb N`$ be prime. Assume that $`P`$ is a [split level](grh_is_split_level.md) of norm $`N`$, with split-level data $`\Lambda`$. Writing $`\bar w`$ for the conjugate of $`w`$, the split-level conditions are as follows.

- For every $`w\in P`$, one has $`\bar w\notin P`$.
- For every $`w\in P`$, the absolute norm of $`w`$ is $`N`$.
- For every $`w\in P`$, the image of $`N`$ in the completion $`E_w`$ is a uniformizer. In multiplicative valuation notation, $`v_w(N)=\mathrm{exp}(-1)`$.
- For every finite place $`w`$ of $`E`$, the image of $`N`$ in $`\mathcal O_E`$ belongs to the prime ideal $`w`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

For $`w\in P`$, let $`\mathcal O_w`$ be the ring of integers of $`E_w`$ with maximal ideal $`\mathfrak m_w`$, and write $`k_w=\mathcal O_w/\mathfrak m_w`$. The residue field $`k_w`$ has cardinality $`N`$ by the cardinality of the residue field and the norm condition. Let $`\iota_w:k_w\xrightarrow{\sim}\mathbb Z/N\mathbb Z`$ be the inverse of the unital ring isomorphism $`\mathbb Z/N\mathbb Z\to k_w`$ sending the class of an integer $`a`$ to $`a\cdot 1_{k_w}`$. This inverse is the identification of the residue field $`k_w\cong\mathbb Z/N\mathbb Z`$ at $`w`$.

We write $`\mathrm{red}_\Lambda`$ for the componentwise residue reduction, the unital ring homomorphism

```math
\mathrm{red}_\Lambda:\prod_{w\in P}\mathcal O_w\longrightarrow (\mathbb Z/N\mathbb Z)^P,
\qquad (x_w)_{w\in P}\longmapsto \bigl(\iota_w(x_w+\mathfrak m_w)\bigr)_{w\in P}.
```

The source is the integral subring of $`\prod_{w\in P}E_w`$. In each coordinate, the reduction at $`w`$ $`\mathrm{res}_w`$ evaluates the tuple at $`w`$ and applies the quotient map to $`k_w`$. The map $`\mathrm{red}_\Lambda`$ then applies $`\iota_w`$ and assembles these coordinate maps into a map to the product. The target has pointwise ring operations. If $`P`$ is empty, both products are the one-element ring and the formula gives the unique ring homomorphism between them.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L61-L61)

```lean
/-- The ring homomorphism from the integral elements of ∏_{w∈P} E_w to (Z/N)^P reducing each
component to its residue field, identified with Z/N. -/
def reduction := RingHom.pi fun w ↦ (Λ.residueEquiv w).toRingHom.comp (residueAt w)
```
