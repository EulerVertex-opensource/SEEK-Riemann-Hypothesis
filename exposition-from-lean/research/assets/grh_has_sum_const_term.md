---
type: lemma
title: "Summation and a uniform norm bound for graded constant terms"
status: draft
source:
  kind: note
depends_on: [grh_exists_splitting_const_term, grh_const_term_congr_rat, grh_x_inv_mul_vec_mat_to_vec, grh_gap_has_sum_theta_mixed_term, grh_gap_tsum_enorm_mixed_term_le, grh_is_unit_j]
uses_definitions: [grh_nonneg_maps, grh_grading_const_term, grh_u1d4ae, grh_space_hom, grh_vec_to_mat, grh_mat_to_vec, grh_to_adele_2, grh_hom_heis_op, grh_space_2, grh_grading_2, grh_weil_data, grh_string_reversal, grh_grade_of, grh_hom_at_point, grh_space_theta, grh_splitting]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.hasSum_constTerm"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "191-206"
  statement_hash: "36d8b9213ec6"
  proof_hash: "30dbdfb8117a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`\mathbb A_E`$ be its adele ring. Let $`\iota,\iota',X,X'`$ be finite sets, $`s\in\mathbb N`$, and $`N\in E`$. Take sign functions $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$, and pointed Hermitian [spaces](../definitions/grh_space_2.md) $`V`$ and $`V'`$ with these index sets and signs. Fix a [grading](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$, a function $`d\colon\iota'\to\mathbb Z`$, and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Set $`W=\mathrm{Hom}(V,V')`$ with the pointed Hermitian structure of the [Hom space](../definitions/grh_space_hom.md), and write $`\mathcal S(W)`$ for its adelic Weil model with its $`L^1`$ norm. Fix $`f\in\mathcal S(W)`$ and a grading $`Y'`$ of $`V'`$ with parameters $`(N,X',\max(s-1,0))`$. Assume that $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ for every $`b\in\iota'`$. The [string reversal](../definitions/grh_string_reversal.md) $`\mathrm{rev}_{Y'}`$ fixes the indices belonging to $`X'`$ and reverses the string.

Let $`I=\iota'\times\iota`$ and set $`\delta(b,a)=d(b)-\mathrm{gr}_Y(a)`$, where the [grade](../definitions/grh_grade_of.md) $`\mathrm{gr}_Y`$ is zero on $`X`$ and is the integer $`s-1-2i`$ at string position $`i`$. Let $`\mathrm{Mat}_{\iota'\times\iota}(E)`$ be the additive group of $`\iota'\times\iota`$ matrices over $`E`$, viewed inside the adelic matrices by the entrywise diagonal embedding. Let $`\mathcal M^{\ge0}_{Y,d}\subseteq \mathrm{Mat}_{\iota'\times\iota}(E)`$ consist of the matrices whose entries vanish wherever $`\delta(b,a)<0`$; this is the [subgroup of rational matrices of nonnegative degree](../definitions/grh_nonneg_maps.md). Write $`Q=\mathrm{Mat}_{\iota'\times\iota}(E)/\mathcal M^{\ge0}_{Y,d}`$ and let $`\tilde q`$ denote a fixed rational representative of $`q\in Q`$.

Write $`C_{Y,d}(g;w)`$ for the [constant term](../definitions/grh_grading_const_term.md). For $`g\in\mathcal S(W)`$ and an adelic matrix $`w`$, this is the quotient mean of the Heisenberg translate $`\varrho_{V\to V'}(w)g`$ evaluated at $`\mathrm{vec}_{V,V'}(v_+)`$, where $`\varrho_{V\to V'}`$ is the [Heisenberg operator](../definitions/grh_hom_heis_op.md), $`\mathrm{vec}_{V,V'}`$ are the [frame coordinates](../definitions/grh_hom_at_point.md), and $`v_+`$ is the matrix obtained from an adelic vector $`v\in\mathbb A_E^I`$ by keeping its strictly positive-degree coordinates and setting the others to zero. The mean integrates at the chosen representatives of $`\mathbb A_E^I/E^I`$ against Haar probability measure, with the convention that the integral of a nonintegrable function is zero. Evaluation of model data at an adelic point uses the model's theta evaluation, so $`f(0)=\theta_W(f)`$, where $`\theta_W`$ is the [theta functional](../definitions/grh_space_theta.md).

