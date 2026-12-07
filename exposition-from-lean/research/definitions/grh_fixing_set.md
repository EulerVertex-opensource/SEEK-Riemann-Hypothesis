---
type: definition
title: "Fixing set with a leading principal minor condition"
status: draft
depends_on: [grh_vector_fixer, grh_lat_middle, grh_g_res, grh_lat_middle_gram, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.fixingSet"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "38-39"
  statement_hash: "00186b5b6471"
  proof_hash: "371e9dbfc011"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum of this shape over $`E`$, with prime $`N`$. For $`i\in\{0,1\}`$, write $`\mathcal P_i`$ for its finite set of chosen places above the level prime $`g_i`$. For a chosen place $`w`$, let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$.

Put $`n=\varrho+1`$ and let $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ be the basis index set of the full space. Write $`f_0,\ldots,f_{n-1}`$ for the indices of the ordered frame $`(e_1,\ldots,e_\varrho,z)`$ in $`B`$. The ambient group is the [residue-field group](grh_g_res.md)

```math
\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}(k_w^B).
```

Take a finite subset $`\Sigma\subseteq \mathcal P_0`$ and a family $`d(w)=(\varepsilon_w,v_w)`$ defined for every $`w\in \mathcal P_0`$, with $`\varepsilon_w\in\{\mathrm{false},\mathrm{true}\}`$ and $`v_w\in k_w^n\setminus\{0\}`$. Let $`u_w\in k_w^B`$ be the column vector obtained by placing the coordinates of $`v_w`$ in the frame positions and filling all other positions with zero.

Over $`k_w`$, let $`J_w`$ be the full lattice-basis Gram matrix. In the block order of $`B`$, its middle block is the [lattice-basis middle Gram matrix](grh_lat_middle_gram.md) $`T_w=T^{\mathrm{lat}}_{\mathfrak s}(N)`$ with $`N`$ cast into $`k_w`$, and its two outer blocks pair by the identity:

```math
J_w=\begin{pmatrix}0&0&I_{\varrho}\\0&T_w&0\\I_{\varrho}&0&0\end{pmatrix}.
```

For $`s=(s_{i,w})\in \mathsf G_S`$ and $`w\in \mathcal P_0`$, set

```math
A_w(s)=\begin{cases}s_{0,w}&\varepsilon_w=\mathrm{false},\\J_w^{-1}(s_{0,w}^{-1})^{\mathsf T}J_w&\varepsilon_w=\mathrm{true},\end{cases}
\qquad
Z_w(s)=\bigl((J_ws_{0,w})_{f_a,f_b}\bigr)_{0\le a,b< n}.
```

For $`0\le\ell\le n`$, let $`D_\ell(Z)=\Delta_{<\ell}(Z)`$ be the leading principal minor of $`Z`$, the determinant of the upper-left $`\ell\times\ell`$ block, with $`D_0(Z)=1`$. We write $`\mathsf G_S^{\Sigma,d}`$ for the fixing set

```math
\mathsf G_S^{\Sigma,d}=\left\{s\in \mathsf G_S\mid
\bigl(\forall w\in\Sigma,\ A_w(s)u_w=u_w\bigr)
\ \land\ \left(\Sigma=\mathcal P_0\ \lor\ \exists w\in \mathcal P_0\ \forall\ell\in\{0,\ldots,n\},\ D_\ell(Z_w(s))\ne0\right)\right\}.
```

When $`\Sigma=\mathcal P_0`$, the vector-fixing condition alone determines membership. When $`\Sigma`$ is proper, a single chosen place must satisfy all the minor conditions, and that place may belong to $`\Sigma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L38-L39)

```lean
/-- The s fixing the given vector d_w at each w in Σ and, unless Σ holds all chosen places above
q₀, having all leading minors of Z(s_w) nonzero at some chosen w above q₀. -/
def Filling.fixingSet Sg (d : ∀ _, _) := {s | (∀ w ∈ Sg, s ∈ S.vectorFixer (i := 0) w (d w)) ∧
    (Sg = Finset.univ ∨ ∃ w, ∀ l, leadingMinor ((S.latMiddle _).frameGram (s 0 w).1) l ≠ 0)}
```
