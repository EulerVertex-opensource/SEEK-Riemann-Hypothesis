---
type: definition
title: "Ramified vectors at split level"
status: draft
depends_on: [grh_is_split_level_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.ramified"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "116-117"
  statement_hash: "214b090c719e"
  proof_hash: "7d3f5c4d6534"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place of $`E`$. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume $`P`$ has split level $`N`$: no place in $`P`$ has its complex conjugate in $`P`$, each $`w\in P`$ has absolute norm $`N`$ and $`N`$ is a uniformizer in the completion $`E_w`$, and a finite place divides $`N`$ exactly when it or its conjugate belongs to $`P`$.

Let $`n`$ be a finite index set and let $`I=n\sqcup\{\ast\}`$ be its disjoint union with a singleton. Put $`F=\prod_{w\in P}E_w`$ and $`O=\prod_{w\in P}\mathcal O_{E_w}\subseteq F`$, where $`\mathcal O_{E_w}`$ is the valuation ring of $`E_w`$. Let $`\pi`$ be a complex representation of $`\mathrm{GL}_I(F)`$ on a vector space $`V_\pi`$, with action $`\rho`$. For $`v\in P`$, write $`\mathrm{red}_v:O\to\mathbb Z/N\mathbb Z`$ for projection to $`\mathcal O_{E_v}`$ followed by [residue reduction](grh_is_split_level_reduction.md) and the split-level identification of its residue field with $`\mathbb Z/N\mathbb Z`$. For $`x\in O^\times`$, let $`g_x\in\mathrm{GL}_I(F)`$ be the scalar matrix $`x\,\mathrm{Id}_I\in\mathrm{GL}_I(O)`$, regarded in $`\mathrm{GL}_I(F)`$ through the inclusion induced by $`O\hookrightarrow F`$.

We write $`V_\pi^{\mathrm{ram}}`$ for the set of ramified vectors, the set of $`\phi\in V_\pi`$ satisfying

```math
\forall w\in P,\ \exists x\in O^\times:\quad
\bigl(\forall v\in P,\ v\ne w\implies \mathrm{red}_v(x)=1\bigr)
\quad\text{and}\quad
\phi\in\mathrm{im}\bigl(\mathrm{Id}_{V_\pi}-\rho(g_x)\bigr).
```

Here reduction is applied to the underlying ring element of $`x`$. The unit may depend on $`w`$ and $`\phi`$, and its residue at $`w`$ is unrestricted beyond being a unit. If $`P`$ is empty, the condition is vacuous and every vector is ramified.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L116-L117)

```lean
/-- Ramified vectors: the φ lying, for each w ∈ P, in the image of 1 − π(x) for some integral
unit scalar x ≡ 1 mod N at the other places of P. -/
def ramified :=
  {φ | ∀ w, ∃ x : Oˣ, (∀ v ≠ w, Λ.reduction x v = 1) ∧ φ ∈ (1 - π.ρ (inclGL (scalar _ x))).range}
```