The complex family $`(C_{Y,d}(f;\tilde q))_{q\in Q}`$ has sum $`f(0)`$, in the sense that its finite subsums converge to $`f(0)`$ along inclusion. Moreover, there exists a finite nonnegative real number $`M`$ such that for every $`g\in\mathcal S(W)`$,

```math
\sum_{q\in Q} |C_{Y,d}(g;\tilde q)|\le M\,\|g\|.
```

The nonnegative sum is taken in $`[0,\infty]`$, with the ordinary norms and $`M`$ embedded there.

## Proof

Let $`J`$ and $`x_W`$ be the rational Gram matrix and adelic frame of $`W`$. Apply [the splitting of the Hom space along positive degrees](grh_exists_splitting_const_term.md) to the reversal hypothesis. It gives a pointed Hermitian space $`U`$, a finite index set $`p`$, and a [splitting](../definitions/grh_splitting.md) $`D`$ of $`W`$ over $`U`$ with isotropic frames $`k,l`$. Write $`A^*`$ for conjugate transpose. The matrix $`J`$ is invertible by the [invertibility of the Gram matrix over the CM field](grh_is_unit_j.md). The splitting gives the following diagonal projection on $`E^I`$ and identity for the constant term, with $`Z_D`$ the zero term along $`D`$:

```math
P=J^{-1}kk^*J=\mathrm{diag}\bigl(\mathbf 1_{\{\delta(r)<0\}}\bigr)_{r\in I},
\qquad
C_{Y,d}(g;w)=\theta_U\bigl(Z_D(\varrho_{V\to V'}(w)g)\bigr).
```

For $`v\in E^I`$, let $`r(v)\in Q`$ be the class of the rational matrix obtained by reshaping $`v`$. Two such matrices represent the same class exactly when their difference vanishes at every negative-degree coordinate. The diagonal description of $`P`$ therefore gives $`r(v)=r(v')`$ exactly when $`Pv=Pv'`$. Define $`e\colon E^p\to Q`$ by $`e(a)=r(la)`$. The splitting identity $`k^*Jl=1`$ holds for every splitting, and $`l^*Jk=1`$ is one of the defining conditions of a splitting. Consequently

```math
(l^*JJ)Pl=l^*Jk\,k^*Jl=1.
```

Thus $`e(a)=e(b)`$ implies $`Pla=Plb`$ and then $`a=b`$. Every class has the form $`r(v)`$, and for any such $`v`$,

```math
Pl(k^*Jv)=J^{-1}k(k^*Jl)k^*Jv=Pv.
```

Hence $`e(k^*Jv)=r(v)`$, proving that $`e`$ is a bijection.

For $`a\in E^p`$, denote its adelic image by $`\widehat a`$, and let $`w_a`$ be the rational matrix obtained by reshaping $`la`$ and embedding its entries in $`\mathbb A_E`$. It represents $`e(a)`$. By [the invariance of the constant term on rational cosets modulo nonnegative-degree maps](grh_const_term_congr_rat.md) and the fact that $`\widetilde{e(a)}`$ represents $`e(a)`$, the constant terms at $`\widetilde{e(a)}`$ and $`w_a`$ are equal. [The formula for the inverse adelic frame on vectorized Hom matrices](grh_x_inv_mul_vec_mat_to_vec.md) expresses $`\mathrm{vec}_{V,V'}(w_a)`$ as $`x_W^{-1}\mathrm{vec}(w_a)`$. The diagonal embedding commutes with matrix–vector multiplication, so this vector is $`x_W^{-1}\widehat l\,\widehat a=\tilde\ell_D\,\widehat a`$, where $`\tilde\ell_D=x_W^{-1}\widehat l`$ is the isotropic frame $`l`$ in standard adelic coordinates. The splitting identity for $`C_{Y,d}`$ and the definition of the mixed-model term $`Z_D(x)g=Z_D(\varrho_W(\tilde\ell_D x)g)`$ now give, for every $`g\in\mathcal S(W)`$,

