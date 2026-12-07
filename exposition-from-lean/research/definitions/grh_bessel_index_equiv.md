---
type: definition
title: "Bijection for the Bessel Basis Indices"
status: draft
depends_on: [grh_shape_2, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.besselIndexEquiv"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "16-19"
  statement_hash: "5aacd7f926d9"
  proof_hash: "f94855a20291"
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`[n]=\{0,\ldots,n-1\}`$, with $`[0]=\varnothing`$, and let $`\{\ast\}`$ be the singleton index set. The [Bessel index set](grh_bessel_index.md) is the tagged disjoint union

```math
I_{\mathrm{Bessel}}=[\varrho]\sqcup\bigl((\kappa\sqcup\{\ast\})\sqcup[\varrho]\bigr).
```

Denote the first block by $`e_i`$, the middle $`\kappa`$-indices by $`k_{\mathrm{mid}}`$, the middle singleton index by $`z`$, and the last block by $`e_i^*`$. We write $`\Phi_{\mathfrak s}`$ for the bijection from $`\kappa\sqcup[2\varrho+1]`$ to $`I_{\mathrm{Bessel}}`$ that sends $`k`$ in the first summand to $`k_{\mathrm{mid}}`$ and is given on the second summand by

```math
\Phi_{\mathfrak s}(j)=\begin{cases}
e_j & 0\le j<\varrho,\\
z & j=\varrho,\\
e^*_{2\varrho-j} & \varrho< j\le 2\varrho.
\end{cases}
```

Its inverse sends $`k_{\mathrm{mid}}`$ to $`k`$ in the first summand, $`e_i`$ to $`i`$ in the second summand, $`z`$ to $`\varrho`$, and $`e_i^*`$ to $`2\varrho-i`$. The bounds in each formula ensure that the natural-number subtraction agrees with ordinary subtraction. When $`\varrho=0`$, the two outer blocks are empty and the sole index in the second summand maps to $`z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L16-L19)

```lean
/-- The bijection from κ ⊔ {0, …, 2ϱ} to the basis indices: κ is kept, and 0, …, 2ϱ go to e_0,
…, e_{ϱ−1}, z, e*_{ϱ−1}, …, e*_0. -/
def Shape.besselIndexEquiv (𝔰 : Shape) :
  𝔰.κ ⊕ Fin (2 * 𝔰.ϱ + 1) ≃ 𝔰.BesselIndex := by refine .symm (.ofBijective
  (.elim (.inr ⟨·, ?_⟩) (.elim (.elim .inl fun _ ↦ .inr ⟨𝔰.ϱ, ?_⟩) (.inr ⟨2 * 𝔰.ϱ - ·, ?_⟩)))
  ?_) <;> simp [↓Fintype.bijective_iff_injective_and_card, Function.Injective] <;> grind
```
