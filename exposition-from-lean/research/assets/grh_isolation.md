---
type: lemma
title: "Isolation bound for the value of a kernel at the identity"
status: draft
source:
  kind: note
depends_on: [grh_is_haar_measure_haar_u, grh_weight_minors_eq_det_zpow_mul_prod, grh_is_hol_of_weight_weight_minors, grh_gap_circle_mean_weight_minors, grh_two_mul_lowest_k_type, grh_is_k_highest_ds_generator, grh_gap_is_unitary_casimir_ge_ds_action, grh_gap_casimir_bound, grh_gap_is_hol_of_weight_coeff_map, grh_ds_coeff_inv, grh_ds_coeff_one, grh_formal_degree_pos, grh_gap_integral_tail_le, grh_norm_ds_coeff_le_pow, grh_integral_mul_hol_minors_pi_le, grh_is_hol_of_weight_hol_minors_pi]
uses_definitions: [grh_is_adelic_hol, grh_hol_minors_pi, grh_is_hol_of_weight, grh_max_op_norm, grh_g_inf_2, grh_haar_u, grh_u_sign, grh_weight_minors, grh_hc_param_2, grh_has_large_gap, grh_ds_coeff, grh_lowest_k_type, grh_ds_module, grh_ds_action, grh_ds_generator, grh_is_unitary_casimir_ge, grh_formal_degree]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "isolation"
  module: "New.Rows.SparseThetaSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/SparseThetaSum.lean"
  lines: "62-84"
  statement_hash: "36453aad0bf4"
  proof_hash: "b5dd07ff4d2c"
---

## Statement

Let $`E`$ be a number field, let $`\Phi`$ be its set of infinite places, and let $`n`$ be a finite nonempty index set. Let $`s:n\to\mathbb Z^\times`$ be a sign vector, $`m\in\mathbb N`$, and $`B\in\mathbb R`$. Assume

```math
2|\Phi|\,|n|^3\le m,\qquad m\le B,\qquad 10^{13}\le B.
```

Let $`o:n\to\mathbb Z`$ be injective and satisfy $`o_i<o_j`$ whenever $`s_i=1`$ and $`s_j=-1`$. Let $`k,w:\Phi\to\mathbb Z^n`$. For every $`\tau\in\Phi`$ and each $`u\in\{k,w\}`$, assume

```math
\begin{aligned}
 u_{\tau j}&\le u_{\tau i} &&\text{if }s_i=s_j\text{ and }o_i<o_j,\\
 u_{\tau i}+300m&\le u_{\tau j} &&\text{if }s_i=1\text{ and }s_j=-1.
\end{aligned}
```

Assume also that $`|k_{\tau i}|\le B`$ for every $`\tau`$ and $`i`$, viewing the integer entries as real numbers in this bound.

Assume $`E`$ is a CM field. Put $`G_\infty=\prod_{\tau\in\Phi}U(\mathrm{diag}s)`$, where $`U(J)`$ consists of invertible matrices $`g`$ satisfying $`g^*Jg=J`$. Put $`G=G_\infty\times G_f`$, where $`G_f`$ consists of invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, with $`*`$ the conjugate transpose for the CM involution. On $`G_\infty`$ use the volume measure given by the product of the compact-dual Haar measures. Write $`p(h)=\max_{\tau\in\Phi}\|h_\tau\|_{\mathrm{op}}`$ for the maximum of the complex Euclidean operator norms. Write $`M_u(h)=m^{\mathrm{hol}}(s,u,h)=\prod_{\tau\in\Phi}m^{\mathrm{hol}}_{\mathrm{loc}}(s,u_\tau,h_\tau)`$. For a single weight vector $`v`$, the holomorphic minor quotient at a matrix $`b`$ is the weight-minor product evaluated at $`(v+c,b)`$ divided by the product in [Definition A.590](../definitions/grh_weight_minors.md) evaluated at $`(c,b)`$, where $`c_i=2\sum_{j\in n}|v_j|`$ for $`s_i=1`$ and $`c_i=0`$ for $`s_i=-1`$. By convention, division by zero gives zero.

A function $`A:G_\infty\to\mathbb C`$ is holomorphic of weight $`u`$ for $`s,o`$ if there is a single function $`\widetilde A`$ on the product of complex matrix spaces such that, for every $`h\in G_\infty`$ and every tuple $`b`$ of invertible matrices upper triangular for $`o`$, the function $`\widetilde A`$ is complex analytic at $`(h_\tau b_\tau)_\tau`$ and satisfies

