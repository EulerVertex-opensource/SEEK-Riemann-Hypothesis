---
type: lemma
title: "A dimension bound for the preimage of a subspace under a projected translate"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_unip_covolume_pos, grh_amplitude_sum_split, grh_self_adjoint, grh_re_trace_bessel_s_le, grh_sum_norm_amplitude_sum_le, grh_finrank_sub_le_re_inner_dyad_sum, grh_amplitude_sum_bessel_s_one, grh_inner_dyad_sum, grh_sum_le_of_positive_type, grh_bessel_degree_pos, grh_as_algebra_hom_eq_sum, grh_is_central_proj_pi_tensor_elem, grh_mass_pos, grh_mem_bessel_s_iff_frame_image, grh_as_algebra_hom_pi_tensor_elem_mul_single, grh_inner_sum_sum_eq_card_mul]
uses_definitions: [grh_weil_data, grh_amplitude_sum, grh_g_res, grh_bessel_degree, grh_mass_2, grh_is_spread, grh_rat_middle, grh_column_dim, grh_energy, grh_main_energy, grh_filling_classes, grh_bessel_coord, grh_filling_is_admissible, grh_bessel_index, grh_unip_covolume, grh_dyad_sum, grh_is_central_proj, grh_pi_tensor_elem, grh_bessel_frame, grh_filling_2, grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.Fits.exists_translate_finrank_comap_le"
  module: "New.Filling.Moments"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Moments.lean"
  lines: "301-345"
  statement_hash: "2d198b16f315"
  proof_hash: "9d9a6cc72fd3"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type, let $`\mathfrak s`$ be a shape of rank $`r`$, and let $`S`$ be an admissible filling of shape $`\mathfrak s`$ over $`E`$. Let $`V`$ be a complex inner-product space and suppose $`E`$ is equipped with Weil data $`\mathcal W_E`$. For $`i\in\{0,1\}`$ put

```math
G_i=\prod_{w\in \mathcal P^{S}(i)}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w),\qquad G=G_0\times G_1=\mathsf G_S.
```

Here $`I_{\mathrm{Bessel}}`$ is the Bessel basis index set of $`\mathfrak s`$ and $`k_w`$ is the residue field at $`w`$. Write $`J=\mathcal C_S\times I_{S,\mathrm{coord}}`$ and $`D=|J|=\dim_{\mathrm{col}}(S)`$. For $`x,y\in J`$ and $`s\in G`$, let $`A_T(x,s,y)`$ be the $`(x_2,y_2)`$ coordinate of the full amplitude sum $`A_{S,\mathrm{full},T}(x_1,s,y_1)`$ over the rational subset $`T`$, and write $`A=A_{U(J_{T_N})(E)}`$ for the sum over all rational elements of $`U(J_{T_N})(E)`$. The amplitude sum uses the convention that the sum of a nonsummable family is zero.

Let $`g_i\in\mathbb C[G_i]`$ for $`i=0,1`$, let $`c\in\mathbb R`$, assume $`V`$ is finite-dimensional, and let $`\rho`$ be a complex representation of $`G`$ on $`V`$ such that $`\langle\rho(s)u,\rho(s)v\rangle=\langle u,v\rangle`$ for all $`s\in G`$ and $`u,v\in V`$. Let $`Q:\mathbb C^J\to V`$ be complex-linear, where $`\mathbb C^J`$ has its Euclidean inner product and coordinate basis $`(e_x)_{x\in J}`$. Suppose that for all $`s\in G`$ and $`x,y\in J`$,

```math
\langle\rho(s)Qe_y,Qe_x\rangle=c\,A(x,s,y),
```

with the inner product conjugate-linear in its first variable. Suppose that each $`g_i`$ is a central idempotent and that, for each $`i`$, the real part of the coefficient of $`1-g_i`$ at the identity of $`G_i`$ is at most $`({b_S}^8)^{-1}/2`$. Assume $`c>0`$. Let $`\widehat\rho:\mathbb C[G]\to\mathrm{End}_{\mathbb C}(V)`$ be the algebra extension of $`\rho`$, set $`R=\widehat\rho(\bigotimes_{i=0}^1g_i)`$, and put $`W=\mathrm{im}R`$. Suppose that

```math
\dim_{\mathbb C}W\le |G|\,(\deg S)\,\mathrm{mass}(E,r).
```

Here the tensor element has coefficient $`\prod_i g_i(s_i)`$ at $`(s_0,s_1)`$, with $`g_i(s_i)`$ denoting a group-algebra coefficient. The degree is the product of the local Bessel degrees and the mass is that of the standard Hermitian lattice genus of rank $`r`$.

Then for every complex subspace $`F\le W`$, with $`\phi=\dim_{\mathbb C}F/\dim_{\mathbb C}W`$, there exists $`s\in G`$ such that

```math
\dim_{\mathbb C}\{v\in\mathbb C^J:R\rho(s)Qv\in F\}\le \frac{1+\phi+19({b_S}^4)^{-1}}{2}\,D.
```

The ratio defining $`\phi`$ is real and is zero when $`W=0`$, by the convention that division by zero gives zero.

## Proof

The Weil datum $`\mathcal W_E`$ supplies a primitive $`5040`$th root of unity in $`E`$ by [Definition A.85](../definitions/grh_weil_data.md). Thus $`E`$ is stably unramified by [Definition A.111](../definitions/grh_stably_unram.md). We use stable unramifiedness for the amplitude split and the primitive root of unity for the identity-amplitude calculation and both applications of the row-norm bound.

Put $`b=b_S`$, $`\delta=(b^4)^{-1}`$, $`\nu=d_{\mathrm{unip},S}`$, and $`M=(\deg S)\,\mathrm{mass}(E,r)`$. The filling bound $`b\ge1000`$ gives $`b>0`$ by [Definition A.612](../definitions/grh_filling_2.md) and [Lemma A.664](grh_of_size_bounds.md). The unipotent covolume, Bessel degree, and mass are positive by [Lemmas A.641](grh_unip_covolume_pos.md), [A.659](grh_bessel_degree_pos.md), and [A.174](grh_mass_pos.md), respectively. Hence $`\nu>0`$ and $`M>0`$. The chosen place sets, residue fields, and Bessel index set are finite, so $`G`$ is finite.

Set $`t=(c\nu)^{-1/2}`$, $`P=tQ`$, and $`P_s=\rho(s)P`$. Applying the unitary operator $`\rho(a^{-1})`$ to both vectors and using $`t^2c=\nu^{-1}`$ gives, for $`a,d\in G`$ and $`x,y\in J`$,

```math
\langle P_d e_y,P_a e_x\rangle=\frac{A(x,a^{-1}d,y)}{\nu}.
```

Let $`\mathcal B`$ be the rational Bessel subgroup of $`U(J_{T_N})(E)`$, characterized by the unitriangular conditions on the frame for the middle Gram matrix $`T_{S,E}`$ in [Lemma A.568](grh_mem_bessel_s_iff_frame_image.md). Apply [Lemma A.669](grh_amplitude_sum_split.md) on the full side with $`T=U(J_{T_N})(E)`$ and $`U=\mathcal B`$. This gives $`A=A_{\mathcal B}+A_{\mathcal B^c}`$, where the complement is taken in $`U(J_{T_N})(E)`$. [Lemma A.678](grh_amplitude_sum_bessel_s_one.md) gives $`A_{\mathcal B}(x,1,y)=\nu\,\mathbf 1_{x=y}`$.

Thus the coordinate of $`(P_s^*P_s-I)e_x`$ at $`y`$ is

```math
\langle P_s e_y,P_s e_x\rangle-\mathbf 1_{x=y}
=\frac{A_{\mathcal B^c}(x,1,y)}{\nu}.
```

Apply [Lemma A.681](grh_sum_norm_amplitude_sum_le.md) with $`i=0`$ and the identity of $`\mathbb C[G_0]`$. This central idempotent has coefficient $`1`$ at the group identity and zero elsewhere. The row indexed by $`x`$ in that bound consists of the coordinates just computed. Hence for every $`s\in G`$,

```math
\sum_{x\in J}\|(P_s^*P_s-I)e_x\|\le\delta D.
```

For $`i=0,1`$, set $`h_i=1-g_i`$ and let $`\iota_i:G_i\to G`$ be the factor inclusion. Define

```math
\begin{aligned}
L_0&=\widehat\rho(h_0\otimes 1), & L_1&=\widehat\rho(1\otimes h_1),\\
L_{01}&=\widehat\rho(h_0\otimes h_1), & L&=I-R.
\end{aligned}
```

The $`h_i`$ are central idempotents. By [Lemma A.44](grh_is_central_proj_pi_tensor_elem.md), the tensors defining $`R,L_0,L_1,L_{01}`$ are central idempotents, and the algebra homomorphism $`\widehat\rho`$ sends them to idempotents. Apply [Lemma A.40](grh_self_adjoint.md) with $`\sigma=\mathrm{id}`$ and the given invariant inner product. Thus $`R,L_0,L_1,L_{01}`$ are orthogonal projections, and $`L=I-R`$ is an orthogonal projection as well. Expanding the tensor of $`(1-h_0,1-h_1)`$ using [Definition A.41](../definitions/grh_pi_tensor_elem.md) gives $`L=L_0+L_1-L_{01}`$.

By [Lemmas A.42](grh_as_algebra_hom_pi_tensor_elem_mul_single.md) and [A.15](grh_as_algebra_hom_eq_sum.md), the group-algebra expansion gives $`L_i=\sum_{u\in G_i}h_i(u)\rho(\iota_i(u))`$. In the normalized coefficient identity take $`a=\iota_i(u)`$ and $`d=1`$. Linearity in the second slot gives

```math
\sum_{x\in J}\langle Pe_x,L_iPe_x\rangle
=\sum_{u\in G_i}h_i(u)\sum_{x\in J}\frac{A(x,\iota_i(u)^{-1},x)}{\nu}.
```

The real part of the $`\mathcal B`$ contribution is at most $`\delta D`$ by [Lemma A.686](grh_re_trace_bessel_s_le.md), since $`h_i`$ is a central idempotent and $`\mathrm{Re}h_i(1)\le b^{-8}/2`$. For the complementary contribution, put

```math
C_i(x,y)=\sum_{u\in G_i}h_i(u)\frac{A_{\mathcal B^c}(x,\iota_i(u)^{-1},y)}{\nu}.
```

Then $`\mathrm{Re}C_i(x,x)\le\|(C_i(x,y))_{y\in J}\|_2`$. Summing over $`x`$ and applying [Lemma A.681](grh_sum_norm_amplitude_sum_le.md) to $`h_i`$ gives a further bound of $`\delta D`$. Thus $`\sum_{x\in J}\langle Pe_x,L_iPe_x\rangle\le2\delta D`$, with each summand real because $`L_i`$ is an orthogonal projection. Also $`\langle Pe_x,L_{01}Pe_x\rangle=\|L_{01}Pe_x\|^2\ge0`$. Since $`L`$ is an orthogonal projection, its expansion gives $`\sum_{x\in J}\|LPe_x\|^2\le4\delta D`$.

Conjugation by a group element permutes the group basis, and the coefficients of the tensor defining $`R`$ are constant on conjugacy classes. Thus the tensor commutes with every group element. Applying $`\widehat\rho`$ shows that $`L`$ commutes with $`\rho(s)`$, and unitarity gives

```math
\sum_{x\in J}\|LP_se_x\|^2=\sum_{x\in J}\|LPe_x\|^2\le4\delta D
```

for every $`s\in G`$.

Fix $`F\le W`$, view it in $`V`$ as $`F_V`$, and put $`f=\dim_{\mathbb C}F`$ and $`U_s=\{v\in\mathbb C^J:R\rho(s)Qv\in F\}`$. For $`v\in U_s`$, one has $`P_sv-LP_sv=RP_sv=tR\rho(s)Qv\in F_V`$. Fix an orthonormal basis of $`V`$ for the dyadic sums in [Definition A.479](../definitions/grh_dyad_sum.md). Let $`X_s`$ be the dyadic sum of $`(P_se_x)_{x\in J}`$ and $`Y`$ the dyadic sum of an orthonormal basis of $`F_V`$. Apply [Lemma A.481](grh_finrank_sub_le_re_inner_dyad_sum.md) to $`P_s,L,U_s,F_V`$ with $`\varepsilon=\delta D`$, using the Gram-error bound and the bound on $`\sum_{x\in J}\|LP_se_x\|^2`$. This gives

```math
\dim_{\mathbb C}U_s\le5\delta D+\mathrm{Re}\langle X_s,Y\rangle.
```

Let $`\Theta(s)`$ be the energy over $`\{s\}`$ of the full amplitude family $`A_{S,\mathrm{full},U(J_{T_N})(E)}`$. By [Definition A.642](../definitions/grh_energy.md), expanding the Euclidean norm in coordinates yields

```math
\Theta(s)=\sum_{x,y\in J}\left|\frac{A(x,s,y)}{\nu}\right|^2.
```

The dyadic inner-product formula in [Lemma A.480](grh_inner_dyad_sum.md) and the normalized coefficient identity give

```math
\langle X_a,X_d\rangle
=\sum_{x,y\in J}|\langle P_d e_y,P_a e_x\rangle|^2
=\Theta(a^{-1}d).
```

For each $`\Omega\subseteq G`$, summing $`\Theta(s)`$ over $`\Omega`$ gives the energy over $`\Omega`$ by finite summation. Apply [Lemma A.688](grh_sum_le_of_positive_type.md) in the dyad tensor space to $`s\mapsto X_s`$, with the chosen subset of level-zero places empty. The support condition is vacuous. At every level-zero place, take the inverse-adjoint choice and the constant-one vector in frame coordinates. This vector is nonzero because the frame contains $`z`$ by [Definition A.58](../definitions/grh_bessel_frame.md). Using $`d_{\mathrm{main}}=D^2/M`$ from [Definition A.660](../definitions/grh_main_energy.md), we get

```math
\sum_{s\in G}\Theta(s)\le(1+9\delta)\frac{D^2}{M}.
```

Write $`n=|G|>0`$. For each $`u\in G`$ there are exactly $`n`$ pairs $`(a,d)`$ with $`a^{-1}d=u`$. [Lemma A.463](grh_inner_sum_sum_eq_card_mul.md) yields $`\|\sum_{s\in G}X_s\|^2=n\sum_{s\in G}\Theta(s)`$. [Lemma A.480](grh_inner_dyad_sum.md) applied to the orthonormal basis of $`F_V`$ gives $`\|Y\|^2=f`$. By Cauchy–Schwarz,

```math
\frac{1}{n}\sum_{s\in G}\mathrm{Re}\langle X_s,Y\rangle
\le D\sqrt{(1+9\delta)\frac{f}{nM}}.
```

Since $`F\le W`$, we have $`f=\phi\dim_{\mathbb C}W`$ even when $`W=0`$, in which case both sides are zero. With $`\phi\ge0`$, the rank assumption gives $`f/(nM)\le\phi`$. By $`2\sqrt{uv}\le u+v`$ for $`u,v\ge0`$, the last average is at most $`D(1+9\delta+\phi)/2`$. Averaging the pointwise dimension bound gives

```math
\frac{1}{n}\sum_{s\in G}\dim_{\mathbb C}U_s
\le5\delta D+\frac{D}{2}(1+9\delta+\phi)
=\frac{D}{2}(1+\phi+19\delta).
```

At least one $`s`$ in the nonempty finite group has $`\dim_{\mathbb C}U_s`$ at most this bound. This gives the required inequality for the arbitrary subspace $`F`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Moments.lean#L301-L345)

```lean
/-- Filling: let ρ be unitary, ⟨ρ(s)Qe_y, Qe_x⟩ = c·(amplitude sums), c > 0, R = ρ(∏g_i) for
central idempotents with Re(1−g_i)(1) ≤ b⁻⁸/2, rank R ≤ |𝖦|·deg·mass. Each subspace F of im
R, of share φ, has an s with dim (Rρ(s)Q)⁻¹F ≤ ½(1 + φ + 19b⁻⁴)D_c. -/
lemma Fits.exists_translate_finrank_comap_le [WeilData E] {g c} [Module.Finite ℂ V] {ρ :
  Representation ℂ _ V} (hρ : ∀ s x y, ⟪ρ s x, ρ s y⟫_ℂ = ⟪x, y⟫_ℂ) {Q :
  EuclideanSpace ℂ (_ × _) →ₗ[ℂ] V} (hQ : ∀ s x y, ⟪ρ s (Q (.single y 1)), Q (.single x 1)⟫_ℂ =
  ofReal c * S.amplitudeSum .univ x.1 s y.1 (x.2, y.2)) (hg : ∀ i, IsCentralProj (g i)) (hb : ∀ i,
  ((1 - g i).coeff 1).re ≤ (S.b ^ 8)⁻¹ / 2) (hc : 0 < c) (hD : finrank ℂ (ρ.asAlgebraHom
  (piTensorElem g)).range ≤ Nat.card S.GRes * S.besselDegree * mass E 𝔰.r) : IsSpread
  ((ρ.asAlgebraHom (piTensorElem g)).rangeRestrict ∘ₗ ρ · ∘ₗ Q) (19 / 2 * (S.b ^ 4)⁻¹) := by
  set R := ρ.asAlgebraHom (piTensorElem g); intro F φ; apply S.of_size_bounds; intros
  obtain ⟨⟨t, ht⟩, G, B, o⟩ := (isSquare_iff.2 (mul_pos hc S.unipCovolume_pos).le).inv,
    IsCentralProj.piTensorElem hg, S.amplitudeSum_split .univ (S.ratMiddle E).besselSᶜ,
    (hg · |>.one_sub); let P := t • Q
  have hu a b x y : ⟪ρ b (P (.single y 1)), ρ a (P (.single x 1))⟫_ℂ =
      S.amplitudeSum .univ x.1 (a⁻¹ * b) y.1 (x.2, y.2) / S.unipCovolume := hρ a⁻¹ .. ▸ by
    simp [← End.mul_apply, ← map_mul, P, ← mul_assoc, ← ofReal_mul, ← ht, hQ, field, hc.ne']
  have pr {z} (hz : IsCentralProj z) y : ⟪_, _⟫_ℂ = _ :=
    (hz.self_adjoint ρ 1 (innerₛₗ ℂ) hρ y _).trans congr(⟪y, $(hz.1.map ρ.asAlgebraHom) y⟫_ℂ)
  have hb' i := add_le_add (S.re_trace_besselS_le (o i) (hb i)) ((sum_norm_amplitudeSum_le i
    (o i)).trans' (sum_le_sum fun a _ ↦ (PiLp.norm_apply_le _ a).trans' (re_le_norm _)))
  refine (exists_le_of_sum_le univ_nonempty (g := fun _ ↦ S.columnDim / 2 * (1 + 9 * (S.b ^ 4)⁻¹ +
    φ)) ((sum_le_sum fun s _ ↦ finrank_sub_le_re_inner_dyadSum (stdOrthonormalBasis ..) (ρ s ∘ₗ P)
    (ρ.asAlgebraHom (1 - piTensorElem g)) (F.comap (R.rangeRestrict ∘ₗ ρ s ∘ₗ Q)) (F.map
    R.range.subtype) (Eq.trans_le ?_ (S.sum_norm_amplitudeSum_le 0 (.one_sub ⟨.zero, by simp⟩)))
    fun _ ↦ (⟨_, F.smul_mem t ·, by simp [P, R]⟩)).trans ?_)).imp fun s h ↦ ?_
  · congr! 2; ext; rw [← basisFun_inner]
    simp [inner_sub_right, LinearMap.adjoint_inner_right, inner_single_left, hu,
      amplitudeSum_besselS_one, ite_div, add_div, B, apply_ite, S.unipCovolume_pos.ne',
      Finsupp.single_apply, MonoidAlgebra.one_def]; grind
  · grw [← re_sum, ← sum_inner, re_le_norm, norm_inner_le_norm, ← sq_le_sq₀, mul_pow,
      @norm_sq_eq_re_inner ℂ, inner_sum_sum_eq_card_mul (energy (S.amplitudeSum .univ) {·}) ?H]
    simp [@norm_sq_eq_re_inner ℂ, ↓inner_dyadSum, apply_ite, ← Submodule.coe_inner, mul_pow,
      ← show φ *
      _ = _ from div_mul_cancel_of_imp (mod_cast by bound [F.finrank_le]), orthonormal_iff_ite.1]
    grw [sum_le_of_positive_type (fun _ ↦ by unfold energy; positivity) _ ?H ∅ (fun _ ↦
      ⟨⊤, 1, by simp⟩) _ nofun, hD, ← four_mul_le_sq_add]
    simp [mainEnergy]; field_simp [mass_pos, besselDegree_pos, ne_of_gt]; any_goals positivity
    repeat norm_num [energy, sum_filter, norm_sq_eq, sum_prod_type, sum_div, hu, div_pow,
      @sum_comm S.Classes _ S.BesselCoord, @sum_comm S.GRes]
  have k := univ.sum_nonneg' fun y ↦ pr (.piTensorElem o) (P (.single y 1)) ▸ inner_self_nonneg
  simp [add_div, show piTensorElem (1 - g ·) = ∑ i,
    piTensorElem (Pi.mulSingle i (1 - g i)) - (1 - piTensorElem g) by
    ext; simp [← map_one piTensorElem, -map_one]; ring, ↓@norm_sq_eq_re_inner ℂ, ↓hρ, columnDim,
    ↓pr G.one_sub, mul_add, mul_sum, @sum_comm (_ × _), asAlgebraHom_piTensorElem_mulSingle, B, (by
    simpa using congr(ρ.asAlgebraHom $(G.2.commute (.single s 1)) ·).symm),
    asAlgebraHom_eq_sum (ρ.comp _), by simpa using (hu · 1)] at *
  linarith
```
