---
type: lemma
title: "Vanishing of row forms orthogonal to translated grid restrictions"
status: draft
source:
  kind: note
depends_on: [grh_grid_signs_zero, grh_exists_is_steep, grh_le_of_has_log_bound, grh_abs_grid_param_le, grh_has_log_lower_of_le, grh_nat_le_of_has_log_bound, grh_eq_zero_of_petersson_restrict_eq_zero, grh_has_gap_grid_param, grh_pi_g_bar_mul_star, grh_card_row_index, grh_nat_lt_of_has_log_bound, grh_gap_exists_is_two_factor_restriction, grh_gap_laplace_method, grh_card_grid_index, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_bound_index_types, grh_has_gap_signs_y_param_w, grh_has_gap_neg, grh_has_log_bound_weights, grh_card_neg_grid_signs, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u]
uses_definitions: [grh_data_2, grh_principal_forms, grh_space_y, grh_grid_level_forms, grh_reindex, grh_g_prod, grh_data_x_2, grh_data_y, grh_to_hc_param, grh_row_index, grh_signs_y, grh_param_w, grh_data_h, grh_laplace_integrand, grh_gap_threshold, grh_cusp_const, grh_parameters_2, grh_grid_space, grh_ds_kernel, grh_chosen_level, grh_pi_g_bar, grh_grid_param, grh_space_quot_measure, grh_hc_param_has_gap, grh_cyclo_conductor, grh_data_w, grh_is_steep, grh_ds_coeff, grh_grid_kernel, grh_space_petersson, grh_haar_u, grh_formalization_conventions, grh_grid_number, grh_data_b1, grh_grid_level_gen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.eq_zero_of_orthogonal_gridLevelForms"
  module: "New.Exchange.RowsReached"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RowsReached.lean"
  lines: "142-162"
  statement_hash: "da57c7551ae8"
  proof_hash: "9a790a6cf042"
---

## Statement

Let $`P`$ be a [parameter object](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the CM field of $`D`$, let $`Y_0`$ be the [chosen adelically framed space](../definitions/grh_space_y.md) at stage $`0`$, and let $`Z_{0,0}=V_{\mathrm{true}}(0,0)`$ be the [Hermitian space at the grid node](../definitions/grh_grid_space.md) $`(\mathrm{true},0,0)`$. Thus $`Z_{0,0}`$ is the framed orthogonal sum of $`Y_0`$ and the standard positive line, with the signs identified by the [signs at the zero-offset grid node](grh_grid_signs_zero.md). Write $`G_Y`$ and $`G_Z`$ for the respective adelic groups in these frames, and write $`G_{Z,\infty}`$ for the archimedean factor of $`G_Z`$. Let $`\iota:G_Y\to G_Z`$ be the block embedding $`x\mapsto x\oplus 1`$ followed by that sign identification.

For a sign vector $`\epsilon`$ and a family of doubled parameters $`l=(l_v)_v`$, the kernel of type $`l`$ is $`k_l(u)=\prod_v e_{\lambda_v}(u_v)`$ with $`l_v=2\lambda_v`$, where $`e_\lambda`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md) and the product is over the infinite places of $`E`$. A form of this type is a bounded continuous complex-valued function on the framed adelic group, left invariant under the rational subgroup in that frame and right invariant under some open subgroup of the finite factor. On $`G_\infty(E,\epsilon)=\prod_{w\mid\infty}U(\mathrm{diag}\epsilon)`$, let $`du`$ be the product over the infinite places of the [normalized Cayley-chart measures](../definitions/grh_haar_u.md) $`d\mu_{\mathrm{diag}\epsilon}`$. A form satisfies $`R_\infty(k_l)F=F`$ whenever $`k_l`$ is integrable with respect to $`du`$, where $`R_\infty(k_l)`$ is the right convolution

```math
(R_\infty(k_l)F)(v)=\int_{G_\infty(E,\epsilon)} k_l(u)F(v(u,1))\,du.
```

Let $`\mathcal Y`$ be the space of forms on $`Y_0`$ of type $`l_W`$, the [doubled row parameter](../definitions/grh_param_w.md), that are fixed by the finite level $`K_{\mathrm{chosen}}`$, the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md). This is the subgroup of the integral finite unitary group whose reductions are the identity at the chosen places above $`g_0`$ and $`g_1`$. The chosen places above $`g_i`$ are those dividing both $`g_i`$ and $`\overline{\pi_G}`$, the [conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$. Let $`\mathcal Z`$ be the space of forms on $`Z_{0,0}`$ of type $`-l^{0}_{\mathrm{true},0,0}`$, the negative of the [grid parameter](../definitions/grh_grid_param.md), that are fixed by the principal finite level of the [grid-level generator](../definitions/grh_grid_level_gen.md) $`a_Z=\overline{\pi_G}^{\,b_1}`$, where $`b_1=N_1\lceil(a/x)/N_1\rceil`$ (with $`a=N_1\lceil xb/N_1\rceil`$) is the [first rounded weight](../definitions/grh_data_b1.md) of $`D`$. At this level the entries of $`k-I`$ belong to $`a_Z\widehat{\mathcal O}_E`$ for $`k`$ in the integral finite unitary group.

There exists $`h_\infty\in G_{Z,\infty}`$ such that for every $`y\in\mathcal Y`$, if

```math
\int_{G_Y}\overline{y(x)}\,\phi\bigl(\iota(x)(h_\infty,1)\bigr)\,d\mu_{Y_0}(x)=0
\qquad\text{for every }\phi\in\mathcal Z,
```

then $`y`$ is identically zero on $`G_Y`$. Here $`d\mu_{Y_0}`$ is the [cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md), and the Bochner integral uses item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`l_v=l_W(v)`$ and $`l'_v=-l^{0}_{\mathrm{true},0,0}(v)`$. At the false base node there are no added blocks and no parity shift. Its parameter and $`l_W(v)`$ both take twice the row parameter at the [same basis number](../definitions/grh_grid_number.md) of each row index. Let $`r`$, $`m`$, and $`f`$ be the row rank of $`D`$, its number of theta lifts, and the number of infinite places of $`E`$, put $`T=\log x`$ and $`B=\log b`$ for the stored logarithmic scales, so $`x=e^T`$, and put $`q=\sqrt g`$, where $`g`$ is the product of the level primes. Use the following parameters in [vanishing from Petersson orthogonality to translated restrictions](grh_eq_zero_of_petersson_restrict_eq_zero.md):

```math
A=r^4,\qquad L=\lceil20e^B\rceil,\qquad n_x=\lceil x\rceil,\qquad \beta=q^{n_x},\qquad N=20(2r+1)^2,\qquad M_0=\beta^{20A(f+1)}.
```

The ceilings here take values in $`\mathbb N`$. The [row index set](../definitions/grh_row_index.md) is nonempty and has cardinality $`r`$ by the [cardinality of the row index set](grh_card_row_index.md). The [grid cardinality formula](grh_card_grid_index.md) at the true base node gives $`r+1`$ indices.

Since $`m`$ is a power of two with positive exponent, the associated exponent $`s`$ is at least $`22`$. From $`s\le32T`$ and $`B\ge10^{12}T`$ we obtain $`B\ge 6.875\cdot10^{11}`$. Now $`T\ge100\log B`$ gives $`T\ge1000`$. Use the rank and lift intervals of $`D`$ and the [bounds for the prime product, part 15](grh_has_log_bound_scales.md). The [square-root rule, part 11](grh_has_log_bound_rules.md) halves the prime product exponents $`20B`$ and $`22B`$ for $`q`$. By the [infinite-place bound, part 11](grh_has_log_bound_scales.md), the upper exponent of $`f`$ is $`11T+\frac15\log B+c`$. The scale conditions of $`D`$ give $`c\le10^{-12}\log B`$ and $`\log B\le T/100`$, so this exponent is less than $`12T`$. The [root discriminant bound, part 2](grh_has_log_bound_index_types.md) has upper exponent $`12T`$ for the field $`E`$ of the same datum. Thus

```math
e^{5T}\le r\le3e^{5T},\qquad m\le2e^{T/2},\qquad f\le e^{12T},\qquad \mathrm{rd}(E)\le e^{12T},\qquad e^{10B}\le q\le e^{11B}.
```

Here $`c`$ is the constant of $`P`$. The lower exponent $`10B>0`$ of $`q`$ gives $`1\le q`$ by the [weak logarithmic comparison](grh_le_of_has_log_bound.md). Since $`T\ge1000`$, the upper exponent $`\log 3`$ of $`3`$ is below the lower exponent $`T`$ of $`n_x\ge x`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`3\le n_x`$. The ceiling also gives $`n_x\le x+1\le2x`$. By the [power rule, part 10](grh_has_log_bound_rules.md), $`q^3`$ has lower exponent $`30B`$. Since $`q^3\le\beta`$, [transfer of lower bounds](grh_has_log_lower_of_le.md) gives this lower exponent for $`\beta`$ as well. The bounds with the full power $`n_x`$ give $`10Bn_x\le\log\beta\le11Bn_x`$ and hence $`10Bx\le\log\beta\le22Bx`$. In particular $`\log\log\beta\le1.02T`$. We will use $`r+1,\,2r+1,\,3r+2\le e^{5.01T}`$, which follows from $`r\le3e^{5T}`$ and $`T\ge1000`$.

The two parameter families [have gap](../definitions/grh_hc_param_has_gap.md) $`2r^8`$. For $`l_v`$ use the [initial row gap](grh_has_gap_signs_y_param_w.md) for the signs of $`Y_0`$. For $`l'_v`$ use the [Harish–Chandra gap at a grid node](grh_has_gap_grid_param.md) at the true base node with offset zero, then apply [gap preservation under negation](grh_has_gap_neg.md). The definition of a large gap in rank $`k`$ requires a gap of $`500k^3`$ plus its specified threshold. For $`k=r`$ or $`r+1`$, both thresholds $`4A`$ and $`r^7`$ give a required gap at most $`2r^8`$. Indeed $`500(r+1)^3+4r^4\le r^7`$ and $`500(r+1)^3+r^7\le2r^7`$ for $`r\ge100`$. Both therefore have upper exponent $`35T+\log(2\cdot3^7)<36T`$, whereas the [gap bound, part 17](grh_has_log_bound_scales.md) has lower exponent $`40T`$. By [weak logarithmic comparison](grh_le_of_has_log_bound.md) and gap monotonicity, this gives the global requirements $`4A`$ and $`2A`$ and the local requirement $`r^7`$ on both families. The [absolute bound for the doubled grid parameter](grh_abs_grid_param_le.md) at $`i=j=0\le m`$ gives the coordinate bound $`L`$ at both base nodes, since negation preserves absolute value.

The quantities $`8(r+1)^2`$ and $`N=20(2r+1)^2`$ have upper exponent $`11T`$, since $`\log20+10.02T<11T`$. Also $`2f(r+1)+2\le4e^{17.01T}\le e^{18T}`$. The upper exponents $`11T`$ and $`18T`$ are less than $`20T`$, the lower exponent of $`A=r^4`$ from $`r\ge e^{5T}`$. The [natural-number comparisons](grh_nat_lt_of_has_log_bound.md) give the strict rank bounds $`8(r+1)^2< A`$ and $`N< A`$, and the [weak comparison](grh_nat_le_of_has_log_bound.md) gives $`2f(r+1)+2\le A`$. To bound the cusp constant, put $`C_E=N_1d`$, the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md) of $`D`$. The congruence $`g_0\equiv1\pmod{C_E}`$ from $`D`$ and $`g_0>1`$ give $`C_E\le g_0-1`$. The [prime bound, part 14](grh_has_log_bound_scales.md) gives $`g_0\le e^{11B}`$. Consequently