```math
\widetilde A((h_\tau b_\tau)_\tau)=\left(\prod_{\tau\in\Phi}\prod_{i\in n}(b_\tau)_{ii}^{u_{\tau i}}\right)A(h).
```

Here upper triangular for $`o`$ means $`(b_\tau)_{ij}=0`$ whenever $`o_j<o_i`$. This is the holomorphic weight condition with the auxiliary sign vector, all of whose entries are $`1`$.

Let $`F:G\to\mathbb C`$ be continuous and assume that for every $`g\in G`$ the function $`h\mapsto F(g(h,1))`$ is holomorphic of weight $`k`$ for $`s,o`$. Let $`z\in G`$ satisfy $`F(z)\ne0`$ and assume $`|F(x)|\le2|F(z)|`$ for every $`x\in G`$. Let $`C,\varepsilon\in\mathbb R`$ and $`K_0:G_\infty\to\mathbb C`$ satisfy $`|K_0(h)|\le C`$ for every $`h\in G_\infty`$.

Suppose that if $`M_w`$ is integrable, then for every $`x\in G`$ with $`|F(z)|\le |F(x)|`$ there exists $`K:G_\infty\to\mathbb C`$ holomorphic of weight $`k-w`$ for $`s,o`$ such that

```math
|K(h)-K_0(h)|\le p(h)^{6m}\varepsilon\quad\text{for every }h\in G_\infty,
\qquad
\int_{G_\infty}\overline{F(x(h,1))}\,K(h)M_w(h)\,dh=0.
```

The integrals are Bochner integrals, which take value zero for nonintegrable integrands. Then $`|K_0(1)|\le 4\varepsilon B^{7m}+\varepsilon`$.

## Proof

Put $`J=\mathrm{diag}s`$ and

```math
I=\int_{G_\infty}|M_k(h)|^2\,dh.
```

Since $`s_i\in\{1,-1\}`$, we have $`J^*=J=J^{-1}`$. By the [Cayley-chart Haar theorem](grh_is_haar_measure_haar_u.md), the compact-dual measure on each copy of $`U(J)`$ is left invariant and finite on compact sets. The compact-dual measure agrees with the [Cayley-chart measure on the unitary group of a Hermitian involution](../definitions/grh_haar_u.md) because the densities, the normalizing volume, and the Cayley map on the invertible-denominator locus agree. The equation $`g^*Jg=J`$ forces $`g`$ to be invertible, so $`U(J)`$ is closed in the ambient matrix space. It is a countable union of its intersections with closed norm balls, and those intersections are compact. Hence each local measure is $`\sigma`$-finite, as is their finite product $`dh`$, which is also left invariant.

For $`g\in U(J)`$, the identity $`g^{-1}=Jg^*J`$ gives $`\|g^{-1}\|_{\mathrm{op}}=\|g\|_{\mathrm{op}}`$. Since $`n`$ is nonempty, $`1\le\|g\|_{\mathrm{op}}\|g^{-1}\|_{\mathrm{op}}`$. Thus $`p(h)\ge1`$ and $`p(1)=1`$.

The order $`o`$ is positive-first. The two inequalities for $`u_\tau`$ give $`K`$-dominance and holomorphic gap $`300m`$ for both $`k_\tau`$ and $`w_\tau`$. The numerical and coordinate bounds are those of the lemma [Positivity and a weighted integral bound for holomorphic minor products](grh_integral_mul_hol_minors_pi_le.md). Its group, measure, minor products, and maximum operator norm are $`G_\infty`$, $`dh`$, $`M_k,M_w`$, and $`p`$, respectively. It follows that $`I>0`$. By the Bochner convention in the statement, positivity implies that $`|M_k|^2`$ is integrable, so $`I`$ is finite. The same lemma gives, for each continuous $`A:G_\infty\to\mathbb C`$ with $`|A(h)|\le Dp(h)^N`$ and $`0\le N\le6m`$ an integer, that $`AM_w`$ is integrable and

```math
\left|\int_{G_\infty}A(h)M_w(h)\,dh\right|\le DB^{7m}I.
```

In particular, taking $`A=1`$, $`D=1`$, and $`N=0`$ gives integrability of $`M_w`$.

