---
type: lemma
title: "Adjoint products of the string map for consecutive lengths"
status: draft
source:
  kind: note
depends_on: [grh_form_adjoint_apply]
uses_definitions: [grh_string_map, grh_grading_shift, grh_to_adele_2, grh_graded_gram, grh_string_reversal, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.formAdjoint_stringMap_mul_stringMap"
  module: "Lib.Weil.Periods.DegreeOfT"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeOfT.lean"
  lines: "37-43"
  statement_hash: "e5b3b3a7816e"
  proof_hash: "48874eeeccd6"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n',X,X'`$ be finite index sets, let $`s\in\mathbb N`$, let $`\varepsilon:n\to\mathbb Z^\times`$ and $`\varepsilon':n'\to\mathbb Z^\times`$, and let $`N\in E`$. Let $`V`$ and $`V'`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index sets and signs $`(n,\varepsilon)`$ and $`(n',\varepsilon')`$, respectively. Each such space consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ for which $`x^{\mathrm H}J_{\mathbb A}x`$ is diagonal with the specified signs at each infinite place and is the identity at the finite places. Here $`J_{\mathbb A}`$ is obtained by applying the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$ entrywise.

Let $`Y`$ be a grading of $`V`$ with parameter $`N`$, complementary index set $`X`$, and string length $`s`$. Let $`Y'`$ be a grading of $`V'`$ with the same parameter $`N`$, complementary index set $`X'`$, and string length $`m=\max(s-1,0)`$. A grading of length $`L`$ identifies the space's index set with the disjoint union of its complementary index set and $`\{0,\ldots,L-1\}`$. Its Gram matrix in these coordinates is the [graded Gram matrix](../definitions/grh_graded_gram.md): the identity on the complement, with zero mixed blocks. The string entry in row $`k`$ and column $`i`$ is zero unless $`i=L-1-k`$, in which case it is $`q_L(k)`$, where $`q_L(k)=-N`$ if $`2k+1=L`$ and $`q_L(k)=1`$ otherwise. The grading also requires $`N\ne0`$ and $`\overline N=N`$ and carries a constant $`c`$ satisfying $`c\ne0`$ and $`\overline c=c`$. Write $`c`$ and $`c'`$ for the constants of $`Y`$ and $`Y'`$.

Let $`T=\mathsf T_{Y,Y'}\in\mathrm{Mat}_{n'\times n}(\mathbb A_E)`$ be the [string map](../definitions/grh_string_map.md). In the grading coordinates, $`T`$ annihilates the complementary basis vectors and sends the source string vector $`e_j`$ to $`\iota(t_j)f_j`$ for $`j< m`$, where $`f_j`$ is the target string vector. It sends $`e_j`$ to zero for $`j\ge m`$. The coefficient $`t_j`$ is the product of two factors. The first is $`1`$ if the assertions “$`s`$ is odd” and “$`2j+1< s`$” have the same truth value, and $`c`$ otherwise. The second is $`-N`$ if $`2j+1=s`$, and $`1`$ otherwise.

For either grading $`Z`$, with length $`L`$ and constant $`d`$, let $`\mathsf L_Z`$ be its [adelic shift matrix](../definitions/grh_grading_shift.md). It annihilates the complement and sends the string vector of index $`j`$ to the vector of index $`j+1`$ multiplied by the diagonal image of the coefficient below, with zero image when $`j+1\ge L`$.

```math
\begin{cases}
-Nd,&2j+1=L,\\
-Nd^2,&2(j+1)=L,\\
d,&\text{otherwise}.
\end{cases}
```

Let $`T^{\#}=(J^{-1})_{\mathbb A}T^{\mathrm H}J'_{\mathbb A}`$ be the form adjoint, where $`J`$ and $`J'`$ are the Gram matrices of $`V`$ and $`V'`$. Then

```math
T^{\#} T=\mathsf L_Y\quad\text{and}\quad\bigl(c'=c\ \Longrightarrow\ TT^{\#}=\mathsf L_{Y'}\bigr).
```

## Proof

If $`s=0`$ or $`s=1`$, then $`m=0`$. The string map is zero, and both shifts are zero because neither string has a pair of consecutive indices. The displayed formula for the form adjoint gives $`T^{\#}=0`$, proving both equalities in these cases.

Suppose $`s\ge2`$, so $`m=s-1`$. Use the basis identifications furnished by the two gradings. Write $`r_L(k)=L-1-k`$ for [reversal](../definitions/grh_string_reversal.md) on a string of length $`L`$. The [entrywise formula for the form adjoint in graded coordinates](grh_form_adjoint_apply.md) computes each adjoint entry by conjugating the entry of $`T`$ at the reversed indices and multiplying by the corresponding source inverse Gram and target Gram entries. The source inverse Gram factor at a string index $`i`$ is $`\iota(q_s(i)^{-1})`$. Indeed, this formula uses the graded Gram matrix with parameter $`N^{-1}`$, whose factor at a reversal-fixed index is $`-N^{-1}=(-N)^{-1}`$ and whose other reversal factors are $`1`$. The target Gram factor at index $`j`$ is $`\iota(q_m(j))`$. Reversal fixes the complementary indices, so the zero mixed and complementary blocks of $`T`$ imply that $`T^{\#}`$ has zero mixed and complementary blocks as well.

For $`0\le j< m`$, put $`u=r_m(j)=s-2-j`$. The only possible nonzero entry in the adjoint column for $`f_j`$ comes from the entry of $`T`$ taking $`e_u`$ to $`f_u`$. Its adjoint row is indexed by $`r_s(u)=j+1`$. The coefficient $`t_u`$ is fixed by the involution because it is a product of factors from $`1,c,-N`$, and since the diagonal embedding commutes with CM conjugation, the same holds for its diagonal image. Thus

```math
T^{\#} f_j=\iota\!\left(t_u\frac{q_m(j)}{q_s(j+1)}\right)e_{j+1}.
```

All denominators here are nonzero since $`N\ne0`$. The ring homomorphism property of $`\iota`$ now gives the coefficient of $`e_{j+1}`$ in $`T^{\#} T e_j`$ as the image of $`t_jt_u q_m(j)/q_s(j+1)`$ for $`0\le j< m`$. The product kills the complement and $`e_{s-1}`$. For $`0\le j< m-1`$, the coefficient of $`f_{j+1}`$ in $`TT^{\#} f_j`$ is the image of $`t_{j+1}t_u q_m(j)/q_s(j+1)`$. This product kills the complement and $`f_{m-1}`$. These are all the entries to compare.

If $`s=2h+1`$, then $`m=2h`$, and the defining tests for $`t_i`$ give $`1`$ for $`i< h`$, $`-Nc`$ for $`i=h`$, and $`c`$ for $`i>h`$. Also $`q_m(j)=1`$, and $`q_s(j+1)=-N`$ exactly at $`j=h-1`$. In the first product, $`j+u=2h-1`$. One index is below $`h`$ and the other is at least $`h`$. The latter equals $`h`$ exactly when $`j=h-1`$ or $`j=h`$. Thus $`t_jt_u=-Nc`$ at those two indices and equals $`c`$ elsewhere. Division by $`q_s(j+1)`$ cancels the factor $`-N`$ at $`j=h-1`$, leaving $`-Nc`$ at $`j=h`$ and $`c`$ elsewhere. This is the shift for length $`2h+1`$, whose exceptional condition is $`2j+1=2h+1`$.

For the second product with $`s=2h+1`$, the indices satisfy $`(j+1)+u=2h`$. At $`j=h-1`$ both equal $`h`$, so the coefficient before applying $`\iota`$ is $`(-Nc)^2/(-N)=-Nc^2`$. At every other index one is below $`h`$ and one is above $`h`$, so the coefficient is $`c`$. Under $`c'=c`$, this is the shift for length $`2h`$, whose exceptional condition is $`2(j+1)=2h`$.

If $`s=2h`$, then $`m=2h-1`$, and the defining tests give $`t_i=c`$ for $`i< h`$ and $`t_i=1`$ for $`i\ge h`$. Now $`q_s(j+1)=1`$, and $`q_m(j)=-N`$ exactly at $`j=h-1`$. In the first product, $`j+u=2h-2`$. At $`j=h-1`$ both indices equal $`h-1`$, giving the coefficient $`-Nc^2`$. At every other index one is below $`h`$ and one is at least $`h`$, giving $`c`$. This is the shift for length $`2h`$, with exceptional condition $`2(j+1)=2h`$.

For the second product with $`s=2h`$, the relation $`(j+1)+u=2h-1`$ forces one index below $`h`$ and one at least $`h`$, giving $`t_{j+1}t_u=c`$ throughout the range $`0\le j< m-1`$. The target Gram factor gives $`-Nc`$ when $`j=h-1`$ lies in that range, and the coefficient is $`c`$ elsewhere. Under $`c'=c`$, this is the shift for length $`2h-1`$, with exceptional condition $`2j+1=2h-1`$. The comparison also covers an empty range of adjacent target indices, since both maps then vanish on the entire target string. The basis computations establish both adelic matrix identities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeOfT.lean#L37-L43)

```lean
/-- For s' = s − 1, 𝖳*𝖳 is the shift `Grading.shift` of Y (X ↦ 0, e_i ↦ c·e_{i+1}, times −N at grade
0 and −Nc at grade 1); if Y, Y' have the same c, 𝖳𝖳* is the shift of Y'. -/
lemma Grading.formAdjoint_stringMap_mul_stringMap : V.formAdjoint V' (Y.stringMap Y') * Y.stringMap
  Y' = Y.shift ∧ (Y'.c = Y.c → Y.stringMap Y' * V.formAdjoint V' (Y.stringMap Y') =
  Y'.shift) := by
  cases s <;> simp [reindex_equiv Y.indexEquiv, reindex_equiv Y'.indexEquiv, Fin.sum_univ_castSucc,
    shift, ne_of_lt, apply_ite toAdele, Fin.forall_fin_succ', Fin.val_inj]
  simp [Y.formAdjoint_apply Y', apply_ite star, gradedGram, stringReversal]
  grind -etaStruct (splits := 20) [Y.3]
```
