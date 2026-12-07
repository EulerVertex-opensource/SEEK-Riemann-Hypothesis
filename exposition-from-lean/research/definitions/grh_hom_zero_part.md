---
type: definition
title: "The degree-zero Hom space of a pair of consecutive lifts"
status: draft
depends_on: [grh_arrow_pair_2, grh_std_space_2, grh_grade_zero_part_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ArrowPair.homZeroPart"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "159-160"
  statement_hash: "4f205b34c422"
  proof_hash: "dd2b87fb8d69"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and Weil data. Let $`\iota,\iota',\iota'',X,X',X'',X_0,q`$ be finite index sets. Let $`V,V',V''`$ be spaces with adelic frames over $`E`$, indexed by $`\iota,\iota',\iota''`$ and with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ taking values in $`\mathbb Z^\times`$. For $`N\in E`$ and $`s,s',s''\in\mathbb N`$, take gradings $`Y,Y',Y''`$ on $`V,V',V''`$ with common parameter $`N`$ and with respective base index sets $`X,X',X_0`$ and string lengths $`s,s',s''`$. Let $`\mathsf A`$ be an [arrow pair](grh_arrow_pair_2.md) for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$.

Write $`I=\iota\sqcup\iota''`$, $`K=(q\sqcup q)\sqcup(X\sqcup X'')`$, and $`I_A`$ for the [standard definite space](grh_std_space_2.md) on a finite set $`A`$, with identity Gram matrix and identity adelic frame. Put $`W=V^-\oplus V''`$ and $`W_0=\mathbb H_q\oplus(I_X^-\oplus I_{X''})`$, where $`S^-`$ is the opposite space with negated rational form and $`\mathbb H_q`$ is the specified hyperbolic space on $`q\sqcup q`$. On $`I`$, let $`w`$ be the grade of $`Y`$ on the first summand and that of $`Y''`$ on the second. A grading assigns grade zero to its base indices and integer grade $`t-1-2k`$ to the string index $`k\in\{0,\dots,t-1\}`$. In particular, the grading of the second summand uses $`X_0`$, while the model space $`W_0`$ uses $`X''`$.

Let $`L=\mathrm{Hom}(V',W)`$, $`L_0=\mathrm{Hom}(I_{X'},W_0)`$, and let $`d(a,l)=w(a)-\mathrm{gr}_{Y'}(l)`$ on $`I\times\iota'`$. We write $`\mathrm{Hom}(Y',Z_{\mathsf A})`$ for the following weight-zero part of $`(L,d)`$ modelled on $`L_0`$. Here $`\mathrm{Hom}(S,T)`$ uses target-first indices, rational Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, adelic frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and sign at $`(a,l)`$ equal to the product of the target sign at $`a`$ and the source sign at $`l`$.

Let $`j_0=j_{Z_{\mathsf A}}\colon K\hookrightarrow I`$ and $`B_0=A_{Z_{\mathsf A}}\in E^{I\times K}`$ be the index embedding and inclusion matrix of the weight-zero identification $`Z_{\mathsf A}`$ of $`\mathsf A`$. Let $`u:X'\hookrightarrow\iota'`$ be the restriction of the grading bijection $`e_{Y'}`$ to $`X'`$, and let $`C\in E^{\iota'\times X'}`$ have column $`x`$ equal to the standard basis vector at $`u(x)`$. The index embedding is $`j:K\times X'\hookrightarrow I\times\iota'`$, given by $`j(b,x)=(j_0(b),u(x))`$. The inclusion matrix is the matrix $`B=B_0\otimes C`$ over $`E`$, with entries

```math
B_{(a,l),(b,x)}=B_{0,a,b}\,\mathbf 1_{l=u(x)}.
```

It is required that $`r\in\mathrm{im}(j)`$ if and only if $`d(r)=0`$ for every $`r\in I\times\iota'`$, that $`B_{r,v}=0`$ whenever $`d(r)\ne 0`$, for every $`r\in I\times\iota'`$ and $`v\in K\times X'`$, and that $`B^*J_LB=J_{L_0}`$, with $`B^*`$ the conjugate transpose. Finally, it is required that for all $`r,r'\in I\times\iota'`$, a nonzero entry $`(J_L)_{r,r'}`$ implies $`d(r)+d(r')=0`$.

These are the data of the [weight-zero part of a Hom space](grh_grade_zero_part_hom.md) $`\mathrm{Hom}(Y',Z)`$ for $`Z=Z_{\mathsf A}`$. The parity inputs follow from the string condition of $`\mathsf A`$: $`s`$ is odd, $`s'=s-1`$ and $`s''=s'-1`$. Since $`s`$ is odd and $`s'=s-1`$, $`s'`$ is even and the string grades for $`Y`$ are even. If $`s'=0`$, then $`s''=0`$ by truncated natural subtraction and the $`Y''`$ string is empty. Otherwise $`s''=s'-1`$ is odd and its string grades are even. Thus $`w`$ is even everywhere. The $`Y'`$ string grades are odd, so $`d(a,l)=0`$ exactly when $`w(a)=0`$ and $`l`$ lies in the image of $`u`$. This gives the range condition, and the support condition follows from the factors of $`B`$. For the Gram condition, $`B_0^*J_WB_0=J_{W_0}`$ and the inverse Gram matrix of $`V'`$ is the graded Gram matrix with parameter $`N^{-1}`$ by [the formula for the inverse Gram matrix of a grading](../assets/grh_j_inv_eq_graded_gram.md). Its transpose restricts to the identity on the base coordinates selected by $`C`$. The Kronecker product therefore gives $`B^*J_LB=J_{W_0}\otimes 1=J_{L_0}`$. Finally, $`J_W`$ pairs only opposite $`w`$-grades by the last required property of $`Z_{\mathsf A}`$, and $`(J_{V'}^{-1})^{\mathsf T}`$ pairs only opposite $`Y'`$-grades by its graded Gram formula. The product Gram matrix consequently pairs only opposite degrees $`d`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L159-L160)

```lean
/-- For a pair D of consecutive lifts, Hom(X', grade-zero part of V⁻ ⊕ V'') as the degree-zero
part of Hom(V', V⁻ ⊕ V''). -/
def ArrowPair.homZeroPart := D.zeroPart.hom Y' (by grind [ArrowPair])
  (by simp [reindex_equiv Y.indexEquiv, reindex_equiv Y''.indexEquiv]; grind [ArrowPair])
```