For a weight family $`v`$, write $`W_v(h)=\prod_\tau m_{v_\tau}(h_\tau)`$ for the product of the weight minors. For $`\theta\in\mathbb R/\mathbb Z`$, let $`T_\theta`$ have diagonal entries $`t_i(\theta)=e^{2\pi\mathrm{i}\theta o_i}`$ at every place, and set $`\chi_v(\theta)=\prod_{\tau,i}t_i(\theta)^{v_{\tau i}}`$. The finite product formula of [Lemma A.66](grh_weight_minors_eq_det_zpow_mul_prod.md) writes each $`m_{v_\tau}`$ on invertible matrices as $`(\det h_\tau)^a`$ times the product of the principal minors on $`\{i:t\le v_{\tau i}\}`$ for $`a<t\le\max_i v_{\tau i}`$, with $`a\le\min_i v_{\tau i}`$. Left multiplication by $`T_\theta`$ contributes exponent $`a+(v_{\tau i}-a)=v_{\tau i}`$ to $`t_i(\theta)`$, so $`W_v(T_\theta h)=\chi_v(\theta)W_v(h)`$. If $`v`$ is weakly decreasing in $`o`$-order at every place, each threshold set is an initial segment. Right multiplication by an invertible upper triangular tuple $`b`$ multiplies each threshold minor by the corresponding minor of $`b`$, since $`(b_\tau)_{S^c,S}=0`$ for an initial segment $`S`$. Consequently $`W_v`$ has holomorphic weight $`v`$, with witness given by the determinant product on the invertible tuples and extended by zero elsewhere.

Let $`A`$ have holomorphic weight $`v`$, with witness $`\widetilde A`$, and suppose $`v`$ is weakly decreasing in $`o`$-order at each place. Near the identity, Gaussian elimination in $`o`$-order gives $`h_\tau=\ell_\tau b_\tau`$, with $`\ell_\tau`$ lower unitriangular and $`b_\tau`$ invertible upper triangular. Applying the witness identity at $`T_\theta h`$ with triangular tuple $`(T_\theta b)^{-1}`$ gives

```math
\chi_v(\theta)^{-1}A(T_\theta h)
=\left(\prod_{\tau,i}(b_\tau)_{ii}^{v_{\tau i}}\right)
\widetilde A(T_\theta\ell T_\theta^{-1}).
```

The Taylor series of $`\widetilde A`$ restricted to lower unitriangular tuples converges uniformly on these conjugates for $`h`$ sufficiently near $`1`$, since conjugation preserves the absolute values of the entries. Each strictly lower entry has frequency $`o_i-o_j>0`$. Integrating the series against normalized circle measure retains only the constant $`A(1)`$. Each initial-segment minor of $`h_\tau`$ is the corresponding minor of $`b_\tau`$, since the initial-segment submatrix of $`\ell_\tau`$ has determinant one. Thus the prefactor equals $`W_v(h)`$ by the finite product formula.

The circle average is real analytic on $`G_\infty`$. Indeed, $`\widetilde A`$ is holomorphic near the compact orbit $`\{T_\theta h\}`$. For each fixed $`h`$, there is a common complex neighborhood in the variable $`h'`$ on which the integrand at $`T_\theta h'`$ is holomorphic for every $`\theta`$. Integration over the compact circle preserves holomorphy there. The group $`U(J)`$ is a real analytic matrix group, with local charts given by translates of the Cayley chart near $`1`$. To see that it is connected, write the ordinary polar decomposition $`g=UP`$. The identity $`J(g^*g)J=(g^*g)^{-1}`$ gives $`JPJ=P^{-1}`$. Hence $`P^t\in U(J)`$ for $`0\le t\le1`$, and $`U`$ is unitary and commutes with $`J`$. The unitaries commuting with $`J`$ form the product of the two connected compact unitary groups on the sign blocks. The product group $`G_\infty`$ is therefore connected. Real analytic continuation gives the circle average $`W_v(h)A(1)`$ everywhere.

Now let $`u`$ be weakly decreasing within each sign block at every place, and let $`H`$ have holomorphic weight $`u`$. Put $`P_+=\{i:s_i=1\}`$ and $`c_{\tau i}=N_\tau\mathbf 1_{i\in P_+}`$, where $`N_\tau=2\sum_j|u_{\tau j}|`$. Both $`c`$ and $`u+c`$ decrease weakly in $`o`$-order by the positive-first order and the inequality $`N_\tau\ge u_{\tau j}-u_{\tau i}`$ across the sign blocks from $`i\in P_+`$ to $`j\notin P_+`$. The finite product formula gives

