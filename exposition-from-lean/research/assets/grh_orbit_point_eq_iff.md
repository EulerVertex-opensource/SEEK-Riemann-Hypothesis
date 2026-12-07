---
type: lemma
title: "Equality with an inverse orbit point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_orbit_point, grh_bessel_frame, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "orbitPoint_eq_iff"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "107-108"
  statement_hash: "5f46772905fd"
  proof_hash: "958bf3e522ee"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$, where $`z`$ is the added index, and let $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$ in that order. Let $`T`$ be any $`M\times M`$ matrix over $`A`$ and form the [split Gram matrix](../definitions/grh_split_gram.md)

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix},
```

where $`I_\varrho`$ is the identity matrix on $`\{0,\ldots,\varrho-1\}`$. Let $`g\in U(J_T)=\{h\in\mathrm{GL}_I(A):h^*J_Th=J_T\}`$, where $`h^*`$ is the conjugate transpose. For every $`b\in\{0,\ldots,\varrho\}`$ and every $`e\in A^I`$, let $`f_b\in A^I`$ have coordinate $`1`$ at the [Bessel frame](../definitions/grh_bessel_frame.md) index $`f_{\mathfrak s}(b)`$ and coordinate $`0`$ elsewhere. That index is $`b`$ in the first summand if $`b<\varrho`$, and the added index $`z`$ in the middle summand if $`b=\varrho`$. Then

```math
g^{-1}f_b=e\quad\Longleftrightarrow\quad ge=f_b,
```

where $`g^{-1}f_b`$ is the [moved frame vector](../definitions/grh_orbit_point.md) and matrices act on column vectors by matrix–vector multiplication.

## Proof

Apply $`g`$, respectively $`g^{-1}`$, to both sides, since invertible matrices act on column vectors by a group action.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L107-L108)

```lean
lemma orbitPoint_eq_iff : orbitPoint b g = e ↔ g *ᵥ e = Pi.single (𝔰.besselFrame b) 1 :=
  inv_smul_eq_iff (g := g).trans comm
```
