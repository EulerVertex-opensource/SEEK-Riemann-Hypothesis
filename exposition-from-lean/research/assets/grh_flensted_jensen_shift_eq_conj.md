---
type: lemma
title: "Conjugation of the Flensted–Jensen integral after a triangular shift"
status: draft
source:
  kind: note
depends_on: [grh_flensted_jensen_eq_of_accretive, grh_conj_weight_minors, grh_gap_is_k_dominant_lowest_k_type]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_flensted_jensen, grh_matrix_is_accretive, grh_block_diag_alg, grh_is_borel_matrix, grh_lowest_k_type, grh_weight_minors, grh_diag_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "flenstedJensen_shift_eq_conj"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "91-98"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon : n \to \mathbb{Z}^\times`$ be a sign tuple, and let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ satisfying the [gap condition](../definitions/grh_hc_param_has_gap.md) with parameter $`h\in\mathbb{R}`$. Let $`X, u \in M_n(\mathbb{C})`$ satisfy:
1. $`u_{i,j} = 0`$ whenever $`\neg(l_i < l_j \text{ and } \varepsilon_i = \varepsilon_j)`$;
2. both $`X`$ and $`(I - u) X`$ are [accretive](../definitions/grh_matrix_is_accretive.md).

Then the [Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) at $`I`$ satisfies

```math
\mathrm{flenstedJensen}_l\bigl(I, ((I - u)X)^*\bigr) = \overline{\mathrm{flenstedJensen}_l(I, X)}.
```

## Proof

Write $`F(A,Z)=\mathrm{flenstedJensen}_l(A,Z)`$ and set $`B=I-u`$. The support condition gives $`B_{ij}=0`$ when $`\varepsilon_i\ne\varepsilon_j`$, so $`B`$ belongs to the [sign-block diagonal algebra](../definitions/grh_block_diag_alg.md), as does $`I`$. It also gives $`B_{ij}=0`$ when $`l_j< l_i`$ and $`B_{ii}=1`$. Thus $`B`$ is upper triangular in the order given by $`l`$, with determinant $`1`$, and is a [Borel matrix](../definitions/grh_is_borel_matrix.md) for $`l`$.

For the common matrix $`g=BX`$, the factorizations $`g=I\cdot(BX)=B\cdot X`$ have accretive second factors by hypothesis. Since $`B`$ is invertible, $`B^{-1}g=X`$. Applying [accretive invariance](../assets/grh_flensted_jensen_eq_of_accretive.md) to the left factors $`I`$ and $`B`$ gives

```math
F(I,BX)=F(B,X).
```

Let $`\Lambda`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$, and write $`m_w`$ for the [weighted principal-minor function](../definitions/grh_weight_minors.md) of weight $`w`$. The gap condition gives injectivity of $`-l`$ and $`K`$-dominance of $`\Lambda`$ [for the order](../assets/grh_gap_is_k_dominant_lowest_k_type.md) $`-l`$, meaning that whenever $`\varepsilon_i = \varepsilon_j`$ and $`l_i < l_j`$ (i.e., $`-l_j < -l_i`$), one has $`\Lambda_i \le \Lambda_j`$.

Fix any unitary matrix $`k`$ in the integral and any threshold $`t \in \mathbb{Z}`$, and set $`S = \{i \in n : \Lambda_i \ge t\}`$. If $`i \in S`$ and $`j \notin S`$, then $`\Lambda_j < t \le \Lambda_i`$, so $`B_{ij}`$ must vanish: otherwise $`i \neq j`$ and $`u_{ij} \neq 0`$, which by hypothesis forces $`\varepsilon_i = \varepsilon_j`$ and $`l_i < l_j`$, whence $`\Lambda_i \le \Lambda_j`$ by $`K`$-dominance, a contradiction. Consequently, for all $`i, r \in S`$, $`(Bk)_{ir} = \sum_{j \in S} B_{ij} k_{jr}`$, so the principal submatrix satisfies $`(Bk)_{S,S} = B_{S,S} k_{S,S}`$. Since $`B`$ is unit upper triangular in the order $`l`$, so is $`B_{S,S}`$ (including the empty-block determinant convention $`\det(B_{\varnothing,\varnothing}) = 1`$), giving $`\det(B_{S,S}) = 1`$ and hence $`\det((Bk)_{S,S}) = \det(k_{S,S})`$. Moreover, $`\det(Bk) = \det(B)\det(k) = \det(k)`$ since $`\det(B) = 1`$. Thus the threshold factors defining $`m_\Lambda(Bk)`$ and $`m_\Lambda(k)`$ agree term by term, proving $`m_\Lambda(Bk) = m_\Lambda(k)`$. The integrands for $`F(B,X)`$ and $`F(I,X)`$ therefore agree pointwise, giving $`F(B,X)=F(I,X)`$.

With first argument $`I`$, the numerator is $`|m_\Lambda(k)|^2`$ and the normalization is real. Replacing $`BX`$ by $`(BX)^*`$ takes $`k^*(BX)k`$ to its adjoint, so the [weighted principal-minor adjoint identity](../assets/grh_conj_weight_minors.md) conjugates the denominator. Complex conjugation commutes with the integral, giving

```math
F(I,(BX)^*)=\overline{F(I,BX)}=\overline{F(I,X)}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L91-L98)

```lean
lemma flenstedJensen_shift_eq_conj (hg : l.HasGap h) {u} (hu : ∀ i j, ¬(l i < l j ∧ ε i = ε j) →
  u i j = 0) (a : X.IsAccretive) (b : ((1 - u) * X).IsAccretive) :
  l.flenstedJensen 1 ((1 - u) * X)ᴴ = conj (l.flenstedJensen 1 X) := have := b.det_ne_zero
  have k : 1 - u ∈ _ := mem_blockDiagAlg.2 (by aesop)
  have := flenstedJensen_eq_of_accretive hg (one_mem _) (by simpa) k (by aesop)
  by simp_all [flenstedJensen, conj_weightMinors, mul_comm, mul_assoc,
    hg.isKDominant_lowestKType.weightMinors_oppBorel_mul hg.neg.1 _ k (by
    simp_all [IsBorelMatrix, BlockTriangular]; grind), diagChar, ← integral_conj]
```
