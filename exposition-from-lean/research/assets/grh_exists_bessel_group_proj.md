---
type: lemma
title: "Continuous projection of the adelic Bessel group onto the definite unitary factor"
status: draft
source:
  kind: note
depends_on: [grh_mem_gamma_iff_rat_coord_matrix, grh_mem_bessel_group_iff, grh_rat_coord_matrix_incl_x, grh_is_embedding_rat_coord_matrix, grh_mem_unipotent]
uses_definitions: [grh_bessel_group, grh_unipotent, grh_rat_bessel, grh_std_space_2, grh_to_unitary, grh_u_of, grh_rat_coord_matrix, grh_to_rat_coords, grh_g_mat, grh_graded_gram, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.exists_besselGroup_proj"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "108-118"
  statement_hash: "e29f443a08d6"
  proof_hash: "17b5b66e2d83"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\mathbb A_E`$ for its adele ring and $`\mathbb A_{E,f}`$ for its finite adele ring. Let $`\iota`$ be a finite index set, let $`X`$ be an index set, let $`s\in\mathbb N`$, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and let $`N\in E`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`\varepsilon`$ on $`\iota`$. Thus $`J`$ is a matrix over $`E`$, $`x\in\mathrm{GL}_\iota(\mathbb A_E)`$, and $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite adeles. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, and $`*`$ denotes conjugate transpose.

Let $`Y`$ be a grading of $`V`$ with parameters $`N,X,s`$. It consists of a bijection $`e\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$, the equality of $`J`$ in these coordinates with the [graded Gram matrix](../definitions/grh_graded_gram.md) $`\mathrm{diag}(I_X,H)`$, the conditions $`N\ne 0`$ and $`\overline N=N`$, and a scalar $`c\in E`$ with $`c\ne 0`$ and $`\overline c=c`$. Here $`I_X`$ is the identity matrix on $`X`$, and $`H_{ab}`$ is zero unless $`a+b=s-1`$, in which case it is $`1`$ for $`a\ne b`$ and $`-N`$ for $`a=b`$. Equip $`X`$ with a finite enumeration.

Write $`G_\varepsilon`$ for the product of the complex unitary groups of $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the unitary group of the identity on $`\iota`$ over $`\mathbb A_{E,f}`$. Let $`G_X`$ be the corresponding group for the all-positive signs on $`X`$. For $`g\in G_\varepsilon`$, write $`M(g)`$ for the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md) $`M_V(g)=xgx^{-1}`$, reindexed by $`e`$ in both variables. Give indices in $`X`$ grade $`0`$ and string indices $`a\in\{0,\ldots,s-1\}`$ grade $`s-1-2a`$ in $`\mathbb Z`$. The [Bessel subgroup](../definitions/grh_bessel_group.md) $`B_Y`$ consists of those $`g\in G_\varepsilon`$ for which $`M(g)_{ij}=\delta_{ij}`$ whenever the row grade is at most the column grade and at least one of $`i,j`$ is a string index. The [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$ consists of those $`g`$ for which $`M(g)-I`$ strictly raises grades. Let $`B_Y(E)=B_Y\cap\Gamma_V`$ be the [rational Bessel subgroup](../definitions/grh_rat_bessel.md), where $`\Gamma_V`$ is the image of the rational unitary group of $`J`$ under the diagonal adelic embedding followed by conjugation by $`x^{-1}`$. Let $`\Gamma_X`$ be the rational subgroup of the [standard definite space](../definitions/grh_std_space_2.md) on $`X`$, whose Gram matrix and adelic point are both the identity. Write $`i_Y\colon G_X\to G_\varepsilon`$ for the inclusion of the definite factor, given in the reindexed rational coordinates by $`\mathrm{diag}(a,I_s)`$ on an element $`a\in G_X`$, where $`I_s`$ is the identity matrix on $`\{0,\ldots,s-1\}`$, and regard its values as lying in $`B_Y`$ when applying $`p`$.

There exists a continuous group homomorphism $`p\colon B_Y\to G_X`$ satisfying all four conditions

```math
\begin{aligned}
&\forall r\in B_Y,\quad r\,i_Y(p(r))^{-1}\in N_Y,\\
&\forall a\in G_X,\quad p(i_Y(a))=a,\\
&\forall r\in B_Y,\quad r\in N_Y\ \Longleftrightarrow\ p(r)=1,\\
&\forall r\in B_Y,\quad r\in B_Y(E)\ \Longrightarrow\ p(r)\in\Gamma_X.
\end{aligned}
```

## Proof

Work over $`\mathbb A_E`$ in the reindexed rational coordinates. By the [change to rational coordinates](../definitions/grh_to_rat_coords.md) and the Gram identity of $`V`$, every $`M(r)`$ preserves $`D=\mathrm{diag}(I_X,H_{\mathbb A})`$, where $`H_{\mathbb A}`$ is the adelic image of $`H`$. By the [matrix-entry criterion for membership in the Bessel subgroup](grh_mem_bessel_group_iff.md), every $`M(r)`$ with $`r\in B_Y`$ has zero entries whenever the row grade is strictly less than the column grade. At equal grades its entries agree with the identity except possibly in the $`X\times X`$ block.

For $`r\in B_Y`$, let $`A(r)=M(r)_{XX}`$ and let $`C(r)`$ be the block with string rows and $`X`$ columns. Every row of $`C(r)`$ of grade at most zero vanishes. If $`H_{ab}\ne 0`$, the two string grades sum to zero because $`a+b=s-1`$. Hence the restriction of $`H_{\mathbb A}`$ to pairs of strictly positive grades is zero. In each entry of $`C(r)^*H_{\mathbb A}C(r)`$, a term with either string grade at most zero vanishes by the support of $`C(r)`$, and a term with both grades positive vanishes by the support of $`H_{\mathbb A}`$. The $`X\times X`$ block of $`M(r)^*D M(r)=D`$ therefore gives

```math
A(r)^*A(r)+C(r)^*H_{\mathbb A}C(r)=I_X,\qquad A(r)^*A(r)=I_X.
```

Since $`I_X`$ is invertible, $`A(r)`$ [defines an element](../definitions/grh_u_of.md) of the unitary group of the identity form over $`\mathbb A_E`$. Define $`p(r)`$ by applying to this element the inverse of the [identification](../definitions/grh_to_unitary.md) of $`G_X`$ with the adelic unitary group for the all-positive signs. Its adelic matrix is $`A(r)`$.

The map $`g\mapsto M(g)`$ preserves products because $`M_V`$ is a monoid homomorphism and reindexing both matrix indices by the same bijection preserves multiplication. For $`r,t\in B_Y`$ and $`i,j\in X`$, a summand $`M(r)_{ik}M(t)_{kj}`$ with a string index $`k`$ vanishes. Indeed, if $`k`$ has grade at least zero, the first factor is zero by the Bessel condition, and if $`k`$ has grade at most zero, the second factor is zero by the same condition. Thus $`A(rt)=A(r)A(t)`$, and $`A(1)=I_X`$. The [adelic matrix](../definitions/grh_g_mat.md) determines the element of $`G_X`$ by this identification and the faithful inclusion of the corresponding unitary group into matrices. This proves that $`p`$ is a group homomorphism. The map $`r\mapsto A(r)`$ is continuous because the [rational-coordinate matrix map is a topological embedding](grh_is_embedding_rat_coord_matrix.md), hence continuous, and reindexing and block extraction are continuous in the product topology on matrix entries. By the criterion for continuity of maps into the adelic unitary group via matrix entries, $`p`$ is continuous.

For $`a\in G_X`$, the definite factor maps into the Bessel subgroup, so $`i_Y(a)\in B_Y`$, and [the formula for the rational-coordinate matrix](grh_rat_coord_matrix_incl_x.md) of $`i_Y(a)`$ gives its reindexed matrix as the block diagonal sum of the adelic matrix of $`a`$ and the string identity. Taking the $`X\times X`$ block yields $`p(i_Y(a))=a`$. The same block formula and multiplicativity give

```math
M\bigl(r\,i_Y(p(r))^{-1}\bigr)=M(r)\mathrm{diag}\bigl(A(r)^{-1},I_s\bigr).
```

The string columns stay unchanged, so their entries of row grade at most the column grade still agree with the identity. In the $`X`$ columns the $`X`$ block becomes $`I_X`$, and each string row of grade at most zero remains zero because its entries in the original $`X`$ columns were all zero. The resulting matrix agrees with the identity at every entry whose row grade is at most its column grade. By [the characterization of membership](grh_mem_unipotent.md) in $`N_Y`$ by degree in rational coordinates, this is exactly membership in $`N_Y`$. If $`p(r)=1`$, this gives $`r\in N_Y`$. Conversely, membership in $`N_Y`$ forces the grade-zero $`X\times X`$ block to be $`I_X`$, which gives $`p(r)=1`$.

Finally, if $`r\in B_Y(E)`$, then $`r\in\Gamma_V`$. By the [entrywise criterion for membership in the rational unitary subgroup](grh_mem_gamma_iff_rat_coord_matrix.md), every entry of its rational-coordinate matrix lies in the image of $`E\to\mathbb A_E`$. The entries of $`A(r)`$ lie in the same image. Since the adelic point of the standard definite space on $`X`$ is the identity, $`A(r)`$ is the rational-coordinate matrix of $`p(r)`$ for that space. Applying the same rationality criterion to this space yields $`p(r)\in\Gamma_X`$. All block and entrywise arguments apply to empty index sets as well.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L108-L118)

