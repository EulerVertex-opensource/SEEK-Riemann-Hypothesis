---
type: lemma
title: "Semilinear intertwining of the finite adelic Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_eq_ud4, grh_forall_psi0_mul_eq_one_iff, grh_exists_eq_smul_omega_vac_elem, grh_data_inner_omega, grh_proj_on_vac_elem, grh_data_inner_proj_on, grh_exists_schrodinger_comb_eq, grh_map_fin_multiplier_mul_conj, grh_fin_multiplier_ne_zero, grh_data_inner_omega_left, grh_omega_mem_finite_part, grh_vac_elem_mem_finite_part, grh_name_schrodinger_act_box_indicator, grh_space_omega_u3f1, grh_mul_vec_fin_vec, grh_fin_heis_op_vac_elem, grh_proj_on_fin_heis_op, grh_data_inner_vac_elem_vac_elem, grh_gap_data_inner_omega_of_vac_elem]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_space_finite_part, grh_std_lattice_psi0, grh_space_u3f1, grh_fin_vec_2, grh_vac_elem, grh_space_omega, grh_multiplier_ratio, grh_is_schwartz_bruhat_2, grh_name, grh_fin_heis_op, grh_semichar, grh_uniformizer_2, grh_data_inner, grh_std_lattice_2, grh_schrodinger_act, grh_fin_multiplier, grh_proj_on, grh_adelic_action, grh_weil_multiplier, grh_real_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.semilinear_intertwines_weil"
  module: "Lib.CM.Reciprocity.SemilinearWeilLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Reciprocity/SemilinearWeilLaw.lean"
  lines: "37-79"
  statement_hash: "b6e123026057"
  proof_hash: "0d2762db3a6c"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a Weil datum $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign vector, and let $`V=(J,X)`$ be a hermitian space with an adelic point for $`E`$, $`n`$ and $`s`$. Thus $`J`$ is a matrix over $`E`$, $`X`$ is an invertible matrix over the adeles, and $`X^*JX`$ is $`\mathrm{diag}(s)`$ at the infinite places and the identity at the finite places.

