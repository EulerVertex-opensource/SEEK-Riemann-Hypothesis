---
type: definition
title: "Splitting data for a Hermitian space"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "58-66"
  statement_hash: "8dccbf7bb41c"
  proof_hash: "a578f5cfafbd"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n`$, $`n_0`$, and $`p`$ be finite index sets, and let $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$ be sign functions. Let $`V`$ and $`V_0`$ be pointed Hermitian spaces over $`E`$ with these respective index sets and sign functions. Write $`J`$ and $`J_0`$ for their Gram matrices. Each pointed space includes an invertible adelic matrix that carries its Gram matrix, after entrywise embedding into the adeles, to the diagonal matrix of its signs at every infinite place and to the identity at the finite places.

A splitting of $`V`$ relative to $`V_0`$ indexed by $`p`$ consists of matrices $`k,l\in E^{n\times p}`$ and $`i\in E^{n\times n_0}`$, and it is required that the following seven conditions hold. We write $`\mathrm{Spl}_p(V,V_0)`$ for the set of such splittings. Here $`M^{\mathrm H}`$ denotes conjugate transpose for the CM involution, $`I_p`$ is the identity matrix indexed by $`p`$, and each zero matrix has the dimensions of the product it equals.

```math
\begin{aligned}
k^{\mathrm H}Jk&=0, & l^{\mathrm H}Jl&=0, & l^{\mathrm H}Jk&=I_p,\\
i^{\mathrm H}Ji&=J_0, & i^{\mathrm H}Jk&=0, & i^{\mathrm H}Jl&=0,\\
|n|&=|n_0|+2|p|. &&&&
\end{aligned}
```

The first two equations say that the columns of each of $`k`$ and $`l`$ pair to zero within that family. The third gives the identity pairing between the columns of $`l`$ and those of $`k`$ in that order. The next three say that $`i`$ preserves the form of $`V_0`$ and pairs to zero with both families. The last condition specifies the dimension count in terms of the index-set cardinalities. Empty index sets are allowed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L58-L66)

```lean
/-- A decomposition V = (lE^p ⊕ kE^p) ⊥ iV₀ over E: isotropic frames l, k with l*Jk = 1, an
isometry i from V₀ orthogonal to both, and rk V = rk V₀ + 2p. -/
structure Space.Splitting p [Fintype p] where
  (k l : Matrix n p E) i : Matrix n _ E
  gram_kk : kᴴ * V.J * k = 0
  gram_ll : lᴴ * V.J * l = 0
  gram_lk : lᴴ * V.J * k = 1
  gram_ii : iᴴ * V.J * i = V₀.J
  gram_ik : iᴴ * V.J * k = 0
  gram_il : iᴴ * V.J * l = 0
  protected card_eq : card n = card n₀ + 2 * card p
```
