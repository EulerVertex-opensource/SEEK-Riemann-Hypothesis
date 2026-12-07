---
type: definition
title: "Splitting from a hyperbolic Gram matrix"
status: draft
depends_on: [grh_hyp_sum, grh_splitting, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "splittingOfGram"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "77-79"
  statement_hash: "ef372b9b2de2"
  proof_hash: "4a0b036fe934"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$ be sign functions, and let $`V`$ and $`V_0`$ be [Hermitian spaces with chosen adelic points](grh_space_2.md) over $`E`$ for $`(n,s)`$ and $`(n_0,s_0)`$, respectively. Such a space has a Gram matrix over $`E`$ and an invertible adelic matrix that carries the Gram matrix, after entrywise embedding into the adeles, to the diagonal sign matrix at every infinite place and the identity at the finite places. Write $`J`$ and $`J_0`$ for the Gram matrices of $`V`$ and $`V_0`$, and let $`A^*`$ denote conjugate transpose with respect to the CM involution.

Set $`C=(p\sqcup p)\sqcup n_0`$, and for $`a\in p`$ write $`a^{(1)}`$ and $`a^{(2)}`$ for its copies in the first and in the second summand $`p`$ of $`C`$. Given an $`n\times C`$ matrix $`M`$ over $`E`$, assume

```math
M^*JM=\begin{pmatrix}0&I_p&0\\ I_p&0&0\\ 0&0&J_0\end{pmatrix},\qquad |n|=|n_0|+2|p|.
```

The right-hand matrix in the Gram equality is the Gram matrix of the [orthogonal sum](grh_hyp_sum.md) $`\mathbb H_p\oplus V_0`$ of the hyperbolic space on $`p\sqcup p`$ and $`V_0`$. The hyperbolic space has signs $`+1`$ on the first copy of $`p`$ and $`-1`$ on the second.

We write $`D_M\in\mathrm{Spl}_p(V,V_0)`$ for the following [splitting](grh_splitting.md) of $`V`$ relative to $`V_0`$ and $`p`$. It takes $`k`$ from the second copy of $`p`$, $`l`$ from the first, and $`i`$ from $`n_0`$. Explicitly, for $`r\in n`$, $`a\in p`$, and $`b\in n_0`$,

```math
\begin{aligned}
k_{r,a}&=M_{r,a^{(2)}},\\
l_{r,a}&=M_{r,a^{(1)}},\\
i_{r,b}&=M_{r,b}.
\end{aligned}
```

The six Gram conditions are obtained by restricting the input Gram equality to the corresponding row and column blocks. They are

```math
\begin{aligned}
k^*Jk&=0, & l^*Jl&=0, & l^*Jk&=I_p,\\
i^*Ji&=J_0, & i^*Jk&=0, & i^*Jl&=0.
\end{aligned}
```

The cardinality condition is the supplied equality $`|n|=|n_0|+2|p|`$. Empty index sets are allowed, with all blocks interpreted at their indicated sizes.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L77-L79)

```lean
/-- The splitting of V whose l, k, i are the three column blocks of a matrix M, when M*JM is the
Gram matrix of hyperbolic space plus V₀ and ranks agree. -/
def splittingOfGram (M : Matrix n _ E) (h : Mᴴ * V.J * M = (hypSum p V₀).J)
    (c : card n = card n₀ + 2 * card p) : V.Splitting V₀ p := by
  use M.toCols₁.toCols₂, M.toCols₁.toCols₁, M.toCols₂ <;> ext <;> apply congrFun₂ h
```
