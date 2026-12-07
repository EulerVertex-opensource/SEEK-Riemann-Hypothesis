---
type: lemma
title: "Short projected Poincaré forms with a uniform index bound"
status: draft
source:
  kind: note
depends_on: [grh_data_n_prime, grh_data_seesaw, grh_span_short_ramified_columns, grh_norm_sq_at_good_proj_translate_le, grh_weyl_norm_sq_bmu_le, grh_height_per_row_le, grh_sum_allowed_loss_mul_log_le, grh_le_of_has_log_bound, grh_exists_index_dvd_bmu_divisible, grh_index_dvd_sup, grh_good_proj_translate_mem_integral_forms, grh_weyl_gauge_smul, grh_index_dvd_comap, grh_weyl_norm_sq_comp_smul, grh_norm_p_eq_inv, grh_twist_one_spec, grh_exists_rat_log_eq_and_padic_norm_eq]
uses_definitions: [grh_projected_poincare, grh_integral_ramified, grh_data_theta, grh_main_height, grh_remainder, grh_budget, grh_data_g, grh_index_le, grh_column, grh_nonsplit_primes, grh_data_n_2, grh_allowed_loss, grh_gain, grh_integral_forms, grh_ramified_columns, grh_data_2, grh_data_rows, grh_norm_sq_at, grh_poincare, grh_scaled_inclusion, grh_is_good_datum, grh_data_b_mu, grh_iota_at_level, grh_good_proj_translate, grh_is_short, grh_height_per_row, grh_index_dvd, grh_data_a, grh_data_e, grh_integral_columns, grh_parameters_2, grh_parameters_n1, grh_weyl_norm_sq, grh_emb_val_ring]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.short_forms"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "138-168"
  statement_hash: "77be137f8c76"
  proof_hash: "6aaebfbc1132"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Write $`C=\mathcal C_D`$, $`V=\mathcal C_{\mathrm{ram}}\subseteq C`$, $`R=\mathcal R_D`$, and $`G=\mathsf G`$. Let $`I=\mathcal C_{\mathrm{ram},\mathrm{int}}\subseteq V`$ be the set of ramified columns integral at every $`\ell`$-adic place of $`\mathbb C`$ for every rational prime $`\ell`$. Write $`P_s=P_D^{\mathrm{proj}}(s):V\to R`$, $`\Theta_\vartheta=\Theta_{D,\vartheta}`$ for the lift attached to an $`m`$-fold twist, and $`\Theta_1`$ for the lift at the trivial twist. Set $`d_C=\dim_{\mathbb C}C`$, $`\mathcal B=f\,a\,(\log b)^3`$, $`h_{\mathrm{main}}`$ to be the main term of the height of $`D`$, $`\mathrm{rem}`$ to be the prime-sum remainder of $`D`$ over its top places, $`m=m_D`$, and $`\log b=\log b_D`$.

There exist a rational number $`q>0`$ and a family of complex-linear maps $`B_s:V\to R`$, indexed by $`s\in G`$, with $`B_s=qP_s`$ for every $`s`$, satisfying both of the following properties.

1. There is a subset $`S\subseteq I`$ with $`\mathrm{span}_{\mathbb C}S=V`$ such that, for every $`\phi\in S`$, every $`s\in G`$, and every field automorphism $`\sigma`$ of $`\mathbb C`$,

   $`\displaystyle \|\Theta_1(B_s\phi)\|_\sigma^2\le \exp\bigl(h_{\mathrm{main}}-m\,\mathrm{rem}+\mathcal B\log b\bigr).`$

   Here $`\|F\|_\sigma^2`$ is the squared Gram norm, the class sum at the level of $`F`$ of the squared Weyl Gram norms of its values after applying $`\sigma`$ to their coordinates.
