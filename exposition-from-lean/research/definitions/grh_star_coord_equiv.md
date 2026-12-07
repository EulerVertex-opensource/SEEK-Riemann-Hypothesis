---
type: definition
title: "Continuous additive equivalence by reindexing, applying the involution, and multiplying by units"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.starCoordEquiv"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "100-102"
  statement_hash: "82dd52b0957a"
  proof_hash: "31768fcc59db"
---

## Statement

Let $`\iota`$ and $`\kappa`$ be arbitrary index sets. Let $`R`$ be a ring equipped with a topology for which multiplication is continuous, and let $`\tau\colon R\to R`$ be a continuous additive, anti-multiplicative involution. Given a bijection $`e\colon\kappa\to\iota`$ and a family of units $`u\colon\kappa\to R^\times`$, we write $`\tau_{e,u}\colon R^\iota\to R^\kappa`$ for the following continuous additive equivalence, with pointwise addition and the product topologies. Its forward map $`F=\tau_{e,u}`$ and inverse map $`G=\tau_{e,u}^{-1}`$ are given by

```math
F(x)_i=u_i\,\tau(x_{e(i)})\qquad(x\in R^\iota,\ i\in\kappa),
```

```math
G(y)_j=\tau\!\left(u_{e^{-1}(j)}^{-1}\,y_{e^{-1}(j)}\right)\qquad(y\in R^\kappa,\ j\in\iota).
```

The units and their inverses in these formulas are viewed as elements of $`R`$. The equivalence includes the identities $`G(F(x))=x`$ for every $`x\in R^\iota`$ and $`F(G(y))=y`$ for every $`y\in R^\kappa`$, the additivity identity $`F(x+x')=F(x)+F(x')`$ for every $`x,x'\in R^\iota`$, and continuity of both $`F`$ and $`G`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L100-L102)

```lean
/-- For a bijection e, units u_i of a topological ring R and a continuous involution τ, the
topological additive isomorphism sending x to (u_i τ(x_{e(i)}))_i. -/
def Std.starCoordEquiv {ι κ R} [Ring R] [TopologicalSpace R] [ContinuousMul R] [StarRing R]
  [ContinuousStar R] (e : κ ≃ ι) (u : κ → Rˣ) : (ι → R) ≃ₜ+ (κ → R) := .mk (by
  use! fun x i ↦ u i * star x (e i), fun x ↦ star (fun i ↦ (u i)⁻¹ * x i) ∘ e.symm <;> cat_disch)
```
