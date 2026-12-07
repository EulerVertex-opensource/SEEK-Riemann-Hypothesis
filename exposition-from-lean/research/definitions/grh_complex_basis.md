---
type: definition
title: "The hyperbolic basis of the complex middle space"
status: draft
depends_on: [grh_hyperbolic_basis, grh_middle_gram, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "complexBasis"
  module: "Lib.DiscreteSeries.Bruhat.ComplexPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexPlace.lean"
  lines: "46-49"
  statement_hash: "f223b471e0df"
  proof_hash: "76ee512112e5"
uses_definitions: [grh_incl_matrix]
---

## Statement

For each [shape](grh_shape_2.md) $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$, put $`J=\{j\in\kappa:j\ne k_0\}`$ and $`k=|\kappa|`$. Let $`x_j`$ and $`z`$ be the standard coordinate vectors of $`V_\varrho=X_0\oplus\mathbb C z`$, with $`X_0=\mathbb C^\kappa`$ and row index set $`\kappa\sqcup\{\ast\}`$. The Hermitian form has the [Gram matrix](grh_middle_gram.md) $`T_1=\mathrm{diag}(I_\kappa,-1)`$ in these coordinates.

We write $`F_{\mathbb C}\in\mathrm{Hyp}(J,T_1,0)`$ for the [hyperbolic basis](grh_hyperbolic_basis.md) with orthonormal index set $`J`$ and parameter $`m=0`$ defined as follows. Its basis matrix $`B=B_{F_{\mathbb C}}`$ has complex entries and column index set $`\{0,1\}\sqcup(\varnothing\sqcup(J\sqcup\varnothing))`$, the two empty summands being indexed by $`m=0`$. Writing $`0,1`$ for the first two column labels and $`j`$ for a label in the remaining $`J`$ block, its columns are

```math
B_{\cdot,0}=\frac{1+\mathrm i}{2}(x_{k_0}+z),\qquad
B_{\cdot,1}=\frac{1+\mathrm i}{2}(x_{k_0}-z),\qquad
B_{\cdot,j}=x_j\quad(j\in J).
```

The three required properties of a hyperbolic basis are the Gram identity, the cardinality identity, and the determinant modulus identity, respectively:

```math
B^*T_1B=\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus I_J,
\qquad k+1=|J|+2,
\qquad \mathrm{mod}_{\mathbb C}(\det T_1)=1.
```

Here $`B^*`$ is the conjugate transpose, and the modulus of the specified complex place is $`\mathrm{mod}_{\mathbb C}(w)=|w|^2`$, viewed in $`[0,\infty]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean#L46-L49)

```lean
/-- The basis of V_ϱ = X₀ ⊕ ℂz made of the hyperbolic pair (1+i)/2·(x_{k₀} ± z) and the
orthonormal vectors x_i, i ≠ k₀. -/
def complexBasis : HyperbolicBasis {i // i ≠ 𝔰.k₀} (𝔰.middleGram (1 : ℂ)) 0 :=
  ⟨of fun i ↦ (fun a ↦ (1 + I) / 2 * (Pi.single 𝔰.k₀ 1 ⊕ᵥ ![1, -1] a) i) ⊕ᵥ
  (0 ⊕ᵥ (inclMatrix ℂ (inl ·.1) i ⊕ᵥ 0)), by simp [← ext_iff, middleGram, map_ofNat]; grind [I_sq],
    by simp; grind [card_pos_iff.2 ⟨𝔰.k₀⟩], by simp [middleGram]⟩
```
