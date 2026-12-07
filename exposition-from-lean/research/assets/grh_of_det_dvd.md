---
type: lemma
title: "Determinant divisibility implies index divisibility for submodules containing the matrix image"
status: draft
source:
  kind: note
depends_on: [grh_gap_hermite]
uses_definitions: [grh_index_dvd, grh_is_valuation_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IndexDvd.of_det_dvd"
  module: "New.Core.ModuleIndex"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Core/ModuleIndex.lean"
  lines: "68-73"
  statement_hash: "0a8ee01490c5"
  proof_hash: "01d940352445"
---

## Statement

Let $`O`$ be a valuation domain, let $`\iota`$ be a finite index set, and let $`z\in O`$, $`A\in O^{\iota\times\iota}`$, and $`N\subseteq O^\iota`$ be an $`O`$-submodule. Suppose $`\det A\mid z`$ and $`\{Av:v\in O^\iota\}\subseteq N`$. Then [the index](../definitions/grh_index_dvd.md) of $`N`$ in $`O^\iota`$ divides $`z`$, that is, $`[O^\iota:N]\mid z`$. Explicitly, for every $`n\in\mathbb N`$ and every family $`(\Phi_k)_{k\in\mathrm{Fin}(n)}`$ in $`O^\iota`$, there exists a matrix $`m\in O^{\mathrm{Fin}(n)\times\mathrm{Fin}(n)}`$ such that $`\det m\mid z`$ and
```math
\sum_{k\in\mathrm{Fin}(n)}m_{ik}\Phi_k\in N
\qquad\text{for every }i\in\mathrm{Fin}(n).
```
Here $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, including the empty set when $`n=0`$. The determinant of an empty square matrix is $`1`$.

## Proof

Fix $`n`$ and the family $`(\Phi_k)`$, and put $`K=\mathrm{Fin}(n)`$. Form the $`K\times\iota`$ matrix $`F`$ with $`F_{kj}=\Phi_k(j)`$ and the square block matrix on $`K\sqcup\iota`$
```math
Y=\begin{pmatrix}I_K&-F\\0&A^{\mathsf T}\end{pmatrix}.
```
To verify the [valuation pair](../definitions/grh_is_valuation_pair.md) condition for $`O\subseteq O`$, fix $`a,b\in O`$. Divisibility in the valuation domain $`O`$ is total. If $`a\mid b`$, take $`e=0`$. Then $`a-e(a-b)=a`$ and $`Oa+Ob=Oa`$. Otherwise $`b\mid a`$, so take $`e=1`$. Then $`a-e(a-b)=b`$ and $`Oa+Ob=Ob`$. In both cases $`e^2=e`$ and $`O(a-e(a-b))=Oa+Ob`$. Apply [the Hermite reduction for valuation pairs](grh_gap_hermite.md) with the identity embedding of $`K\sqcup\iota`$ and the weight equal to $`1`$ on $`K`$ and $`0`$ on $`\iota`$. It gives $`U\in\mathrm{GL}_{K\sqcup\iota}(O)`$ and a matrix $`D`$ such that $`Y=UD`$ and $`U^{-1}Y=D`$. The block triangular condition forces $`D_{12}=0`$, since each row in $`K`$ has weight $`1`$ and each column in $`\iota`$ has weight $`0`$.

Write the top block row of $`U^{-1}`$ as $`(X\;W)`$, with $`X`$ indexed by $`K\times K`$ and $`W`$ by $`K\times\iota`$. Multiplying this block row by the two block columns of $`Y`$ gives $`D_{11}=X`$ and $`D_{12}=-XF+WA^{\mathsf T}`$. In particular,
```math
XF=WA^{\mathsf T}.
```
For each $`i\in K`$, define $`w_i\in O^\iota`$ by $`w_i(\ell)=W_{i\ell}`$. For every $`j\in\iota`$, the entry in row $`i`$ and column $`j`$ of this matrix equality reads
```math
\sum_{k\in K}X_{ik}\Phi_k(j)
=\sum_{\ell\in\iota}W_{i\ell}A_{j\ell}
=(Aw_i)(j).
```
Thus $`\sum_{k\in K}X_{ik}\Phi_k=Aw_i\in N`$ by the image hypothesis.

The determinant formulas for block triangular matrices, the upper block triangular formula for $`Y`$ and the lower block triangular formula for $`D`$, together with $`\det(A^{\mathsf T})=\det A`$ and multiplicativity of the determinant, give
```math
\det A=\det Y=(\det U)(\det D)
=(\det X)\bigl((\det U)(\det D_{22})\bigr).
```
Hence $`\det X\mid\det A`$, and $`\det A\mid z`$ gives $`\det X\mid z`$ by transitivity. Taking $`m=X`$ gives the required matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Core/ModuleIndex.lean#L68-L73)

```lean
/-- Let O be a valuation domain and A a square matrix over O indexed by ι whose determinant
divides z. If N contains the image of A in O^ι, then `IndexDvd` holds for (O^ι, N, z). -/
lemma IndexDvd.of_det_dvd [IsDomain O] [ValuationRing O] [Fintype ι] {A : Matrix ι ι O} {N}
    (h : A.det ∣ z) (e : .map A.mulVecLin ⊤ ≤ N) : IndexDvd ⊤ N z := fun _ Φ _ ↦
  (isValuationPair_top.hermite (.refl _) (fromBlocks 1 (-of Φ) 0 Aᵀ) (1 ⊕ᵥ 0)).elim fun _ ⟨_, D, t,
  a, b⟩ ↦ ⟨_, .trans ⟨_, by simpa [mul_left_comm, (ext (by tauto) : D.toBlocks₁₂ = 0)] using
  (D.fromBlocks_toBlocks ▸ congr(($a).det) :)⟩ h, fun i ↦ e ⟨_ ∘ _, ⟨⟩, funext (by simpa [← b,
  toBlocks₁₁, mul_apply, mulVec_eq_sum, neg_add_eq_sub] using (@t (.inl i) <| .inr ·))⟩⟩
```
