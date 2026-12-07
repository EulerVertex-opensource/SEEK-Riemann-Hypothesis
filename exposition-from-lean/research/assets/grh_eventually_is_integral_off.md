---
type: lemma
title: "Eventual integrality of a finite adelic unitary element and its inverse"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_integral_off, grh_filling_g_fin, grh_int_gl_2, grh_integral_off]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Filling.eventually_isIntegralOff"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "57-58"
  statement_hash: "e02f8083edd6"
  proof_hash: "4ab16a45ba50"
---

## Statement

Let $`E`$ be a field equipped with a CM type, let $`\mathfrak{s}`$ be a shape, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak{s}`$. For every $`x\in G^{\mathrm{lat}}_f`$, there exists a finite set $`T_0`$ of finite places of $`E`$ such that, for every finite set $`T`$ of finite places with $`T_0\subseteq T`$, all entries of the underlying matrix of $`x`$ and of its inverse are integral at every finite place outside $`T`$. Equivalently,
```math
\forall x\in G^{\mathrm{lat}}_f,\quad \exists T_0\subseteq\Sigma_f(E)\text{ finite},\quad \forall T\subseteq\Sigma_f(E)\text{ finite},\quad T_0\subseteq T\Longrightarrow \mathrm{is\,integral\,outside}_S(T,x).
```
Here $`\Sigma_f(E)`$ is the set of finite places of $`E`$, and $`G^{\mathrm{lat}}_f=U(J_{T^{\mathrm{lat}}_S(\mathbb A_{E,f})})`$ is the [finite adelic unitary group in the specified lattice basis](../definitions/grh_filling_g_fin.md), where $`J_M`$ is the full split Gram matrix with middle block $`M`$. The sets $`T`$ need not be stable under conjugation.

## Proof

Fix $`x\in G^{\mathrm{lat}}_f`$ and let $`g`$ be its underlying invertible matrix over the finite adele ring $`\mathbb A_{E,f}`$. Let $`I`$ denote its finite matrix index set.

Write $`R_T`$ for the [subring of finite adeles integral at every finite place outside](../definitions/grh_integral_off.md) $`T`$. A finite adele is integral outside every sufficiently large finite set of places. Thus, for each $`i,j\in I`$, there is a finite set $`A_{ij}`$ of finite places such that $`g_{ij}\in R_T`$ whenever $`A_{ij}\subseteq T`$. Apply the same fact to $`(g^{-1})_{ij}`$ to obtain a finite set $`B_{ij}`$ with the corresponding property for this inverse entry. Set
```math
T_0=\bigcup_{i,j\in I}(A_{ij}\cup B_{ij}).
```
This set is finite because $`I`$ is finite. If $`T_0\subseteq T`$, every $`A_{ij}`$ and $`B_{ij}`$ is contained in $`T`$, so
```math
(\forall i,j\in I,\ g_{ij}\in R_T)\quad\text{and}\quad
(\forall i,j\in I,\ (g^{-1})_{ij}\in R_T).
```
By the [entrywise characterization of the image of a general linear group over a subring](../definitions/grh_int_gl_2.md), these two conditions imply
```math
g\in\mathrm{im}\bigl(\mathrm{GL}_I(R_T)\to\mathrm{GL}_I(\mathbb A_{E,f})\bigr),
```
where the map is induced by the inclusion of $`R_T`$ into the finite adele ring. Membership in this image is precisely the [condition](../definitions/grh_is_integral_off.md) that $`x`$ is integral outside $`T`$, denoted by $`\mathrm{is\,integral\,outside}_S(T,x)`$. By the definition of $`R_T`$, this is integrality of each entry of $`g`$ and $`g^{-1}`$ at every finite place outside $`T`$. The condition therefore holds for every finite $`T`$ containing $`T_0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L57-L58)

```lean
lemma eventually_isIntegralOff : ∀ᶠ T in .atTop,
  S.IsIntegralOff T x := by simp [mem_intGL, eventually_mem_integralOff]
```