```math
C_{\mathrm{cusp}}(E,r,C_E)=8fr\mathrm{rd}(E)+48r^6 f^2 C_E+1\le e^{12B}.
```

The [product and power rules, parts 5 and 10](grh_has_log_bound_rules.md) give the first term upper exponent $`\log24+29T\le31T`$ and the second upper exponent $`\log(48\cdot3^6)+11B+54T\le11B+55T`$. Including the constant term gives an upper exponent of at most $`\log 3+11B+55T\le12B`$ because $`B\ge10^{12}T`$. With $`g`$ of upper exponent $`22B`$, the product $`g\,C_{\mathrm{cusp}}(E,r,C_E)^2`$ has upper exponent $`46B`$, where $`C_{\mathrm{cusp}}`$ is the [cusp constant](../definitions/grh_cusp_const.md). Since $`L\le21e^B`$ and $`r+1\le e^B`$, the quantity $`2000(r+L+1)^6`$ has upper exponent $`\log2000+6\log22+6B\le7B`$. These exponents and the upper exponent $`12T`$ of $`f`$ are each strictly below $`10Bx`$, the lower exponent of $`\beta`$. The [weak logarithmic comparison](grh_le_of_has_log_bound.md) gives all three bounds by $`\beta`$.

At each infinite place $`v`$, apply its chosen embedding $`\Phi_v`$ to the [conjugate-product identity for the image](grh_pi_g_bar_mul_star.md) of $`\pi_G`$. Since complex embeddings preserve CM conjugation, this gives $`|\Phi_v(\overline{\pi_G})|^2=g`$, so $`|\Phi_v(a_Z)|=q^{b_1}`$. Part 19 of the [rounded-weight bounds](grh_has_log_bound_scales.md) gives $`b_1`$ lower exponent $`B-2`$ for the first rounded weight of $`D`$. Using $`A\le e^{20.04T}`$, $`f+1\le e^{12.01T}`$, $`3r+2\le e^{5.01T}`$, and $`n_x\le e^{1.01T}`$, the [product rule, part 5](grh_has_log_bound_rules.md) gives $`20A(f+1)(3r+2)n_x`$ upper exponent $`\log20+38.07T\le40T`$. The scale bound $`B\ge10^{12}T`$ implies $`40T< B-2`$, so the [natural-number comparison](grh_nat_le_of_has_log_bound.md) bounds this exponent of $`q`$ by $`b_1`$. Because $`q\ge1`$, it follows that

