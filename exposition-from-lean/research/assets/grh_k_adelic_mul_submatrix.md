---
type: lemma
title: "Multiplication by the adelic splitting matrix on positive-weight rows"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_a, grh_space_2, grh_splitting, grh_k_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "kAdelic_mul_submatrix"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "47-49"
  statement_hash: "04fc6ea7b3f8"
  proof_hash: "72665d9b4e92"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`\mathbb A_E`$ for its [adele ring](../definitions/grh_a.md). Let $`n`$ and $`n_0`$ be finite index sets, let $`t\colon n\to\mathbb Z^\times`$ and $`t_0\colon n_0\to\mathbb Z^\times`$, and let $`m`$ be any index set. Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`U`$ for $`(E,n,t)`$ and $`V_0`$ for $`(E,n_0,t_0)`$, with $`x_U\in\mathrm{GL}_n(\mathbb A_E)`$ the adelic frame of $`U`$. Let $`\mathrm{wt}\colon n\to\mathbb Z`$, put $`n_+=\{i\in n\mid 0<\mathrm{wt}(i)\}`$, and let $`\iota\colon n_+\hookrightarrow n`$ be the inclusion. For a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_{n_+}(U,V_0)`$ with isotropic frame $`k`$, assume $`k=P_\iota^E`$, the inclusion matrix over $`E`$, whose $`p`$-th column is the standard basis vector indexed by $`\iota(p)`$. Let $`\tilde k=x_U^{-1}k_{\mathbb A}`$ be the [isotropic frame in standard adelic coordinates](../definitions/grh_k_adelic.md). Then for every $`B\in\mathrm{Mat}_{n\times m}(\mathbb A_E)`$ such that $`B_{ij}=0`$ whenever $`\mathrm{wt}(i)<1`$, one has
```math
\tilde k\,B[\iota,\mathrm{id}_m]=x_U^{-1}B,
```
where $`B[\iota,\mathrm{id}_m]`$ restricts $`B`$ to the rows indexed by $`n_+`$, and $`x_U^{-1}`$ is viewed as an adelic matrix.

## Proof

Since the diagonal embedding is a ring homomorphism, $`k_{\mathbb A}`$ is the inclusion matrix $`P_\iota`$ over $`\mathbb A_E`$, so $`\tilde k\,B[\iota,\mathrm{id}_m]=x_U^{-1}P_\iota B[\iota,\mathrm{id}_m]`$. The product $`P_\iota B[\iota,\mathrm{id}_m]`$ keeps the rows of $`B`$ indexed by $`n_+`$ and replaces the others by zero, and those other rows of $`B`$ already vanish because $`\mathrm{wt}(i)\le0<1`$ there; hence $`P_\iota B[\iota,\mathrm{id}_m]=B`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L47-L49)

```lean
lemma kAdelic_mul_submatrix (B : Matrix n m (𝔸 E)) (h : HasDegreeGe wt 0 1 B) : D.kAdelic *
  B.submatrix val id = U.x⁻¹.1 * B := by erw [Matrix.mul_assoc, hD, map_inclMatrix,
  ← (eq_inclMatrix_mul_iff (.subtype _)).2]; simp_all; bound
```
