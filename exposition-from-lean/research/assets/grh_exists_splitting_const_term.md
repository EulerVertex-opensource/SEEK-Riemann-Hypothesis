---
type: lemma
title: "Splitting the Hom space along positive degrees and identifying the constant term"
status: draft
source:
  kind: note
depends_on: [grh_j_inv_eq_graded_gram, grh_x_inv_mul_vec_mat_to_vec, grh_k_adelic_mul_vec, lib_adele_fundamental_domain_volume, grh_exists_splitting, grh_is_unit_j, grh_zero_term_apply, grh_is_theta_functional_raw_theta]
uses_definitions: [grh_space_hom, grh_map_degree, grh_grading_const_term, grh_hom_heis_op, grh_graded_gram, grh_string_reversal, grh_mat_to_vec, grh_vec_to_mat, grh_weil_data, grh_space_2, grh_grading_2, grh_grade_of, grh_splitting, grh_space_theta, grh_k_adelic, grh_raw_theta, grh_hom_at_point, grh_incl_matrix, grh_heis_rep, grh_space_rat_vectors, grh_adelic_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.exists_splitting_constTerm"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "160-174"
  statement_hash: "241da2967981"
  proof_hash: "00b88192380a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring. Let $`\iota,\iota',X,X'`$ be index sets, with $`\iota,\iota',X`$ finite. Take sign functions $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon':\iota'\to\mathbb Z^\times`$, and let $`V`$ and $`V'`$ be [spaces](../definitions/grh_space_2.md) with adelic frames and these respective index sets and signs. Fix $`s\in\mathbb N`$, $`N\in E`$, [gradings](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ of $`V'`$ with parameters $`(N,X',\max(s-1,0))`$, and a function $`d:\iota'\to\mathbb Z`$. Suppose

```math
d(\mathrm{rev}_{Y'}(b))=-d(b)\qquad(b\in\iota'),
```

where $`\mathrm{rev}_{Y'}`$ is the [string reversal](../definitions/grh_string_reversal.md) of $`Y'`$.

Set $`W=\mathrm{Hom}(V,V')`$, the [Hom space](../definitions/grh_space_hom.md), with index set $`I=\iota'\times\iota`$ and Gram matrix $`J_W=J_{V'}\otimes (J_V^{-1})^{\mathsf T}`$. For $`r=(b,a)\in I`$, put $`\mu(r)=d(b)-\mathrm{gr}_Y(a)`$ and let $`P=\{r\in I:\mu(r)>0\}`$. The source [grade](../definitions/grh_grade_of.md) $`\mathrm{gr}_Y`$ is zero on the $`X`$ block and is the integer $`s-1-2i`$ at string position $`i\in\{0,\ldots,s-1\}`$. Let $`K:E^P\to E^I`$ be the coordinate inclusion, whose column at $`r\in P`$ is the standard basis vector at $`r`$. Write $`\Delta_-`$ for the diagonal matrix over $`E`$ with entry $`1`$ at indices of negative degree and $`0`$ elsewhere, and write $`\dagger`$ for conjugate transpose.

There exist $`m\in\mathbb N`$, a sign function $`s_0:\{0,\ldots,m-1\}\to\mathbb Z^\times`$, a space $`U`$ with adelic frame and signs $`s_0`$ indexed by $`\{0,\ldots,m-1\}`$, and a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_P(W,U)`$ of $`W`$ over $`U`$ with isotropic index set $`P`$, whose isotropic frame we denote $`k_D`$, such that

```math
k_D=K,\qquad J_W^{-1}\bigl(k_D\,((k_D)^\dagger J_W)\bigr)=\Delta_-.
```

For the same splitting, for every $`f\in\mathcal S(W)`$ and every $`w\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$,

```math
C_{Y,d}(f;w)=\theta_U\bigl(Z_D(\varrho_{V\to V'}(w)f)\bigr).
```

Here $`\mathcal S(W)`$ is the adelic Weil model, $`\varrho_{V\to V'}(w)`$ is the [Heisenberg operator](../definitions/grh_hom_heis_op.md) at the frame coordinates of $`w`$, and $`\theta_U`$ is the [theta functional](../definitions/grh_space_theta.md) of $`U`$. The [constant term](../definitions/grh_grading_const_term.md) $`C_{Y,d}`$ is the quotient mean of the translated datum evaluated on the positive-degree coordinates in the adelic frame of $`W`$. The splitting zero term $`Z_D`$ is the model map obtained by averaging along the adelic isotropic frame of $`D`$. Both means use normalized Haar measure on the corresponding quotient by rational vectors.

## Proof

First, $`J_W`$ can pair only indices of opposite degree. Indeed, [the formula for the inverse of the Gram matrix of a grading](grh_j_inv_eq_graded_gram.md) gives $`J_V^{-1}`$ as the graded Gram matrix for $`Y`$ with parameter $`N^{-1}`$, and the grading equation for $`Y'`$ gives $`J_{V'}`$ as the graded Gram matrix for $`Y'`$ with parameter $`N`$. In each graded Gram matrix a nonzero entry joins an index to its string reversal. On the complementary block this follows from the identity matrix, and on the string it follows from the reversal condition in the [graded Gram matrix](../definitions/grh_graded_gram.md), which also covers a middle index fixed by reversal. Thus if $`J_W((b,a),(b',a'))\ne 0`$, then $`b`$ is the reversal of $`b'`$ for $`Y'`$ and $`a'`$ is the reversal of $`a`$ for $`Y`$. The source grade changes sign under reversal, since it is zero on $`X`$ and $`s-1-2(s-1-i)=-(s-1-2i)`$ on the string. The hypothesis gives the corresponding sign change for $`d`$. Consequently, for all $`r,t\in I`$,

```math
J_W(r,t)\ne 0\quad\Longrightarrow\quad \mu(r)=-\mu(t).
```

The conjugate transpose of $`K`$ is coordinate restriction because the entries of $`K`$ are zeros and ones. Hence $`K^\dagger K=1`$, as in the left-inverse property of the transpose of an inclusion matrix, and $`K^\dagger J_W K`$ is the submatrix on $`P\times P`$. The opposite-degree condition makes this submatrix zero. Apply [the existence of a hyperbolic splitting with a prescribed isotropic frame](grh_exists_splitting.md) to the left-invertible isotropic matrix $`K`$. This gives $`m,s_0,U,D`$ with $`k_D=K`$.

Let $`\Delta_+`$ be the diagonal projector onto the positive-degree coordinates. Then $`KK^\dagger=\Delta_+`$. For any $`r,t\in I`$, $`(\Delta_+J_W)(r,t)`$ is $`J_W(r,t)`$ times the indicator of $`\mu(r)>0`$, and $`(J_W\Delta_-)(r,t)`$ is $`J_W(r,t)`$ times the indicator of $`\mu(t)<0`$. The indicators agree wherever the entry is nonzero. Therefore $`K(K^\dagger J_W)=J_W\Delta_-`$, and multiplication by $`J_W^{-1}`$ gives the required identity. The inverse is an ordinary inverse by the [invertibility of the Gram matrix over the CM field](grh_is_unit_j.md).

Now fix $`f,w`$ and put $`g=\varrho_{V\to V'}(w)f`$. Write a subscript $`\mathbb A`$ for the entrywise diagonal embedding $`E\to\mathbb A_E`$. For a finite index set $`L`$, let $`\Lambda_L=\{v_{\mathbb A}:v\in E^L\}\subseteq\mathbb A_E^L`$ be the coordinatewise diagonal image of $`E^L`$. By [the fundamental-domain theorem for adeles](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md), $`E_{\mathbb A}`$ is discrete in $`\mathbb A_E`$ and the quotient $`\mathbb A_E/E_{\mathbb A}`$ is compact Hausdorff, so the finite products $`\mathbb A_E^L/\Lambda_L\cong(\mathbb A_E/E_{\mathbb A})^L`$ are compact Hausdorff for $`L=I`$ and $`L=P`$. Let $`\pi:\mathbb A_E^I\to\mathbb A_E^P`$ be coordinate restriction and let $`e_P`$ be extension by zero. The map $`\pi`$ is an additive continuous surjection with right inverse $`e_P`$, and it sends $`\Lambda_I`$ into $`\Lambda_P`$ since it restricts rational coordinates.

Write $`\tilde k=x_W^{-1}(k_D)_{\mathbb A}`$ for the [isotropic frame in standard adelic coordinates](../definitions/grh_k_adelic.md) and $`x_W`$ for the adelic frame of $`W`$. For a framed space $`V_1`$ ($`V_1=U`$ or $`W`$) and $`h\in\mathcal S(V_1)`$, write $`\widetilde h(z)=\theta^{\mathrm{raw}}_{V_1}(\varrho_{V_1}(z)h)`$ for the function associated to $`h`$ via the [raw theta functional](../definitions/grh_raw_theta.md) and the [adelic Heisenberg representation](../definitions/grh_heis_rep.md). At the zero vector of $`\mathbb A_E^{\{0,\ldots,m-1\}}`$, the definition of the [theta functional](../definitions/grh_space_theta.md) gives $`\widetilde{Z_D g}(0)=\theta^{\mathrm{raw}}_U(\varrho_U(0)(Z_D g))=\theta_U(Z_D g)`$. Thus the [pointwise formula for the zero term](grh_zero_term_apply.md) at the zero vector (where the contribution from the complementary embedding vanishes) expresses $`\theta_U(Z_D g)`$ as the quotient mean modulo $`\Lambda_P`$ of

```math
F(b)=\widetilde g(\tilde k b)=\theta^{\mathrm{raw}}_W\bigl(\varrho_W(\tilde k b)g\bigr)\qquad(b\in\mathbb A_E^P).
```

We verify that $`F`$ is continuous and $`\Lambda_P`$-periodic. Matrix multiplication $`b\mapsto\tilde k b`$ is continuous on $`\mathbb A_E^P`$, the [adelic Heisenberg representation](../definitions/grh_heis_rep.md) $`x\mapsto\varrho_W(x)g`$ is continuous into $`\mathcal S(W)`$, and $`\theta^{\mathrm{raw}}_W:\mathcal S(W)\to\mathbb C`$ is continuous, so $`F`$ is continuous. For periodicity, take $`a\in\Lambda_P`$ and $`b\in\mathbb A_E^P`$, and write $`a=c_{\mathbb A}`$ with $`c\in E^P`$. Since $`k_D\in\mathrm{Mat}_{I\times P}(E)`$ and the diagonal embedding is a ring homomorphism, $`\tilde k a=x_W^{-1}(k_D)_{\mathbb A}c_{\mathbb A}=x_W^{-1}(k_D c)_{\mathbb A}`$ belongs to the [rational-vector subgroup](../definitions/grh_space_rat_vectors.md) $`R_W=\{x_W^{-1}y_{\mathbb A}:y\in E^I\}`$ of $`W`$. Let $`s_W`$ be the sign function of $`W`$ and $`J_{s_W,\mathbb A}`$ its standard adelic form. From $`x_W^\dagger (J_W)_{\mathbb A}x_W=J_{s_W,\mathbb A}`$ we obtain $`(x_W^{-1})^\dagger J_{s_W,\mathbb A}x_W^{-1}=(J_W)_{\mathbb A}`$, and since the diagonal embedding commutes with conjugation,

```math
\tilde k^\dagger J_{s_W,\mathbb A}\tilde k=(k_D)_{\mathbb A}^\dagger (x_W^{-1})^\dagger J_{s_W,\mathbb A}x_W^{-1}(k_D)_{\mathbb A}=(k_D^\dagger J_W k_D)_{\mathbb A}=0
```

by the isotropy condition $`k_D^\dagger J_W k_D=0`$ of $`D`$. Consequently $`(\tilde k b)^\dagger J_{s_W,\mathbb A}(\tilde k a)=b^\dagger(\tilde k^\dagger J_{s_W,\mathbb A}\tilde k)a=0`$, so the bicharacter $`\beta`$ of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) for $`W`$ satisfies $`\beta(\tilde k a,\tilde k b)=\psi_E(0)=1`$. By the multiplication law of the [adelic Heisenberg representation](../definitions/grh_heis_rep.md), $`\varrho_W(\tilde k a)(\varrho_W(\tilde k b)g)=\beta(\tilde k a,\tilde k b)\varrho_W(\tilde k(a+b))g=\varrho_W(\tilde k(a+b))g`$. Applying [rational-translation invariance of the raw theta functional](grh_is_theta_functional_raw_theta.md) on the space $`W`$ (indexed by the finite set $`I`$) to $`\tilde k a\in R_W`$ and $`\varrho_W(\tilde k b)g\in\mathcal S(W)`$ gives