2. For every finite subset $`t\subseteq G`$, every $`n\in\mathbb N`$, and every family $`y=(y_0,\dots,y_{n-1})`$ in $`R`$ with $`y_i\in\bigcup_{s\in t}B_s(I)`$ for each $`i`$, the family $`y`$ has integrality index at most $`|t|d_C\mathcal B`$. Explicitly, this means that there is a function $`e:\mathbb N\to\mathbb R`$ with

   $`\displaystyle \sum_{\ell\in U}e(\ell)\le |t|d_C\mathcal B \qquad\text{for every finite }U\subseteq\mathbb N,`$

   such that for every rational prime $`\ell`$, every $`\ell`$-adic place $`\iota:\mathbb C\to\mathbb C_\ell`$, and every $`m`$-fold twist $`\vartheta`$ whose level norm is coprime to $`\ell`$, there is a matrix $`u\in M_n(O_\iota)`$ with

   $`\displaystyle |\iota(\det u)|\ge \exp(-e(\ell)), \qquad \Theta_\vartheta\!\left(\sum_{k=0}^{n-1}u_{ik}y_k\right)\in\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota) \quad\text{for every }0\le i<n.`$

   Here $`O_\iota=\{z\in\mathbb C:|\iota(z)|\le1\}`$, and membership in $`\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota)`$, where $`\kappa`$ and $`\epsilon`$ are the weight and determinant exponent of the lifted level forms, means that every value of the lifted level form has Weyl gauge at most $`1`$ at its argument. Explicitly, $`\kappa=\kappa_Y`$ and $`\epsilon=e^{\mathrm{det}}_D(m_D)`$, as in [Definition A.717](../definitions/grh_index_le.md). The quantifiers include $`t=\varnothing`$ and $`n=0`$, with the empty determinant equal to $`1`$.

## Proof

Put $`A=\mathcal P_{\mathrm{ns}}`$ and $`T=A\cup\{N_{\mathrm{lev}}\}`$. For $`\ell\in\mathbb N`$, put $`L_\ell=\mathrm{err}_D(\ell)`$, let $`g_\ell=\mathrm{gain}(\ell)`$ on $`A`$ and $`0`$ off $`A`$, and set $`a_\ell=\lfloor L_\ell-g_\ell\rfloor`$. The allowed loss vanishes off $`T`$ by [Definition A.381](../definitions/grh_allowed_loss.md), so $`a_\ell=0`$ there. [Definition A.349](../definitions/grh_nonsplit_primes.md) and [Lemma A.306](grh_data_n_prime.md) make $`T`$ a finite set of primes. Set $`q=\prod_{\ell\in T}\ell^{a_\ell}>0`$ and $`B_s=qP_s`$. [Lemma A.695](grh_exists_rat_log_eq_and_padic_norm_eq.md) and the normalization of [Lemma A.13](grh_norm_p_eq_inv.md) give

```math
\log q=\sum_{\ell\in T}a_\ell\log\ell,
\qquad
|\iota(q)|=\ell^{-a_\ell}
```

for every prime $`\ell`$ and every place $`\iota`$ above it, since $`\iota`$ agrees with the canonical embedding on rational scalars.

Let $`\jmath:V\hookrightarrow C`$ be the inclusion and put $`Z=\mathcal P_D\circ i_N`$, with the fixed scalar in $`i_N`$ supplied by the seesaw identity (Lemma 3.14 of the paper). For every ordinary twist $`\omega`$, the same lemma supplies a good datum $`\Psi_\omega`$ such that for every $`\phi\in V`$,

```math
\iota_{\omega^{\mathrm{tame}}}(Z\phi)
={B^{(D)}}_\mu(\omega^{\mathrm{tame}},\Psi_\omega)(\jmath\phi).
```

The equality is in the space of smooth algebraic forms on $`Y_m`$. The level-valued lift has the same underlying form by [Definition A.338](../definitions/grh_iota_at_level.md), and $`P_s=T_D^{\mathrm{good}}(s)\circ Z`$ by [Definition A.715](../definitions/grh_projected_poincare.md). For an $`m`$-fold twist $`\vartheta`$, take $`\omega`$ to be its underlying ordinary twist. The two twists have the same tame data and level norm. For the trivial $`m`$-fold twist, the underlying ordinary twist is trivial by [Lemma A.488](grh_twist_one_spec.md).

