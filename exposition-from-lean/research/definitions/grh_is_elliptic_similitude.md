---
type: definition
title: "Elliptic similitude of a matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsEllipticSimilitude"
  module: "Lib.LocalGL.TraceFormula.ChangingSigns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/ChangingSigns.lean"
  lines: "67-68"
  statement_hash: "980fb943d873"
  proof_hash: "77bc38cedc64"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type. For each infinite place $`w`$ of $`E`$, write $`\Phi_w:E\hookrightarrow\mathbb C`$ for the chosen complex embedding inducing $`w`$. Let $`n`$ be a finite index set, $`\nu\in\mathbb Q`$, $`y\in\mathrm{GL}_n(E)`$, and $`\beta\in\mathrm{Mat}_{n\times n}(E)`$. Write $`p_y\in E[T]`$ for the characteristic polynomial of the underlying matrix of $`y`$, and write $`y^{\mathrm H}`$ for its conjugate transpose with respect to CM conjugation on $`E`$. We say that $`y`$ is an elliptic similitude of $`\beta`$ with multiplier $`\nu`$ if all four conditions hold:

1. $`p_y`$ is irreducible in $`E[T]`$.
2. $`\nu\ne 0`$ in $`\mathbb Q`$.
3. $`y^{\mathrm H}\beta y=\nu\beta`$, where $`\nu`$ is viewed in $`E`$ and acts by scalar multiplication on the entries of $`\beta`$.
4. For every infinite place $`w`$ of $`E`$ and every $`r\in\mathbb C`$ belonging to the multiset of roots of the polynomial obtained by applying $`\Phi_w`$ to the coefficients of $`p_y`$, one has $`r\overline r=\nu`$ in $`\mathbb C`$, where $`\overline r`$ is complex conjugation and $`\nu`$ is viewed in $`\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/ChangingSigns.lean#L67-L68)

```lean
/-- y has irreducible characteristic polynomial, ν ≠ 0, yᴴβy = νβ, and under each embedding of
the CM type all complex roots r of that polynomial satisfy r r̄ = ν. -/
def IsEllipticSimilitude (ν : ℚ) (y : GL n E) β := Irreducible y.1.charpoly ∧ ν ≠ 0 ∧ y.1ᴴ * β * y =
  (ν : E) • β ∧ ∀ᵉ (w) (r ∈ (y.1.charpoly.map (Φ w)).roots), r * star r = ν
```
