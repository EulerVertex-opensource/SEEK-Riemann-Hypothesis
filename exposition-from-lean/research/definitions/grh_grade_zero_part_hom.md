---
type: definition
title: "The weight-zero part of a Hom space for an even string"
status: draft
depends_on: [grh_grade_zero_part, grh_space_hom, grh_std_space_2, grh_grade_of, grh_graded_gram, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GradeZeroPart.hom"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "118-122"
  statement_hash: "8d1e2de82314"
  proof_hash: "1f751deee6ea"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota,\iota',\iota'',X'`$ be finite index sets, and let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) over $`E`$ indexed by $`\iota,\iota',\iota''`$, with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ valued in $`\mathbb Z^\times=\{\pm1\}`$, respectively. Such a space on an index set $`I`$ with sign function $`\eta`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^{\mathrm H} J_{\mathbb A}x`$ is $`\mathrm{diag}(\eta)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is obtained by applying the diagonal adelic embedding entrywise and $`^{\mathrm H}`$ denotes conjugate transpose. For two such spaces $`S,T`$, write $`\mathrm{Hom}(S,T)`$ for the [Hermitian Hom space](grh_space_hom.md), whose indices are ordered target first, then source. Its sign function is the product of the two signs, its Gram matrix is $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, and its adelic frame is $`x_T\otimes(x_S^{-1})^{\mathsf T}`$. The [standard space](grh_std_space_2.md) $`I_{X'}`$ has all signs $`+1`$ and both matrices equal to the identity.

Let $`s'\in\mathbb N`$, $`N\in E`$, and let $`Y'`$ be a [grading](grh_grading_2.md) of $`V'`$ with parameters $`N,X',s'`$. Its data are a bijection $`e_{Y'}\colon X'\sqcup\{0,\ldots,s'-1\}\to\iota'`$, the equality of $`J_{V'}`$ with the following matrix in the coordinates given by $`e_{Y'}`$, the conditions $`N\ne0`$ and $`\overline N=N`$, and an element $`c\in E`$ with $`c\ne0`$ and $`\overline c=c`$. The matrix is the identity on $`X'`$, with zero mixed blocks. On the string $`\{0,\ldots,s'-1\}`$, its $`(a,b)`$ entry is zero unless $`a+b=s'-1`$, in which case it is $`-N`$ if $`a=b`$ and $`1`$ otherwise. Write $`d=\mathrm{gr}_{Y'}\colon\iota'\to\mathbb Z`$ for the [grade function](grh_grade_of.md). Its value is $`0`$ on $`e_{Y'}(X')`$ and $`s'-1-2k`$ at $`e_{Y'}(k)`$ for a string position $`k`$, with the arithmetic performed in $`\mathbb Z`$. The string is empty when $`s'=0`$.

Let $`w\colon\iota\to\mathbb Z`$ and let $`Z`$ be a [weight-zero part](grh_grade_zero_part.md) of $`(V,w)`$ modelled on $`V''`$. Thus $`Z`$ gives an injection $`j_Z\colon\iota''\hookrightarrow\iota`$ with image $`\{i:w(i)=0\}`$ and a matrix $`A=A_Z`$ over $`E`$ with rows indexed by $`\iota`$ and columns by $`\iota''`$. The matrix satisfies $`A_{ia}=0`$ if $`w(i)\ne0`$ and $`A^{\mathrm H} J_V A=J_{V''}`$. It is further required of $`Z`$ that $`w(i)+w(k)=0`$ whenever $`(J_V)_{ik}\ne0`$. Assume $`s'`$ is even and $`w(i)`$ is even for every $`i\in\iota`$.

Set $`L=\mathrm{Hom}(V',V)`$, $`L_0=\mathrm{Hom}(I_{X'},V'')`$, and $`W(i,b)=w(i)-d(b)`$ on $`\iota\times\iota'`$. We write $`\mathrm{Hom}(Y',Z)`$ for the weight-zero part of $`(L,W)`$ modelled on $`L_0`$ with the following data and properties.

1. The index embedding sends $`(a,x)\in\iota''\times X'`$ to $`(j_Z(a),t(x))`$, where $`t=e_{Y'}|_{X'}\colon X'\hookrightarrow\iota'`$.
2. Its image consists exactly of the indices $`(i,b)`$ with $`W(i,b)=0`$. The string grades are odd because $`s'`$ is even, so $`d(b)=w(i)`$ forces $`b`$ to lie in the image of $`t`$ and then forces $`w(i)=0`$.
3. The inclusion matrix is $`M=A\otimes C`$, where $`C=P_t`$ is the matrix of the map $`t`$, whose $`x`$-th column is the standard basis vector at $`t(x)`$. In entries,

   $`\displaystyle M_{(i,b),(a,x)}=A_{ia}\,\delta_{b,t(x)}.`$

4. For every row $`(i,b)`$ and column $`(a,x)`$, $`W(i,b)\ne0`$ implies $`M_{(i,b),(a,x)}=0`$. A nonzero entry requires both $`w(i)=0`$ and $`b=t(x)`$, which gives $`d(b)=0`$.
5. The Gram identity is $`M^{\mathrm H} J_L M=J_{L_0}`$. By [the formula for the inverse Gram matrix of a grading](../assets/grh_j_inv_eq_graded_gram.md), $`J_{V'}^{-1}`$ is the same reindexed block matrix with parameter $`N^{-1}`$, so $`C^{\mathrm H}(J_{V'}^{-1})^{\mathsf T}C=I_{X'}`$. The Kronecker product gives $`M^{\mathrm H} J_L M=(A^{\mathrm H} J_V A)\otimes I_{X'}=J_{V''}\otimes I_{X'}=J_{L_0}`$.
6. For every pair of ambient indices $`(i,b),(k,b')`$, a nonzero entry $`(J_L)_{(i,b),(k,b')}`$ implies $`W(i,b)+W(k,b')=0`$. Indeed, a nonzero entry requires nonzero entries in both Gram factors. The $`V`$ factor forces $`w(i)+w(k)=0`$ by the corresponding property of $`Z`$. The inverse-transpose factor pairs two indices in the $`X'`$ block, where both grades are zero, or two string positions summing to $`s'-1`$, where the two grades also sum to zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L118-L122)

```lean
/-- If V'' is the weight-zero part of V, all weights even, and Y' has a string of even length,
then Hom(X', V'') is the weight-zero part of Hom(V', V). -/
def GradeZeroPart.hom (Z : GradeZeroPart V V'' w) (hs' : Even s') (hw : ∀ i, Even (w i)) :
    GradeZeroPart (V'.hom V) ((stdSpace E X').hom V'') fun r ↦ w r.1 - Y'.gradeOf r.2 := by
  use Z.index.prodMap (.trans .inl Y'.indexEquiv.toEmbedding), ?_, Z.incl ⊗ₖ inclMatrix E
    (Y'.indexEquiv ∘ .inl) <;> simp [gram_incl, hom_J, Y'.J_inv_eq_gradedGram] <;> simp [gradedGram,
    reindex_equiv Y'.indexEquiv] <;> grind [incl_eq_zero, GradeZeroPart]
```