Choose $`S=\{\phi\in V:\mathrm{short}(\exp\mathcal B)(\jmath\phi)\}`$. Shortness gives $`S\subseteq I`$, and [Lemma A.392](grh_span_short_ramified_columns.md) gives $`\mathrm{span}_{\mathbb C}S=V`$. Fix $`\phi\in S`$ and $`\sigma\in\mathrm{Aut}(\mathbb C)`$. At each finite adelic argument $`g`$ of the column, let $`v=(\sigma\circ(\jmath\phi))(g)`$ be the transported coordinate vector, and write $`Q_{\mathrm W}(v)=\mathrm{Re}(v^*G_{\mathrm W}v)`$ for its squared Weyl norm ([Definition A.129](../definitions/grh_weyl_norm_sq.md)), with $`G_{\mathrm W}`$ the Weyl Gram matrix in complex coordinates. Since $`\sigma(q)=q`$ and $`q`$ is real, the transported vector for $`q\jmath\phi`$ is $`qv`$, and shortness gives

```math
Q_{\mathrm W}(qv)
=\mathrm{Re}((qv)^*G_{\mathrm W}(qv))
=q^2Q_{\mathrm W}(v)
\le \exp(2\log q+\mathcal B).
```

Apply the pointwise bound of [Lemma A.395](grh_weyl_norm_sq_bmu_le.md) to $`q\jmath\phi`$ with the good datum for the trivial ordinary twist and input exponent $`2\log q+\mathcal B`$. By the seesaw identity its output is the smooth lift of $`Z(q\phi)`$. [Lemma A.405](grh_norm_sq_at_good_proj_translate_le.md) adds $`x^{99}`$ to the exponent, where $`x=x_{D,\mathrm{scale}}`$. Linearity gives $`T_D^{\mathrm{good}}(s)(Z(q\phi))=B_s\phi`$. The level lift of this row is $`\Theta_1(B_s\phi)`$ by [Definition A.440](../definitions/grh_data_theta.md), so for every $`s\in G`$,

```math
\|\Theta_1(B_s\phi)\|_\sigma^2\le \exp(H),
\qquad
H=x^{99}+2\log q+h_{0,\mathrm{row}}
 +2\sum_{\ell\in A}\mathrm{gain}(\ell)\log\ell+2\mathcal B.
```

Since $`a_\ell\le L_\ell-g_\ell`$ and $`\log\ell\ge0`$ on $`T`$, the global allowed-loss bound (Lemma 3.34 of the paper) gives

```math
\begin{aligned}
\log q+\sum_{\ell\in A}\mathrm{gain}(\ell)\log\ell
&=\sum_{\ell\in T}(a_\ell+g_\ell)\log\ell\\
&\le\sum_{\ell\in T}L_\ell\log\ell
\le\mathcal B.
\end{aligned}
```

The height bound of [Lemma A.713](grh_height_per_row_le.md) now gives $`H\le h_{\mathrm{main}}-m\,\mathrm{rem}+x^{99}+5\mathcal B`$. Admissibility ([Definition A.373](../definitions/grh_data_2.md)) gives $`32\log x\ge s_D\ge22`$ and $`\log b\ge10^{12}\log x`$. Thus $`x\ge1`$, $`\log b\ge6`$, and $`x^{99}\le b`$. The parameter condition $`N_0\mid 2(d+1)`$ of [Definition A.363](../definitions/grh_parameters_2.md) implies $`N_0>0`$, since $`2(d+1)>0`$. Hence $`N_1>0`$ by [Definition A.365](../definitions/grh_parameters_n1.md), and rounding in [Definition A.356](../definitions/grh_data_a.md) gives $`a\ge xb\ge b`$. The number field $`E_D`$ of [Definition A.351](../definitions/grh_data_e.md) has a complex embedding, so its number $`f`$ of infinite places is at least $`1`$ (see “Number of infinite places of the field attached to admissible data”). Therefore $`\mathcal B=fa(\log b)^3\ge x^{99}`$ and

```math
x^{99}+5\mathcal B\le6\mathcal B\le\mathcal B\log b.
```

Substituting in $`H`$ proves the first property.

For the second property, fix $`t,n,y`$ as in the statement. Use the natural-valued complex dimension $`d_C=d_V`$ of $`C`$, with value zero in infinite dimension as in Lemma 3.51 of the paper. Set $`e(\ell)=|t|d_CL_\ell\log\ell`$ for every $`\ell\in\mathbb N`$, with $`\log 0=0`$. The global allowed-loss bound of Lemma 3.34 of the paper gives $`\sum_{\ell\in U}e(\ell)\le |t|d_C\mathcal B`$ for every finite $`U\subseteq\mathbb N`$.

