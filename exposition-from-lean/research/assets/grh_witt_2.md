---
type: lemma
title: "Witt’s theorem for Hermitian frames with equal Gram matrices"
status: draft
source:
  kind: note
depends_on: [lib_witt_extension_hermitian]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "witt"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "140-141"
  statement_hash: "9c81238de8d0"
  proof_hash: "9550fa52458f"
---

## Statement

Let $`R`$ be a field, let $`n`$ and $`k`$ be finite index sets, and let $`X,Y\in R^{n\times k}`$. Equip $`R`$ with an involution $`z\mapsto\bar z`$ and suppose there exists $`z\in R`$ with $`z-\bar z\ne 0`$. Write $`A^*`$ for conjugate transpose. Let $`J\in R^{n\times n}`$ satisfy $`J^*=J`$ and be invertible. Suppose $`X`$ and $`Y`$ each admit a left inverse over $`R`$, so there are $`L_X,L_Y\in R^{k\times n}`$ with $`L_XX=L_YY=I_k`$. If

```math
X^*JX=Y^*JY,
```

then there exists $`g\in U(J)=\{g\in\mathrm{GL}_n(R)\mid g^*Jg=J\}`$ such that $`gX=Y`$.

## Proof

By [Witt's extension theorem for Hermitian forms](../library/scharlau_quadratic_hermitian_forms/assets/lib_witt_extension_hermitian.md), applied to the space of columns $`V=R^n`$ with the form
```math
h(x,y)=y^*Jx\qquad(x,y\in R^n).
```
The involution is a field automorphism of order dividing $`2`$, and it is nontrivial because $`z\ne\bar z`$ for some $`z`$, so it has order $`2`$. The form $`h`$ is linear in $`x`$, and $`h(y,x)=x^*Jy=(y^*J^*x)^*=\overline{h(x,y)}`$ because $`J^*=J`$; it is nondegenerate because $`J`$ is invertible. Only the order of the slots differs from the matrix expression $`X^*JX`$, which is conjugate-linear in the first slot.

Let $`U=\{Xc:c\in R^k\}`$ be the column span of $`X`$. Since $`L_XX=I_k`$, the map $`c\mapsto Xc`$ is injective, so $`\sigma(Xc)=Yc`$ is a well-defined linear map $`U\to R^n`$, and it is injective because $`L_YY=I_k`$. For $`c,d\in R^k`$,
```math
h(\sigma(Xc),\sigma(Xd))=d^*\,Y^*JY\,c=d^*\,X^*JX\,c=h(Xc,Xd).
```
The cited theorem gives a linear bijection $`g`$ of $`R^n`$, that is $`g\in\mathrm{GL}_n(R)`$, with $`h(gx,gy)=h(x,y)`$ for all $`x,y`$ and $`gXc=Yc`$ for all $`c`$. The first condition reads $`y^*g^*Jgx=y^*Jx`$ for all $`x,y`$, so $`g^*Jg=J`$ and $`g\in U(J)`$; the second gives $`gX=Y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L140-L141)

```lean
/-- Witt's theorem: over a field with involution having some z − z̄ ≠ 0, for invertible
hermitian J, left invertible X, Y with XᴴJX = YᴴJY satisfy g X = Y for some g in U(J).

Known result: Witt's extension theorem for hermitian forms; unimodular lattices; Iwasawa
decomposition. -/
lemma witt : ∃ g : U J, g.1.1 * X =
  Y := by simpa using witt_of_quasiReflection_mem hz hJ hJ' hX hY h ⊤
```