```math
C_{Y,d}(g;\widetilde{e(a)})=\theta_U\bigl(Z_D(\widehat a)g\bigr).
```

The right-hand family for $`g=f`$, indexed by $`a\in E^p`$, [has sum](grh_gap_has_sum_theta_mixed_term.md) $`\theta_W(f)=f(0)`$. The bijection $`e`$ carries finite subsets to finite subsets and preserves inclusion, so the family on $`Q`$ has the same sum.

There is a [finite nonnegative real](grh_gap_tsum_enorm_mixed_term_le.md) $`B`$ such that $`\sum_{a\in E^p}\|Z_D(\widehat a)g\|\le B\|g\|`$ for every $`g`$. The bounded linear functional $`\theta_U`$ satisfies $`|\theta_U(h)|\le\|\theta_U\|_{\mathrm{op}}\|h\|`$ by the operator norm inequality. Reindex by $`e`$, apply this inequality term by term, and take the supremum over finite subsums. Multiplication by the fixed operator norm commutes with the nonnegative sum. It follows that

```math
\sum_{q\in Q}|C_{Y,d}(g;\tilde q)|
\le \|\theta_U\|_{\mathrm{op}}\sum_{a\in E^p}\|Z_D(\widehat a)g\|
\le \bigl(\|\theta_U\|_{\mathrm{op}} B\bigr)\|g\|.
```

Both factors in $`M=\|\theta_U\|_{\mathrm{op}}B`$ are finite and independent of $`g`$, so this single $`M`$ works for the entire model space.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L191-L206)

```lean
lemma hasSum_constTerm : HasSum (fun x : _ ⧸ Y.nonnegMaps d ↦ Y.constTerm d f x.out) (f 0) ∧ ∃ M :
  NNReal, ∀ f : 𝒮 (V.hom V'), ∑' x : _ ⧸ Y.nonnegMaps d, ‖Y.constTerm d f x.out‖ₑ ≤ M * ‖f‖ₑ := by
  choose _ _ U D _ P L using Y.exists_splitting_constTerm hd; let r x :
    _ ⧸ Y.nonnegMaps d := ⟦⟨_, vecToMat x, rfl⟩⟧
  have k x y : _ = (r x = r y) := congr($P *ᵥ x = $P *ᵥ y).trans (by
    simp [nonnegMaps, eq_iff_sub_mem, HasDegreeGe, funext_iff, r, vecToMat, ← map_sub]; grind)
  let e := Equiv.ofBijective (r ∘ D.l.mulVec) ⟨fun a b
    h ↦ by simpa [← Matrix.mul_assoc] using
    congr((D.lᴴ * (V.hom V').J * (V.hom V').J) *ᵥ $((k ..).mpr h)), Quot.ind fun ⟨_, x, rfl⟩ ↦
    ⟨(D.kᴴ * (V.hom V').J) *ᵥ matToVec x, (k _ (matToVec x)).mp (by simp [↓mulVec_mulVec])⟩⟩
  simp_rw [← e.hasSum_iff, ← e.tsum_eq, comp_def, fun f a ↦
    (by erw [constTerm_congr_rat hd _ _ (out_eq' _), L, mixedTerm, ← mulVec_mulVec,
    ← funext (toAdele.map_mulVec _ a), homHeisOp, ← x_inv_mulVec_matToVec]; rfl :
    Y.constTerm d f (e a).out = θ _ (D.mixedTerm _ f))]
  exact ⟨hasSum_theta_mixedTerm f, D.tsum_enorm_mixedTerm_le.imp' _ fun _ h f ↦ by
    grw [U.θ.le_opENorm, ENNReal.tsum_mul_left, h, ← mul_assoc]; rfl⟩
```