Fix a prime $`\ell`$, a place $`\iota`$ above it, and an $`m`$-fold twist $`\vartheta`$ of level norm coprime to $`\ell`$. Put $`\beta=-a_\ell=\lceil g_\ell-L_\ell\rceil<g_\ell-L_\ell+1`$. Let $`M`$ be the module of integral columns at $`\iota`$ of [Definition A.493](../definitions/grh_integral_columns.md). Lemma 3.35 of the paper gives $`j_\ell\in\mathbb N`$ with $`j_\ell\le L_\ell d_C`$ and an $`O_\iota`$-submodule $`W\subseteq C`$ with $`\mathrm{index\,divisibility}(M,W,\ell^{j_\ell})`$. For $`\phi\in V`$ with $`\jmath\phi\in W`$, apply its integrality conclusion to the underlying ordinary twist $`\omega`$ of $`\vartheta`$ and the good datum $`\Psi_\omega`$ from the seesaw identity. Then $`\ell^{-\beta}{B^{(D)}}_\mu(\omega^{\mathrm{tame}},\Psi_\omega)(\jmath\phi)`$ has Weyl gauge at most $`1`$ at every evaluation point. The scalars $`q`$ and $`\ell^{-\beta}`$ have the same norm at $`\iota`$ by $`-\beta=a_\ell`$. Gauge homogeneity ([Lemma A.127](grh_weyl_gauge_smul.md)) therefore gives the same bound with $`q`$ in place of $`\ell^{-\beta}`$. By the seesaw identity, the level realization with the same underlying smooth form, and [Definition A.164](../definitions/grh_integral_forms.md), we obtain

```math
q\,\iota^{\mathrm{lev}}(\omega^{\mathrm{tame}})(Z\phi)
\in\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota).
```

The good projected translate preserves this integrality by [Lemma A.404](grh_good_proj_translate_mem_integral_forms.md), so $`\Theta_\vartheta(B_s\phi)\in\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota)`$ for every $`s\in G`$.

Set $`M_V=\jmath^{-1}(M)`$ and $`N_R=\Theta_\vartheta^{-1}(\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota))`$, both regarded as $`O_\iota`$-submodules. For every $`s\in G`$, we have $`\jmath(M_V)\subseteq M`$ and $`\jmath^{-1}(W)\subseteq B_s^{-1}(N_R)`$. Pulling back along $`\jmath`$ by Lemma 3.28 of the paper gives $`\mathrm{index\,divisibility}(M_V,B_s^{-1}(N_R),\ell^{j_\ell})`$. By [Lemma A.297](grh_index_dvd_sup.md), the $`O_\iota`$-span of $`N_R\cup\bigcup_{s\in t}B_s(M_V)`$ has index divisibility into $`N_R`$ by $`\ell^{|t|j_\ell}`$. Since $`I\subseteq M_V`$, every member of the family $`y`$ lies in this span. Applying [Definition A.296](../definitions/grh_index_dvd.md) to $`y`$ gives a matrix $`u\in M_n(O_\iota)`$ with $`\det u\mid\ell^{|t|j_\ell}`$ in $`O_\iota`$ and every row combination $`\sum_k u_{ik}y_k`$ in $`N_R`$. If $`t=\varnothing`$, the span is $`N_R`$ and the condition on $`y`$ forces $`n=0`$. For $`n=0`$ and any $`t`$, the empty matrix has determinant $`1`$ and the row conditions are vacuous.

Write $`\ell^{|t|j_\ell}=\det(u)c`$ with $`c\in O_\iota`$. Since $`|\iota(c)|\le1`$ and $`\log\ell>0`$, [Lemma A.13](grh_norm_p_eq_inv.md) and $`j_\ell\le L_\ell d_C`$ give

```math
|\iota(\det u)|\ge\ell^{-|t|j_\ell}
=\exp(-|t|j_\ell\log\ell)\ge\exp(-e(\ell)).
```

The row conditions follow from the definition of $`N_R`$. The same $`e`$ was fixed before choosing $`\ell`$, $`\iota`$, and $`\vartheta`$, as required by [Definition A.717](../definitions/grh_index_le.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L138-L168)

