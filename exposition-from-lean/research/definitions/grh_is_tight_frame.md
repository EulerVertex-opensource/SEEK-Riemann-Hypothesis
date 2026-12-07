---
type: definition
title: "Weighted tight frame for a CM type"
status: draft
depends_on: [grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTightFrame"
  module: "Lib.Weil.Construction.ConjugateJetDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ConjugateJetDefs.lean"
  lines: "21-22"
  statement_hash: "f93a7647fa3e"
  proof_hash: "2ff241b9d546"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\sigma:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\sigma`$. Equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$, and let $`\alpha\in\mathbb A_{E,f}^\times`$ be its specified finite idele. Let $`I`$ be a finite index set, $`w:I\to E`$, $`m:I\to\mathbb N`$, and $`M\in\mathbb N`$. Write $`w_i=w(i)`$, and let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place.

We say that $`(w,m)`$ is a tight frame of length $`M`$ if both of the following conditions hold:

1. For every $`i\in I`$, the finite adele $`\alpha^{-1}w_i`$ lies in $`\widehat{\mathcal O}_E`$, where $`w_i`$ is embedded diagonally into $`\mathbb A_{E,f}`$. Equivalently, writing $`c_f(w)=(\alpha^{-1}w_i)_{i\in I}\in\mathbb A_{E,f}^{I}`$ for the finite adelic image of $`w`$, $`c_f(w)`$ has all its entries in $`\widehat{\mathcal O}_E`$.
2. For every pair of infinite places $`\sigma,\tau`$ of $`E`$,

```math
\sum_{i\in I} m(i)\,\Phi_\sigma(w_i)\,\overline{\Phi_\tau(w_i)}
=
\begin{cases}
M & \text{if }\sigma=\tau,\\
0 & \text{if }\sigma\ne\tau.
\end{cases}
```

The equality is in $`\mathbb C`$, with $`m(i)`$ and $`M`$ viewed as complex numbers. Zero multiplicities and $`M=0`$ are allowed. The first condition applies even to indices of zero multiplicity, and the sum is zero if $`I`$ is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ConjugateJetDefs.lean#L21-L22)

```lean
/-- The w_i lie in the lattice E ∩ αÔ and, taken m_i times, form a tight frame of length M: ∑
m_i σ(w_i)·conj(τ(w_i)) = Mδ_{στ} for σ, τ in the CM type. -/
def IsTightFrame (m : I → ℕ) (M : ℕ) := (∀ i, finiteImage w i ∈ Ô E) ∧ ∀ σ τ, ∑ i, m i *
    (Φ σ (w i) * starRingEnd ℂ (Φ τ (w i))) = ite (σ = τ) ↑M 0
```
