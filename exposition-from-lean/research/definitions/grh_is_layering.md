---
type: definition
title: "Layering of paired row and column indices"
status: draft
depends_on: [grh_var_sign, grh_vacuum_weight, grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLayering"
  module: "Lib.DiscreteSeries.Theta.JointHarmonicExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/JointHarmonicExists.lean"
  lines: "30-34"
  statement_hash: "95bebc473ffa"
  proof_hash: "752132907ff2"
uses_definitions: []
---

## Statement

Let $`L`$ be a finite set of layer indices, and let $`I_t`$ be a finite index set for each $`t\in L`$. Let $`R`$ be a row index set, $`C`$ a finite column index set, and $`\iota`$ a variable index set. Fix sign maps $`\varepsilon:R\to\mathbb Z^\times`$ and $`\varepsilon':C\to\mathbb Z^\times`$. Let $`T=(\sigma,\gamma,\gamma',v_T)`$ be a [Fock dual pair](grh_fock_dual_pair.md) with these sign maps, consisting of a sign $`\sigma\in\mathbb Z^\times`$, integers $`\gamma,\gamma'`$, and a bijection $`v_T\colon R\times C\simeq\iota`$. Fix integer-valued row functions $`l,\nu:R\to\mathbb Z`$ and maps $`\rho_t:I_t\to R`$ and $`\kappa_t:I_t\to C`$ for every $`t\in L`$.

Identify each integer unit with its value in $`\{1,-1\}`$. Write $`\sigma\varepsilon_r\varepsilon'_c`$ for the [sign of the variable](grh_var_sign.md) $`X_{rc}`$ and $`\nu^0_T(s)=\gamma-\#\{c\in C:\sigma s\varepsilon'(c)\ne 1\}`$ for the [vacuum weight](grh_vacuum_weight.md) of a row of sign $`s`$.

We say that $`(\rho,\kappa)`$ is a layering for $`(T,l,\nu)`$ if the following four conditions hold.

- **Row injectivity.** For every $`t\in L`$, the map $`\rho_t`$ is injective.
- **Column-sign agreement.** For every $`t,u\in L`$, every $`i\in I_t`$, every $`j\in I_u`$, every $`k\in I_t`$, and every $`m\in I_u`$, if $`\rho_t(i)=\rho_u(j)`$, then $`\varepsilon'(\kappa_t(k))=\varepsilon'(\kappa_u(m))`$. This includes $`t=u`$.
- **Row closure.** For every $`t\in L`$, $`i\in I_t`$, and $`r\in R`$, if $`\varepsilon(r)=\varepsilon(\rho_t(i))`$ and $`\sigma\varepsilon_{\rho_t(i)}\varepsilon'_{\kappa_t(i)}\bigl(l(r)-l(\rho_t(i))\bigr)>0`$, then there exists $`j\in I_t`$ with $`\rho_t(j)=r`$.
- **Row weight.** For every $`r\in R`$,

```math
\nu(r)=\nu^0_T(\varepsilon(r))+\sum_{t\in L}\sum_{\substack{i\in I_t\\\rho_t(i)=r}}\sigma\varepsilon_r\varepsilon'_{\kappa_t(i)}.
```

The weight identity is in $`\mathbb Z`$, and an empty sum is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/JointHarmonicExists.lean#L30-L34)

```lean
/-- Finitely many layers of paired rows ρ_t (distinct) and columns κ_t, with one column sign on
layers sharing a row, rows closed under moving outwards in l, and total weight ν. -/
structure IsLayering where
  injective t : Injective (ρ t)
  sign_eq t u i j k m : ρ t i = ρ u j → ε' (κ t k) = ε' (κ u m)
  closed t i r : ε r = ε (ρ t i) → 0 < T.varSign (ρ t i, κ t i) * (l r - l (ρ t i)) → ∃ j, ρ t j = r
  weight_eq r : ν r = T.vacuumWeight (ε r) + ∑ t, ∑ i with ρ t i = r, (T.varSign (r, κ t i)).1
```
