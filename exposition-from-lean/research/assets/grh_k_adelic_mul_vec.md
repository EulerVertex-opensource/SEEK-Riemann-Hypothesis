---
type: lemma
title: "Adelic action of the splitting frame on positive-weight vectors"
status: draft
source:
  kind: note
depends_on: [grh_k_adelic_mul_submatrix]
uses_definitions: [grh_to_adele_2, grh_space_2, grh_splitting, grh_k_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "kAdelic_mulVec"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "51-52"
  statement_hash: "033f86356f7a"
  proof_hash: "c08c09f56082"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and let $`E\to\mathbb A_E`$, $`a\mapsto a_{\mathbb A}`$, be the [diagonal embedding](../definitions/grh_to_adele_2.md) defined using those choices. Let $`n,n_0`$ be finite index sets and let $`t:n\to\mathbb Z^\times`$ and $`t_0:n_0\to\mathbb Z^\times`$. Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`U`$ for $`(E,n,t)`$ and $`V_0`$ for $`(E,n_0,t_0)`$. Here a space with sign function $`t`$ has a matrix $`J_U`$ over $`E`$ and a frame $`x_U\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x_U^*(J_U)_{\mathbb A}x_U`$ equals $`\mathrm{diag}(t)`$ at each infinite place and the identity in the finite adelic component. The embedding on matrices is applied entrywise.

Let $`\mathrm{wt}:n\to\mathbb Z`$, put $`n_+=\{i\in n:\mathrm{wt}(i)>0\}`$, and write $`\iota:n_+\hookrightarrow n`$ for the inclusion. Let $`D\in\mathrm{Spl}_{n_+}(U,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`U`$ with residual space $`V_0`$ and isotropic index set $`n_+`$. Assume its isotropic frame $`k`$ is the inclusion matrix $`P_\iota`$ over $`E`$, whose column at $`p\in n_+`$ is the standard basis vector indexed by $`\iota(p)`$. Set $`\tilde k=x_U^{-1}k_{\mathbb A}`$, the [isotropic frame in standard adelic coordinates](../definitions/grh_k_adelic.md). Then for every $`y:n\to\mathbb A_E`$ such that $`y(i)=0`$ whenever $`\mathrm{wt}(i)\le 0`$, one has the equality of vectors indexed by $`n`$

```math
\tilde k(y\circ\iota)=x_U^{-1}y.
```

## Proof

This is the one-column case of the preceding matrix identity for the adelic splitting matrix on positive-weight rows: regard $`y`$ as an $`n\times1`$ matrix whose single column has weight $`0`$; it vanishes in the rows with $`\mathrm{wt}(i)<1`$, that is with $`\mathrm{wt}(i)\le0`$, and restricting its rows along $`\iota`$ gives $`y\circ\iota`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L51-L52)

```lean
lemma kAdelic_mulVec {y} (h : ∀ i, ¬0 < wt i → y i = 0) : D.kAdelic *ᵥ y ∘ val = ↑U.x⁻¹ *ᵥ y :=
  congr(($(kAdelic_mul_submatrix D hD (replicateCol _ y) (by simp; bound)) · ()))
```