```math
M_0^{3r+2}\le |\Phi_v(a_Z)|.
```

For the local estimate, fix $`v`$ and write $`B_v`$ for the [weight](../definitions/grh_data_w.md) of $`D`$ at stage $`0`$ and place $`v`$. At the place $`v`$, the [weight bounds, parts 1 and 3](grh_has_log_bound_weights.md) give the nominal lower exponent $`B-\log x_1`$ and transfer it to the lift weight at stage $`0`$. Since $`0<\log x_1\le 10^{-6}B`$, that exponent is strictly above the upper exponent $`0`$ of $`1`$. The [weak logarithmic comparison](grh_le_of_has_log_bound.md) gives $`B_v\ge1`$. Part 2 gives the upper exponent $`B+2`$ for this initial lift weight, so $`B_v\le e^{B+2}`$. Use the steep witnesses from [a common steep ordering at the base node of either grid](grh_exists_is_steep.md). In that application their index splittings have a common first summand and strings of lengths $`M`$ and $`M+1`$, respectively, after transporting the enlarged sign vector by the identification of signs at $`Z_{0,0}`$. At the two base nodes the [negative sign count](grh_card_neg_grid_signs.md) gives $`\lfloor m/2\rfloor`$ and $`\lfloor(m+1)/2\rfloor`$ negative signs, respectively. Both counts are $`m/2`$ because $`m`$ is even. In the definition of a [steep](../definitions/grh_is_steep.md) parameter all indices outside the string have positive sign, while the string has alternating signs starting with $`+1`$. Thus $`\lfloor M/2\rfloor=\lfloor(M+1)/2\rfloor=m/2`$, which yields $`M=m`$ and in particular $`M`$ even.

