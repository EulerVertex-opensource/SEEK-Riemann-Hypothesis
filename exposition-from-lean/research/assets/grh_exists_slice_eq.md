---
type: lemma
title: "Evaluation of positive-coordinate Fock polynomials in an adapted mixed model"
status: draft
source:
  kind: note
depends_on: [grh_frame_at_real_unitary, grh_pos_proj_eq, grh_poly_vector_one, grh_real_box_prod_poly_vector, grh_is_vacuum_hom_ext]
uses_definitions: [grh_real_signs, grh_poly_vector, grh_vec_to_mat, grh_real_box_prod, grh_vac_vector, grh_real_coord_sum, grh_real_heis, grh_weil_data, grh_space_2, grh_splitting, grh_frame_at, grh_model_eval, grh_rep_left, grh_mixed_model, grh_real_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PositivePart.exists_slice_eq"
  module: "New.Exchange.DeterminantVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/DeterminantVectors.lean"
  lines: "59-83"
  statement_hash: "4ddf39acdeb4"
  proof_hash: "050957f765a8"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\Sigma`$ for its set of infinite places and $`\mathbb A_E`$ for its adele ring. Let $`n,n',r`$ be finite index sets and $`s:n\to\mathbb Z^\times`$, $`s':n'\to\mathbb Z^\times`$ sign functions. Let $`W`$ and $`W'`$ be pointed [Hermitian spaces](../definitions/grh_space_2.md) over $`E`$ with index sets $`n,n'`$ and signs $`s,s'`$. Their adelic frames put their forms in the standard coordinates with diagonal signs $`s`$ and $`s'`$ at each infinite place and identity form at the finite part. Let $`D\in\mathrm{Spl}_r(W,W')`$ be a [splitting](../definitions/grh_splitting.md), with isotropic frames $`\ell,k`$ satisfying $`\ell^*J_Wk=1`$ and an embedding $`i`$ of $`W'`$ orthogonal to both, with $`i^*J_Wi=J_{W'}`$ and $`|n|=|n'|+2|r|`$.

Let $`t\in\mathrm{GL}_r(\mathbb A_E)`$ and suppose that $`1`$ is adapted to $`t`$ for $`D`$, as witnessed by $`h`$. This means that the adelic frame with column blocks $`\ell_{\mathbb A}(t^{-1})^*`$, $`k_{\mathbb A}t`$, and $`i_{\mathbb A}`$ in standard coordinates has orthonormal columns at each infinite place and integral finite entries. Let $`L,K,I`$ be the matrices of the [mixed Schrödinger–Fock model](../definitions/grh_mixed_model.md) $`\mathcal M^{\mathrm{mix}}_h`$ of the adapted splitting, obtained by taking the block-diagonal archimedean parts of the first, second, and third blocks, respectively. Write $`B=\Sigma\times n`$, $`C=\Sigma\times n'`$, and $`R=\Sigma\times r`$. Give $`B`$ and $`C`$ the signs $`\epsilon(\tau,j)=s(j)`$ and $`\epsilon'(\tau,j)=s'(j)`$, and denote their positive-coordinate projections by $`Q`$ and $`Q'`$. Set $`B_+=\{j\in B:\epsilon(j)=1\}`$.

For every $`a\in\mathbb C^R`$ and $`u\in\mathbb C^C`$, there exists $`U\in\mathbb C^B`$ such that

```math
QU=-La+IQ'u-Ka
```

and, for every complex multivariate polynomial $`P`$ indexed by $`B_+`$, the Fock vector $`v_P`$ obtained by renaming its variables along $`B_+\hookrightarrow B`$ and applying the [polynomial Fock vector map](../definitions/grh_poly_vector.md) for $`\epsilon`$ satisfies

```math
(S_h(a) v_P)(u)=v_P(U).
```

Here $`S_h(a)`$ is the slice of $`\mathcal M^{\mathrm{mix}}_h`$ at $`a`$, and explicitly $`v_P(x)=P((\overline{x_j})_{j\in B_+})\exp(-\|x\|^2/2)`$ with the Euclidean coordinate norm.

## Proof