```math
W_c(h)=\prod_\tau\det\bigl((h_\tau)_{P_+,P_+}\bigr)^{N_\tau}.
```

The positive block is invertible. A nonzero vector supported on $`P_+`$ has positive $`J`$-norm and hence cannot be sent by $`h_\tau`$ to a vector supported on the negative block. Thus $`W_c`$ is nonzero on the group, with $`W_c(1)=1`$. The product of analytic witnesses adds weights, so the circle mean just proved applies to $`HW_c`$ of weight $`u+c`$. Using the left character of $`W_c`$ and dividing by $`W_c(h)`$ gives

```math
\int_{\mathbb R/\mathbb Z}\chi_u(\theta)^{-1}H(T_\theta h)\,d\theta=M_u(h)H(1).
```

Here $`M_u=W_{u+c}/W_c`$, so $`M_u(1)=1`$ and $`M_u(T_\theta h)=\chi_u(\theta)M_u(h)`$. The lemma [Holomorphicity of the product of minor quotients with prescribed weight](grh_is_hol_of_weight_hol_minors_pi.md) gives that $`M_w`$ is holomorphic of weight $`w`$. Every holomorphic weight function is continuous by restricting its analytic witness at $`b=1`$.

Write $`\chi=\chi_k`$ and $`x_\theta=z(T_\theta,1)`$. Evaluate the witness of $`h\mapsto F(z(h,1))`$ at $`T_\theta`$ using $`h=1`$, $`b=T_\theta`$ and using $`h=T_\theta`$, $`b=1`$. This gives $`F(x_\theta)=\chi(\theta)F(z)`$. Since $`|\chi(\theta)|=1`$ and $`M_w`$ is integrable, choose a witness $`K_\theta`$ for each fixed $`\theta`$. Let $`K_*`$ be the witness at $`\theta=0`$. The bounds at $`1`$ give $`C\ge0`$, $`\varepsilon\ge0`$, and $`|K_*(1)-K_0(1)|\le\varepsilon`$. For all $`h`$,

```math
|K_*(h)|\le C+\varepsilon p(h)^{6m}\le(C+\varepsilon)p(h)^{6m}.
```

Since $`K_*`$ is continuous, the weighted integral lemma gives $`Q=K_*M_w\in L^1(dh)`$.

Set $`W_\theta(h)=\chi(\theta)\overline{F(x_\theta(h,1))}`$. This is jointly continuous and bounded by $`2|F(z)|`$. For each fixed $`\theta`$, the continuous function $`A_\theta=W_\theta(K_*-K_\theta)`$ satisfies

```math
|A_\theta(h)|\le4\varepsilon|F(z)|p(h)^{6m}.
```

The weighted integral lemma gives integrability of $`A_\theta M_w`$. The difference $`W_\theta K_\theta M_w=W_\theta Q-A_\theta M_w`$ is integrable as well, and its integral is zero by the witness hypothesis multiplied by $`\chi(\theta)`$. It follows that

```math
\left|\int_{G_\infty}W_\theta(h)Q(h)\,dh\right|
=\left|\int_{G_\infty}A_\theta(h)M_w(h)\,dh\right|
\le4\varepsilon|F(z)|B^{7m}I.
```

The jointly measurable integrand $`W_\theta Q`$ is bounded in absolute value by $`2|F(z)|\,|Q|`$, which is integrable for the product of the probability circle measure and $`dh`$. Fubini's theorem applies. The circle mean for $`H(h)=F(z(h,1))`$, conjugated, gives

```math
\int_{\mathbb R/\mathbb Z}W_\theta(h)\,d\theta=\overline{M_k(h)F(z)}.
```

Thus $`Q\overline{M_k}`$ is integrable since $`F(z)\ne0`$. Integrating the bound for $`W_\theta Q`$ in $`\theta`$ gives

```math
|F(z)|\left|\int_{G_\infty}Q(h)\overline{M_k(h)}\,dh\right|
\le4\varepsilon|F(z)|B^{7m}I.
```