Apply [the existence of a two-factor restriction for steep parameters](grh_gap_exists_is_two_factor_restriction.md) to the steep witnesses for $`l_v`$ and the transported $`-l'_v`$. The latter has the gap of the true base node before negation. With $`M`$ even and $`B_v\ge1`$, this gives an element $`\omega_v`$ in the enlarged archimedean unitary group at $`v`$ for which the map

```math
u\longmapsto \bigl(u,\omega_v^{-1}\mathrm{diag}(u,1)\omega_v\bigr)
```

satisfies the two-factor Laplace datum condition for $`l_v,l'_v`$ with zero phase. The same result gives $`\|\omega_v\|\le(r+1)^2(6B_v)^{2M+1}`$. Squaring and taking logarithms gives an upper bound of $`4\log(r+1)+(4m+2)(B+4)`$ for $`\log\|\omega_v\|^2`$. This gives upper exponent $`41Be^{T/2}`$ for $`\|\omega_v\|^2`$, using $`m\le2e^{T/2}`$ and $`T\ge1000`$. It is less than the lower exponent $`10Bx`$ of $`\beta`$ because $`x=e^T`$ and $`e^{T/2}>41/10`$. The [weak comparison](grh_le_of_has_log_bound.md) gives $`\|\omega_v\|^2\le\beta`$.