Write $`A_f=\mathbb A_{E,f}`$, use bars for CM conjugation on $`A_f`$ and on finite places, and let $`\mathcal S(V)`$ be the adelic reproducing model, with [vacuum element](../definitions/grh_vac_elem.md) $`\varphi^\circ_V`$ and [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$. For $`x\in A_f^n`$, consider the [Heisenberg operator](../definitions/grh_space_u3f1.md) $`\varrho_V(\lambda_f(x))`$, where the [vector](../definitions/grh_fin_vec_2.md) $`\lambda_f(x)`$ has zero archimedean part and finite part $`\alpha x`$ for the idele $`\alpha`$ in the Weil datum. Write $`\Omega_g=\omega_V(1,g)`$, the [adelic Weil representation](../definitions/grh_space_omega.md) at $`(1,g)`$, for $`g`$ in the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(E,n)=\{g\in\mathrm{GL}_n(A_f):g^*g=I\}`$, and let $`\Delta_f(g)`$ be the [finite adelic multiplier](../definitions/grh_fin_multiplier.md). Let $`\mathcal N_R(\Psi)`$ denote the operator attached to $`\Psi`$ by the [naming map](../definitions/grh_name.md) above $`R`$. A function $`\Psi\colon A_f^n\to\mathbb C`$ is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`R`$ if $`\Psi(e_Rx)=\Psi(x)`$ for every $`x`$, where the idempotent $`e_R`$ retains the coordinates at $`R`$, if $`\Psi`$ is locally constant, and if there is a compact $`C\subseteq A_f^n`$ with $`e_Rx\in C`$ whenever $`\Psi(x)\ne0`$.

Let $`\sigma\colon\mathbb C\to\mathbb C`$ be a unital ring endomorphism and let $`L\colon\mathcal S(V)\to\mathcal W_f(V)`$ be $`\sigma`$-semilinear. Let $`b\in A_f`$ and let $`R`$ be a set of finite places. Assume $`R\cap\overline R=\varnothing`$ and, for the [character](../definitions/grh_std_lattice_psi0.md) $`\psi_0(t)=\psi_f(j\alpha\bar\alpha t)`$ from the Weil datum, assume

```math
\sigma(\psi_0(t))=\psi_0(b\bar b\,t)\qquad(t\in A_f).
```

Assume also that for every $`f\in\mathcal W_f(V)`$ and every $`x\in A_f^n`$ one has $`L(\varrho_V(\lambda_f(x))f)=\varrho_V(\lambda_f(bx))Lf`$, with the values of $`L`$ viewed in $`\mathcal S(V)`$.

Then $`b`$ is a unit in $`A_f`$, and there exist $`c\in\mathbb C`$ and $`z\in A_f`$ with $`z\bar z=1`$ such that $`L\varphi^\circ_V=c\,\Omega_{z1_n}\varphi^\circ_V`$, where $`z\,1_n`$ is the scalar matrix, such that for every $`f\in\mathcal W_f(V)`$ and every $`g\in G_f(E,n)`$ one has, with the [multiplier ratio](../definitions/grh_multiplier_ratio.md) $`\delta_\sigma(g)=\sigma(\Delta_f(g))/\Delta_f(g)`$,

```math
L(\Omega_gf)=\frac{\sigma(\Delta_f(g))}{\Delta_f(g)}\,\Omega_g(Lf),
```

and such that for every $`\Psi\colon A_f^n\to\mathbb C`$ that is Schwartz–Bruhat above $`R`$ one has

```math
L\bigl(\mathcal N_R(\Psi)\varphi^\circ_V\bigr)=c\,\Omega_{z1_n}\bigl(\mathcal N_R(\sigma\circ\Psi)\varphi^\circ_V\bigr).
```

## Proof

Write $`O=\widehat{\mathcal O}_E`$ for the ring of finite adeles integral at every finite place and $`\Lambda=\widehat{\mathcal O}_E^{\,n}`$ for the [standard lattice](../definitions/grh_std_lattice_2.md). Put $`d=b\bar b`$. By [self-duality of the integral finite adeles under the Weil character](grh_forall_psi0_mul_eq_one_iff.md), $`t\in O`$ precisely when $`\psi_0(tv)=1`$ for every $`v\in O`$. Since $`\sigma`$ is injective and preserves $`1`$, the character hypothesis gives $`t\in O\iff dt\in O`$. Taking $`t=1`$ gives $`d\in O`$. For any finite place $`w`$, take $`t`$ to be the adele supported at $`w`$ with component a uniformizer inverse. This $`t`$ is outside $`O`$, so $`dt`$ is outside $`O`$. All components of $`dt`$ away from $`w`$ are zero. By the valuation criterion for division by a uniformizer, the component at $`w`$ would be integral if the multiplicative valuation of $`d_w`$ were less than $`1`$. Thus the valuation of $`d_w`$ is exactly $`1`$ at every $`w`$.

Since $`\bar d=d`$, the result on [norms of conjugation-invariant integral finite adelic units](grh_exists_norm_eq_ud4.md), using the stable unramifiedness included in the Weil datum, gives $`a_0\in O^\times`$ with $`\bar a_0a_0=d`$. Put $`p=e_R`$, $`q=\bar p`$, and $`r=1-p-q`$. These are pairwise orthogonal idempotents because $`R\cap\bar R=\varnothing`$. In particular $`r`$ is fixed by conjugation. Set $`a=p+qd+ra_0`$. It is a unit of $`O`$ with inverse $`p+qd^{-1}+ra_0^{-1}`$. On multiplying $`a`$ by its conjugate, the cross terms vanish and the three remaining terms are $`pd`$, $`qd`$, and $`rd`$. Consequently $`a\bar a=d`$, $`pa=p`$, and $`p\bar a=pd`$. Set $`u=ba^{-1}`$. Then $`u\bar u=1`$, so $`u`$ is a unit with inverse $`\bar u`$ and $`b=ua`$ is a unit. Write $`U=u\,1_n\in G_f(E,n)`$, the central scalar matrix.

Let $`c_0=(1-j^{-1})/2`$ from the Weil datum, and write

```math
\mathrm{sc}(x)=\psi_0\!\left(\frac{c_0}{2}\sum_{i\in n}\bar x_i x_i\right),\qquad \varrho_f(x)=\mathrm{sc}(x)\,\varrho_V(\lambda_f(x)).
```

These are the [semicharacter](../definitions/grh_semichar.md) and the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md). The character hypothesis gives $`\sigma(\mathrm{sc}(x))=\mathrm{sc}(bx)`$ because the quadratic sum for $`bx`$ is $`d`$ times that for $`x`$. Semilinearity and the assumed intertwining of $`\varrho_V\circ\lambda_f`$ therefore give $`L(\varrho_f(x)f)=\varrho_f(bx)Lf`$ for $`f\in\mathcal W_f(V)`$. By definition of the finite part, the vectors $`\varrho_f(x)\varphi^\circ_V`$ span $`\mathcal W_f(V)`$. For every $`g\in G_f(E,n)`$ and $`x\in A_f^n`$, applying [the adelic Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md) at $`(1,g)`$ and $`\lambda_f(x)`$, together with [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md) giving $`(1,g)\cdot\lambda_f(x)=\lambda_f(gx)`$, yields $`\Omega_g\varrho_V(\lambda_f(x))=\varrho_V(\lambda_f(gx))\Omega_g`$. Since $`g^*g=I`$, we have $`(gx)^*(gx)=x^*g^*gx=x^*x`$ and hence $`\mathrm{sc}(gx)=\mathrm{sc}(x)`$; multiplying the raw covariance identity by this common scalar and using complex linearity of $`\Omega_g`$ gives $`\Omega_g\varrho_f(x)=\varrho_f(gx)\Omega_g`$. Moreover, by [the standard lattice fixes the vacuum under the finite Heisenberg operators](grh_fin_heis_op_vac_elem.md), $`\varrho_f(y)\varphi^\circ_V=\varphi^\circ_V`$ for $`y\in\Lambda`$. Also, $`\Omega_g\varphi^\circ_V\in\mathcal W_f(V)`$, since [the vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md) and [the finite adelic unitary group preserves the finite part](grh_omega_mem_finite_part.md).

Fix $`g\in G_f(E,n)`$. For $`y\in\Lambda`$ we have $`a^{-1}y\in\Lambda`$, so $`\varrho_f(g(a^{-1}y))`$ fixes $`\Omega_g\varphi^\circ_V`$. Applying $`L`$ shows that $`\varrho_f(Ugy)`$ fixes $`L(\Omega_g\varphi^\circ_V)`$, since $`b`$ is a scalar and $`ba^{-1}=u`$. The characterization of [vectors fixed by finite Heisenberg operators on a translated lattice](grh_exists_eq_smul_omega_vac_elem.md), applied to $`Ug`$, now gives a $`c_g\in\mathbb C`$ such that $`L(\Omega_g\varphi^\circ_V)=c_g\Omega_{Ug}\varphi^\circ_V`$. Set $`c=c_1`$. This gives $`L\varphi^\circ_V=c\,\Omega_U\varphi^\circ_V`$.

Write $`\langle\cdot,\cdot\rangle_V`$ for the [sesquilinear form](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$, conjugate-linear in the first variable. Let $`P=P^S_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md) with $`S`$ the set of all finite places. Since $`P`$ [fixes the vacuum vector](grh_proj_on_vac_elem.md) and by [self-adjointness of the averaging operator](grh_data_inner_proj_on.md), $`P\varphi^\circ_V=\varphi^\circ_V`$ and $`P`$ is self-adjoint for this form. The [projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md) gives $`P\varrho_f(x)\varphi^\circ_V=\mathbf 1_\Lambda(x)\varrho_f(x)\varphi^\circ_V`$, since the box at all finite places is $`\Lambda`$. Thus $`\langle\varphi^\circ_V,\varrho_f(x)\varphi^\circ_V\rangle_V=0`$ off $`\Lambda`$. On $`\Lambda`$ it equals $`1`$ by $`\varrho_f(x)\varphi^\circ_V=\varphi^\circ_V`$ and the [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md). Since both $`a`$ and $`a^{-1}`$ are integral, $`ax\in\Lambda`$ if and only if $`x\in\Lambda`$. Using covariance, $`b=ua`$, and the fact that [Weil operators preserve the inner product](grh_data_inner_omega.md), we obtain on a generator

