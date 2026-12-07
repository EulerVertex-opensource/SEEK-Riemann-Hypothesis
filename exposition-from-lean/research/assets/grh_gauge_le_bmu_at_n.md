---
type: lemma
title: "The ι-gauge of B_μφ is at most N^{3mfb} everywhere, for ramified φ with F^{ϱ+1}φ integral at d_0"
status: draft
source:
  kind: note
depends_on: [grh_is_split_level_non_induced_places, grh_chain2_pair_translates_eq_smul_chain, grh_restrict_to_y_of_diag, grh_adele_extension_map_diag_n, grh_gauge_le_chain, grh_kernel_omega_omega, grh_name_last_col_datum_mem_raises, grh_weyl_gauge_smul, grh_m_eq_two_mul_varrho_add_two, grh_at_places_conj_mem_mirabolic, grh_pair_weil_finite_name, grh_pair_weil_name_of_mem, grh_disjoint_star, grh_on_hom_snd_inv_mul_vec, grh_is_split_level_lift_fn_eq_residue_datum, grh_is_schwartz_bruhat_residue_datum, grh_level_of_le_kf, grh_lift_integral_fn_mul]
uses_definitions: [grh_data_2, grh_data_n_2, grh_is_good_datum, grh_ramified_columns, grh_fourier_op, grh_non_induced_rep, grh_data_u3f1, grh_integral_forms_at, grh_column, grh_diag_point_n, grh_gauge_le, grh_data_f, grh_data_b, grh_data_b_mu, grh_data_lift_kernel, grh_is_split_level_name, grh_last_col_datum, grh_is_split_level_diag_n, grh_init_index, grh_is_schwartz_bruhat_2, grh_is_split_level_lift_fn, grh_vec_to_mat, grh_is_split_level_reduction, grh_parameters_2, grh_is_split_level, grh_pi_places, grh_data_twist, grh_weyl_gauge, grh_restrict_to_y, grh_chain_comb, grh_translate_datum, grh_columns_y, grh_last_entry, grh_pair_weil_finite, grh_pair_translates, grh_proj_on_fin_part, grh_g_prod, grh_column_level, grh_raises, grh_level_of_2, grh_eval_places, grh_det_char_at, grh_space_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gaugeLe_Bmu_at_N"
  module: "New.Columns.TwistedHeckeType"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/TwistedHeckeType.lean"
  lines: "113-135"
  statement_hash: "8416d06a023f"
  proof_hash: "bde58cc1c703"
---

## Statement

**Setup.** Let $`P`$ be a parameter record ([Definition A.363](../definitions/grh_parameters_2.md)) and $`D`$ an admissible datum ([Definition A.373](../definitions/grh_data_2.md)) over $`P`$. Let $`N`$ be the level prime ([Definition A.305](../definitions/grh_data_n_2.md)) of $`D`$, and let $`\iota=\iota_N\colon\mathbb C\to\mathbb C_N`$ be a fixed $`N`$-adic place. Let $`S=S_N`$ be the set of complex conjugates of the primes of $`E`$ above $`N`$ induced by the CM type. Then $`(S,N)`$ is a split level, by the fact that the conjugates of the induced places form a split level, and the choice of split-level data does not affect the meaning. For each $`j`$ write

```math
d_j=d_{N,j}=\iota_S\bigl(\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_{\mathcal P_\pi})\bigr)\in G_f(E,X_j)
```

for the diagonal finite adelic unitary element (Definition 3.49 of the paper), where $`\iota_S`$ is the split-level homomorphism, $`\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_{\mathcal P_\pi})`$ is the diagonal matrix on the initial basis indices and the last index, and $`\mathcal P_\pi`$ is the set of places dividing $`\pi`$. Let $`\mathsf F=\mathsf F_{\pi^{\mathrm{nonind}}_0}`$ be the Fourier operator (Definition 3.50 of the paper) of the representation at the non-induced places $`\pi^{\mathrm{nonind}}_0`$ (Definition 3.49 of the paper), acting on stage-zero forms. Write $`m`$ for the number of theta lifts, $`\varrho`$ for the truncated half-count of lifts ([Definition A.310](../definitions/grh_data_u3f1.md)), $`f`$ for the number of infinite places of $`E`$ (Definition 2.12 of the paper), and $`b=\exp(\log b)\in\mathbb R`$ for the scale $`b`$ of $`D`$ ([Definition A.350](../definitions/grh_data_b.md)). Powers $`N^{(\cdot)}`$ are real powers.

**Hypotheses.** Let $`\vartheta`$ be a twist ([Definition A.308](../definitions/grh_data_twist.md)) for $`D`$, with underlying tame character $`\vartheta^{\mathrm{tame}}`$, and let $`\Psi`$ be a finitely supported complex function on the set of translation tuples such that $`\Psi`$ is a good datum ([Definition A.394](../definitions/grh_is_good_datum.md)) for $`\vartheta`$. Let $`\varphi\in\mathcal C_D`$ be a level-invariant column ([Definition A.389](../definitions/grh_column.md)) lying in the ramified column space $`\mathcal C_{\mathrm{ram}}`$ ([Definition A.391](../definitions/grh_ramified_columns.md)). Finally, assume $`\mathsf F^{\varrho+1}\varphi\in(\mathcal C_D)^{\mathrm{int}}_{\iota,d_0}`$, the submodule of forms integral at $`d_0`$ ([Definition A.161](../definitions/grh_integral_forms_at.md)). This means $`\mathsf F^{\varrho+1}\varphi\in\mathcal C_D`$ and $`\lVert(\mathsf F^{\varrho+1}\varphi)(g)\rVert_{\iota,gd_0}\le 1`$ for every $`g\in G_f(E,X_0)`$, where $`\lVert\cdot\rVert_{\iota,\cdot}`$ is the Weyl gauge ([Definition A.126](../definitions/grh_weyl_gauge.md)) of weight $`(\kappa,0)`$.

**Conclusion.** The Weyl gauge (Definition 3.7 of the paper) of $`B_\mu\varphi`$ at $`1`$ is bounded by $`N^{3mfb}`$, where

```math
B_\mu=B_\mu(\vartheta^{\mathrm{tame}},\Psi)=\mathrm{Res}^{X_m}_{Y_m}\circ\Theta_m,\qquad \Theta_m=\Theta^{\Psi,\Phi}_{\vartheta,m},\quad \Phi(x)_j=x\cdot\Upsilon_j,
```

is the restricted weighted chain map ([Definition A.495](../definitions/grh_data_b_mu.md)), built from the restriction to $`Y_m`$, the combination of theta-lift chains ([Definition A.494](../definitions/grh_chain_comb.md)), and the translates of the normalized vacuum $`x\cdot\Upsilon_j`$ ([Definition A.489](../definitions/grh_translate_datum.md)). Concretely, for every $`g\in G_f(E,Y_m)`$,

```math
\lVert(B_\mu\varphi)(g)\rVert_{\iota,g}\le N^{3mfb},
```

where the gauge has weight $`(c_Y,e_m)`$, with $`c_Y`$ the column counts on $`Y_m`$ and $`e_m`$ the determinant exponent at stage $`m`$.

## Proof

**Notation.** Write $`\Lambda`$ for the split-level data on $`(S,N)`$. Let $`k_j=\mathcal K^X_{\vartheta,j}`$ be the kernel built from $`\vartheta^{\mathrm{tame}}`$ ([Definition A.492](../definitions/grh_data_lift_kernel.md)), and let $`\omega_j=\omega^f_{a,b_\omega}`$ be its finite Weil action. Let $`V_j`$ be the Hermitian Hom space from the standard definite space on $`X_j`$ to that on $`X_{j+1}`$. For the finite parts $`\mathcal W_f(V_j)`$ and the input $`\varphi`$, set

```math
\Xi_j=\mathcal N_S(\mathbf 1^{\mathrm{col}}_{e_*}),\qquad
T_j=\omega_j(d_j,d_{j+1})\circ\Xi_j,\qquad
\varphi'=\mathsf F^{\varrho+1}\varphi.
```

Here $`e_*`$ is the last standard basis vector of the target, and the integrality hypothesis gives $`\varphi'\in\mathcal C_D`$.

**Step 1 (twisted Hecke identity).** Apply the uniform scalar comparison for $`\vartheta^{\mathrm{tame}}`$ ([A uniform scalar comparison of paired Heisenberg translates and Fourier-transformed theta lifts](grh_chain2_pair_translates_eq_smul_chain.md)). It gives a single $`t\in\mathbb C`$ with $`\lVert\iota(t)\rVert\le N^{2mfb}`$ such that for every finite-part data family $`v=(v_j)_j`$ and every ramified column $`\psi`$,

```math
C_{\varrho+1}(\psi)
=t\,\bigl(\Theta_{k_{2\varrho+1}}(T_{2\varrho+1}v_{2\varrho+1})\circ\cdots\circ
\Theta_{k_0}(T_0v_0)\bigr)(\mathsf F^{\varrho+1}\psi).
```

Here $`C_{\varrho+1}`$ is the paired chain for the kernels $`k_j`$ and data $`\bigl(\mathrm{Pair}_D((P^{\mathcal P_\pi}v_j)_j,i)\bigr)_i`$, where $`P^{\mathcal P_\pi}`$ denotes the vacuum projection at $`\mathcal P_\pi`$ on the corresponding finite part.

**Step 2 (restriction to $`Y_m`$).** By definition $`B_\mu\varphi=\mathrm{Res}^{X_m}_{Y_m}(\Theta_m\varphi)`$. For each infinite place $`\tau`$, apply the adelic extension formula with stage $`m`$ and place set $`\mathcal P_\pi`$ ([Adelic extension of the split-level diagonal matrix](grh_adele_extension_map_diag_n.md)). The extension of $`\sigma_\tau=\iota\circ\overline{\Phi}_\tau`$ sends $`d_m`$ to a diagonal matrix with entries $`1`$ on the initial indices. Its last entry is $`N`$ if $`\overline{\mathfrak P_\tau}\in\mathcal P_\pi`$ and $`1`$ otherwise. The diagonal restriction bound then applies (A diagonal gauge bound transfers to the restriction to $`Y_m`$ [↗](grh_restrict_to_y_of_diag.md)). It suffices to prove

```math
\lVert(\Theta_m\varphi)(g)\rVert_{\iota,gd_m}\le N^{3mfb}
\qquad(g\in G_f(E,X_m)).
```

**Step 3 (gauge bound for the modified chain).** Apply the chain gauge bound (A $`p`$-adic gauge bound for a chain of modified theta lifts [↗](grh_gauge_le_chain.md)) with prime $`N`$, operators $`T_j`$, points $`d_j`$, exponents $`r(j)=fb`$, and input $`\varphi'`$. By [Definition A.308](../definitions/grh_data_twist.md), $`g_{\mathrm{lev}}(D)N`$ is coprime to $`\mathrm N(\vartheta)=\prod_{w\in Q}q_w`$, so $`N`$ is coprime to $`\mathrm N(\vartheta)`$. Step 5 proves the required commutation for every $`j`$, $`x\in\mathrm{supp}\Psi`$, $`a_0\in K^{\mathrm{col}}_j`$, and $`b_0\in K^{\mathrm{col}}_{j+1}`$.

For $`x\in\mathrm{supp}\Psi`$ and $`j<m`$, the cutoff bound gives $`\Xi_j(x\cdot\Upsilon_j)\in S^{\le N^{fb}}_{k_j}(1,1)`$ (An $`N`$-adic Weyl gauge bound for the last-column cutoff [↗](grh_name_last_col_datum_mem_raises.md)). By the composition law ([Composition law for the action of a theta kernel](grh_kernel_omega_omega.md)),

```math
\omega_j(g,h)T_j(x\cdot\Upsilon_j)
=\omega_j(gd_j,hd_{j+1})\Xi_j(x\cdot\Upsilon_j).
```

Applying the $`(1,1)`$ raising inequality at $`(gd_j,hd_{j+1})`$ gives $`T_j(x\cdot\Upsilon_j)\in S^{\le N^{fb}}_{k_j}(d_j,d_{j+1})`$. The input gauge at $`d_0`$ is bounded by $`1`$ by integrality. Hence, for $`\Phi'(x)_j=T_j(x\cdot\Upsilon_j)`$ and $`\Theta'_m=\Theta^{\Psi,\Phi'}_{\vartheta,m}`$,

```math
\lVert(\Theta'_m\varphi')(g)\rVert_{\iota,gd_m}\le N^{\sum_{j<m}fb}=N^{mfb}
\qquad(g\in G_f(E,X_m)).
```

**Step 4 (assembly).** The chain identity at $`N`$ in the good-datum hypothesis ([Definition A.394](../definitions/grh_is_good_datum.md)) gives

```math
\Theta^{\Psi,\Phi}_{\vartheta,2(\varrho+1)}\varphi
=\sum_{x\in\mathrm{supp}\Psi}\Psi(x)\,C^x_{\varrho+1}(\varphi),
```

where $`C^x_{\varrho+1}`$ is the chain in Step 1 with $`v_j=x\cdot\Upsilon_j`$. Since $`\varphi`$ is ramified, we can apply Step 1 to each $`x`$ and factor out the common scalar $`t`$. Since $`m=2(\varrho+1)`$ by [Lemma A.400](grh_m_eq_two_mul_varrho_add_two.md), this gives $`\Theta_m\varphi=t\,\Theta'_m\varphi'`$. The scalar law for the Weyl gauge ([Lemma A.127](grh_weyl_gauge_smul.md)) and Step 3 yield

```math
\lVert(\Theta_m\varphi)(g)\rVert_{\iota,gd_m}
=\lVert\iota(t)\rVert\,\lVert(\Theta'_m\varphi')(g)\rVert_{\iota,gd_m}
\le N^{2mfb}N^{mfb}=N^{3mfb}.
```

Step 2 now gives the required bound for $`B_\mu\varphi`$ at $`1`$.

**Step 5 (commutation).** Fix $`j`$, $`x\in\mathrm{supp}\Psi`$, $`a_0\in K^{\mathrm{col}}_j`$, and $`b_0\in K^{\mathrm{col}}_{j+1}`$. Put $`v=x\cdot\Upsilon_j`$. Write $`\delta_r=\mathrm{diag}(1_{\mathrm{Fin}(n_r-1)},N_{\mathcal P_\pi})`$ over $`\prod_{w\in S}E_w`$, so $`d_r=\iota_S(\delta_r)`$ and $`(d_r)_S=\delta_r`$ by the component formula for the split embedding (see [Finite Weil action on operators named by split-level matrix functions](grh_pair_weil_finite_name.md)). Diagonal conjugation of $`a_0`$ and $`b_0^{-1}`$ (see [Diagonal conjugation sends the column-level subgroup into the local mirabolic subgroup](grh_at_places_conj_mem_mirabolic.md)) gives

```math
A=\delta_j^{-1}(a_0)_S\delta_j\in\mathrm{GL}_{X_j}(\mathcal O_S),
\qquad
B=\delta_{j+1}^{-1}(b_0)_S^{-1}\delta_{j+1}\in\mathrm{GL}_{X_{j+1}}(\mathcal O_S),
```

where $`\mathcal O_S=\prod_{w\in S}\mathcal O_w`$. The reductions $`\bar A,\bar B`$ fix the last source and target standard basis vectors $`e_{\mathrm{in}},e_{\mathrm{out}}`$, respectively.

Put $`f_0(M)=\mathbf 1_{\{M e_{\mathrm{in}}=e_{\mathrm{out}}\}}`$ on the residue matrices, so $`\mathbf 1^{\mathrm{col}}_{e_*}=\mathrm{infl}_\Lambda f_0`$. Let $`d=|X_j|`$ and $`d'=|X_{j+1}|`$. By the finite Weil action formula above, for every $`u\in\mathcal W_f(V_j)`$,

```math
\begin{aligned}
T_ju&=c_j\,\mathcal N_S\!\left(y\mapsto
(\mathrm{infl}_\Lambda f_0)(\delta_{j+1}^{-1}y\delta_j)\right)u,\\
c_j&=(\chi_{b_\omega,d'}\lvert\cdot\rvert^{-d'/2})_S(\det\delta_j)^{-1}
\,(\chi_{a,d}\lvert\cdot\rvert^{-d/2})_S(\det\delta_{j+1}).
\end{aligned}
```

Use this formula on $`v`$ and $`\omega_j(a_0,b_0)v`$. The scalar $`c_j`$ is common to the two expressions. By the definition of $`\mathcal N_S`$ ([The split-level naming map on the finite part of the Weil model](../definitions/grh_is_split_level_name.md)) and the realization of $`\omega_j`$ as the restriction of the ambient Weil action at $`((1,a_0),(1,b_0))`$ ([Definition A.492](../definitions/grh_data_lift_kernel.md)), the ambient named function is

```math
\Phi_{\mathrm{pb}}(z)=(\mathrm{infl}_\Lambda f_0)(\delta_{j+1}^{-1}z_S\delta_j).
```

To check the Schwartz–Bruhat condition, work on $`Z=\mathrm{Mat}_{X_{j+1}\times X_j}(\mathbb A_{E,f})`$, identified entrywise with the indexed coordinates of the equivariance lemma ([Equivariance of the mixed-model name operator under integral finite components](grh_pair_weil_name_of_mem.md)). Write $`P_S z`$ for the matrix with the components of $`z`$ at $`S`$ and zero elsewhere. Set $`F(z)=(\mathrm{infl}_\Lambda f_0)(z_S)`$. The split-level lift agrees with the residue datum ([The split-level lift agrees with the adelic residue datum](grh_is_split_level_lift_fn_eq_residue_datum.md)). Since $`S\cap\bar S=\varnothing`$ ([A split-level set of finite places is disjoint from its conjugate](grh_disjoint_star.md)), the residue-datum lemma ([Schwartz–Bruhat property of residue data at finite places disjoint from their conjugates](grh_is_schwartz_bruhat_residue_datum.md)) gives local constancy of $`F`$, the identity $`F(P_S z)=F(z)`$, and a compact $`C\subset Z`$ containing $`P_S z`$ whenever $`F(z)\ne0`$.

Let $`L(z)=d_{j+1}^{-1}zd_j`$. Both $`L`$ and its inverse $`w\mapsto d_{j+1}w d_j^{-1}`$ are continuous because they are matrix multiplications by fixed matrices over the topological ring $`\mathbb A_{E,f}`$. In the indexed coordinates $`L`$ is the inverse finite-adelic Hom action ([Inverse finite-adelic action on vectorized matrices](grh_on_hom_snd_inv_mul_vec.md)). Multiplication is componentwise at every place, so $`P_SL=LP_S`$. Evaluation at $`S`$ gives $`(Lz)_S=\delta_{j+1}^{-1}z_S\delta_j`$, hence $`\Phi_{\mathrm{pb}}=F\circ L`$. Continuity of $`L`$ gives local constancy of $`\Phi_{\mathrm{pb}}`$, and

```math
\Phi_{\mathrm{pb}}(P_S z)=F(P_S Lz)=F(Lz)=\Phi_{\mathrm{pb}}(z).
```

If $`\Phi_{\mathrm{pb}}(z)\ne0`$, then $`L(P_S z)=P_SLz\in C`$, so $`P_S z\in L^{-1}(C)`$. This set is compact as the image of $`C`$ under the continuous inverse of $`L`$. This proves all three clauses of the Schwartz–Bruhat condition above $`S`$.

Both $`a_0`$ and $`b_0`$ belong to the integral subgroup $`K_0`$ in their respective ranks because the column level is contained in the chosen level ([Definition A.388](../definitions/grh_column_level.md)), which is contained in $`K_0`$ by [Lemma A.147](grh_level_of_le_kf.md). Apply the mixed-model naming equivariance above with $`((1,a_0),(1,b_0))`$. With the common scalar factored out, $`\omega_j(a_0,b_0)T_jv`$ and $`T_j\omega_j(a_0,b_0)v`$ now apply naming operators to the same vector $`\omega_j(a_0,b_0)v`$. The named functions are $`\Phi_{\mathrm{pb}}(b_0^{-1}za_0)`$ and $`\Phi_{\mathrm{pb}}(z)`$, respectively.

Writing $`y=\delta_{j+1}^{-1}z_S\delta_j`$, the arguments of $`\mathrm{infl}_\Lambda f_0`$ in those two functions are $`ByA`$ and $`y`$. Integral lift equivariance ([Equivariance of the integral matrix lift under left and right multiplication](grh_lift_integral_fn_mul.md)) gives

```math
(\mathrm{infl}_\Lambda f_0)(ByA)
=\bigl(\mathrm{infl}_\Lambda(M\mapsto f_0(\bar B M\bar A))\bigr)(y).
```

For every residue matrix $`M`$,

```math
(\bar B M\bar A)e_{\mathrm{in}}=\bar B M e_{\mathrm{in}},
\qquad
\bar B M e_{\mathrm{in}}=e_{\mathrm{out}}
\quad\Longleftrightarrow\quad M e_{\mathrm{in}}=e_{\mathrm{out}},
```

since $`\bar A`$ fixes $`e_{\mathrm{in}}`$ and $`\bar B`$ is invertible and fixes $`e_{\mathrm{out}}`$. Therefore $`f_0(\bar B M\bar A)=f_0(M)`$, so the two named functions coincide. This gives $`\omega_j(a_0,b_0)T_jv=T_j\omega_j(a_0,b_0)v`$, as required in Step 3.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/TwistedHeckeType.lean#L113-L135)

```lean
/-- For ι : ℂ → ℂ_N, Ψ good for ϑ, and a ramified column φ with F^{ϱ+1}φ a column integral at
`Data.diagPointN` (F = `IsSplitLevel.fourierOp` of `Data.nonInducedRep`), B_μφ has ι-gauge at most
N^{3mfb} everywhere. -/
lemma Data.gaugeLe_Bmu_at_N {P} (D : Data P) [PadicPlace D.N] (l := D.isSplitLevel_nonInducedPlaces)
  {ϑ Ψ} (H : IsGoodDatum ϑ Ψ) {φ} (r : φ ∈ D.ramifiedColumns) (hφ : (fourierOp (D.nonInducedRep 0) ^
  (D.ϱ + 1)) φ ∈ integralFormsAt D.Column (D.diagPointN 0)) : GaugeLe 1 (D.N ^ (3 * D.m
  * D.f * D.b)) (Bμ ϑ Ψ φ) := (D.chain₂_pairTranslates_eq_smul_chain ϑ).rec fun t h ↦
  GaugeLe.restrictToY_of_diag D (D.adeleExtension_map_diagN _ _) fun g ↦ by
  have b := H.gaugeLe_chain ϑ.1.7.coprime_mul_left (fun j ↦ (D.liftKernel ϑ j).ω (_,
    _) ∘ₗ l.name (lastColDatum lastBasisVector)) (fun j x _ a b hb ↦ ?_) _ (φ := ⟨_, hφ.1⟩)
    (fun x _ _ h _ _ _ ↦ by simpa [Kernel.ω_ω] using name_lastColDatum_mem_raises _ _ x h ..) hφ.2 g
  · have := by simpa [*, smul_comm _ t, ← Ψ.smul_sum] using H.chain_at_N φ
    simp [weylGauge_smul, @id (_ = 2 * (_ + 1)) D.m_eq_two_mul_varrho_add_two ▸ this] at *
    grw [b, h.1]; simp [← rpow_add, NeZero.pos]; grind
  obtain ⟨⟨A, r, e⟩, B, s, f⟩ := D.atPlaces_conj_mem_mirabolic a,
    D.atPlaces_conj_mem_mirabolic ⟨b, hb⟩⁻¹; ext1
  simp [liftKernel_ω, lastColDatum,
    pairWeilFinite_name, -coe_units_inv]; congr 1; dsimp [IsSplitLevel.name, comp_def]
  rw [← atPlaces_embedGL (diagN ..), ← atPlaces_embedGL (diagN (InitIndex _ j) _),
    pairWeil_name_of_mem disjoint_star (hΨ := by
    simpa only [onHom_snd_inv_mulVec, vecToMat_matToVec, Matrix.map_mul, comp_def] using!
      (l.isSchwartzBruhat_liftFn _).comp_mulVec
      (G.onHom (s := 1) (s' := 1) ((1, _), 1, _)).2⁻¹.1) (levelOf_le_Kf a.2.1) (levelOf_le_Kf hb.1)]
  congr! 3; convert liftIntegralFn_mul l.reduction _ A B using 2 <;> simp [*, Matrix.mul_assoc,
    mul_apply_eq_vecMul, vecMul_transpose, -val_map_apply, show _ᵀ _ = _ from (mulVec_single_one ..
    ).symm.trans r, (mulVec_injective_of_isUnit (Units.isUnit _)).eq_iff' s] <;> norm_cast
```