Apply [the Laplace method for two-factor data](grh_gap_laplace_method.md) to this map with threshold $`r^7`$ and the Cayley-chart measure $`\mu_v`$ on the row unitary group at $`v`$, the corresponding factor of the row convolution measure. Multiplication is continuous and therefore Borel measurable. The [Haar measure result](grh_is_haar_measure_haar_u.md) gives finiteness on compact sets because the diagonal sign matrix $`J`$ is a Hermitian involution. Right invariance follows from [measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with left multiplier $`1`$, right multiplier in $`U(J)`$, and scalar $`1`$, since the right multiplier preserves $`J`$. The first projection is the proper identity map, and the second is continuous by the block embedding and group multiplication. The upper exponents $`12\log 10`$ of $`10^{12}`$ and $`B+\log22`$ of $`2r+1+L\le22e^B`$ are both below the lower exponent $`30B`$ of $`\beta`$. Apply the [weak comparison](grh_le_of_has_log_bound.md) for these two size hypotheses. For the remaining numerical hypothesis,

```math
\log\!\left(10^{30}\bigl((2r+1)^2\log\beta\bigr)^3\right)
\le 30\log10+3(10.02+1.02)T<35T.
```

Since $`35T`$ is a lower exponent for $`r^7`$, the [weak comparison](grh_le_of_has_log_bound.md) gives the required inequality.

If $`\|u-I\|\le1`$, then the operator norm of a block-diagonal matrix gives $`\|\mathrm{diag}(u-I,0)\|\le1`$. The second component minus the identity is the conjugate of this block matrix by $`\omega_v`$. Submultiplicativity bounds the norm of this conjugate by $`\|\omega_v\|^2`$ because $`\omega_v^{-1}=J'\omega_v^*J'`$ for the enlarged sign matrix $`J'`$, which is unitary. Thus the second component has norm at most $`1+\beta`$, as required. Write $`\psi_l`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) at $`l=2\lambda`$. The Laplace estimate gives the following inequality with the measure on the left taken as a real number by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The set is compact because it is a closed bounded set of matrices satisfying $`u^*Ju=J`$.

```math
\mu_v\{u:\|u-I\|\le1\}\le
\beta^N\left|\int \psi_{l_v}(u)\,\overline{\psi_{l'_v}(\omega_v^{-1}\mathrm{diag}(u,1)\omega_v)}\,d\mu_v(u)\right|.
```

The exponential in the [two-factor Laplace integrand](../definitions/grh_laplace_integrand.md) is $`1`$ because the phase is zero. This estimate and $`\|\omega_v\|^2\le\beta`$ give the local hypothesis of the vanishing from Petersson orthogonality at every infinite place.