```math
\begin{aligned}
\langle\Omega_U\varphi^\circ_V,L(\varrho_f(x)\varphi^\circ_V)\rangle_V
 &=c\langle\Omega_U\varphi^\circ_V,\varrho_f(bx)\Omega_U\varphi^\circ_V\rangle_V\\
 &=c\langle\varphi^\circ_V,\varrho_f(ax)\varphi^\circ_V\rangle_V
 =c\,\sigma(\langle\varphi^\circ_V,\varrho_f(x)\varphi^\circ_V\rangle_V).
\end{aligned}
```

Both sides are additive and $`\sigma`$-semilinear in the vector $`\varrho_f(x)\varphi^\circ_V`$. The equality therefore extends to every $`f\in\mathcal W_f(V)`$. In particular, with $`m_g=\langle\varphi^\circ_V,\Omega_g\varphi^\circ_V\rangle_V`$, the equality at $`f=\Omega_g\varphi^\circ_V`$ gives $`c_gm_g=c\sigma(m_g)`$, since $`\Omega_{Ug}=\Omega_U\Omega_g`$ and $`\Omega_U`$ preserves the form.

To compute $`m_g`$, recall that the multiplier of the [adelic multiplier action](../definitions/grh_adelic_action.md) $`\mathcal A_s`$ is the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md) $`\Delta_{\mathbb A}`$; by its definition

