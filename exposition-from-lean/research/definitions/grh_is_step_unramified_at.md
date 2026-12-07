---
type: definition
title: "The Step Unramifiedness Predicate at a Finite Place"
status: draft
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsStepUnramifiedAt"
  module: "Lib.GaloisRep.BaseChange.BaseChangeLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeLevel.lean"
  lines: "20-21"
  statement_hash: "8dccc1d33e85"
  proof_hash: "b55cd8550577"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place of $`E`$. Let $`E'/E`$ be an extension with $`E'`$ a number field. Fix a multiplicative homomorphism $`\mu:(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ and a finite place $`w`$ of $`E`$, where $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$.

We say that $`w`$ is step-unramified for $`(E',\mu)`$ if, for every finite place $`u`$ of $`E'`$ whose underlying prime contracts to $`w`$, both conditions hold.

1. There exists an $`E`$-automorphism $`\sigma\in\mathrm{Aut}_E(E')`$ outside the inertia subgroup of the prime underlying $`u`$ in $`\mathrm{Aut}_E(E')`$.
2. For every $`x\in(E'_u)^\times`$ with $`v_u(x)=1`$, where $`v_u`$ is the multiplicative valuation on the completion $`E'_u`$ and is evaluated on the underlying field element of $`x`$,

```math
\mu\bigl([\mathrm{N}_{E'_u/E_w}(x)]_w\bigr)=1.
```

Here finite places are the nonzero prime ideals of the respective rings of integers. The local norm $`\mathrm{N}_{E'_u/E_w}:(E'_u)^\times\to(E_w)^\times`$ sends $`x`$ to the $`w`$-component of the image of $`[x]_u`$ under the algebra norm on finite ideles. At either place, $`[y]_v`$ denotes the finite idele with component $`y`$ at $`v`$ and component $`1`$ at all other finite places.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeLevel.lean#L20-L21)

```lean
/-- At every place u of E' above w, some element of Gal(E'/E) lies outside the inertia group of
u, and μ∘Nm is trivial on the local units at u. -/
def IsStepUnramifiedAt w := ∀ u : FinPlace E', u.below E = w → (∃ σ, σ ∉ u.1.inertia Gal(E'/E)) ∧
  ∀ x, v x.1 = 1 → μ (locIdele _ (localNorm E u x)) = 1
```
