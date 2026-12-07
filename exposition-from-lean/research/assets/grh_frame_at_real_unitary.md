---
type: lemma
title: "Unitarity and the sign-form identity for an adapted frame at an infinite place"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map]
uses_definitions: [grh_std_form_2, grh_space_2, grh_splitting, grh_frame_at, grh_is_ortho_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameAt_real_unitary"
  module: "New.Exchange.DeterminantVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/DeterminantVectors.lean"
  lines: "45-50"
  statement_hash: "8ad44733eca2"
  proof_hash: "03a6fbdf4c64"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`N,N',R`$ be finite index sets, let $`s:N\to\mathbb Z^\times`$ and $`s':N'\to\mathbb Z^\times`$, and let $`W`$ and $`W'`$ be [Hermitian spaces](../definitions/grh_space_2.md) over $`E`$ with index sets $`N,N'`$ and signs $`s,s'`$. Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`W`$ over $`W'`$ indexed by $`R`$. Fix $`t\in\mathrm{GL}_R(\mathbb A_E)`$, where $`\mathbb A_E`$ is the adele ring of $`E`$.

Write $`M=\mathrm{fr}_D(1,t)`$ for the [adelic frame](../definitions/grh_frame_at.md) of $`D`$, with $`1`$ the identity of the adelic unitary group for $`E`$ and $`s`$. Its row set is $`N`$ and its column set is $`C=(R\sqcup R)\sqcup N'`$. Its three column blocks, in order, are $`\ell_{\mathbb A}(t^{-1})^*`$, $`k_{\mathbb A}t`$, and $`i_{\mathbb A}`$, where $`\ell_{\mathbb A},k_{\mathbb A},i_{\mathbb A}`$ are the matrices of the splitting in standard adelic coordinates and $`*`$ denotes conjugate transpose. Assume that $`1`$ is adapted to $`t`$ for $`D`$. This means that $`M`$ has orthonormal columns at every infinite place and that the finite part of each entry of $`M`$ is integral at every finite place.

For every infinite place $`w`$ of $`E`$, let $`P`$ be the complex $`N\times C`$ matrix obtained by evaluating $`M`$ entrywise at $`w`$. Then

```math
P^*P=I_C,\qquad PP^*=I_N,\qquad
\mathrm{diag}(s)P
=P\begin{pmatrix}
0&I_R&0\\
I_R&0&0\\
0&0&\mathrm{diag}(s')
\end{pmatrix}.
```

## Proof

Fix an infinite place $`w`$. The orthonormality part of the adaptedness hypothesis, which says that $`M`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md), gives $`P^*P=I_C`$. The dimension count for splittings gives $`|N|=|N'|+2|R|=|C|`$. The identity $`P^*P=I_C`$ makes $`P:\mathbb C^C\to\mathbb C^N`$ injective, since applying $`P^*`$ to $`Pv=0`$ gives $`v=0`$. The two spaces have the same finite dimension, so $`P`$ is surjective. For any $`y=Pv`$ in $`\mathbb C^N`$, we have $`PP^*y=P(P^*P)v=Pv=y`$. Hence $`PP^*=I_N`$.

Write $`J,J'`$ for the rational forms of $`W,W'`$, $`x,x'`$ for their adelic frames, and $`\iota`$ for entrywise diagonal embedding into the adeles. For each pair $`A,B`$ of rational column blocks from $`\ell,k,i`$, the [adelic Gram identity in standard coordinates](grh_gram_at_point_eq_map.md) for the pointed space $`W`$ gives

```math
(x^{-1}\iota(A))^*J_{s,\mathbb A}(x^{-1}\iota(B))=\iota(A^*JB).
```

Thus the splitting relations $`\ell^*J\ell=k^*Jk=0`$ and $`\ell^*Jk=I_R`$ give the same pairings for $`\ell_{\mathbb A},k_{\mathbb A}`$ in standard coordinates. The complement block is $`i_{\mathbb A}=x^{-1}\iota(i)x'`$. Its pairings with both isotropic blocks vanish because $`i^*J\ell=i^*Jk=0`$, and the reverse pairings vanish by Hermitian symmetry. Its self-pairing is $`(x')^*\iota(i^*Ji)x'=(x')^*\iota(J')x'=J_{s',\mathbb A}`$ by the frame identity for $`W'`$.

In $`M`$ the first two blocks are multiplied on the right by $`(t^{-1})^*`$ and $`t`$, respectively. Their upper cross block becomes $`t^{-1}I_Rt=I_R`$, and the lower cross block is its adjoint. These multiplications preserve every zero block and leave the complement self-pairing unchanged. Hence

```math
M^*J_{s,\mathbb A}M
=\begin{pmatrix}
0&I_R&0\\
I_R&0&0\\
0&0&J_{s',\mathbb A}
\end{pmatrix},
```

where $`J_{s,\mathbb A}`$ is the [standard adelic sign form](../definitions/grh_std_form_2.md). Since evaluation at $`w`$ preserves products and conjugate transpose and sends $`J_{s,\mathbb A}`$ to $`\mathrm{diag}(s)`$, the left-hand side evaluates to $`P^*\mathrm{diag}(s)P`$. On the right-hand side, entrywise evaluation preserves the zero and identity blocks. The diagonal entries of the residual standard form have infinite component $`s'(j)`$ at every infinite place, and its off-diagonal entries vanish. Thus the right-hand side evaluates to the complex block matrix in the statement. Denote this matrix by $`B`$. Multiplying $`P^*\mathrm{diag}(s)P=B`$ on the left by $`P`$ gives $`\mathrm{diag}(s)P=PB`$ by associativity and $`PP^*=I_N`$. Since $`w`$ was arbitrary, all three identities hold at every infinite place.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/DeterminantVectors.lean#L45-L50)

```lean
lemma frameAt_real_unitary {t} (h :
  D.IsAdapted 1 t) w : let P := atRealPlace (D.frameAt 1 t) w; (Pᴴ * P = 1 ∧ P * Pᴴ = 1) ∧
    signMatrix s * P = P * fromBlocks (n := r ⊕ r) (fromBlocks 0 1 1 0) 0 0 (signMatrix s') := by
  intro P; have o := (mul_eq_one_comm_of_card_eq _ _ _ (by simp +arith [D.card_eq])).1 (h.1 w)
  erw [h.1, o, ← Matrix.one_mul (_ * P), ← o, P.mul_assoc, ← Pᴴ.mul_assoc, gram_map_real]
  simp [↓gram_frameAt, stdForm, signMatrix]
```
