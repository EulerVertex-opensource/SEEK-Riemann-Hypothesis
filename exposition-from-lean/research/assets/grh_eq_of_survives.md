---
type: lemma
title: "The survival condition forces equality in a coordinate of the adjoint products"
status: draft
source:
  kind: note
depends_on: [lib_adele_ring_self_dual, grh_exists_eichler_map, grh_hom_bicharacter_eq, grh_map_j_inv_mul_map_j, grh_is_hermitian_j, grh_j_inv_eq_graded_gram, grh_map_graded_gram_mul_apply, grh_vec_mul_j_apply, grh_std_add_char_half]
uses_definitions: [grh_survives, grh_grade_of, grh_string_reversal, grh_string_map, grh_std_add_char, grh_to_adele_2, grh_hom_bicharacter, grh_rat_coord_matrix, grh_weil_data, grh_space_2, grh_grading_2, grh_unipotent, grh_graded_gram, grh_eichler_map]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.eq_of_survives"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "43-59"
  statement_hash: "cfce3e456a14"
  proof_hash: "d0b8b3f006e3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring, $`\iota:E\to \mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), and $`\psi_E`$ for its [standard additive character](../definitions/grh_std_add_char.md). Write $`j\in E`$ for the element specified by the Weil datum, and use $`\dagger`$ for conjugate transpose.

Let $`I,I',X`$ be finite index sets and let $`X'`$ be an index set. Take sign functions $`\varepsilon:I\to\mathbb Z^\times`$ and $`\varepsilon':I'\to\mathbb Z^\times`$, [spaces](../definitions/grh_space_2.md) $`V`$ over $`E`$ with index set $`I`$ and signs $`\varepsilon`$ and $`V'`$ with index set $`I'`$ and signs $`\varepsilon'`$, a natural number $`s`$, and $`N\in E`$. Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameter $`N`$, residual index set $`X`$, and string length $`s`$. Let $`Y'`$ be a grading of $`V'`$ with the same parameter $`N`$, residual index set $`X'`$, and string length $`\max(s-1,0)`$.

Write $`\mathrm{gr}_Y`$ for the [grade](../definitions/grh_grade_of.md) and $`\mathrm{rev}_Y`$ for the [string reversal](../definitions/grh_string_reversal.md) of $`Y`$. The grade is zero on $`X`$ and is $`s-1-2a`$ on string index $`a`$. The reversal fixes $`X`$ and sends string index $`a`$ to $`s-1-a`$. Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). It is zero on the residual block and both off-diagonal blocks. Its string block has an entry only where the source and target string indices both equal $`a`$. There the entry is the image in $`\mathbb A_E`$ of the following product. The first factor is $`1`$ if “$`s`$ is odd” and “$`2a+1< s`$” have the same truth value, and is the scalar $`c_Y`$ of $`Y`$ otherwise. The second factor is $`-N`$ if $`2a+1=s`$ and is $`1`$ otherwise.

Let $`J`$ and $`J'`$ be the Gram matrices of $`V`$ and $`V'`$ mapped entrywise to $`\mathbb A_E`$, and let $`S`$ be the entrywise image of the inverse Gram matrix of $`V`$ over $`E`$. For an $`I'\times I`$ matrix $`y`$ over $`\mathbb A_E`$, let $`y^{\#}=Sy^\dagger J'`$ be its form adjoint. For either pair of weight functions $`g_1,g_2`$ on the row and column sets of a matrix $`B`$, say that $`B`$ has degree at least $`d`$ if $`B_{pq}=0`$ whenever $`g_1(p)< g_2(q)+d`$.

Fix $`w\in\mathrm{Mat}_{I'\times I}(\mathbb A_E)`$ and $`D:I'\to\mathbb Z`$. Assume that $`w`$ [survives](../definitions/grh_survives.md) for $`(Y,Y',D)`$. This means that for every $`u`$ in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$, writing $`U=M_V(u)`$ for its [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), if $`U-1`$ has degree at least $`2`$ for $`(\mathrm{gr}_Y,\mathrm{gr}_Y)`$ and $`w(U-1)`$ has degree at least $`1`$ for $`(D,\mathrm{gr}_Y)`$, then $`\beta_{V,V'}(\mathsf TU,\mathsf T)=\beta_{V,V'}(wU,w)`$. Here $`\beta_{V,V'}`$ is the [Hom-space bicharacter](../definitions/grh_hom_bicharacter.md) for $`V,V'`$.

For every $`v\in \mathbb A_E^I`$ and every $`k\in I`$, assume all three conditions below:

- For every $`p\in I`$, if $`\mathrm{gr}_Y(p)<\max(1,2+\mathrm{gr}_Y(k))`$, then $`v_p=0`$.
- For every $`p\in I'`$, if $`D(p)\le\max(\mathrm{gr}_Y(k),-1)`$, then $`(wv)_p=0`$.
- For every $`p\in I'`$ and $`q\in I`$, if $`D(p)+\mathrm{gr}_Y(q)\le0`$, then $`w_{p,\mathrm{rev}_Y(k)}=0`$ or $`v_q=0`$.

