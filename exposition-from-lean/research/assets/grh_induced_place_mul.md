---
type: lemma
title: "Equivariance of the induced finite place under multiplication of infinite places"
status: draft
source:
  kind: note
depends_on: [grh_phi_mul]
uses_definitions: [grh_parameters_2, grh_gal_of_place, grh_gal_of_place_int]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.inducedPlace_mul"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "42-43"
  statement_hash: "b4c992dfce05"
  proof_hash: "0efa94fc1d7c"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D'\in\mathrm{Data}(P)`$ be admissible data, let $`K`$ be the quadratic field of $`P`$, and let $`E`$ be the CM field of $`D'`$, the field attached to $`P`$ at the exponent $`s`$ of $`D'`$. Let $`p\in\mathbb N`$ be prime and fix a unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, a $`p`$-adic place.

The infinite places $`\Phi_{D'}`$ of $`E`$ carry the group structure given by the [identification](../definitions/grh_gal_of_place.md) with $`\mathrm{Gal}(E/K)`$. Write $`\sigma_v`$ for the automorphism associated with $`v\in\Phi_{D'}`$ and $`\phi_u\colon E\hookrightarrow\mathbb C`$ for the chosen embedding over $`K`$ at $`u\in\Phi_{D'}`$. Write $`\mathfrak P_u`$ for the finite place of $`E`$ induced by $`\iota_p\circ\phi_u`$, namely the prime ideal of elements $`x\in\mathcal O_E`$ with $`\|\iota_p(\phi_u(x))\|_p<1`$. For a finite place $`\mathfrak q`$, define $`v\cdot\mathfrak q`$ to be the inverse image of $`\mathfrak q`$ under the restriction of $`\sigma_v`$ to $`\mathcal O_E`$. Then for every $`u,v\in\Phi_{D'}`$,

```math
\mathfrak P_{uv}=v\cdot\mathfrak P_u.
```

## Proof

Fix $`u,v\in\Phi_{D'}`$ and let $`x\in\mathcal O_E`$. The automorphism $`\sigma_v`$ fixes the integer coefficients of any monic polynomial over $`\mathbb Z`$ satisfied by $`x`$, so $`\sigma_v(x)`$ also belongs to $`\mathcal O_E`$. This is the [action](../definitions/grh_gal_of_place_int.md) of $`\sigma_v`$ on the ring of integers. By the [compatibility of infinite-place embeddings with Galois composition](grh_phi_mul.md), the chosen embeddings satisfy $`\phi_{uv}(x)=\phi_u(\sigma_v(x))`$, with the algebraic integers viewed in $`E`$. Applying the definition of $`\mathfrak P_u`$ and the membership criterion for the prime ideal induced by a $`p`$-adic embedding gives

```math
\begin{aligned}
x\in\mathfrak P_{uv}
&\iff \|\iota_p(\phi_{uv}(x))\|_p<1\\
&\iff \|\iota_p(\phi_u(\sigma_v(x)))\|_p<1\\
&\iff \sigma_v(x)\in\mathfrak P_u\\
&\iff x\in v\cdot\mathfrak P_u.
\end{aligned}
```

The last equivalence is the membership rule for the inverse image ideal. The two ideals therefore have the same elements, so the finite places are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L42-L43)

```lean
lemma Data.inducedPlace_mul σ τ : D'.inducedPlace (σ * τ) =
  τ • inducedPlace σ := by ext; simp [inducedPlace, phi_mul]
```