```math
F(a+b)=\theta^{\mathrm{raw}}_W\bigl(\varrho_W(\tilde k(a+b))g\bigr)=\theta^{\mathrm{raw}}_W\bigl(\varrho_W(\tilde k a)\varrho_W(\tilde k b)g\bigr)=\theta^{\mathrm{raw}}_W\bigl(\varrho_W(\tilde k b)g\bigr)=F(b).
```

Because $`F`$ is continuous and $`\Lambda_P`$-periodic, the integrand $`q\mapsto F(\tilde q)`$ on the compact quotient $`\mathbb A_E^P/\Lambda_P`$ is independent of the chosen coset representatives $`\tilde q`$ and equals the continuous (hence integrable) function $`\bar F`$ descended from $`F`$. Since $`\pi(\Lambda_I)\subseteq\Lambda_P`$, $`\pi`$ induces a continuous surjective group homomorphism $`\bar\pi:\mathbb A_E^I/\Lambda_I\to\mathbb A_E^P/\Lambda_P`$, and $`F\circ\pi`$ is continuous and $`\Lambda_I`$-periodic with descended function $`\bar F\circ\bar\pi`$. The pushforward of the Haar probability measure on $`\mathbb A_E^I/\Lambda_I`$ along $`\bar\pi`$ is a translation-invariant Borel probability measure on the compact Hausdorff abelian group $`\mathbb A_E^P/\Lambda_P`$, hence equals its unique Haar probability measure. By change of variables for pushforward measures, the quotient mean of $`F`$ modulo $`\Lambda_P`$ therefore equals the quotient mean of $`F\circ\pi`$ modulo $`\Lambda_I`$.