Then

```math
\bigl(\mathsf T^{\#}\mathsf T v\bigr)_k=\bigl(w^{\#}wv\bigr)_k.
```

## Proof

Fix $`v,k`$ satisfying the three conditions. Put $`d=\mathrm{gr}_Y(k)`$, $`b=\mathrm{rev}_Y(k)`$, $`m=\max(1,d+2)`$, and $`\jmath=\iota(j)`$. The grade and reversal formulas give $`\mathrm{rev}_Y^2=1`$ and $`\mathrm{gr}_Y(\mathrm{rev}_Y(p))=-\mathrm{gr}_Y(p)`$ for every $`p\in I`$. In each column $`q`$ of $`J`$, only row $`\mathrm{rev}_Y(q)`$ can have a nonzero entry. This follows from the identity block on $`X`$ and the reversal block on the string in the [graded Gram matrix](../definitions/grh_graded_gram.md). The same row and column support holds for $`S`$ by [the formula for the inverse of the Gram matrix of a grading](grh_j_inv_eq_graded_gram.md), which replaces $`N`$ by $`N^{-1}`$ in the graded Gram matrix. The identity $`SJ=1`$ holds because [the adelic image of the inverse Gram matrix is a left inverse](grh_map_j_inv_mul_map_j.md). Over the commutative ring $`\mathbb A_E`$, a square matrix with a left inverse is invertible, by taking determinants and applying the adjugate formula. Thus $`S=J^{-1}`$. Both $`J`$ and $`J'`$ are Hermitian, since [the matrix of a space is Hermitian](grh_is_hermitian_j.md) and the diagonal embedding commutes with conjugate transpose, and therefore $`S`$ is Hermitian as well.

Fix any $`t\in \mathbb A_E`$. Let $`J_V`$ denote the Gram matrix of $`V`$ over $`E`$, and choose the column $`x\in \mathbb A_E^I`$ supported at $`b`$ with

```math
x_b=\overline{\iota\bigl(j^{-1}(J_V^{-1})_{kb}\bigr)t}.
```

Since $`m>\max(0,d)`$, the first vanishing condition ensures that $`v`$ vanishes in grades at most $`\max(0,d)`$. Also, $`x`$ vanishes in every grade other than $`-d`$. Apply [the existence of an adelic Eichler transformation in the unipotent subgroup](grh_exists_eichler_map.md) to $`v,x,d`$. It gives $`u\in N_Y`$ whose rational-coordinate matrix $`U`$ satisfies, by the formula for the [Eichler map](../definitions/grh_eichler_map.md),

```math
U-1=vx^\dagger J-xv^\dagger J-\tau vv^\dagger J,
\qquad \tau=\tfrac12 x^\dagger Jx.
```

The Hermitian property of $`J`$ gives $`\overline\tau=\tau`$. The row $`x^\dagger J`$ is supported only in column $`k`$, and $`(v^\dagger J)_q=\overline{v_{\mathrm{rev}_Y(q)}}J_{\mathrm{rev}_Y(q),q}`$. In particular, a nonzero entry of $`v^\dagger J`$ in column $`q`$ implies $`\mathrm{gr}_Y(q)\le-m`$.

The first term of $`U-1`$ is supported in rows of grade at least $`m`$ and in column $`k`$, so its grade increase is at least $`m-d\ge2`$. The second term is supported in row $`b`$ and in columns of grade at most $`-m`$, so its increase is also at least $`m-d`$. The third term has increase at least $`2m\ge2`$. Hence $`U-1`$ has degree at least $`2`$ for $`(\mathrm{gr}_Y,\mathrm{gr}_Y)`$.

On multiplying by $`w`$, the first term becomes $`(wv)x^\dagger J`$. At any nonzero entry in row $`p`$, the second vanishing condition gives $`D(p)>\max(d,-1)`$, and the column is $`k`$. Thus $`D(p)-\mathrm{gr}_Y(k)\ge1`$. In the second term, a nonzero entry in row $`p`$ and column $`q`$ requires both $`w_{p,b}\ne0`$ and $`v_{\mathrm{rev}_Y(q)}\ne0`$. The third vanishing condition then gives $`D(p)+\mathrm{gr}_Y(\mathrm{rev}_Y(q))>0`$, or $`D(p)-\mathrm{gr}_Y(q)\ge1`$. In the last term, a nonzero entry requires $`(wv)_p\ne0`$ and $`(v^\dagger J)_q\ne0`$, which give $`D(p)\ge0`$ and $`\mathrm{gr}_Y(q)\le-m\le-1`$. This proves the degree bound for $`w(U-1)`$ and allows us to apply survival to $`u`$. We obtain $`\beta_{V,V'}(\mathsf TU,\mathsf T)=\beta_{V,V'}(wU,w)`$.

