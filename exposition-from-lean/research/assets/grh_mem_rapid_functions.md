---
type: lemma
title: "Rapid decay of automorphic functions when all signs agree"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_compact_of_definite, grh_exists_mul_height_pow_le]
uses_definitions: [grh_rapid_functions, grh_space_height]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsAutomorphic.mem_rapidFunctions"
  module: "Lib.Adelic.CuspForms.Definite"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Definite.lean"
  lines: "74-76"
  statement_hash: "93673b607344"
  proof_hash: "5d4ff69ea602"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times=\{\pm1\}`$, and let $`V=(J,x)`$ consist of an $`I\times I`$ matrix $`J`$ over $`E`$ and an invertible $`I\times I`$ matrix $`x`$ over the adeles of $`E`$. Require that $`x^*J_{\mathbb A}x`$ be $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is obtained by the entrywise diagonal embedding. Let $`G=G_\infty\times G_f`$, where $`G_\infty`$ is the product over the infinite places of the complex unitary groups of $`\mathrm{diag}(s)`$ and $`G_f`$ is the unitary group of the identity form over the finite adeles. Write $`\Gamma_V`$ for the subgroup obtained by diagonally embedding the $`E`$-rational unitary group of $`J`$ and conjugating by $`x^{-1}`$.

Let $`F:G\to\mathbb C`$ be automorphic for $`V`$. Thus $`F`$ is continuous, $`F(\gamma g)=F(g)`$ for every $`\gamma\in\Gamma_V`$ and $`g\in G`$, and there is an open subgroup $`K\le G_f`$ such that $`F(g(1,k))=F(g)`$ for every $`k\in K`$ and $`g\in G`$. Suppose that $`s(i)=s(j)`$ for every $`i,j\in I`$. Then $`F`$ belongs to the [subrepresentation](../definitions/grh_rapid_functions.md) $`\mathcal A^{\mathrm{rd}}(V)`$ of rapidly decreasing automorphic functions for $`V`$ under right translation by $`G_f`$. In addition to the automorphy already assumed, this membership means that

```math
\forall B\in\mathbb N\;\exists C\in\mathbb R\;\forall g\in G,\qquad |F(g)|\,\mathrm{ht}_V(g)^B\le C.
```

Here $`\mathrm{ht}_V(g)=\lambda_{V\cdot g}^{-1}`$ is the [height](../definitions/grh_space_height.md), the reciprocal of the first minimum of $`V`$ moved by $`g`$, with the minimum cut off at $`1`$ and the reciprocal at zero taken to be zero.

## Proof

Since $`s(i)=s(j)`$ for all $`i,j\in I`$, [cocompactness of the rational unitary subgroup when all signs agree](grh_exists_is_compact_of_definite.md) applies to $`V`$ and gives a compact subset $`D\subseteq G`$ such that for every $`g\in G`$ there exists $`\gamma\in\Gamma_V`$ with $`\gamma g\in D`$. Because $`F`$ is continuous on $`G`$, it is continuous on the compact set $`D`$, so there exists a real constant $`C_0\in\mathbb R`$ with $`|F(u)|\le C_0`$ for all $`u\in D`$.

Fix $`B\in\mathbb N`$. Since $`D\subseteq G`$ is compact, the [uniform bound for scaled powers of the height on compact translates](grh_exists_mul_height_pow_le.md) applied to $`V`$, $`B`$, $`D`$, and the scaling constant $`C_0`$ yields a constant $`C\in\mathbb R`$ such that $`C_0\,\mathrm{ht}_V(g)^B\le C`$ whenever $`g\in G`$ and $`\gamma\in\Gamma_V`$ satisfy $`\gamma g\in D`$. For any $`g\in G`$, choose $`\gamma\in\Gamma_V`$ with $`\gamma g\in D`$. By left $`\Gamma_V`$-invariance of $`F`$, we have $`|F(g)|=|F(\gamma g)|\le C_0`$. Since $`\mathrm{ht}_V(g)\ge 0`$ by definition of the [height](../definitions/grh_space_height.md), it follows that $`\mathrm{ht}_V(g)^B\ge 0`$ and hence

```math
|F(g)|\,\mathrm{ht}_V(g)^B\le C_0\,\mathrm{ht}_V(g)^B\le C.
```

Together with the assumed automorphy of $`F`$, this gives $`F\in\mathcal A^{\mathrm{rd}}(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Definite.lean#L74-L76)

```lean
lemma Space.IsAutomorphic.mem_rapidFunctions (h : V.IsAutomorphic F) (d : ∀ i j, s i =
  s j := by simp) :
  F ∈ V.rapidFunctions := ⟨h, isRapid_of_isCocompact h.1 h.2 (V.exists_isCompact_of_definite d)⟩
```