For $`z\in\mathbb A_E^I`$, the vector $`e_P\pi z`$ is obtained by keeping the positive-degree coordinates and setting all others to zero. Since $`k_D=K`$, [the adelic action of the splitting frame on positive-weight vectors](grh_k_adelic_mul_vec.md) gives $`\tilde k\pi z=x_W^{-1}(e_P\pi z)`$. By [the formula for the inverse adelic frame on vectorized Hom matrices](grh_x_inv_mul_vec_mat_to_vec.md), this last vector equals $`\mathrm{vec}_{V,V'}(\mathrm{vec}^{-1}(e_P\pi z))`$, in the [frame coordinates](../definitions/grh_hom_at_point.md). Therefore $`F\circ\pi`$ is exactly the function averaged modulo $`\Lambda_I`$ in the definition of $`C_{Y,d}`$. This proves the constant-term identity for every $`f,w`$. The construction of $`D`$ preceded their choice.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L160-L174)

```lean
lemma exists_splitting_constTerm : ∃ m s₀ U D, (D :
  (V.hom V').Splitting (n₀ := Fin m) (s₀ := s₀) U {r // 0 < Y.mapDegree d r}).k = inclMatrix E val ∧
  (V.hom V').J⁻¹ * (D.k * (D.kᴴ * (V.hom V').J)) = diagonal (if Y.mapDegree d · < 0
  then 1 else 0) ∧ ∀ f w, Y.constTerm d f w = U.θ (D.zeroTerm (homHeisOp w f)) := by
  have : ∀ a b, (V.hom V').J a b ≠ 0 → Y.mapDegree d a = -Y.mapDegree d b := by
    simp [hom, Y.J_inv_eq_gradedGram, Y'.2, gradedGram, stringReversal, reindex_equiv Y.indexEquiv,
      reindex_equiv Y'.indexEquiv, mapDegree] at *; grind
  peel (V.hom V').exists_splitting ⟨_, inclMatrix_transpose_mul_self
    (.subtype (0 < Y.mapDegree d ·))⟩ (by simp [entrywise, inclMatrix]; grind) with _ _ _ D H
  use H, by erw [inv_mul_eq_iff_eq_mul_of_invertible, H, Matrix.ext (M := _ᴴ * _),
    ← (eq_inclMatrix_mul_iff _).2] <;> simp [diagonal_apply, inclMatrix, mul_apply] <;> grind
  intros; erw [D.zeroTerm_apply, ← quotMean_comp (_root_.ratVectors ..) (.mk' _ (by tauto)) _ _
    val_injective.surjective_comp_right _] <;> simp_all [constTerm, ↓isContPeriodic_along_k,
    comp_def, ← x_inv_mulVec_matToVec,
    mem_ratVectors, ↓← kAdelic_mulVec _ H, matToVec, vecToMat, -sub_pos, -Int.sub_pos]; fun_prop
```