```math
\Delta_{\mathbb A}(1,g)
 =\left(\prod_{w\mid\infty}\Delta_\infty(1)\right)\Delta_f(g)
 =\Delta_f(g).
```

Each archimedean factor is $`1`$ by the definition of the [real multiplier](../definitions/grh_real_multiplier.md) $`\Delta_\infty`$, since the relevant minor of the identity matrix is $`1`$, including when the negative block is empty. Since $`g\in G_f(E,n)`$, the pair $`(1,g)`$ belongs to the adelic unitary group of $`V`$. The [vacuum matrix coefficient of the adelic Weil representation](grh_gap_data_inner_omega_of_vac_elem.md) at this pair gives $`m_g=1/\overline{\Delta_f(g)}`$. Put $`D=\Delta_f(g)`$. By [nonvanishing of the finite multiplier](grh_fin_multiplier_ne_zero.md), $`D\ne0`$. Since $`\sigma`$ is a unital field endomorphism, $`\sigma(\overline D)\ne0`$ as well. For this $`g`$ and $`\sigma`$, [invariance of the product of the finite multiplier and its conjugate](grh_map_fin_multiplier_mul_conj.md) gives $`\sigma(D)\sigma(\overline D)=D\overline D`$. Dividing by $`D\sigma(\overline D)`$ yields $`\sigma(m_g)/m_g=\overline D/\sigma(\overline D)=\sigma(D)/D`$. Hence

```math
c_g=c\,\frac{\sigma(m_g)}{m_g}=c\,\frac{\sigma(\Delta_f(g))}{\Delta_f(g)}.
```

Since $`U`$ commutes with $`g`$, this proves the desired intertwining identity at $`\varphi^\circ_V`$. On a generator $`\varrho_f(x)\varphi^\circ_V`$, the left side is $`L(\varrho_f(gx)\Omega_g\varphi^\circ_V)=\varrho_f(bgx)L(\Omega_g\varphi^\circ_V)`$. On the right, $`\Omega_gL(\varrho_f(x)\varphi^\circ_V)=\Omega_g\varrho_f(bx)L\varphi^\circ_V=\varrho_f(gbx)\Omega_gL\varphi^\circ_V`$. These use the same Heisenberg operator because $`b`$ is scalar, so the vacuum identity proves the equality on $`\varrho_f(x)\varphi^\circ_V`$. Both sides are additive and $`\sigma`$-semilinear on $`\mathcal W_f(V)`$, which proves the equality throughout $`\mathcal W_f(V)`$.