The global restriction lemma therefore supplies a single archimedean $`h_\infty`$ before the quantification over forms. Its source form space is $`\mathcal Y`$ because the [forms fixed by the principal level at the chosen places](../definitions/grh_principal_forms.md) $`\mathcal F_D`$ use the trivial character on $`K_{\mathrm{chosen}}`$. Its target is $`\mathcal Z`$ because the [kernel](../definitions/grh_grid_kernel.md) $`e^-_{\mathrm{true}}(0,0)`$ negates the enlarged doubled parameter, and the [forms of principal level](../definitions/grh_grid_level_forms.md) $`\mathcal F^{\mathrm{lev}}_{\mathrm{true}}(0,0)`$ carry the trivial character on the principal level of $`a_Z`$. The reindexed sum in the restriction lemma is exactly the embedding $`\iota`$, and the [Petersson product](../definitions/grh_space_petersson.md) conjugates the source form in the integral. The lemma concludes that the underlying function of every $`y`$ with the stated vanishing pairings equals the zero function.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RowsReached.lean#L142-L162)

```lean
/-- There is a real point g of U(Z_{0,0}) such that a form y of level g₀g₁ on Y₀ vanishes if it is
orthogonal to x ↦ φ((x ⊕ 1)g) for all forms φ of principal level `Data.gridLevelGen` on
Z_{0,0} = Y₀ ⊕ ⟨1⟩.

Every row pairs with a restriction of explicit level. -/
lemma Data.eq_zero_of_orthogonal_gridLevelForms {P} (D : Data P) : ∃ g,
  ∀ y ∈ D.principalForms (D.spaceY 0), (∀ φ ∈ D.gridLevelForms 0, (spaceY ..).petersson y (fun x ↦
  φ (G.reindex (.refl _) D.gridSigns_zero.symm (.sum (x, 1)) * (g, 1))) = 0) → y.1 = 0 := by
  choose e S using D.exists_isSteep
  obtain ⟨o, a⟩ := pow_right_mono₀ (D.le_of_hasLogBound : 1 ≤ √D.gProd),
    (D.abs_gridParam_le (z := ·) · bot_le bot_le)
  have := D.hasLogLower_of_le (o (D.nat_le_of_hasLogBound : 3 ≤ ⌈D.x⌉₊))
  refine' eq_zero_of_petersson_restrict_eq_zero (D.Y 0) (D.r ^ 4) (√D.gProd ^ ⌈D.x⌉₊)
    (D.hasGap_signsY_paramW · |>.mono _) (D.hasGap_gridParam · .. |>.neg.mono _) (a false) _ _ _ _ _
    _ le_rfl (have := congr(√‖Φ · $D.piGBar_mul_star‖); _) fun w ↦ .imp (fun ω ⟨c, T, A⟩ ↦
    have b := le_trans (by grw [c]) _; ⟨b, (T.laplace_method (h := D.r ^ 7) _ ((hasGap_gridParam
      ..).mono _) ((D.gridSigns_zero ▸ hasGap_gridParam ..).neg.mono _) D.le_of_hasLogBound
    (a false w) ((abs_neg _).trans_le <| a true w ·) _ _ _ .monoidHom_id _ fun s o ↦ by
      grw [eq_add_of_sub_eq (A s), norm_add_le, norm_mul₃_le, ← b, U.norm_inv, norm_fromBlocks, o]
      simp [sq]).trans_eq congr(_ * ‖$(?_)‖)⟩) ((S _ w).exists_isTwoFactor_restriction (by grind)
    (D.gridSigns_zero ▸ S ..) (D.gridSigns_zero ▸ hasGap_gridParam ..) D.le_of_hasLogBound)
  any_goals simp [HCParam.laplaceIntegrand, gapThreshold, cuspConst, ↓card_rowIndex]
  any_goals first | exact D.le_of_hasLogBound | rfl | fun_prop | use D.nat_lt_of_hasLogBound | grw
    [(D.le_of_hasLogBound : _ + 1 ≤ √D.gProd),
    (D.le_of_hasLogBound : 6 * _ ≤ √D.gProd), ← pow_add, ← pow_mul] | simp_all [← pow_mul]
  repeat use o D.nat_le_of_hasLogBound
```
