---
type: definition
title: "Harmonicity for the row group"
status: draft
depends_on: [grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.IsHarmonic"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "90-90"
  statement_hash: "922357aca181"
  proof_hash: "db348ada4478"
uses_definitions: []
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be sets indexing rows, columns, and polynomial variables, respectively. Let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be the row and column sign maps, where $`\mathbb Z^\times=\{-1,1\}`$. A [Fock dual pair](grh_fock_dual_pair.md) $`T`$ for these maps consists of a sign $`\sigma\in\mathbb Z^\times`$, two integers $`\gamma,\gamma'`$, and a bijection $`v_T\colon R\times C\to\iota`$. Write $`X_{r,c}`$ for the variable indexed by $`v_T(r,c)`$. We say that a polynomial $`\Phi\in\mathbb C[X_i]_{i\in\iota}`$ is harmonic for $`T`$ (harmonic for the row group) if for every $`a\in R`$, every $`b\in R`$, and every $`c\in C`$,
```math
\varepsilon(a)\ne\varepsilon(b)\quad\Longrightarrow\quad
\frac{\partial}{\partial X_{a,c}}\left(\frac{\partial\Phi}{\partial X_{b,c}}\right)=0,
```
where both derivatives are formal polynomial derivatives and the equality is in the polynomial ring.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L90-L90)

```lean
/-- Φ is harmonic for the row group: ∂_ac∂_bc Φ = 0 whenever ε_a ≠ ε_b, so no monomial has
variables of opposite signs in one column. -/
def IsHarmonic := ∀ a b c, ε a ≠ ε b → (Φ.pderiv (T.varEquiv (b, c))).pderiv (T.varEquiv (a, c)) = 0
```