```lean
lemma Grading.exists_besselGroup_proj : ∃ p : Y.besselGroup →* _, Continuous p ∧
  (∀ r, r * (Y.inclX (p r))⁻¹ ∈ Y.unipotent) ∧ (∀ a, p ⟨_, Y.inclX_mem_besselGroup a⟩ = a) ∧
  (∀ r, ↑r ∈ Y.unipotent ↔ p r = 1) ∧ ∀ r, r.1 ∈ Y.ratBessel → p r ∈ (stdSpace ..).Γ := by
  refine ⟨.mk' (fun r ↦ G.toUnitary.symm
    (U.of ?_ (toBlocks₁₁ ((V.ratCoordMatrix r).onFun Y.indexEquiv)) (flip .trans (congr(toBlocks₁₁
    ($((V.toRatCoords r).2).onFun Y.indexEquiv)).trans ?_) (r.rec ?_)))) ?_, G.continuous_iff.2 ?_,
    .symm ⟨?h, fun _ ↦ ((?h.2.1 _).2 ((MonoidHom.div_mem_ker_iff _).2 (?h.1 _).symm) :)⟩⟩ <;>
    simp +contextual [G.mat, gradedGram, entrywise, Space.mem_Gamma_iff_ratCoordMatrix,
    reindex_equiv Y.indexEquiv, ← (stdSpace ..).isEmbedding_ratCoordMatrix.2.eq_iff,
    mem_besselGroup_iff, Y.2, ratCoordMatrix_inclX, toBlocks₁₁] <;>
    first | fun_prop | simp [Space.ratCoordMatrix]; grind -funext [star_zero, sum_eq_zero]
```