Finally let $`B=\mathbf 1_{\Lambda_R}`$ be the indicator of the integral box above $`R`$, put $`p_+=p+q`$, and write $`F_y`$ for the [Schrödinger translate](../definitions/grh_schrodinger_act.md) of $`B`$ by $`y`$ above $`R`$. By [finite Schrödinger expansions of Schwartz–Bruhat functions](grh_exists_schrodinger_comb_eq.md), every Schwartz–Bruhat $`\Psi`$ above $`R`$ has a finite expansion $`\Psi=\sum_y d_yF_y`$. The formula for the Schrödinger action is

```math
F_y(x)=\psi_0\!\left(\frac12\sum_{i\in n}\bar y_i\,p(2x_i+y_i)\right)B(x+y).
```

Since $`pa=p`$, the indicators $`B(x+ay)`$ and $`B(x+y)`$ agree. Since $`p\bar a=pd`$, the character argument defining $`F_{ay}(x)`$ is $`d`$ times the one defining $`F_y(x)`$. The character hypothesis and preservation of $`0`$ and $`1`$ now give $`\sigma\circ F_y=F_{ay}`$. Applying $`\sigma`$ pointwise to the finite sum yields $`\sigma\circ\Psi=\sum_y\sigma(d_y)F_{ay}`$.

Since $`R\cap\overline R=\varnothing`$, we have $`e_{R\cup\overline R}=p+q=p_+`$. For any $`w\in A_f^n`$, the formula for [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md) gives $`\mathcal N_R(F_w)\varphi^\circ_V=\varrho_V(\lambda_f(p_+w))(P^R_V\varphi^\circ_V)`$, and applying the fact that [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md) with the set of places $`R`$ yields $`P^R_V\varphi^\circ_V=\varphi^\circ_V`$; hence $`\mathcal N_R(F_w)\varphi^\circ_V=\varrho_V(\lambda_f(p_+w))\varphi^\circ_V`$ (in particular for both $`w=y`$ and $`w=ay`$). Using the hypothesis on $`L`$ at $`\varphi^\circ_V`$, the formula for $`L\varphi^\circ_V`$, and the fact that [the adelic Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md) together with [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md), we obtain

```math
\begin{aligned}
L(\mathcal N_R(F_y)\varphi^\circ_V)
 &=\varrho_V(\lambda_f(bp_+y))L\varphi^\circ_V\\
 &=c\,\varrho_V(\lambda_f(up_+ay))\Omega_U\varphi^\circ_V\\
 &=c\,\Omega_U\varrho_V(\lambda_f(p_+ay))\varphi^\circ_V
 =c\,\Omega_U \mathcal N_R(F_{ay})\varphi^\circ_V.
\end{aligned}
```

The map $`\mathcal N_R`$ is complex-linear in its function argument. Summing this identity with the transformed coefficients $`\sigma(d_y)`$ proves the required equality for $`\Psi`$. Taking $`z=u`$ gives the same scalar and norm-one adele in both vacuum formulas.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Reciprocity/SemilinearWeilLaw.lean#L37-L79)

