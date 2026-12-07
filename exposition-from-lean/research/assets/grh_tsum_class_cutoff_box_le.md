---
type: lemma
title: "Dimension-dependent bound for class-cutoff weights in a frame box"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_frame_image_inv_mul_eq_iff, grh_eq_and_mem_class_unip0, grh_tsum_class_cutoff_eq_one, grh_is_int_matrix_term_position, grh_coe_term_position, grh_exists_norm_le_of_bessel_size_le, grh_frame_vector_sub_eq_sum, grh_norm_sum_le_mul_norm_sum_frame_vector, grh_mem_bessel_u, grh_basis_scale_bessel_frame, grh_is_integral_frame_products, grh_real_frame_gram_eq_inner, grh_real_frame_gram_rat_to_inf, grh_terms_over_inv, grh_terms_over_mul]
uses_definitions: [grh_terms_over, grh_class_unip, grh_rat_to_inf, grh_boxed_points, grh_class_cutoff, grh_frame_vector, grh_shape_n, grh_box_size, grh_frame_box, grh_class_unip0, grh_bessel_frame, grh_fi_level, grh_filling_is_admissible, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_bessel_size, grh_frame_products, grh_filling_kappa, grh_filling_class_basis, grh_lat_basis, grh_to_bessel_h, grh_bessel_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tsum_classCutoff_box_le"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "513-556"
  statement_hash: "6698299809ce"
  proof_hash: "9c842971985e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be filling data of shape $`\mathfrak s`$ over $`E`$ that is [admissible](../definitions/grh_filling_is_admissible.md). Write $`b`$ for the real scale of $`S`$, $`N`$ for its prime, and $`n=\varrho+1`$. Let $`I=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$ be the basis index set, with the first and last blocks indexing the hyperbolic pairs $`(e_a,e_a^*)`$. The frame consists of $`f_a=e_a`$ for $`0\le a<\varrho`$ and $`f_\varrho=z`$.

Let $`G_S(E)`$ be the unitary group over $`E`$ with these hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$. Let $`G_1`$ be the complex unitary group for the corresponding form with $`N=1`$, and put $`G_\infty=\prod_{v\mid\infty}G_1`$. Write $`\gamma\mapsto\gamma_\infty`$ for the [homomorphism](../definitions/grh_rat_to_inf.md) $`G_S(E)\to G_\infty`$ to the rescaled archimedean components. Let $`\mathcal C_S`$ be the [double-coset space](../definitions/grh_filling_classes.md) of the finite adelic unitary group of the identity form on $`X_0`$, with the rational image on the left and the column level on the right. Let $`\mathsf G_S`$ be the [finite residue group](../definitions/grh_g_res.md), the product, over $`i\in\{0,1\}`$ and $`\mathfrak p\in\mathcal P_i`$, of the groups $`\mathrm{GL}_I`$ over the residue fields at $`\mathfrak p`$, where $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the $`i`$-th level prime.

For $`d\in\mathcal C_S`$, let $`\mathsf U_d(g)`$ be the [class unipotent group](../definitions/grh_class_unip.md) and $`\beta_d\colon G_\infty\to[0,\infty]`$ the [class cutoff](../definitions/grh_class_cutoff.md). The group $`\mathsf U_d(g)`$ consists of the rational Bessel unipotent elements $`u`$ for which $`h_d^{-1}u_fh_d`$ lies in the principal level $`K(g)`$, where $`u_f`$ is the [finite adelic image in the lattice basis](../definitions/grh_rat_to_fin.md) and $`h_d`$ is the finite adelic image of the chosen representative of $`d`$. Write $`\mathcal T(c,s,d)`$ for the [set of terms](../definitions/grh_terms_over.md) $`\gamma\in G_S(E)`$ whose finite position $`h_c^{-1}\gamma_fh_d`$ belongs to the integral lattice stabilizer and reduces to $`s`$. The set $`G_\infty^{\mathrm{box}}`$ of [boxed points](../definitions/grh_boxed_points.md) consists of those $`t\in G_\infty`$ for which, at every infinite place $`v`$, all $`t_v^{-1}f_a`$ have Euclidean norm at most $`b^{2n^2}`$ and $`\lVert t_v\rVert_{\mathsf S}\le b^{6n+2}`$. Here the [Bessel size](../definitions/grh_bessel_size.md) $`\lVert t_v\rVert_{\mathsf S}`$ is the infimum of $`\|u t_v\|_{\mathrm{op}}+1`$ over the complex Bessel subgroup $`\mathsf S`$.

Fix $`c\in\mathcal C_S`$, $`s\in\mathsf G_S`$, an arbitrary index set $`\alpha`$, $`y,y'\in G_\infty`$, $`x\in[0,\infty]`$, and maps $`k:\alpha\to\mathcal C_S`$, $`\gamma,\delta:\alpha\to G_S(E)`$, and $`w:\alpha\to[0,\infty]`$. Assume that $`p\mapsto(k(p),\delta(p))`$ is injective on $`\alpha`$. Put $`A=\{p\in\alpha:w(p)\ne0\}`$. Suppose that for every $`p\in A`$,

```math
\gamma(p)\in\mathcal T(c,s,k(p)),\qquad
\delta(p)^{-1}\gamma(p)\in \mathsf U_{k(p)}(g),\qquad
\gamma(p)_\infty^{-1}y\in G_\infty^{\mathrm{box}},\qquad
w(p)\le\beta_{k(p)}\bigl(\delta(p)_\infty^{-1}y'\bigr)x.
```

Let $`V`$ be a real linear subspace of $`\prod_{v\mid\infty}\prod_{a=0}^{n-1}\mathbb C^I`$, where each factor $`\mathbb C^I`$ carries the standard Hermitian inner product and is regarded as a real vector space. Define $`F_p(v,a)=y_v^{-1}\gamma(p)_{\infty,v} f_a`$. If $`F_p-F_q\in V`$ for every $`p\in A`$ and every $`q\in A`$, then

```math
\sum_{p\in\alpha}w(p)\le b^{6n^2\dim_{\mathbb R}V}\,x.
```

Products and inverses in $`G_\infty`$ are pointwise. The sum in $`[0,\infty]`$ is the supremum of all finite subsums, the positive real number $`b^{6n^2\dim_{\mathbb R}V}`$ is viewed in $`[0,\infty]`$, and multiplication in $`[0,\infty]`$ uses $`0\cdot\infty=\infty\cdot0=0`$.

## Proof

Put $`R=b^{2n^2}`$, $`L=b^{6n+2}`$, and $`m=(NR)^{-1}`$, with $`N`$ viewed as a real number in these estimates. The filling data give $`b\ge1000`$, $`N\ge5`$, and $`\varrho\ge10^5`$, so $`R,L,m`$ are positive. Give the space of frame tuples the maximum norm over all pairs $`(v,a)`$, using the Euclidean norm in each factor. The boxed-point hypothesis gives $`\|F_p\|\le R`$ on $`A`$. If $`A`$ is empty, the sum is zero. Assume henceforth that $`A`$ is nonempty.

Fix $`p,q\in A`$ with $`D=\|F_q-F_p\|< m`$. We show that the rational frames $`\gamma(p)(f_a)_a`$ and $`\gamma(q)(f_a)_a`$ coincide. Write $`\eta=\gamma(p)^{-1}\gamma(q)`$ and $`Y=\gamma(p)_\infty^{-1}y`$. Thus $`F_p(v,a)=Y_v^{-1}f_a`$ and $`F_q(v,a)=(\eta_{\infty,v}^{-1}Y_v)^{-1}f_a`$, in the notation of [moved frame vectors](../definitions/grh_frame_vector.md). The [inversion](grh_terms_over_inv.md) and [multiplication](grh_terms_over_mul.md) laws for terms give $`\eta\in\mathcal T(k(p),1,k(q))`$, since the reductions of $`\gamma(p)`$ and $`\gamma(q)`$ are both $`s`$.

Write $`J_N`$ for the rational Gram matrix, $`J_1`$ for its complex counterpart with $`N=1`$, and $`Z(u)_{aj}=f_a^\dagger J_Nu f_j`$ for the entries of the [frame product matrix](../definitions/grh_frame_products.md). Each entry of $`Z(\eta)`$ is integral over $`\mathbb Z`$ by [integrality of the frame pairings](grh_is_integral_frame_products.md). The entries of $`Z(1)`$ are ordinary integers, since the frame Gram matrix is zero except for the entry $`-N`$ at $`(\varrho,\varrho)`$. Write $`\kappa_v`$ for the [real scale](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$. Applying [the rescaling formula for frame Gram entries](grh_real_frame_gram_rat_to_inf.md) and [their description as inner products](grh_real_frame_gram_eq_inner.md) to $`\eta`$ and to $`1`$, then subtracting, gives

```math
\frac{\kappa_v^{\varrho-a}\kappa_v^{\varrho-j}}{N}\,\Phi_v\bigl(Z(\eta)_{aj}-Z(1)_{aj}\bigr)
=\bigl\langle F_p(v,a),J_1\bigl(F_q(v,j)-F_p(v,j)\bigr)\bigr\rangle_{\mathrm{Euc}}.
```

By the inner-product bound for $`J_1`$, the right-hand side has absolute value at most $`RD`$. Since $`|\kappa_v|\ge1`$ by admissibility and both exponents in the numerator are nonnegative, we have $`|\Phi_v(Z(\eta)_{aj}-Z(1)_{aj})|\le NRD<1`$ at every infinite place. The vanishing criterion for algebraic integers small at every infinite place therefore gives $`Z(\eta)=Z(1)`$.

For each frame index $`j`$, set $`d=(\eta-1)f_j`$. The frame-product equality gives $`f_a^\dagger J_N d=0`$ for every $`a`$. Pairing with the $`e_a`$ makes the final-block coordinates of $`d`$ vanish, and pairing with $`z`$ makes the $`z`$ coordinate vanish because $`N\ne0`$. Since $`\eta`$ preserves $`J_N`$, expanding $`(f_j+d)^\dagger J_N(f_j+d)=f_j^\dagger J_N f_j`$ gives $`d^\dagger J_Nd=0`$. The two cross terms vanish by the frame-product equality and Hermitian symmetry. As the final block of $`d`$ is zero, the hyperbolic blocks contribute zero to $`d^\dagger J_Nd`$. The middle component thus has zero value under the middle form and has zero $`z`$ coordinate. By the vanishing of isotropic middle vectors with zero last coordinate it vanishes. This proves that the frame images of $`\eta`$ and $`1`$ agree on the middle and final rows.

For a fixed column $`j`$, write $`d_a=((\eta-1)f_j)_{e_a}`$ for its remaining entries. To see that they are algebraic integers, write $`B_h`$ for the [basis matrix](../definitions/grh_filling_class_basis.md) of the class-$`h`$ lattice. Its two factors are the embedded class representative acting on $`X_0`$ and the [lattice basis change](../definitions/grh_lat_basis.md) $`B^{\mathrm{lat}}`$. The block formula for the [embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$ of the identity-form unitary group gives the identity on the first and last blocks and fixes $`z`$. The block formula for the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) $`B^{\mathrm{lat}}(\bar\pi)`$, evaluated at the filling’s finite idele $`\bar\pi`$, likewise gives the identity on the first and last blocks and fixes $`z`$. Thus $`B_h`$ fixes every frame vector and left multiplication by $`B_h^{-1}`$ preserves the first rows. By [the formula for the term position](grh_coe_term_position.md), the finite position of $`\eta`$ is $`B_{k(p)}^{-1}\eta_f B_{k(q)}`$, with $`\eta_f`$ the entrywise finite adelic image of $`\eta`$. Its $`(e_a,f_j)`$ entry is the finite adelic image of $`(\eta f_j)_{e_a}`$. This entry is integral at every finite place by [entrywise integrality of the term position](grh_is_int_matrix_term_position.md). The characterization of integral diagonal finite adeles shows that $`(\eta f_j)_{e_a}`$ is integral over $`\mathbb Z`$. Subtracting the corresponding entry of $`f_j`$ gives the asserted integrality of $`d_a`$.

We show that $`d_a=0`$ by descending induction on $`a`$ from $`\varrho-1`$ to $`0`$. At each $`v`$, the cut condition on $`Y_v`$ and [the operator-norm bound from Bessel size](grh_exists_norm_le_of_bessel_size_le.md) give $`u_v`$ in the complex Bessel unipotent subgroup with $`\|u_vY_v\|_{\mathrm{op}}\le L`$. Write $`s_{v,i}=\kappa_v^{\varrho-i}/\sqrt N`$ for the nonzero scale of $`f_i`$, as given by [the basis scales along the Bessel frame](grh_basis_scale_bessel_frame.md). Since the middle and final rows of the two rational frame images agree, [the difference formula for transported frame vectors](grh_frame_vector_sub_eq_sum.md) gives

```math
F_q(v,j)-F_p(v,j)=\sum_{i=0}^{\varrho-1}\Phi_v(d_i)\frac{s_{v,j}}{s_{v,i}}Y_v^{-1}f_i.
```

Apply $`u_vY_v`$ to this identity and take its $`e_a`$ coordinate. The first block of $`u_v`$ is upper unitriangular by [the entrywise criterion for the Bessel unipotent subgroup](grh_mem_bessel_u.md) and the [levels](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ of the split indices, so the terms with $`i< a`$ have zero $`e_a`$ coordinate and the diagonal entry at $`i=a`$ is $`1`$. The terms with $`i>a`$ vanish by induction. The resulting coordinate is $`\Phi_v(d_a)s_{v,j}/s_{v,a}`$, whose absolute value is at most $`LD`$. Since $`1\le|\kappa_v|\le b^{23}`$, we have

```math
\left|\frac{s_{v,a}}{s_{v,j}}\right|=|\kappa_v|^{j-a}\le |\kappa_v|^{\varrho}\le b^{23\varrho},
```

where $`j-a`$ in the ratio is an integer exponent. The bound $`\varrho\ge10^5`$ gives $`6n+2+23\varrho\le2n^2`$, so $`|\Phi_v(d_a)|\le b^{23\varrho}LD\le RD<1/N\le1`$ at every $`v`$. Applying the vanishing criterion to the algebraic integer $`d_a`$ closes the induction. This works in every frame column. Thus $`\eta`$ fixes the frame pointwise, which proves that the rational frames of $`\gamma(p)`$ and $`\gamma(q)`$ coincide.

Let $`\mathcal F`$ be the range of the rational frame map $`p\mapsto(\gamma(p)f_a)_a`$ on $`A`$. Choose one representative $`p`$ for each frame in $`\mathcal F`$ and fix any $`p_*\in A`$. The vectors $`F_p-F_{p_*}`$ associated to the representatives lie in $`V`$ and have norm at most $`2R`$. Two representatives of distinct frames have distance at least $`m`$ by the implication just proved. The space $`V`$ is finite-dimensional because the sets of infinite places, frame indices, and basis indices are finite. Consequently the packing bound for separated points with radius $`2R`$ and separation $`m`$ gives

```math
|\mathcal F|\le (1+4R/m)^{\dim_{\mathbb R}V}=(1+4NR^2)^{\dim_{\mathbb R}V}.
```

In particular $`\mathcal F`$ is finite. Admissibility gives $`N\le b^{60n}`$. Since $`b\ge1000`$ and $`60n+4n^2+1\le6n^2`$ for $`n\ge100001`$,

```math
1+4NR^2\le 1+4b^{60n+4n^2}\le5b^{60n+4n^2}\le b^{60n+4n^2+1}\le b^{6n^2}.
```

Now fix a fiber $`A_0`$ of the frame map on $`A`$, choose $`p_0\in A_0`$, and put $`k_*=k(p_0)`$. Since [equal Bessel frame images force equal target classes](grh_eq_and_mem_class_unip0.md), for each $`q\in A_0`$ we have $`k(q)=k_*`$ and $`\gamma(q)^{-1}\gamma(p_0)\in \mathsf U^0_{k_*}(g)\subseteq \mathsf U_{k_*}(g)`$, where $`\mathsf U^0_{k_*}(g)`$ is the [frame-fixing subgroup](../definitions/grh_class_unip0.md). Together with the support hypothesis this gives

```math
u_q=\delta(q)^{-1}\gamma(p_0)=\bigl(\delta(q)^{-1}\gamma(q)\bigr)\bigl(\gamma(q)^{-1}\gamma(p_0)\bigr)\in \mathsf U_{k_*}(g).
```

If $`u_q=u_{q'}`$, cancellation gives $`\delta(q)=\delta(q')`$, and the common class label and injectivity hypothesis give $`q=q'`$. With $`Y'=\gamma(p_0)_\infty^{-1}y'`$, the homomorphism property gives $`(u_q)_\infty Y'=\delta(q)_\infty^{-1}y'`$. We may therefore sum the weight bounds along the injection $`q\mapsto u_q`$. Since [the class cutoff sums to one over the rational unipotent subgroup](grh_tsum_class_cutoff_eq_one.md),

```math
\sum_{q\in A_0}w(q)\le \left(\sum_{u\in \mathsf U_{k_*}(g)}\beta_{k_*}\bigl(u_\infty Y'\bigr)\right)x=x.
```

The reindexing inequality follows from the finite-subsum description of nonnegative sums. Factoring $`x`$ out of the sum in $`[0,\infty]`$ is valid also for $`x=0`$ and $`x=\infty`$.

Every finite subsum of the weights on $`A`$ splits among the frame fibers and is bounded by $`|\mathcal F|x`$. Taking the supremum over finite subsums, dropping the zero terms outside $`A`$, and applying the cardinality bound proves the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L513-L556)

```lean
/-- Frame count: let w_p ≤ β_{k_p}(δ_p⁻¹y')·x, with p ↦ (k_p, δ_p) injective. If, where w_p ≠ 0,
γ_p ∈ δ_p𝖴_{k_p}(g) lies over (c,s,k_p), γ_p⁻¹y ∈ `Filling.boxedPoints`, and the frames y⁻¹γ_pf
differ in a real subspace V, then ∑w_p ≤ b^(6(ϱ+1)² dim V)·x. -/
lemma tsum_classCutoff_box_le {c s α y y' x} {k γ δ w : α → _} (hi : ∀ {p q}, k p = k q → δ p = δ
  q → p = q) (H : ∀ p ∈ w.support, γ p ∈ S.termsOver c s (k p) ∧ (δ p)⁻¹ * γ p ∈ S.classUnip (k p) ∧
  (S.ratToInf (γ p))⁻¹ * y ∈ S.boxedPoints ∧ w p ≤ S.classCutoff (k p) ((S.ratToInf (δ p))⁻¹ * y') *
  x) {V : Submodule ℝ _} (hV : let F p v := frameVector ((S.ratToInf (γ p) v)⁻¹ * y v); ∀ᵉ
    (p ∈ w.support) (q ∈ w.support), F p - F q ∈ V) :
  ∑' p, w p ≤ .ofReal (S.b ^ (6 * 𝔰.n ^ 2 * finrank ℝ V)) * x := S.of_size_bounds fun _ _ _ o ↦ by
  intros; rw [← tsum_subtype_support]
  have ⟨r, ε⟩ : 0 < S.boxSize ∧ 0 < S.N * S.boxSize := by simp [boxSize, *]
  generalize w.support = A at *; choose K hδ hB h using Subtype.forall'.1 H
  refine (exists_image_eq_injOn_of_subset_range le_rfl).elim fun u ⟨e, i⟩ ↦
    tsum_le_of_encard_range_le _ (e ▸ i.encard_image ▸ .trans' ?_ (encard_le_of_separated (f :=
    fun p ↦ (⟨_, hV _ (choice ⟨p⟩).2 _ p.2⟩ : V)) (inv_pos.2 ε) (add_pos r r).le (fun p a q b ↦
    Not.imp_symm fun n ↦ i a b (frameImage_inv_mul_eq_iff.1 ?_)) (by simp_all [norm_sub_le_of_le,
    frameBox]))) (K · |> termsOver.eq_and_mem_classUnip₀ <| K ·)
    (R := fun p q ↦ k p = k q ∧ (γ p)⁻¹ * γ q ∈ S.classUnip₀ (k p)) fun B H p a o ↦ by
    grw [← one_mul x, ← tsum_classCutoff_eq_one (k p) (S.ratToInf (γ p)⁻¹ * y'),
      ← tsum_comp_le_tsum_of_injective
      (f := fun q ↦ ⟨_, (o q q.2 p a).1 ▸ mul_mem (hδ ⟨_, H q.2⟩) (o q q.2 p a).2.1⟩)
      fun q r this ↦ Subtype.ext (hi (o _ q.2 _ r.2).1 (by simpa)), ← ENNReal.tsum_mul_right]
    gcongr with q; simpa [o q _ p a] using h ⟨_, H q.2⟩
  grw [pow_mul, N_le, boxSize, ← two_mul, o, o]; simp [← pow_add, ← pow_succ', field]
  grw [one_le_pow₀ ‹_›, ← two_mul, o, ← pow_succ']; gcongr; nlinarith [S.ϱ_le]
  set g := _ * γ q; let F u v := frameVector ((S.ratToInf u v)⁻¹ * ((S.ratToInf (γ p))⁻¹ * y) v)
  have J {f : _ → E} (z : ∀ {s c γ}, γ ∈ S.termsOver _ s c → IsIntegral ℤ (f γ)) a (h : ∀ v, _ ≤ _
    * ‖F g v a - F 1 v a‖) := sub_eq_zero.1 (eq_zero_of_norm_Φ ((@z _ _ g (.mul (.inv (K p))
    (K q))).sub (z (S.classUnip _).one_mem.2)) fun v ↦ (h v).trans_lt
    ((lt_div_iff₀' ε).1 (by simp_all [g, F, pi_norm_lt_iff])))
  suffices _ from Matrix.ext (Sum.rec (WellFoundedGT.fix fun a I b ↦ J (f := (·.1 _ _))
    (by have := termsOver.isIntMatrix_termPosition · (.inl a) (𝔰.besselFrame b); cases b <;>
    simpa [coe_termPosition]) b fun v ↦ by
    choose w hw r using exists_norm_le_of_besselSize_le (hB p v).2
    grw [frameVector_sub_eq_sum (Matrix.ext this),
      ← (div_le_iff₀' _).2 (norm_sum_le_mul_norm_sum_frameVector _ _ (.inl a)),
      r, sum_eq_single a (by clear * - I hw; simp_all [mem_besselU, FI.level]; grind)] <;>
      simp [mem_besselU.1 hw, ↓basisScale_besselFrame, field, ↓Units.norm_pos]
    grw [abs_kappa_le, ← one_le_abs_kappa, ← pow_mul, boxSize, ← S.N_prime.one_le, Nat.sub_le]
    simp [← pow_add]; gcongr; nlinarith [S.ϱ_le]) this)
  have h a b := J (isIntegral_frameProducts · b a) a fun v ↦ by
    grw [mul_assoc, ← (hB p v).1 b, ← norm_inner_J₁_le, map_sub, map_sub, inner_sub_right]
    simp [F, ↓← realFrameGram_eq_inner, ↓realFrameGram_ratToInf, ← mul_sub, ← pow_add,
      field]; bound [S.one_le_abs_kappa]
  rcases congr(diag $(g.2)), (S.eq_zero_of_ratMiddle_form_eq_zero <|
    (g.1.1 - 1).col · ∘ .inr ∘ .inl)
  simp_all [frameGram, splitGram, middleGram, forall_fin_succ']
```
