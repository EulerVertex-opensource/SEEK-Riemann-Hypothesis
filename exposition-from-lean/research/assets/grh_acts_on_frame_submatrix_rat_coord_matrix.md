---
type: lemma
title: "Action of the positive-weight block on the isotropic frame"
status: draft
source:
  kind: note
depends_on: [grh_k_adelic_mul_submatrix]
uses_definitions: [grh_rat_coord_matrix, grh_space_2, grh_std_form_2, grh_splitting, grh_to_rat_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "actsOnFrame_submatrix_ratCoordMatrix"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "54-56"
  statement_hash: "c05dd3e2f499"
  proof_hash: "d7441742ebfb"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and write $`A=\mathbb A_E`$ for its adele ring. Let $`n,n_0`$ be finite index sets with sign functions $`t:n\to\mathbb Z^\times`$ and $`t_0:n_0\to\mathbb Z^\times`$. Let $`g\in G(E,t)`$, the product of the unitary groups for $`\mathrm{diag}(t)`$ at the infinite places and the unitary group for the identity form over the finite adeles. Let $`U=(J_U,x_U)`$ and $`V_0=(J_0,x_0)`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,t)`$ and $`(E,n_0,t_0)`$, respectively. Each has a Gram matrix over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^*J_Ax=J_{t,\mathbb A}`$ (respectively $`J_{t_0,\mathbb A}`$), where $`J_A`$ denotes the entrywise image of $`J`$ in $`A`$ and the [standard form](../definitions/grh_std_form_2.md) has the indicated sign diagonal at infinity and the identity at the finite places.

Let $`\mathrm{wt}:n\to\mathbb Z`$, put $`P=\{i\in n:0<\mathrm{wt}(i)\}`$, and let $`\iota:P\hookrightarrow n`$ be the inclusion. Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`U`$ relative to $`V_0`$ indexed by $`P`$. Its frame matrices $`k,\ell\in\mathrm{Mat}_{n\times P}(E)`$ and $`j\in\mathrm{Mat}_{n\times n_0}(E)`$ satisfy $`k^*J_Uk=\ell^*J_U\ell=0`$, $`\ell^*J_Uk=I_P`$, $`j^*J_Uj=J_0`$, $`j^*J_Uk=j^*J_U\ell=0`$, and $`|n|=|n_0|+2|P|`$. Assume $`k`$ is the inclusion matrix with column $`e_{\iota(a)}`$ for each $`a\in P`$.

Identify $`g`$ with its adelic matrix and set $`M=M_U(g)=x_Ugx_U^{-1}`$, the [matrix](../definitions/grh_rat_coord_matrix.md) of $`g`$ in rational coordinates. Suppose that for every $`i,l\in n`$, if $`\mathrm{wt}(i)<1`$ and $`0<\mathrm{wt}(l)`$, then $`M_{il}=0`$. Define $`C\in\mathrm{Mat}_{P\times P}(A)`$ by $`C_{ab}=M_{\iota(a),\iota(b)}`$. Then $`g`$ acts on the frame by $`C`$. Explicitly, with $`\tilde k=x_U^{-1}k_A`$, one has

```math
g\tilde k=\tilde kC.
```

## Proof

Let $`S=k_A`$. The entrywise map $`E\to A`$ preserves zero and one, so $`S`$ is the inclusion matrix over $`A`$, since inclusion matrices commute with entrywise ring homomorphisms. By column selection by right multiplication with an inclusion matrix, for every $`i\in n`$ and $`b\in P`$ we have $`(MS)_{ib}=M_{i,\iota(b)}`$.

Fix $`i\in n`$ and $`b\in P`$. If $`\mathrm{wt}(i)>0`$, there is a unique $`a\in P`$ with $`\iota(a)=i`$. Row $`i`$ of $`S`$ has a single nonzero entry, a $`1`$ in column $`a`$. Thus $`(SC)_{ib}=C_{ab}=M_{i,\iota(b)}`$. If $`\mathrm{wt}(i)\le 0`$, row $`i`$ of $`S`$ is zero. In this case $`\mathrm{wt}(i)<1`$ and $`0<\mathrm{wt}(\iota(b))`$, so the hypothesis gives $`M_{i,\iota(b)}=0=(SC)_{ib}`$. This proves $`MS=SC`$ entrywise. The equality also covers $`P=\varnothing`$, when both matrices have no columns.

The rational-coordinate matrix is $`M=x_Ugx_U^{-1}`$ by the definitions of $`M_U`$ and of the [change to rational coordinates](../definitions/grh_to_rat_coords.md). Using $`\tilde k=x_U^{-1}S`$ and associativity, we obtain

```math
g\tilde k
= x_U^{-1}MS
= x_U^{-1}SC
= \tilde kC.
```

This is the defining equality for $`g`$ to act on the frame by $`C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L54-L56)

```lean
lemma actsOnFrame_submatrix_ratCoordMatrix (h : ∀ i l, wt i < 1 → 0 < wt l → U.ratCoordMatrix g i
  l = 0) : D.ActsOnFrame g (submatrix (U.ratCoordMatrix g) val val) := by erw [ActsOnFrame,
  kAdelic_mul_submatrix D hD ((U.ratCoordMatrix g).submatrix id _)] <;> simp_all [← mul_inclMatrix]
```
