---
type: definition
title: "Inner Product Invariance and a Casimir Lower Bound"
status: draft
depends_on: [grh_casimir_value]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsUnitaryCasimirGe"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "20-21"
  statement_hash: "f53e6d9459ed"
  proof_hash: "e5510a68eef8"
---

## Statement

Let $`I`$ be a finite index set, let $`H`$ be a complex inner product space, and let $`\varepsilon:I\to\mathbb Z^\times=\{-1,1\}`$ be a sign function. Let $`l:I\to\mathbb Z`$ be the doubled Harish–Chandra parameter, and let $`\rho`$ be a $`\mathfrak{gl}_I(\mathbb C)`$-module structure on $`H`$. Thus $`\rho:\mathrm{Mat}_{I\times I}(\mathbb C)\to\mathrm{End}_{\mathbb C}(H)`$ is complex-linear and satisfies $`\rho(XY-YX)=\rho(X)\rho(Y)-\rho(Y)\rho(X)`$ for all matrices $`X,Y`$. Write $`E_{ab}`$ for the action under $`\rho`$ of the matrix unit at $`(a,b)`$, with products of endomorphisms denoting composition. The inner product is conjugate-linear in its first argument.

Define the integers $`d_i`$ and the [Casimir value](grh_casimir_value.md) $`\mathrm{cas}(l)`$ by

```math
d_i=\#\{j\in I:l_j< l_i\}-\#\{j\in I:l_i< l_j\},\qquad
\mathrm{cas}(l)=\frac14\sum_{i\in I}\bigl((l_i)^2-(d_i)^2\bigr),
```

where the entries are viewed as real numbers in the formula for $`\mathrm{cas}(l)`$. Define the endomorphism

```math
\Omega=\sum_{a\in I}\sum_{b\in I}E_{ab}E_{ba}.
```

This is the compact Casimir endomorphism $`\rho(\mathrm{Cas}_{\mathfrak k})`$ for the constant sign function with value $`1`$, because that sign function gives equal signs for every pair of indices.

We say that $`\rho`$ is infinitesimally unitary with Casimir bounded below by $`\mathrm{cas}(l)`$ (for $`\varepsilon`$) if both of the following conditions hold.

- For all $`a,b\in I`$ and all $`v,w\in H`$,

  $`\displaystyle \langle E_{ab}v,w\rangle=\varepsilon_a\varepsilon_b\langle v,E_{ba}w\rangle,`$

  where the integer unit $`\varepsilon_a\varepsilon_b`$ is viewed as a complex scalar.
- For every $`y\in H`$,

  $`\displaystyle \mathrm{cas}(l)\,\|y\|^2\leq\mathrm{Re}\langle y,\Omega y\rangle.`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L20-L21)

```lean
/-- The inner product of H is invariant, ⟨E_ab v, w⟩ = ε_aε_b⟨v, E_ba w⟩, and the Casimir
operator satisfies Re⟨y, Ωy⟩ ≥ (|λ|² − |ρ|²)‖y‖² for all y. -/
def IsUnitaryCasimirGe (ρ : GlModule n H) := (∀ a b v w, inner ℂ (ρ.E a b v) w = ↑(ε a * ε b) *
  inner ℂ v (ρ.E b a w)) ∧ ∀ y, l.casimirValue * ‖y‖ ^ 2 ≤ (inner ℂ y (ρ.casimirK 1 y)).re
```