The product witness gives $`Q`$ weight $`(k-w)+w=k`$. By left invariance, translating $`Q\overline{M_k}`$ by $`T_\theta`$ preserves its integral and its $`L^1`$ norm. The translated integrand is jointly continuous, and the integral of its $`L^1`$ norm over the circle is finite, so Fubini's theorem applies again. Using the left character of $`M_k`$ and the circle mean for $`Q`$, we obtain

```math
\int_{G_\infty}Q(h)\overline{M_k(h)}\,dh
=\int_{G_\infty}Q(1)|M_k(h)|^2\,dh
=I K_*(1),
```

where $`M_w(1)=1`$. Cancel $`|F(z)|I>0`$ to get $`|K_*(1)|\le4\varepsilon B^{7m}`$. The bound at $`1`$ for $`|K_*(1)-K_0(1)|`$ and the triangle inequality give $`|K_0(1)|\le4\varepsilon B^{7m}+\varepsilon`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/SparseThetaSum.lean#L62-L84)

```lean
/-- Isolation, for k, w as in `integral_mul_holMinorsPi_le`. Let F be continuous, holomorphic of
weight k,
|F| ≤ 2|F(z)| ≠ 0, K₀ bounded. If each x with |F(x)| ≥ |F(z)| has ∫conj F(xh)·K·mh_w = 0 for
some K holomorphic of weight k − w, |K − K₀| ≤ ε‖h‖^{6m}, then |K₀(1)| ≤ (4B^{7m} + 1)ε. -/
lemma isolation [IsCMField E]
    {F z C ε} {K₀ : _ → ℂ} (hF : Continuous F) (c : IsAdelicHol o k F) (ha : F z ≠ 0)
    (h2 : ∀ x, ‖F x‖ ≤ 2 * ‖F z‖) (g : ∀ h, ‖K₀ h‖ ≤ C) (H : Integrable (holMinorsPi s w) → ∀ x, ‖F
  z‖ ≤ ‖F x‖ → ∃ K, IsHolOfWeight s o (k - w) K ∧ (∀ h, ‖K h - K₀ h‖ ≤ maxOpNorm h ^ (6 * m) * ε) ∧
  ∫ h, star (F (x * (h, 1))) * K h * holMinorsPi s w h = 0) : ‖K₀ 1‖ ≤ 4 * ε * B ^ (7 * m) + ε := by
  have ⟨I, i⟩ := integral_mul_holMinorsPi_le hn hm hB ho hu hd hw hk hk'
  choose K hK r _ using fun θ ↦ H (by simpa using i 1 continuous_one 1 0 : _ ∧ _).1
    _ (by simpa using congr(‖$((c z).apply_mul_diagTorus 1 (@toCircle 1 θ ^ o ·))‖).ge)
  refine let W θ h := _; have v h : ∫ θ, W θ h = _ :=
        (c z).circle_mean_holMinorsPi ho hd h ▸ integral_conj; ?_
  have hf := ((i (K 0) (by fun_prop) (C + ε) _ le_rfl fun h ↦ by
    grw [norm_le_insert' _ (K₀ h), r, ← g]; ring; bound).1.comp_snd volume).mul_bdd (g :=
    W.uncurry) (by fun_prop) (.of_forall (by simp [W]; tauto))
  obtain ⟨j, this⟩ := hf.integral_prod_right, integral_prod_symm _ hf ▸ integral_prod _ hf ▸
    norm_integral_le_of_norm_le_const (hf.prod_right_ae.mono fun θ X ↦ by
      have ⟨d, q⟩ := i (W θ * (K 0 - K θ)) (by fun_prop) (4 * ε * ‖F z‖) _ le_rfl fun h ↦ by
        simp [W]; grw [h2, ← sub_sub_sub_cancel_right _ _ (K₀ h), norm_sub_le, r, r]; linarith
      rwa [← sub_eq_zero.1 ((integral_sub d X).symm.trans _)]
      simp; ring_nf; simp_all [W, mul_right_comm _ _⁻¹, mul_assoc z, integral_neg])
  simp_all [← mul_assoc, integrable_mul_const_iff, -Pi.mul_apply]
  grw [norm_le_insert (K 0 1), r]
  simpa [↓(sub_add_cancel k w ▸ (hK 0).mul ho.1
    (isHolOfWeight_holMinorsPi ho hu)).integral_mul_conj_holMinorsPi ho hd j, I, field] using this
```