```lean
/-- Short forms: for some rational q > 0 and B_s = q·`Data.projectedPoincare` s, (a) the φ in
`Data.integralRamified` with ‖Θ₁B_sφ‖²_σ ≤ exp(h_main − m·rem + 𝓑 log b) for all s, σ span the
ramified columns; (b) for t ⊆ 𝖦, every finite family in ⋃_{s∈t} B_s(`Data.integralRamified`) has
index (`Data.IndexLe`) at most |t|·dim(columns)·𝓑, where 𝓑 = `Data.budget`. -/
lemma Data.short_forms : ∃ q > (0 : ℚ), ∃ B, B = (q : ℂ) • D.projectedPoincare ∧ (∃ S ⊆
  D.integralRamified, span ℂ S = ⊤ ∧ ∀ φ ∈ S, ∀ s σ, (D.Θ 1 (B s φ)).normSqAt σ ≤ exp (D.mainHeight
  - D.m * D.remainder + D.logB * D.budget)) ∧ ∀ (t : Finset D.G) n (y : Fin n → _), (∀ i, y i ∈
  Set.image2 (B ·) t D.integralRamified) → D.IndexLe y (#t * finrank ℂ D.Column * D.budget) := by
  -- `q` divides out the gains, less the allowed losses
  obtain ⟨q, q0, e, v⟩ := exists_rat_log_eq_and_padic_norm_eq (D.nonsplitPrimes ∪ {D.N})
    (fun l ↦ ⌊D.allowedLoss l - ite (l ∈ D.nonsplitPrimes)
    (D.gain l) 0⌋) (by grind [N_prime]) (by grind [allowedLoss, Int.floor_zero])
  choose Ψ G S using D.seesaw.choose_spec
  refine ⟨q, q0, _, rfl, ⟨_, fun φ k l _ _ ↦ ⟨φ.1.2, k.1 l⟩, D.span_short_ramifiedColumns,
    fun φ k s σ ↦ (map_smul (D.projectedPoincare s) .. ▸ normSqAt_goodProjTranslate_le
    (S .. ▸ weylNormSq_Bmu_le (B := 2 * log q + D.budget)
    (G 1) (by simpa [two_mul, exp_add, exp_log, q0, sq] using k.2 σ ·) ·)).trans (by
    grw [e, heightPerRow_le, Int.floor_le]
    simp [sub_mul, -mem_filter, -union_singleton]
    grw [sum_allowedLoss_mul_log_le]; ring; simpa using D.le_of_hasLogBound)⟩, fun t n y h ↦
    ⟨fun l ↦ #t * finrank ℂ D.Column * (_ * log l),
    fun U ↦ by grw [← mul_sum, sum_allowedLoss_mul_log_le], fun l _ ι ϑ c ↦
    (exists_indexDvd_Bmu_divisible (Int.ceil_lt_add_one _)).elim fun n a ↦ a.2.elim fun _ b ↦
    (IndexDvd.sup (N' := (integralForms ι).comap ((D.Θ ϑ).restrictScalars embValRing)) (f :=
    ((q : ℂ) • D.projectedPoincare · |>.restrictScalars embValRing)) (fun s ↦ b.1.comap
    (D.ramifiedColumns.subtype.restrictScalars _) le_rfl fun φ _ h ↦ congr($((D.Θ ϑ).map_smul ..) ∈
    integralForms ι).mpr (goodProjTranslate_mem_integralForms ι (fun g ↦ by
    erw [weylGauge_smul, congr($(S ..).1 g)]
    simpa [v, weylGauge_smul, ← Int.floor_neg] using (b.2 _ _ (G ϑ) c _ h φ.2).2 g) s)) t _ y
    fun k ↦ subset_span (.inl (Set.image2_subset_left (by exact fun _ ↦ (· l)) (h k)))).imp
    fun u ⟨k, h⟩ ↦ ⟨?_, h⟩⟩⟩
  · apply (Valuation.valuationSubring.integers _).le_of_dvd at k
    simp [norm_p_eq_inv, ← NNReal.coe_le_coe] at k
    grw [← k, ← le_log_iff_exp_le] <;> simp [NeZero.pos]
    linarith [mul_le_mul_of_nonneg_right a.1 (mul_nonneg (#t).cast_nonneg (log_natCast_nonneg l))]
```
