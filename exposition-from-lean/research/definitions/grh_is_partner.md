---
type: definition
title: "Partner functions on matrix spaces"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPartner"
  module: "Lib.General.LinearAlgebra.PartnerAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartnerAlgebra.lean"
  lines: "27-30"
  statement_hash: "11bd4efb67f0"
  proof_hash: "3c78dc2f8883"
---

## Statement

Let $`R`$ be a commutative ring, $`O`$ a subring of $`R`$, $`A`$ and $`B`$ index sets, $`N`$ a finite index set, and $`e:B\sqcup A\to N`$ a bijection. Let $`\chi`$ be a multiplicative character of $`R`$ with values in $`\mathbb C`$, and let $`\Phi:\mathrm{Mat}_{A\times N}(R)\to\mathbb C`$ and $`\Psi:\mathrm{Mat}_{N\times B}(R)\to\mathbb C`$. Write $`H`$ for the image of $`\mathrm{GL}_N(O)`$ in $`\mathrm{GL}_N(R)`$ under the map induced by inclusion. For $`k\in H`$, let $`X_k=k^{-1}[A,\ast]\in\mathrm{Mat}_{A\times N}(R)`$ be the rows of the inverse selected by the right summand and $`Y_k=k[\ast,B]\in\mathrm{Mat}_{N\times B}(R)`$ the columns selected by the left summand, so that

```math
(X_k)_{i,j}=(k^{-1})_{e(\iota_A(i)),j}\quad(i\in A,\ j\in N),
\qquad
(Y_k)_{j,t}=k_{j,e(\iota_B(t))}\quad(j\in N,\ t\in B),
```

where $`\iota_B\colon B\to B\sqcup A`$ and $`\iota_A\colon A\to B\sqcup A`$ are the two inclusions. We say that $`\Phi`$ and $`\Psi`$ are partners for $`(O,e,\chi)`$ if the following three conditions hold.

- For every $`x\in\mathrm{Mat}_{A\times N}(R)`$, if $`\Phi(x)\ne 0`$, then there exists $`k\in H`$ with $`x=X_k`$.
- For every $`y\in\mathrm{Mat}_{N\times B}(R)`$, if $`\Psi(y)\ne 0`$, then there exists $`k\in H`$ with $`y=Y_k`$.
- For every $`k\in H`$,

```math
\Phi(X_k)=\chi(\det k)\,\Psi(Y_k),
```

where $`\det k`$ is the determinant in $`R`$ of the matrix $`k`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartnerAlgebra.lean#L27-L30)

```lean
/-- Φ vanishes off the matrices x_k, Ψ off the y_k (k in GL_n(O); `invLastRows`, `firstCols`), and
Φ(x_k) = χ(det k)Ψ(y_k) for all such k. -/
structure IsPartner (χ : MulChar R ℂ) (Φ Ψ : _ → ℂ) where
  supp_left x : Φ x ≠ 0 → ∃ k ∈ intGL n O, x = invLastRows e k
  supp_right y : Ψ y ≠ 0 → ∃ k ∈ intGL n O, y = firstCols e k
  apply_eq : ∀ k ∈ intGL n O, Φ (invLastRows e k) = χ k.1.det * Ψ (firstCols e k)
```