Use the Hermitian pairing $`\langle x,y\rangle=x^*y`$, linear in the second variable, and set $`J(c,z,d)=Lc+Iz+Kd`$. Let $`S`$ and $`S'`$ be the diagonal sign matrices on $`B`$ and $`C`$. By the definitions of the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D`$, of the archimedean part $`A_\infty`$ of an adelic matrix, and of the mixed model $`\mathcal M^{\mathrm{mix}}_h`$, the map $`J`$ acts at each infinite place $`\tau`$ by the corresponding frame matrix $`F_\tau`$, with inputs in the order $`(c,d,z)`$. The sign identity in [the real unitarity of the adapted frame](grh_frame_at_real_unitary.md) says that applying the output sign matrix to $`F_\tau`$ is equivalent to first swapping the two $`r`$-blocks and applying the $`s'`$ sign matrix to the $`n'`$-block. Thus $`SJ(c,z,d)=J(d,S'z,c)`$. Since $`Q=(1+S)/2`$ and $`Q'=(1+S')/2`$ by [the formula for the positive projection](grh_pos_proj_eq.md), we have

```math
QJ(c,z,d)=J\left(\frac{c+d}{2},Q'z,\frac{c+d}{2}\right).
```

The frame preserves the Hermitian pairing because $`F_\tau^*F_\tau=1`$ at every place. Summing the pairings over the places and adding the contributions of the three input blocks gives

```math
\langle J(c,z,c),J(d,w,d)\rangle=2\langle c,d\rangle+\langle z,w\rangle.
```

Take $`U=J(-a,u,-a)`$. The projection identity gives the required formula for $`QU`$.

Write $`B_-=B\setminus B_+`$ and let $`\iota_+:\mathbb C^{B_+}\to\mathbb C^B`$ extend a vector by zero. The decomposition into positive and negative coordinates is the sign-compatible [coordinate sum](../definitions/grh_real_coord_sum.md). Write $`\boxtimes_\infty`$ for its [external product of Fock vectors](../definitions/grh_real_box_prod.md), and write $`\varphi^\circ_+,\varphi^\circ_-,\varphi^\circ_\epsilon,\varphi^\circ_{\epsilon'}`$ for the Gaussian vacua of the corresponding Fock spaces. Let $`f_P`$ be the polynomial Fock vector before renaming, in the all-positive Fock space on $`B_+`$. By [the external product of polynomial Fock vectors](grh_real_box_prod_poly_vector.md) with the second polynomial equal to $`1`$, and since [the polynomial Fock vector](grh_poly_vector_one.md) of $`1`$ is the vacuum, we have $`v_P=f_P\boxtimes_\infty\varphi^\circ_-`$. The maps

```math
f\longmapsto (S_h(a)(f\boxtimes_\infty \varphi^\circ_-))(u),\qquad f\longmapsto (f\boxtimes_\infty \varphi^\circ_-)(U)
```

are continuous complex-linear functionals on the positive Fock space by boundedness of the box product and slice and continuity of [point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_x`$. By [the uniqueness of continuous linear maps agreeing on vacuum translates](grh_is_vacuum_hom_ext.md), they agree if they agree on every Heisenberg translate $`\varrho_+(y)\varphi^\circ_+`$, with $`y\in\mathbb C^{B_+}`$. If $`Y=\iota_+ y`$, then

```math
(\varrho_+(y)\varphi^\circ_+)\boxtimes_\infty \varphi^\circ_-=\varrho_\epsilon(Y)\varphi^\circ_\epsilon.
```

Indeed, for this orthogonal sum, the external product applies the integrated left representation of the first factor to the vector obtained by integrating the second factor against the right representation on the full vacuum. Since the integrated representation intertwines Heisenberg translation, translating the first factor therefore applies the left representation at $`y`$ to the resulting box product. By the definition of the [restriction to the first summand](../definitions/grh_rep_left.md) this is $`\varrho_\epsilon(Y)`$, and the external product $`\varphi^\circ_+\boxtimes_\infty\varphi^\circ_-`$ of the two vacua is $`\varphi^\circ_\epsilon`$.

By the decomposition condition in the definition of a [mixed model](../definitions/grh_mixed_model.md), write $`Y=J(c,z,d)`$. Since $`QY=Y`$, the projection identity gives $`Y=J(m,w,m)`$ with $`m=(c+d)/2`$ and $`w=Q'z`$. In particular $`S'w=w`$. For a sign matrix $`S_0`$, the defining formulas for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{S_0}`$, the [Heisenberg operator](../definitions/grh_real_heis_op.md) $`\varrho_{S_0}`$, and the Gaussian vacuum give

```math
(\varrho_{S_0}(v)\varphi^\circ_{S_0})(x)
=\exp\left(-\frac{\|x-v\|^2}{2}+\frac{\langle x,S_0v\rangle-\langle v,S_0x\rangle}{2}\right).
```

When $`S_0v=v`$, self-adjointness gives $`\langle v,S_0x\rangle=\langle v,x\rangle`$. Expanding the squared norm reduces the exponent to $`-\|x\|^2/2-\|v\|^2/2+\langle x,v\rangle`$.

Now the transformation law of the slice under Heisenberg operators and its value on the vacuum, the second and third conditions in the definition of a mixed model, give

```math
(S_h(a)(\varrho_\epsilon(Y)\varphi^\circ_\epsilon))(u)
=\beta_1(2a+m,m)\exp(-\|a+m\|^2)(\varrho_{\epsilon'}(w)\varphi^\circ_{\epsilon'})(u),
```

where $`\beta_1`$ uses the identity sign matrix on $`R`$. Its exponent is $`(\langle m,2a+m\rangle-\langle 2a+m,m\rangle)/2=\langle m,a\rangle-\langle a,m\rangle`$. Combining the three exponentials, using $`S'w=w`$ and expanding $`\|a+m\|^2`$, gives the single exponent

```math
-\|a\|^2-\|m\|^2-2\langle a,m\rangle-\frac{\|u\|^2}{2}-\frac{\|w\|^2}{2}+\langle u,w\rangle.
```

For the other functional, $`SY=Y`$ gives $`(\varrho_\epsilon(Y)\varphi^\circ_\epsilon)(U)=\exp(-\|U\|^2/2-\|Y\|^2/2+\langle U,Y\rangle)`$. The frame pairing identity yields $`\|U\|^2=2\|a\|^2+\|u\|^2`$, $`\|Y\|^2=2\|m\|^2+\|w\|^2`$, and $`\langle U,Y\rangle=-2\langle a,m\rangle+\langle u,w\rangle`$. Substitution gives the same exponent. The two continuous functionals therefore agree on all the vacuum translates and hence on $`f_P`$ for every $`P`$. This proves the evaluation identity for the single witness $`U`$ chosen above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/DeterminantVectors.lean#L59-L83)

```lean
/-- In the mixed model of a splitting adapted at 1, for all a, u some U has positive part
Iu₊ − La − Ka and (slice a v)(u) = v(U) for every Fock vector v of a polynomial in the positive
coordinates. -/
lemma PositivePart.exists_slice_eq {t} (h : D.IsAdapted 1 t) a u : ∃ U,
  posProj (realSigns E s) *ᵥ U = h.mixedModel.L *ᵥ -a + h.mixedModel.I *ᵥ posProj
  (realSigns E s') *ᵥ u + h.mixedModel.K *ᵥ -a ∧ ∀ P, let v := polyVector _ (rename
    (@Subtype.val _ (realSigns E s · = 1)) P); h.mixedModel.slice a v u = v U := by
  let J a z b := h.mixedModel.L *ᵥ a + h.mixedModel.I *ᵥ z + h.mixedModel.K *ᵥ b
  have q a z b : posProj (realSigns E s) *ᵥ J a z b =
      J (midpoint ℂ a b) (posProj (realSigns E s') *ᵥ z) (midpoint ℂ a b) := by
    ext ⟨w, l⟩; have := congr(($((frameAt_real_unitary h w).2) *ᵥ
      (vecToMat a w ⊕ᵥ vecToMat b w ⊕ᵥ vecToMat z w)) l)
    simp [J, posProj_eq, midpoint_eq_smul_add, signMatrix, ↓mulVec_add, IsAdapted.mixedModel,
      mulVec, dotProduct, vecToMat] at *
    grind
  have n a u c z : star (J a u a) ⬝ᵥ J c z c = 2 * star a ⬝ᵥ c + star u ⬝ᵥ z := by rw [(?_ : J =
    fun a z b ↦ realMatrix (D.frameAt 1 t) *ᵥ fun (w, i) ↦ (vecToMat a w ⊕ᵥ vecToMat b w ⊕ᵥ vecToMat
    z w) i), star_mulVec_dotProduct, mulVec_mulVec, realMatrix_orthonormal _ h] <;> simp [entrywise,
    vecToMat, J, IsAdapted.mixedModel, funext_iff] <;> grind
  have ⟨_, _, _, e⟩ := h.mixedModel.exists_decomp
  have' he : _ ∘ Equiv.sumCompl (realSigns E s · = 1) = _ := Sum.comp_elim ..
  use J (-a) u (-a), by simp [q, J], fun P ↦ sub_eq_zero.1 (.trans
    (by simp [← polyVector_one, realBoxProd_polyVector]; rfl) congr($((hom_ext fun y ↦ ?_ :
    (modelEval u ∘L h.mixedModel.slice a - modelEval _) ∘L (realBoxProd he).flip vacVector = 0)) P))
  simp [realBoxProd, OrthogonalSum.tmul, Rep.left]; erw [(realCoordSum he).tmul_vacElem,
    (by ext; simp_all [realCoordSum, posProj] : (realCoordSum he).equiv (y, 0) = posProj (realSigns
    E s) *ᵥ (realCoordSum he).equiv (y, 0)), ← e ((realCoordSum _).equiv _), q, slice_realHeisOp]
  simp [*, realHeis.eq_1, realVac, ← exp_add, signMatrix_eq_posProj_sub, ↓signMatrix_one]; grind
```