For any $`I'\times I`$ matrix $`y`$ over $`\mathbb A_E`$, write $`C=y^\dagger J'y`$ and $`z=\jmath x^\dagger Cv`$. We claim that $`\beta_{V,V'}(yU,y)=\psi_E(z)`$, identifying the unit circle with its image in $`\mathbb C`$. By the [trace formula for the Hom bicharacter](grh_hom_bicharacter_eq.md), the argument of $`\psi_E`$ on the left is $`\tfrac{\jmath}{2}\mathrm{tr}(SCU)`$. The Eichler formula, cyclicity of trace, and $`JS=1`$ give

```math
\mathrm{tr}(SCU)=\mathrm{tr}(SC)+x^\dagger Cv-v^\dagger Cx-\tau v^\dagger Cv.
```

Indeed, the trace of $`SCa c^\dagger J`$ is $`c^\dagger JSCa=c^\dagger Ca`$ for any columns $`a,c`$. Since $`C`$ and $`S`$ are Hermitian, $`\overline{\mathrm{tr}(SC)}=\mathrm{tr}(CS)=\mathrm{tr}(SC)`$. The scalar $`\tau v^\dagger Cv`$ is also fixed by conjugation. Now $`\overline\jmath=-\jmath`$, since $`\overline j=-j`$ for the Weil datum and the diagonal embedding commutes with CM conjugation. Thus the contributions of $`\mathrm{tr}(SC)`$ and $`-\tau v^\dagger Cv`$ after multiplication by $`\jmath/2`$ are anti-invariant under conjugation. The averaging identity for the standard additive character says $`\psi_E(a)=\psi_E((a+\overline a)/2)`$, so each of those two contributions has character value $`1`$. The remaining contribution is $`(z+\overline z)/2`$, because $`v^\dagger Cx=\overline{x^\dagger Cv}`$. Its character value is $`\psi_E(z)`$ by the same identity. This proves the claim.

The Weil datum gives $`j`$ positive imaginary part at every infinite place, so $`j\ne0`$. Using the choice of $`x_b`$ and the fact that row $`k`$ of $`S`$ is supported in column $`b`$, we get

```math
\jmath x^\dagger Cv=tS_{kb}(Cv)_b=t(SCv)_k=t(y^{\#} yv)_k.
```

Apply the character formula first with $`y=\mathsf T`$ and then with $`y=w`$. The equality from survival and the additive-character law give

```math
\psi_E\!\left(t\bigl((\mathsf T^{\#}\mathsf T v)_k-(w^{\#}wv)_k\bigr)\right)=1.
```

This holds for every $`t\in \mathbb A_E`$. The [nondegeneracy of the standard additive character pairing](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md) forces the coordinate difference to vanish, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L43-L59)

```lean
lemma Grading.eq_of_survives {w D} (H : Y.Survives Y' D w) v k (h : (∀ p,
  Y.gradeOf p < 1 ⊔ (2 + Y.gradeOf k) → v p = 0) ∧ (∀ p, D p ≤ Y.gradeOf k ⊔ -1 → (w *ᵥ v) p = 0) ∧
  ∀ p q, D p + Y.gradeOf q ≤ 0 → w p (Y.stringReversal k) = 0 ∨ v q = 0 := by simp; grind) :
  ((V.formAdjoint V' (Y.stringMap Y') * Y.stringMap Y') *ᵥ v) k = ((V.formAdjoint V'
  w * w) *ᵥ v) k := sub_eq_zero.1 (eq_zero_of_forall_stdAddChar_eq_one
  fun t ↦ let x := Pi.single (Y.stringReversal k) (star (↑(j⁻¹ * V.J⁻¹ k (Y.stringReversal k)) *
    t)); (Y.exists_eichlerMap v x (Y.gradeOf k)).elim fun u ⟨hu, e⟩ ↦ by
    have b y : stdAddChar E (toAdele j * star x ⬝ᵥ (yᴴ * V'.J.map toAdele * y) *ᵥ v) =
      V.homBicharacter V' (y * V.ratCoordMatrix u)
      y := by rw [← stdAddChar_half, homBicharacter_eq, eq_comm,
      ← stdAddChar_half]; congr 3; simp [e, formAdjoint, ← dotProduct_mulVec, dotProduct_comm _
      (_ ᵥ* _), ← Matrix.mul_assoc, mul_eq_one_symm V.map_J_inv_mul_map_J, (isHermitian_J
      _).eq, ← trace_conjTranspose, conjTranspose_nonsing_inv, trace_mul_comm _ (map _ _)]; grind
    simpa [↓← b, x, AddChar.map_sub_eq_div, div_eq_one, Circle.ext_iff, ← mul_assoc, ← map_mul,
      formAdjoint, Y.J_inv_eq_gradedGram, ↓map_gradedGram_mul_apply, mulVec_apply_eq_sum, mul_sum,
      mul_comm t (toAdele _)] using
      H u hu (by simp [e, Y.vecMul_J_apply, vecMulVec_apply, x, -single_vecMul]; grind))
```
