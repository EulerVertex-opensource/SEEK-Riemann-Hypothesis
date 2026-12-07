---
type: lemma
title: "Rational unitary normalization of a surviving matrix on positive grades"
status: draft
source:
  kind: note
depends_on: [grh_eq_of_survives, grh_form_adjoint_string_map_mul_string_map, grh_space_witt, grh_map_graded_gram_mul_apply, grh_map_j_inv_mul_map_j, grh_grade_of_string_reversal]
uses_definitions: [grh_survives, grh_space_gamma, grh_agrees_with_t, grh_rat_coord_matrix, grh_to_adele_2, grh_grade_of, grh_grading_shift, grh_rat_embed, grh_string_map, grh_weil_data, grh_space_2, grh_grading_2, grh_graded_gram, grh_unipotent, grh_hom_bicharacter, grh_string_reversal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.exists_agreesWithT"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "92-113"
  statement_hash: "2812fbfb90b5"
  proof_hash: "a6e91c6efda0"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E=(\prod_{v\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and for a matrix $`M`$ over $`E`$ write $`M_{\mathbb A}`$ for its entrywise image under the [diagonal embedding](../definitions/grh_to_adele_2.md) $`E\to\mathbb A_E`$ using those choices. Let $`\iota,\iota',X,X'`$ be finite index sets, let $`\epsilon:\iota\to\{\pm1\}`$ and $`\epsilon':\iota'\to\{\pm1\}`$ be sign functions, and let $`V`$ and $`V'`$ be [spaces](../definitions/grh_space_2.md) over $`E`$ with the indicated indices and signs. Thus each space consists of a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix becomes the diagonal sign matrix at every infinite place and the identity at the finite adeles.

Fix $`s\in\mathbb N`$ and $`N\in E`$. Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with complement indexed by $`X`$ and string of length $`s`$, and let $`Y'`$ be a grading of $`V'`$ with complement indexed by $`X'`$ and string of length $`s'=\max(s-1,0)`$, both for the same $`N`$. Each grading specifies a bijection from its complement indices and its string indices to the space's basis indices, identifies the Gram matrix with the [graded Gram matrix](../definitions/grh_graded_gram.md), and supplies a nonzero conjugation-fixed scalar $`c`$. The common parameter $`N`$ is nonzero and fixed by conjugation. The graded Gram matrix is the identity on the complement, has zero mixed blocks, and pairs each string index with its reverse, with entry $`1`$ except for a middle index paired with itself, where the entry is $`-N`$.

Write $`\mathrm{gr}_Y`$ and $`\mathrm{gr}_{Y'}`$ for the [integer grades](../definitions/grh_grade_of.md) of $`Y`$ and $`Y'`$. A complement index has grade zero and the string index $`a`$ in a string of length $`r`$ has grade $`r-1-2a`$, using zero-based indexing. Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). This is the entrywise adelic image of the matrix that is zero outside the string-to-string block. Within that block, its entry at row $`b`$ and column $`a`$ is zero unless $`b=a`$. At a matching pair the entry over $`E`$ is the product of two factors. The first is $`1`$ if the equivalence “$`s`$ is odd if and only if $`2a+1< s`$” holds, and $`c`$ from $`Y`$ otherwise. The second is $`-N`$ if $`2a+1=s`$, and $`1`$ otherwise.

For every $`\iota'\times\iota`$ adelic matrix $`w`$ that is the entrywise image of a matrix over $`E`$, suppose $`w`$ [survives](../definitions/grh_survives.md) for $`(Y,Y',0)`$. This means that for every $`u`$ in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$, writing $`U=M_V(u)`$ for its [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), if $`U-I`$ raises grades from $`\mathrm{gr}_Y`$ to $`\mathrm{gr}_Y`$ by at least $`2`$ and $`w(U-I)`$ raises grades from $`\mathrm{gr}_Y`$ to the constant target grade zero by at least $`1`$, then $`\beta_{V,V'}(\mathsf TU,\mathsf T)=\beta_{V,V'}(wU,w)`$, where $`\beta_{V,V'}`$ is the [Hom-space bicharacter](../definitions/grh_hom_bicharacter.md). A matrix raises grades by at least $`d`$ when its entry in row $`b`$ and column $`a`$ vanishes whenever the row grade is less than the column grade plus $`d`$. The subgroup $`N_Y`$ consists of the adelic unitary elements for which $`U-I`$ strictly raises grades.

Then there exists $`\delta\in \Gamma_{V'}`$, the image of the rational unitary group under the adelic frame embedding, such that for every $`b\in\iota'`$ and $`a\in\iota`$ with $`\mathrm{gr}_Y(a)>0`$ and $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$,

```math
\bigl(M_{V'}(\delta)\,w\bigr)_{ba}=\mathsf T_{ba}.
```

## Proof

Write $`w=A_{\mathbb A}`$ and $`\mathsf T=B_{\mathbb A}`$ for matrices $`A,B`$ over $`E`$. Let $`P=\{i\in\iota:\mathrm{gr}_Y(i)>0\}`$, and write $`A_P`$ and $`B_P`$ for the restrictions to columns in $`P`$. Put $`J=J_V`$ and $`J'=J_{V'}`$, with adelic images $`J_{\mathbb A}`$ and $`J'_{\mathbb A}`$. For an adelic matrix $`M`$ of the same shape as $`w`$, let $`M^{\#}=J_{\mathbb A}^{-1}M^*J'_{\mathbb A}`$ be its form adjoint, where $`*`$ is conjugate transpose. The graded Gram formula makes $`J`$ invertible, since each row has exactly one nonzero entry, in the column given by string reversal, and the reversal is a permutation. Write $`\mathrm{rev}_Y`$ for this [reversal](../definitions/grh_string_reversal.md) on $`\iota`$, including the fixed complement indices.

We use [the coordinate equality forced by survival](grh_eq_of_survives.md) in the following form. Suppose $`M`$ survives for target weights zero, and take an adelic vector $`v`$ on $`\iota`$ and an index $`k\in\iota`$. The result gives $`(\mathsf T^{\#}\mathsf Tv)_k=(M^{\#}Mv)_k`$ if all three conditions hold: $`v_p=0`$ for $`\mathrm{gr}_Y(p)<\max(1,2+\mathrm{gr}_Y(k))`$, $`(Mv)_b=0`$ for every $`b`$ with $`0\le\max(\mathrm{gr}_Y(k),-1)`$, and $`M_{b,\mathrm{rev}_Y(k)}=0`$ or $`v_q=0`$ for every $`b,q`$ with $`\mathrm{gr}_Y(q)\le0`$. We will use this both for $`M=w`$ and for $`M=\mathsf T`$. For $`\mathsf T`$ the survival condition holds by reflexivity, since both sides of its bicharacter equality are $`\beta_{V,V'}(\mathsf TU,\mathsf T)`$.

First, for any rational matrix whose adelic image $`M`$ survives, its restriction to $`P`$ has trivial kernel over $`E`$. To see this, take a vector in that kernel, extend it by zero to all of $`\iota`$, and embed its entries into the adeles to obtain $`v`$. Matrix multiplication commutes with the embedding, so $`Mv=0`$. Prove $`v_i=0`$ for every $`i\in P`$ by induction in increasing grade on the finite set $`P`$, as in strong induction on an integer weight. Suppose $`i`$ has string index $`a`$, and all entries at strictly lower positive grades have vanished. Because $`\mathrm{gr}_Y(i)=s-1-2a>0`$, the next string index $`a+1`$ exists. Let $`k`$ be its basis index. Then $`\mathrm{gr}_Y(k)=\mathrm{gr}_Y(i)-2`$ and $`\max(1,2+\mathrm{gr}_Y(k))=\mathrm{gr}_Y(i)`$. The first condition of the survival result follows from the induction hypothesis and extension by zero. The second follows from $`Mv=0`$. For the third, $`v_q=0`$ whenever $`\mathrm{gr}_Y(q)\le0`$.

It follows that $`(\mathsf T^{\#}\mathsf Tv)_k=0`$. By [the adjoint products of the string map for consecutive lengths](grh_form_adjoint_string_map_mul_string_map.md), $`\mathsf T^{\#}\mathsf T`$ is the [shift matrix](../definitions/grh_grading_shift.md) $`\mathsf L_Y`$. In row $`k`$ the shift has only the possible contribution from column $`i`$. The defining coefficient at that position is the adelic image of $`c`$ if $`\mathrm{gr}_Y(i)>1`$, and of $`-Nc^2`$ if $`\mathrm{gr}_Y(i)=1`$. Indeed, $`2a+1< s`$ rules out the grade-zero factor in the shift formula, and $`2(a+1)=s`$ holds exactly at grade $`1`$. Both coefficients are nonzero over $`E`$, so their images are units and $`(\mathsf T^{\#}\mathsf Tv)_k=0`$ gives $`v_i=0`$. This completes the induction. The diagonal embedding is injective, so the original kernel vector over $`E`$ is zero. Since a matrix with trivial kernel has a left inverse, applying this to $`w`$ and $`\mathsf T`$ gives left inverses over $`E`$ for $`A_P`$ and $`B_P`$.

Next, let $`i,j\in P`$, take $`v=e_i`$, the coordinate vector at $`i`$, and take $`k=\mathrm{rev}_Y(j)`$. Since [string reversal negates the grade](grh_grade_of_string_reversal.md), $`\mathrm{gr}_Y(k)=-\mathrm{gr}_Y(j)\le-1`$. Thus $`\max(1,2+\mathrm{gr}_Y(k))=1`$, and $`e_i`$ satisfies the first condition of the survival result because $`\mathrm{gr}_Y(i)\ge1`$. The second imposes no vanishing since $`\max(\mathrm{gr}_Y(k),-1)=-1`$. The third holds because $`e_i`$ vanishes on nonpositive grades. With $`M=w`$, the result therefore gives

```math
(\mathsf T^{\#}\mathsf T)_{\mathrm{rev}_Y(j),i}=(w^{\#} w)_{\mathrm{rev}_Y(j),i}.
```

Row $`j`$ of $`J_{\mathbb A}`$ is supported at $`\mathrm{rev}_Y(j)`$ by the graded Gram formula, as expressed by [the entry formula for left multiplication by a mapped graded Gram matrix](grh_map_graded_gram_mul_apply.md). Multiplying the displayed equality by $`(J_{\mathbb A})_{j,\mathrm{rev}_Y(j)}`$ gives equality at $`(j,i)`$ after left multiplication by $`J_{\mathbb A}`$. The adjoint formula reduces these two entries to $`(\mathsf T^*J'_{\mathbb A}\mathsf T)_{ji}`$ and $`(w^*J'_{\mathbb A}w)_{ji}`$. The entrywise embedding commutes with multiplication and conjugate transpose by the ring homomorphism property and since the diagonal embedding commutes with conjugate transpose. Injectivity of the embedding now gives, over $`E`$,

```math
A_P^*J'A_P=B_P^*J'B_P.
```

The two left inverses and this Gram equality are the hypotheses of [Witt's extension theorem for frames](grh_space_witt.md) for $`V'`$. It gives $`h\in U(J')(E)`$ such that $`hA_P=B_P`$. If $`P`$ is empty, the desired entry condition is vacuous and one may take the identity. Otherwise take $`\delta=x_{V'}^{-1}h_{\mathbb A}x_{V'}`$, the image of $`h`$ under the [rational unitary homomorphism](../definitions/grh_rat_embed.md), which belongs to $`\Gamma_{V'}`$ by the definition of that subgroup. The frame conjugation in this homomorphism is undone by passing to rational coordinates, so $`M_{V'}(\delta)=h_{\mathbb A}`$. Therefore $`M_{V'}(\delta)w`$ agrees with $`\mathsf T`$ on every column in $`P`$. This implies the required equality for all rows of grade strictly below the column grade.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L92-L113)

```lean
/-- Let s' = s − 1. If a rational w satisfies `Grading.Survives` (frequency T, target weights 0),
some rational unitary δ of V' makes δw agree with T in negative degree on basis vectors of positive
grade. -/
lemma Grading.exists_agreesWithT : ∀ w ∈ ratMatrices .., Y.Survives Y' 0 w → ∃ δ ∈ V'.Γ,
  Y.AgreesWithT Y' (V'.ratCoordMatrix δ * w) := by
  rintro _ ⟨_, rfl⟩ H
  have L {x} (H : Y.Survives Y' 0 (map x toAdele)) : HasLeftInv (k := univ.filter (0 < Y.gradeOf ·))
      (x.submatrix id (↑)) := .of_ker_le_bot fun u hu ↦
    funext (int_weight_induction (Y.gradeOf ·.1) (by
    simp [reindex_equiv Y.indexEquiv]
    by_contra! ⟨a, l, _⟩
    have e : x.map (↑) *ᵥ toAdele ∘ Finsupp.indicator _ (u ⟨·, ·⟩) = 0 := by
      simp_all [funext_iff, mulVec_apply_eq_sum, ← map_mul, ← map_sum, sum_dite]
    absurd Y.eq_of_survives _ H _ (Y.indexEquiv (.inr ⟨a + 1, by omega⟩))
      (by rw [e]; simp [reindex_equiv Y.indexEquiv]; grind)
    simp [formAdjoint_stringMap_mul_stringMap, ← mulVec_mulVec, e, shift]
    simp [mulVec_apply_eq_sum, reindex_equiv Y.indexEquiv, -mul_dite, ← map_mul,
      ← map_sum]; grind [Y.3]))
  refine (V'.witt (L H) (L fun _ _ _ ↦ rfl) (ext fun k i ↦ toAdele.injective ?_)).elim fun g e ↦
    ⟨_, ⟨g, rfl⟩, fun b a _ _ ↦ by simpa [mul_apply, ratCoordMatrix, ratEmbed,
    stringMap] using! congr(toAdele ($e b ⟨a, by simpa⟩))⟩
  have G {M} := Y.2 ▸ Y.map_gradedGram_mul_apply toAdele (replicateCol _ M) k ()
  simpa [↓← replicateCol_mulVec, formAdjoint, ← Matrix.mul_assoc,
    mul_eq_one_symm V.map_J_inv_mul_map_J, mul_apply, stringMap, ↓mulVec_mulVec] using
    G.trans (G.trans congr(_ * $(Y.eq_of_survives _ H (Pi.single i 1) _))).symm
```
