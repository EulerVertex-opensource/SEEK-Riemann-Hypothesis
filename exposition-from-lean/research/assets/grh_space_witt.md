---
type: lemma
title: "Witt’s extension theorem for frames in a Hermitian space with an adelic point"
status: draft
source:
  kind: note
depends_on: [lib_witt_extension_hermitian, grh_conj_transpose_j, grh_witt_2]
uses_definitions: [grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.witt"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "58-59"
  statement_hash: "bd6d05dc2e58"
  proof_hash: "521f7b60e203"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place of $`E`$. Let $`n`$ and $`m`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J=J_V\in E^{n\times n}`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^H J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding entrywise, using the chosen embeddings at the infinite places. The superscript $`H`$ denotes conjugate transpose for the relevant involution, in particular the CM involution over $`E`$.

For every $`X,Y\in E^{n\times m}`$, suppose $`X`$ and $`Y`$ each have a left inverse over $`E`$, meaning that there exist $`L_X,L_Y\in E^{m\times n}`$ with $`L_XX=I_m`$ and $`L_YY=I_m`$. If

```math
X^H JX=Y^H JY,
```

then there exists $`g\in U(J)(E)=\{g\in\mathrm{GL}_n(E)\mid g^H Jg=J\}`$ such that $`gX=Y`$.

## Proof

The statement is the matrix form of [Witt's extension theorem](../library/scharlau_quadratic_hermitian_forms/assets/lib_witt_extension_hermitian.md) for the form $`h(u,u')=u^HJu'`$ on $`E^n`$, relative to the CM involution, which is a nontrivial involution of $`E`$. The cited result takes forms linear in the first variable; replacing $`h`$ by $`(u,u')\mapsto h(u',u)`$ passes between the two conventions and has the same isometries.

**$`h`$ is Hermitian and nondegenerate.** From $`x^HJ_{\mathbb A_E}x=J_{s,\mathbb A}`$ with $`x`$ invertible, $`J_{\mathbb A_E}=(x^H)^{-1}J_{s,\mathbb A}x^{-1}`$ is invertible and equal to its conjugate transpose, because the diagonal matrix $`J_{s,\mathbb A}`$ with real entries $`\pm1`$ is. The diagonal embedding is injective and commutes with the involutions, so $`J^H=J`$ and $`J`$ is invertible.

**The partial isometry.** Since $`X`$ and $`Y`$ have left inverses, $`c\mapsto Xc`$ and $`c\mapsto Yc`$ are injective on $`E^m`$. Let $`U=XE^m`$ and define $`\sigma\colon U\to E^n`$ by $`\sigma(Xc)=Yc`$. This map is well defined, linear and injective. For $`c,c'\in E^m`$,
```math
h(\sigma Xc,\sigma Xc')=c^HY^HJYc'=c^HX^HJXc'=h(Xc,Xc').
```

**Extension.** By Witt's theorem, $`\sigma`$ extends to a linear bijection $`g`$ of $`E^n`$ preserving $`h`$. As a matrix, $`g\in\mathrm{GL}_n(E)`$ satisfies $`g^HJg=J`$, so $`g\in U(J)(E)`$. Moreover $`gXc=Yc`$ for every $`c`$, that is, $`gX=Y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L58-L59)

```lean
/-- Witt's theorem for a hermitian space V: if X, Y are left invertible n × m matrices over E
with XᴴJX = YᴴJY, J the matrix of V, then gX = Y for some g in U(J)(E). -/
protected lemma witt {X Y : Matrix n m E} : HasLeftInv X → HasLeftInv Y → Xᴴ * V.J * X = Yᴴ * V.J *
  Y → ∃ g : U V.J, g.1.1 * X = Y := witt exists_isUnit_sub_star V.conjTranspose_J (by simp)
```
