---
type: lemma
title: "A measurable kernel majorant for frame-volume ratios with a Hua integral bound"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_le_of_bessel_size_le, grh_frame_matrix_unitriangular, grh_frame_volume_pos, grh_hua_integral_le, grh_j1_eq, grh_ostrowski_taussky, grh_bessel_frame_injective, grh_frame_vector_eq_sum]
uses_definitions: [grh_bessel_size, grh_shape_frame_mat, grh_shape_n, grh_shape_k, grh_real_frame_gram, grh_is_normal_form, grh_frame_x0_part, grh_frame_volume, grh_frame_matrix, grh_bessel_frame, grh_shape_j1, grh_frame_cols, grh_frame_vector, grh_shape_2, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_kernel_frameVolume_le"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "164-235"
  statement_hash: "2685b2a4e11c"
  proof_hash: "0be84229dd9f"
---

## Statement

Let the [shape](../definitions/grh_shape_2.md) consist of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`n=\varrho+1`$ and $`k=|\kappa|`$, the [number of frame vectors](../definitions/grh_shape_n.md) and the [number of indices](../definitions/grh_shape_k.md). Use the ambient complex coordinate space with ordered blocks $`(e_a)_{a\in[\varrho]}`$, the standard basis of $`X_0=\mathbb C^\kappa`$, the vector $`z_{\mathrm{vec}}`$, and $`(e_a^*)_{a\in[\varrho]}`$. The Hermitian matrix $`J=J_{T_1}`$, the [complex Gram matrix of the full split space](../definitions/grh_shape_j1.md), pairs $`e_a`$ with $`e_a^*`$ by identity blocks, is the identity on $`X_0`$, and is $`-1`$ on $`z_{\mathrm{vec}}`$, with all other blocks zero. Let $`G_1=\{g\in\mathrm{GL}(\mathbb C)\text{ on this space}\mid g^*Jg=J\}`$. Write $`F`$ for the [coordinate matrix](../definitions/grh_frame_cols.md) of the frame $`(e_a)_{a\in[\varrho]},z_{\mathrm{vec}}`$, and $`F_0`$ for the matrix of the standard basis columns of $`X_0`$. Here $`*`$ denotes conjugate transpose. For $`g\in G_1`$ let $`Z_{\mathfrak s}(g)`$ be the [Gram matrix of the frame and its translate](../definitions/grh_real_frame_gram.md), $`(gF)_{X_0}`$ the $`X_0`$ [coordinates of the transformed frame](../definitions/grh_frame_x0_part.md), and $`\Delta_{\mathrm{fr}}(g)`$ the [frame volume](../definitions/grh_frame_volume.md):

```math
Z_{\mathfrak s}(g)=F^*JgF,\qquad (gF)_{X_0}=F_0^*gF,\qquad \Delta_{\mathrm{fr}}(g)=\left|\det\left(((1-J)F)^*g^{-1}F\right)\right|.
```

Write $`\lVert y\rVert_{\mathsf S}`$ for the [Bessel size](../definitions/grh_bessel_size.md), $`\lVert y\rVert_{\mathsf S}=\inf_{s\in\mathsf S}(\|sy\|_{2\to2}+1)`$, where $`\mathsf S`$ is the Bessel subgroup for the form with matrix $`J`$ and the norm is the Euclidean operator norm. For a map $`u`$ of finite index sets, let $`P_u`$ be the matrix whose column at $`b`$ is the standard basis column at $`u(b)`$. Write $`[d]=\{0,\ldots,d-1\}`$. We say that $`\gamma`$ is [in normal form from index](../definitions/grh_is_normal_form.md) $`j`$ if there is a single $`\lambda\in\mathbb C`$ with $`\lambda\overline\lambda=1`$ such that for every $`b\in[n]`$ with $`b\ge j`$ there are $`x,v\in\mathbb C^{[n]}`$ satisfying $`Fx=\gamma Fv`$, $`x_b=\lambda`$, $`v_b=1`$, and $`x_a=v_a=0`$ for every $`a>b`$.

Fix $`y\in G_1`$ and $`\theta\in\mathbb R`$ with $`\lVert y\rVert_{\mathsf S}\le\theta`$. Let $`\sigma`$ be a finite index set, $`j\in\mathbb N`$, $`e\colon\sigma\hookrightarrow[j]`$ an injection, and $`R\in\mathbb C^{\sigma\times\sigma}`$ with $`\det R\ne0`$. Let $`Z\in\mathbb C^{[n]\times[n]}`$ and suppose $`j\le n`$. For the initial inclusion $`i\colon[j]\hookrightarrow[n]`$ put $`z=Z[i,i]`$ and assume $`\det z\ne0`$. Put $`m=|\sigma|`$. For every $`V\in\mathbb C^{\kappa\times[j]}`$ there exists a measurable function $`K\colon\mathbb C^{\kappa\times\sigma}\to[0,\infty]`$ such that, for product Lebesgue measure on the complex entries,

```math
\int K(a)\,da\le \left[
\left(\frac{(2\theta^2)^j}{|\det z|}\right)^{k+n}
\left(\frac{\pi^m}{m!\,(\theta^m|\det R|)^2}\right)^k
\right]_+.
```

For every $`\gamma\in G_1`$ and $`A\in\mathbb C^{\kappa\times\sigma}`$ satisfying $`Z_{\mathfrak s}(\gamma)=Z`$, $`\gamma`$ in normal form from index $`j`$, and $`(\gamma F)_{X_0}P_i=V+AR P_e^*z`$, this same function satisfies

```math
\left[\left(\frac{\Delta_{\mathrm{fr}}(y)}{\Delta_{\mathrm{fr}}(\gamma^{-1}y)}\right)^{k+n}\right]_+\le K(A).
```

Here $`[x]_+=\max(x,0)`$ is the nonnegative part of a real number $`x`$, viewed in $`[0,\infty]`$. The determinant of a matrix on an empty index set is $`1`$.

## Proof

By the [operator-norm bound from Bessel size](grh_exists_norm_le_of_bessel_size_le.md) there is an element $`\omega`$ of the Bessel unipotent subgroup with $`\|\omega y\|_{2\to2}\le\theta`$. Since $`\omega y`$ is invertible on a space containing $`z_{\mathrm{vec}}`$, its norm is positive and hence $`\theta>0`$. Write $`P=P_i`$, $`E=P_e`$, $`I=FP`$, and define

```math
T=\theta(F^*\omega F)[i,i].
```

Since [the Bessel frame submatrix is upper unitriangular](grh_frame_matrix_unitriangular.md), the frame block $`F^*\omega F`$ is upper triangular with diagonal entries $`1`$. Its principal submatrix on the first $`j`$ indices is unitriangular. The principal submatrix on the indices selected by $`e`$ is also unitriangular when $`\sigma`$ is ordered by its image under $`e`$. Taking determinants therefore gives

```math
\det T=\theta^j,\qquad \det(E^*TE)=\theta^m.
```

Set $`L=((1-J)F)^*=F^*(1-J)`$ and $`H=Ly^{-1}F`$. The [strict positivity of the frame volume](grh_frame_volume_pos.md) gives $`|\det H|=\Delta_{\mathrm{fr}}(y)>0`$. Define

```math
B=H^{-1}Ly^{-1},\qquad p=Z[:,i]z^{-1},\qquad C=Tp^*B,
```

where $`Z[:,i]`$ consists of all rows and the columns selected by $`i`$. Then $`BF=1`$ and $`P^*p=1`$, so $`p^*P=1`$ as well. With the fixed $`V`$, set

```math
c=(Vz^{-1}T^*-F_0^*C^*)E,\qquad S=R E^*T^*E,\qquad a_0=\frac{(2\theta^2)^j}{|\det z|}.
```

In particular $`|\det S|=|\det R|\theta^m>0`$. Define $`G(A)=AS+c`$ and take

```math
K(A)=\left[a_0^{k+n}\,|\det(1+G(A)^*G(A))|^{-(k+n)}\right]_+.
```

For every $`A`$, the matrix $`1+G(A)^*G(A)`$ is positive definite. Its determinant is nonzero, so the affine map, matrix multiplication, determinant, modulus, and reciprocal used in this expression give a measurable kernel. To bound its integral, apply [Hua's bound for a determinant integral over complex rows](grh_hua_integral_le.md) with column index $`\sigma`$, the full finite row set $`\kappa`$, the shift $`c`$, the right multiplier $`S`$, the positive definite matrix $`1`$ on $`\sigma`$, the scalar $`a_0^{k+n}`$, and the exponent parameter $`r=n`$. The required $`m\le n`$ follows from the injection $`i\circ e`$. The sum of the row outer products in that lemma is $`G(A)^*G(A)`$, since its $`(u,v)`$ entry is $`\sum_{b\in\kappa}\overline{G(A)_{bu}}G(A)_{bv}`$. Integration over every row is integration against the full product measure. The identity matrix has determinant $`1`$ and there are $`k`$ rows, so the lemma bounds the integral by

```math
\left[a_0^{k+n}\left(\frac{\pi^m}{m!\,|\det S|^2}\right)^k\right]_+.
```

Substituting $`|\det S|=|\det R|\theta^m`$ gives the asserted integral bound.

Now fix $`\gamma`$ and $`A`$ satisfying the three pointwise hypotheses. Put $`t=\gamma I z^{-1}`$ and $`M=Bt z-P`$. The Gram hypothesis gives $`F^*Jt=p`$. We first compute the determinant of $`B\gamma F`$ using the flags. For each $`b\in[n]`$ we choose columns $`x_b,v_b`$ supported at indices at most $`b`$, with $`|(x_b)_b|=1`$, $`(v_b)_b=1`$, and

```math
(B\gamma F)v_b=(1+Mp^*)x_b.
```

If $`b=i(d)`$ for $`d\in[j]`$, take both columns to be the standard column at $`b`$. Then $`p^*P=1`$ and $`P+M=Bt z`$, so the two sides are both $`(Bt z)`$ applied to the standard column at $`d`$. If $`b\ge j`$, take the columns supplied by normal form. They satisfy $`B\gamma Fv_b=x_b`$ because $`BF=1`$. In this case $`j< n`$, so all columns of $`I`$ lie among the isotropic $`e_a`$, and $`I^*JF=0`$. Since $`p^*=t^*JF`$, the flag equality gives

```math
p^*x_b=t^*J\gamma Fv_b=(z^{-1})^*I^*\gamma^*J\gamma Fv_b=(z^{-1})^*I^*JFv_b=0.
```

This proves the column identity in both cases. Assembling the columns gives two upper triangular matrices, each with determinant of modulus $`1`$. Taking determinant moduli in the resulting matrix identity and using the identity $`\det(1+UV)=\det(1+VU)`$ yields

```math
|\det(B\gamma F)|=|\det(1+Mp^*)|=|\det(1+p^*M)|=|\det(p^*Bt z)|.
```

The final equality uses $`p^*P=1`$. On the other hand, $`B\gamma F=H^{-1}Ly^{-1}\gamma F`$, and thus its determinant modulus is $`\Delta_{\mathrm{fr}}(\gamma^{-1}y)/\Delta_{\mathrm{fr}}(y)`$. Put $`\Theta=-CtT^*`$. Since $`C=Tp^*B`$ and $`|\det T|=\theta^j`$, these identities give

```math
\frac{\Delta_{\mathrm{fr}}(y)}{\Delta_{\mathrm{fr}}(\gamma^{-1}y)}=\frac{\theta^{2j}}{|\det z|\,|\det\Theta|}.
```

In particular $`\det\Theta\ne0`$, by the [strict positivity of the frame volume](./grh_frame_volume_pos.md).

Define $`Y=JtT^*-C^*`$ and $`W=F_0^*Y`$. The identities $`F^*Jt=p`$ and $`BF=1`$ give $`F^*Y=0`$. Thus the $`e_a`$ and $`z_{\mathrm{vec}}`$ coordinates of every column of $`Y`$ vanish. By the [column decomposition of the split Gram matrix](grh_j1_eq.md), its Hermitian form on such columns is exactly the Euclidean form on their $`X_0`$ coordinates. Consequently $`Y^*JY=W^*W`$. Also $`F_0^*J=F_0^*`$, so the pointwise hypothesis on $`(\gamma F)_{X_0}P`$ gives

```math
WE=\bigl((V+AR E^*z)z^{-1}T^*-F_0^*C^*\bigr)E=c+AS=G(A).
```

We next show that $`\Theta+\Theta^*-(1+W^*W)`$ is positive semidefinite. Let $`F_z`$ be the single standard column at $`z_{\mathrm{vec}}`$, and set

```math
D=Cy,\qquad Q=\theta^{-1}(\omega y)^{-1}I,\qquad N=F_z^*Iz^{-1}T^*.
```

Since $`J^*=J`$ and $`J^2=1`$, $`J`$ is unitary for the Euclidean inner product. For $`g=\omega y\in G_1`$, the identity $`g^*Jg=J`$ gives $`g^{-1}=Jg^*J`$. Multiplication on either side by $`J`$ and taking the adjoint preserve the Euclidean operator norm, so

```math
\|g^{-1}\|_{2\to2}=\|Jg^*J\|_{2\to2}=\|g^*\|_{2\to2}=\|g\|_{2\to2}\le\theta.
```

Since $`i`$ and the [Bessel frame index map](grh_bessel_frame_injective.md) are injective, the columns of $`I`$ are distinct standard basis vectors. Thus $`I^*I=1`$ and $`\|I\|_{2\to2}\le1`$. As $`\theta>0`$, submultiplicativity gives $`\|Q\|_{2\to2}\le\theta^{-1}\|g^{-1}\|_{2\to2}\|I\|_{2\to2}\le1`$. Applying the [expansion of an inverse-transformed Bessel frame vector](grh_frame_vector_eq_sum.md) to the first $`j`$ frame columns gives $`QT=y^{-1}I`$. Indeed, in the expansion for a column indexed by $`i(d)`$, upper triangularity forces all coefficients in rows greater than $`i(d)`$ to vanish. The surviving coefficients are precisely the corresponding column of $`T/\theta`$. Consequently

```math
DQT=CI=Tp^*BF P=T,
```

and invertibility of $`T`$ gives $`DQ=1`$. The Bessel inequality for complex matrices therefore gives $`DD^*-1=D(1-QQ^*)D^*\succeq0`$, where $`\succeq0`$ denotes positive semidefiniteness.

Because $`y^{-1}J(y^{-1})^*=J`$ and $`LJ=-L`$, writing $`C=Tp^*H^{-1}Ly^{-1}`$ gives $`CJC^*=-DD^*`$. The columns of $`I`$ are selected from the $`e_a`$ and $`z_{\mathrm{vec}}`$, so $`I^*JI=-I^*F_zF_z^*I`$. Unitarity of $`\gamma`$ then gives $`Tt^*JtT^*=-N^*N`$. Expanding $`Y^*JY`$ with $`J^2=1`$ now yields

```math
W^*W=Y^*JY=Tt^*JtT^*-Tt^*C^*-CtT^*+CJC^*=\Theta+\Theta^*-N^*N-DD^*.
```

It follows that

```math
\Theta+\Theta^*-(1+W^*W)=DD^*-1+N^*N\succeq0.
```

Apply the [Ostrowski–Taussky determinant inequality](grh_ostrowski_taussky.md) on the $`j`$ indices with the positive definite matrix $`1+W^*W`$. This gives $`|\det(1+W^*W)|\le 2^j|\det\Theta|`$. Moreover, $`E`$ is a coordinate inclusion of norm at most $`1`$, and $`G(A)=WE`$, so

```math
WW^*-G(A)G(A)^*=W(1-EE^*)W^*\succeq0.
```

By monotonicity of the determinant modulus under positive semidefinite increments, the determinant modulus of $`1+G(A)G(A)^*`$ is at most that of $`1+WW^*`$. The rectangular determinant identity $`\det(1+UV)=\det(1+VU)`$ converts this into

```math
|\det(1+G(A)^*G(A))|\le |\det(1+W^*W)|\le 2^j|\det\Theta|.
```

All these determinant moduli are positive. Taking reciprocals in the last bound and substituting the frame-volume identity gives

```math
\frac{\Delta_{\mathrm{fr}}(y)}{\Delta_{\mathrm{fr}}(\gamma^{-1}y)}\le \frac{(2\theta^2)^j}{|\det z|\,|\det(1+G(A)^*G(A))|}.
```

Raising the two nonnegative sides to the power $`k+n`$ and applying the monotone map $`x\mapsto[x]_+`$ proves the pointwise bound for the same $`K`$. The matrix identities and full-product integral also apply to empty index sets, with determinant $`1`$ and empty coordinate product measure of mass $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/VolumeKernel.lean#L164-L235)

```lean
/-- Fix `besselSize` y ≤ θ, e: σ ↪ j, V; R, z = Z_j (leading block) invertible. Some measurable
K has ∫K ≤
((2θ²)^j/|det z|)^(k+n)(π^|σ|/(|σ|!θ^{2|σ|}|det R|²))^k, and (Δ(y)/Δ(γ⁻¹y))^(k+n) ≤ K(A)
whenever Z(γ) = Z, `IsNormalForm` j γ, and γf₁, …, γf_j have X₀-components V + (AR,0)z. -/
lemma exists_kernel_frameVolume_le {y θ} (hθ : besselSize y ≤ θ) {σ j} [Fintype.{0} σ] (e :
  σ ↪ Fin j) (R : Matrix σ σ ℂ) (hR : R.det ≠ 0) {Z : 𝔰.FrameMat} {l : j ≤ 𝔰.n} : let i := castLE l
  let z := Z.submatrix i i
  z.det ≠ 0 → ∀ V, ∃ K, Measurable K ∧ ∫⁻ a : Matrix 𝔰.κ σ ℂ, K a ≤ .ofReal (((2 * θ ^ 2) ^ j /
  ‖z.det‖) ^ (𝔰.k + 𝔰.n) * (π ^ Fintype.card σ / (Fintype.card σ).factorial /
    (θ ^ Fintype.card σ * ‖R.det‖) ^ 2) ^ 𝔰.k) ∧ ∀ γ A, realFrameGram γ = Z → IsNormalForm j γ →
    frameX₀Part γ * inclMatrix ℂ i = V + A * R * (inclMatrix ℂ e)ᴴ * z →
    .ofReal ((frameVolume y / frameVolume (γ⁻¹ * y)) ^ (𝔰.k + 𝔰.n)) ≤ K A := by
  have ⟨ω, ι, g⟩ := _root_.exists_norm_le_of_besselSize_le hθ
  intro i z hD V
  have := (Units.norm_pos _).trans_le g
  let T := (θ • frameMatrix ω).submatrix i i
  have : T.det = θ ^ j ∧ (T.submatrix e e).det = θ ^ Fintype.card σ := by constructor
    <;> erw [det_smul_of_tower θ, det_eq_one_of_unitriangular fun _ _ ↦
    (frameMatrix_unitriangular ι _ _ ·|>.trans _)] <;> simp [i]
  have hB := (mul_mul_eq_of_mul_eq rfl).symm.trans (nonsing_inv_mul _
    (norm_pos_iff.1 (frameVolume_pos y)).isUnit)
  set B := (_ : 𝔰.FrameMat) * (_ : type_of% 𝔰.frameColsᴴ)
  let I := inclMatrix ℂ (𝔰.besselFrame ∘ i)
  let p := Z.submatrix id i * z⁻¹
  have o : p.submatrix i id = 1 := mul_nonsing_inv _ hD.isUnit
  let C := T * pᴴ * B
  let c := (V * z⁻¹ * Tᴴ - 𝔰.definiteColsᴴ * Cᴴ) * inclMatrix ℂ e
  let S := R * ((T * inclMatrix ℂ e)ᴴ * inclMatrix ℂ e)
  refine ⟨_, by fun_prop, (lintegral_eq_lmarginal_univ 0).trans_le ((hua_integral_le S ?_ c
    .one (by bound) _ (card_le_of_embedding (e.trans (castLEEmb l))) _).trans_eq
    (congrArg _ (congrArg _ ?_))), fun γ A s ⟨_, u, h⟩ v ↦ ENNReal.ofReal_mono ?_⟩
  iterate 2 simp [S, mul_inclMatrix, *, mul_comm]
  let t := γ.1.1 * I * z⁻¹
  have f : 𝔰.frameColsᴴ * 𝔰.J₁ * t = p :=
    mul_mul_eq_of_mul_eq (by simp [← s, I, inclMatrix, ← ext_iff])
  let M := B * t * z - inclMatrix ℂ i
  choose X _ w x using fun b ↦ show ∃ X Y, (B * γ.1.1 * 𝔰.frameCols) *ᵥ Y = (1 + M * pᴴ) *ᵥ X ∧
      ‖X b‖ = 1 ∧ Y b = 1 ∧ ∀ a > b, X a = 0 ∧ Y a = 0 by
    by_cases! b < j; use Pi.single b 1, Pi.single b 1
    simp_all [M, t, I, i, funext_iff, (congr($o ⟨b, ‹_›⟩) : p b = _), inclMatrix]
    obtain ⟨X, Y, e, rfl, _⟩ := h b ‹_›
    use X, Y, ?_, by simpa using congr(√‖$u‖)
    convert congr((B + M * tᴴ * 𝔰.J₁) *ᵥ $e).symm <;> simp [← mul_inclMatrix, ← f, t,
      isHermitian.eq, ← U.form_mul_inv_eq, *]
    simp [I, J₁_eq, (funext fun a ↦ besselFrame_castSucc ⟨a, by lia⟩ : 𝔰.besselFrame ∘ i = _)]
  have k : I = _ := (mul_inclMatrix 𝔰.frameCols i).symm
  let Y := 𝔰.J₁ * t * Tᴴ - Cᴴ
  let W := 𝔰.definiteColsᴴ * Y
  let G := A * S + c
  have P := PosDef.one.add_posSemidef G.posSemidef_self_mul_conjTranspose
  have n := congr(‖det $((ext_col w : _ * (of _)ᵀ = _ * (of X)ᵀ))‖)
  simp +contextual [*, M, mul_inclMatrix pᴴ, ↓det_mul, ← Matrix.mul_assoc, ↓M.det_one_add_mul_comm,
    det_of_isLowerTriangular (of _), BlockTriangular] at n
  grw [show ∑ i, _ = Gᴴ * G by ext; apply Matrix.sum_apply, det_one_add_mul_comm, show _ / _ = _ by
    simp [B, field, -conjTranspose_sub].trans congr($n⁻¹), (det_one_add_mul_comm W _ ▸
    ostrowski_taussky (Θ := -C * t * Tᴴ) (.add .one W.posSemidef_conjTranspose_mul_self)
    ?_ :).trans' (norm_det_le_norm_det_of_posSemidef P.posSemidef ?_)]
  iterate 2 simp [C, *, det_neg, pow_two, mul_pow, field, ↓det_mul, div_pow, P.det_pos.ne']
  let D := C * y.1.1
  let Q := θ⁻¹ • (ω * y)⁻¹.1.1 * I
  convert (posSemidef_bessel (E := Q) (by grw [l2_opNorm_mul, norm_smul, U.norm_inv, g,
    norm_inclMatrix_le_one] <;> simp [*, i, besselFrame_injective]) D).add
    (𝔰.zColᴴ * I * z⁻¹ * Tᴴ).posSemidef_conjTranspose_mul_self
  simp [(by simp +contextual [W, ← ext_iff, inclMatrix, J₁_eq] : 𝔰.frameColsᴴ * Y = 0 → Wᴴ * W =
    Yᴴ * (𝔰.J₁ * Y)) (by simp [Y, *, C, ← Matrix.mul_assoc, ← B.conjTranspose_mul]), Y, t,
    isHermitian.eq, mul_mul_eq_of_mul_eq mul_self, mul_mul_eq_of_mul_eq (U.form_mul_inv_eq γ).symm,
    ← D.conjTranspose_mul, show D * Dᴴ = -(C * (𝔰.J₁ * Cᴴ)) by
    simpa [D, C, B, mul_mul_eq_of_mul_eq mul_self] using congr(C * $(U.coe_inv mul_self y⁻¹) *
      Dᴴ), show D * Q = 1 by simp [D, C, mul_mul_eq_of_mul_eq hB, mul_inclMatrix pᴴ, *,
    mul_eq_one_comm (a := T), ← show y⁻¹.1.1 * I = Q * T by
    ext a b; simp_rw +zetaDelta [mul_inclMatrix]; apply congr($(frameVector_eq_sum (i b) ι) a).trans
    rw [mul_apply, sum_of_injective i] <;> simp [frameVector, field,
      i]; grind [frameMatrix_unitriangular, one_apply_ne]]]
  simp [k, J₁_eq]; abel
  convert posSemidef_bessel (norm_inclMatrix_le_one e.2) W
  simp [W, Y, G, S, c, t, k, ← sub_eq_of_eq_add v, hD, J₁_eq]; abel
```