```lean
/-- Let L be σ-semilinear with values in 𝒲_f, Lϱ(x) = ϱ(bx)L on 𝒲_f, σψ₀(z) = ψ₀(bb̄z), R ∩ R̄ =
∅. Then b is a unit, Lω(g) = (σΔ(g)/Δ(g))ω(g)L on 𝒲_f, and some c and unitary adele z have L
vac = cω(z)vac, L(Ψ⊗vac) = cω(z)(σΨ⊗vac), Ψ Schwartz–Bruhat above R.

Known result: Galois action on CM theta functions and on the finite Weil representation. -/
lemma Space.semilinear_intertwines_weil {σ} {L : _ →ₛₗ[σ] V.finitePart} b {R} (hR :
  R.IsConjDisjoint) (hψ : ∀ z, σ (psi₀ E z) = psi₀ E (b * star b * z)) (hL : ∀ᵉ (f ∈ V.finitePart)
  (x), L (V.ϱ (finVec x) f) = V.ϱ (finVec (b • x)) (L f)) : IsUnit b ∧ ∃ c z, L V.vacElem =
  (c : ℂ) • V.ω (1, scalarFin n z) V.vacElem ∧ (∀ᵉ (f ∈ V.finitePart) (g : Gf E n), L (V.ω g f) =
  multiplierRatio σ g • V.ω g (L f)) ∧ ∀ Ψ, IsSchwartzBruhat R Ψ → L (V.name R Ψ V.vacElem) =
  c • V.ω (1, scalarFin n z) (V.name R (σ ∘ Ψ) V.vacElem) := by
  have (f) (h : f ∈ V.finitePart) x : L (V.finHeisOp x f) =
    V.finHeisOp (b • x) (L f) := by simp [finHeisOp, semichar, *]; ac_rfl
  obtain ⟨a, a', u, i, rfl, h⟩ : ∃ (a a' : Ô E) (u : unitary _),
      a.1 * a' = 1 ∧ b = u.1 * a ∧ idem R * a = idem R := by
    obtain ⟨⟨a, a', i⟩, e⟩ := exists_norm_eq_Ô (star_mul_star b b) fun w ↦ by
      have k x := forall_psi₀_mul_eq_one_iff (singleAdele w x)
      simp_rw [← σ.injective.eq_iff (b := 1), hψ, map_one, ← mul_assoc,
        stdLattice.forall_psi₀_mul_eq_one_iff] at k
      simp_all [mem_Ô, ← and_forall_ne w, mul_comm, -map_mul]
      grind [v_uniformizer_inv_mul_le_one_iff, k (uniformizer w).1⁻¹,
        v_uniformizer_inv_mul_le_one_iff (y := 1)]
    simp [Subtype.ext_iff] at e i
    let g x (y : Ô E := ⟨_, idem_mem_Ô R⟩ * (1 - x)) := x + y - star y * x
    use! g a, g a', b * g a' <;> simp [g, mem_iff] <;>
      grind [idem_mul_self, idem_mul_star, star_mul, star_one]
  choose c j using fun g ↦ exists_eq_smul_omega_vacElem (g :=
    scalarFin n u * g) (L _).2 fun y _ ↦ by simpa [scalarFin, mul_assoc, *,
    ← smul_one_eq_diagonal] using congr((L $(V.omega_finHeisOp g (a'.1 • y) V.vacElem)).1).symm
  have := by simpa using j 1
  have k : ∀ f ∈ V.finitePart, V.dataInner (V.ω (scalarFin n u) V.vacElem) (L f) =
    c 1 * σ (V.dataInner V.vacElem f) := by
    apply span_induction <;> simp +contextual [field, *]; intro x
    erw [mul_smul, ← diagonal_const_mulVec, ← omega_finHeisOp _ (1, scalarFin n u), dataInner_omega,
      ← projOn_vacElem (S := ⊤)]
    by_cases x ∈ stdLattice .. <;> simp [*, (smul_mem_stdLattice a'.2).mt, ↓dataInner_projOn,
      mul_comm]
  refine ⟨isUnit_coe.mul (.of_mul_eq_one _ i), _, _, this, ?_,
    fun _ ↦ ?_ ∘ (exists_schrodingerComb_eq hR ·)⟩
  · apply span_induction <;> simp +contextual [*, (commute_scalarFin _).eq, mul_comm]
    grind [multiplierRatio, map_finMultiplier_mul_conj, finMultiplier_ne_zero, map_eq_zero, by
      simpa [j, dataInner_omega_left] using (k _ <| omega_mem_finitePart · vacElem_mem_finitePart)]
  rintro ⟨d, rfl : ∑ _ ∈ _, _ = _⟩
  rw [show σ ∘ _ = ∑ y ∈ _, σ (d y) • schrodingerAct R (a.1 • y) (boxIndicator n R) by
    ext; simp [schrodingerAct, apply_ite σ, *]; congr! 4; grind [u.2.2]]
  simp [name_schrodingerAct_boxIndicator, *, ω_ϱ, mulVec_finVec, Finset.smul_sum]
  congr! 1
  erw [diagonal_const_mulVec u.1]; simp; ring
```
