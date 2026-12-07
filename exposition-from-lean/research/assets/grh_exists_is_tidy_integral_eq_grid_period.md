---
type: lemma
title: "A tidy grid-period formula for theta lifts from principal-level forms"
status: draft
source:
  kind: note
depends_on: [grh_eq_zero_of_orthogonal_grid_level_forms, grh_grid_level_forms_eq_map_iota_plus, grh_exists_is_tidy_diagonal_period_form_eq, grh_exists_restrict_bordered, grh_level_y_le_chosen_level, grh_is_conj_kernel_pair_grid_kernel, grh_iota_plus_adjoint_weighted_chain, grh_nat_le_of_has_log_bound, grh_mem_level_of, grh_is_open_level_of, grh_finite_level_space, grh_inner_eq_petersson, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_std_level_index_level_of_subgroup, grh_modulus_residue_reduction, grh_exists_reduction_k0_eq]
uses_definitions: [grh_is_tidy, grh_data_path, grh_grid_level_forms, grh_m_fold_twist, grh_std_level_index, grh_level_y, grh_lift_chain_y, grh_space_y, grh_grid_period, grh_iota_plus, grh_period_pairing, grh_data_lift_y, grh_space_petersson, grh_parameters_2, grh_data_2, grh_grid_level_gen, grh_principal_forms, grh_param_w, grh_signs_y, grh_space_quot_measure, grh_edge_tuple, grh_is_short_sum, grh_grid_signs, grh_grid_form, grh_grid_diag_equiv, grh_diagonal_period_form, grh_triangle_order, grh_triangle_modulus, grh_data_level_places, grh_form_y, grh_tri_lift, grh_grid_char, grh_chain_char, grh_theta_kernel_y, grh_grid_harmonic, grh_datum_y, grh_upsilon_y, grh_formalization_conventions, grh_grid_space, grh_grid_param, grh_grid_kernel, grh_chosen_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isTidy_integral_eq_gridPeriod"
  module: "New.Exchange.CrudeRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeRows.lean"
  lines: "23-40"
  statement_hash: "ee5f7b82fa4e"
  proof_hash: "72709decb898"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with number of lifts $`m`$ and CM field $`E`$. Write $`\mathcal L_j=\mathcal F^{\mathrm{lev}}_{\mathrm{true}}(0,j)`$ for the complex subspace of [forms of principal level](../definitions/grh_grid_level_forms.md) at node $`(0,j)`$ of the $`Z`$-grid, fixed by the principal congruence subgroup of the [grid level generator](../definitions/grh_grid_level_gen.md) $`\overline{\pi_G}^{\,b_1}`$. Let $`\mathcal F_D`$ be the space of [principal-level forms](../definitions/grh_principal_forms.md) on $`Y_0`$ [↗](../definitions/grh_space_y.md), of type given by the [doubled row parameter](../definitions/grh_param_w.md) $`l_W`$ and the signs of $`Y_0`$, fixed by the principal level at the chosen places above $`g(0)`$ and $`g(1)`$.

For an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$, use its underlying tame character in the definitions of the [level](../definitions/grh_level_y.md) $`K^Y_{\vartheta,j}`$ and the [lift chain](../definitions/grh_lift_chain_y.md) $`\Theta^Y_{\vartheta,j}`$. The subgroup $`K^Y_{\vartheta,j}`$ consists of the elements of the standard lattice stabilizer $`K_0`$ that reduce to the identity at the chosen places and the places of the twist. The operator $`\Theta^Y_{\vartheta,j}`$ is the composition of the first $`j`$ [lifts](../definitions/grh_data_lift_y.md) $`\theta^Y_{\vartheta,i}`$, starting with the inclusion of $`\mathcal F_D`$. Write $`G_j=G(E,\epsilon_{Y_j})`$ for the adelic group in the chosen frame of $`Y_j`$, with [signs](../definitions/grh_signs_y.md) $`\epsilon_{Y_j}`$, and let $`\mu_{Y_j}`$ be the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G_j`$ that computes the quotient integral.

There exists a family $`\Phi`$ assigning to each $`m`$-fold twist $`\vartheta`$ a complex linear functional on complex-valued functions on the set $`\mathcal S_\vartheta`$ of [edge tuples](../definitions/grh_edge_tuple.md). For every $`\vartheta`$, $`\Phi_\vartheta`$ is [tidy](../definitions/grh_is_tidy.md) of order $`4m`$ on the stage-zero path edges $`\mathsf E_0`$. Thus it satisfies the equivariance condition and the [short-sum](../definitions/grh_is_short_sum.md) condition of tidiness for the stage-zero path, whose edges are $`(0,j)\to(0,j+1)`$ for $`0\le j< m`$ in each grid. There then exist an archimedean point $`g_\infty\in G_\infty(E,\epsilon^{0}_{\mathrm{true},0,0})`$, where $`\epsilon^{0}_{\mathrm{true},0,0}`$ are the [signs](../definitions/grh_grid_signs.md) at the node $`(\mathrm{true},0,0)`$, a scalar $`\alpha\in\mathbb C`$, and a surjective complex-linear map $`R\colon\mathcal L_m\to\mathcal F_D`$ such that for every $`m`$-fold twist $`\vartheta`$, every $`\Xi\in\mathcal F_{\mathrm{false}}(0,m)`$, and every $`\phi\in\mathcal L_m`$,

```math
[K_0:K^Y_{\vartheta,m}]\int_{G_m}\Xi(x)\,\bigl(\Theta^Y_{\vartheta,m}(R\phi)\bigr)(x)\,d\mu_{Y_m}(x)
=\alpha\,\mathscr P_0\bigl(\Phi;(\vartheta,\Xi,\phi),g_\infty\bigr).
```

Here $`\mathcal F_{\mathrm{false}}(0,m)`$ is the [space of forms at the grid node](../definitions/grh_grid_form.md) and $`\mathscr P_0`$ is the [grid period](../definitions/grh_grid_period.md) at stage zero (with $`0\le m`$), with $`\phi`$ viewed as a form at node $`(0,m)`$ of the $`Z`$-grid. The index is the natural-valued [standard level index](../definitions/grh_std_level_index.md), viewed in $`\mathbb C`$. The index and the integral use items 13 and 16, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Choose $`g`$ using [the vanishing of row forms orthogonal to translated grid restrictions](grh_eq_zero_of_orthogonal_grid_level_forms.md). For a form $`f`$ at node $`(0,0)`$ of the $`Z`$-grid, let $`F_g(f)`$ be the function on $`G_0`$ given by $`F_g(f)(x)=f((x\oplus 1)(g,1))`$. The block embedding uses the stage-zero [diagonal reindexing](../definitions/grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_0`$. The property of $`g`$ is that if $`y\in\mathcal F_D`$ and $`\langle y,F_g(f)\rangle_{Y_0}=0`$ for every $`f\in\mathcal L_0`$, then $`y=0`$. Here $`\langle y,F\rangle_{Y_0}=\int_{G_0}\overline{y(x)}F(x)\,d\mu_{Y_0}(x)`$ is the [Petersson pairing](../definitions/grh_space_petersson.md).

Consider the [diagonal period pairing](../definitions/grh_diagonal_period_form.md) $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{0,g}`$ at stage zero for the twist $`\vartheta`$. In its defining period pairing the weight is $`1`$ and the finite scalar occurs to the zeroth power, so its second argument is evaluated at $`(x\oplus 1)(g,1)`$. In particular, for a form $`y`$ on $`Y_0`$ of the positive parameter type and a form $`f`$ of the required type at the bordered node, the definition gives

```math
\langle\overline y,f\rangle^{\mathrm{diag}}_{0,g}=\langle y,F_g(f)\rangle_{Y_0}.
```

At the false node $`(0,0)`$ both coordinates are at most $`m`$, so [the two kernels at a bounded grid node are conjugate](grh_is_conj_kernel_pair_grid_kernel.md). Pointwise conjugation preserves boundedness and automorphy and conjugates the archimedean convolution identity. Thus $`y\mapsto\overline y`$ carries $`y`$ to the required first-argument type. Apply [the representation of the bordered restriction period by a linear map](grh_exists_restrict_bordered.md) to $`g`$. Its witness is a complex-linear map $`T\colon\mathcal L_0\to\mathcal F_D`$ with

```math
\langle y,Tf\rangle_{Y_0}=\langle\overline y,f\rangle^{\mathrm{diag}}_{0,g}
\qquad(f\in\mathcal L_0),
```

whenever $`y`$ has the positive parameter type on $`Y_0`$ and is fixed by $`K^Y_{\vartheta,0}`$. The level in that result is exactly $`K^Y_{\vartheta,0}`$ by the definition of $`K^Y`$.

Let $`A=\iota^+_{1,\mathrm{true},0}`$ be the [iterated descent](../definitions/grh_iota_plus.md) for the trivial $`m`$-fold twist $`1`$. By [the surjectivity of untwisted descent at principal level](grh_grid_level_forms_eq_map_iota_plus.md), $`A`$ maps $`\mathcal L_m`$ onto $`\mathcal L_0`$. Define $`R=T\circ A|_{\mathcal L_m}`$. If $`y\in\mathcal F_D`$ is orthogonal to the range of $`R`$, then $`\langle y,Tf\rangle_{Y_0}=0`$ for every $`f\in\mathcal L_0`$, since each $`f`$ has a preimage under $`A|_{\mathcal L_m}`$. Every such $`y`$ is fixed by $`K^Y_{1,0}`$ because its principal level contains $`K^Y_{1,0}`$ by [the inclusion of the level](grh_level_y_le_chosen_level.md) of $`Y_j`$ in the chosen level, and fixed spaces reverse inclusions of levels. The restriction identity for the trivial twist now gives $`\langle y,F_g(f)\rangle_{Y_0}=0`$ for all $`f\in\mathcal L_0`$. The defining property of $`g`$ gives $`y=0`$. At offset zero the false node $`(0,0)`$ has [framed space](../definitions/grh_grid_space.md) $`Y_0`$ and its signs are $`\epsilon_{Y_0}`$ by definition. Both added block lists are empty and the parity shift is zero, so its [doubled grid parameter](../definitions/grh_grid_param.md) is twice the row parameter under the chosen basis numbering, namely $`l_W`$. Thus the type kernel of $`\mathcal F_D`$ is the [positive grid kernel](../definitions/grh_grid_kernel.md) $`e^+_{\mathrm{false}}(0,0)`$. Since both indices are at most $`m`$, the positive member in [the conjugate-kernel result at a bounded grid node](grh_is_conj_kernel_pair_grid_kernel.md) is a cusp kernel of order zero. Apply [openness for a finite family of reductions](grh_is_open_level_of.md) on the basis of $`Y_0`$, with the finite family of chosen places and the trivial subgroup of the product of their residue general linear groups. This makes the [chosen level](../definitions/grh_chosen_level.md) open in the finite adelic group. The [finite-dimensionality theorem for fixed-level cusp-kernel forms](grh_finite_level_space.md) applied to $`Y_0`$, $`e^+_{\mathrm{false}}(0,0)`$ and this open subgroup gives finite-dimensionality of $`\mathcal F_D`$. In its [Petersson inner product](grh_inner_eq_petersson.md), the range of $`R`$ and its orthogonal complement sum to $`\mathcal F_D`$. The complement is zero, so $`R`$ is surjective.

Take $`C`$ and $`\Phi`$ from [the tidy grid formula for the initial diagonal period](grh_exists_is_tidy_diagonal_period_form_eq.md), and set $`\alpha=C`$. This gives the asserted tidiness for every twist. Fix $`\vartheta`$, $`\Xi`$, and $`\phi`$ in the stated domains, and put $`X=\iota^+_{\vartheta,\mathrm{false},0}\Xi`$ and $`f=A\phi`$. The stage-zero identity of that result gives

```math
\lvert\mathrm{GL}_{I_{\mathrm{false}}(0,m)}(R_{\mathrm{false}})\rvert\,\langle X,f\rangle^{\mathrm{diag}}_{0,g}
=C\,\mathscr P_0\bigl(\Phi;(\vartheta,\Xi,\phi),g\bigr),
```

where $`\lvert\mathrm{GL}_{I_{\mathrm{false}}(0,m)}(R_{\mathrm{false}})\rvert`$ is the [order of the general linear group at the triangle node](../definitions/grh_triangle_order.md) for $`\vartheta`$.

To apply the restriction identity at this twist, we need $`\overline X`$ to be fixed by $`K^Y_{\vartheta,0}`$. The upper exponent for $`1`$ is $`0`$ by [part 3 of the logarithmic bound rules](grh_has_log_bound_rules.md), and the lower exponent for $`m`$ is $`(\log x)/2`$ by [part 4 of the scale bounds](grh_has_log_bound_scales.md). The datum satisfies $`0< s\le 32\log x`$, since $`s=22(e+1)`$ for some $`e\in\mathbb N`$, so $`0<(\log x)/2`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le m`$. Use the first assertion of [the adjointness and principal-level invariance of the weighted theta-lift chain](grh_iota_plus_adjoint_weighted_chain.md) with grid flag false, chain length $`1`$, and initial form zero. Its assertion about the descent at node $`(0,1-1)=(0,0)`$ says that $`X`$ is fixed by the kernel of reduction from $`K_0`$ modulo the [triangle modulus](../definitions/grh_triangle_modulus.md) $`\mathfrak m^{\triangle}_{\mathrm{false},\vartheta}`$. This modulus is the product of all the [level places](../definitions/grh_data_level_places.md) in $`\mathsf P_\vartheta`$, each with exponent one. Each place in the family divides the modulus, so [compatibility of modulus and placewise reduction](grh_modulus_residue_reduction.md) identifies reduction through the quotient ring at that place with reduction of the original integral adelic entry. The places are distinct, so the Chinese remainder theorem applied to the matrix entries identifies reduction to the identity modulo the product with reduction to the identity at every place in the family. By [the description of membership in the level subgroup of a family of places](grh_mem_level_of.md), the image of that kernel in the finite adelic group is $`K^Y_{\vartheta,0}`$. Right translation commutes with pointwise conjugation, so the description of the level subspace of forms as the right-invariant forms gives the required fixed-level condition for $`\overline X`$. Applying the restriction identity with $`y=\overline X`$ gives

```math
\langle X,f\rangle^{\mathrm{diag}}_{0,g}=\langle\overline X,Tf\rangle_{Y_0}=\int_{G_0} X(x)\,(R\phi)(x)\,d\mu_{Y_0}(x).
```

Apply the second assertion of the same adjointness result with grid flag false, chain length $`m`$, and initial form $`R\phi`$ viewed in the full form space on $`Y_0`$. Write $`U`$ for the resulting weighted chain applied to $`R\phi`$. At node $`(0,m)`$ the descent $`\iota^+`$ is the identity. The adjointness assertion therefore gives

```math
\int_{G_m}\Xi(x)\,U(x)\,d\mu_{Y_m}(x)=\int_{G_0}X(x)\,(R\phi)(x)\,d\mu_{Y_0}(x).
```

The weighted chain here is exactly $`\Theta^Y_{\vartheta,m}`$ on the principal-level input. Indeed, at each node $`(0,j)`$ of the false grid the space at offset zero is $`Y_j`$ and the positive-parameter kernel is the kernel of the [form space](../definitions/grh_form_y.md) $`\mathcal F(Y_j)`$. The [triangle lift](../definitions/grh_tri_lift.md) $`\theta^{\triangle}`$ in row zero uses the [grid character](../definitions/grh_grid_char.md) $`\mu^{\mathrm{true}}_{\vartheta,j,I}`$. For a basis index set $`I`$ of size $`n`$, this is the [chain character](../definitions/grh_chain_char.md) $`\mu^0_{j+1}\vartheta^{j+1}`$ multiplied by $`\upsilon^{\lfloor n/2\rfloor}`$, the character used by the [theta kernel](../definitions/grh_theta_kernel_y.md) $`\mathcal K^Y_{\vartheta,j}`$. The harmonic is the [grid harmonic](../definitions/grh_grid_harmonic.md) $`P^{\mathrm{grid}}_{0,\mathrm{false},\mathrm{true},j}\bigl((\mathrm{false},0,j),(\mathrm{false},0,j+1)\bigr)`$, as in the [datum](../definitions/grh_datum_y.md) of the $`j`$th lift $`\varphi^Y_{\vartheta,j}`$. The modular datum at the standard block-inclusion indicator specializes to $`\varphi^Y_{\vartheta,j}`$, with the finite part the [vacuum datum](../definitions/grh_upsilon_y.md) $`\Upsilon^Y_{\vartheta,j}`$ at the same modulus. This identification holds by unfolding the definitions. The false triangle modulus is a nonzero product of the chosen and twist primes. These are all its prime divisors, and none is the conjugate of any in the family. Thus [lifting invertible matrices modulo a CM modulus](grh_exists_reduction_k0_eq.md) makes reduction from $`K_0`$ onto $`\mathrm{GL}_{I_{\mathrm{false}}(0,j)}(R_{\mathrm{false}})`$ surjective for the basis $`I_{\mathrm{false}}(0,j)`$ of $`Y_j`$. The same entrywise reduction criterion identifies $`K^Y_{\vartheta,j}`$ with its kernel. Taking the index of this kernel, as in [the index formula for a subgroup defined by reduction](grh_std_level_index_level_of_subgroup.md) with the trivial subgroup, gives $`[K_0:K^Y_{\vartheta,j}]=\lvert\mathrm{GL}_{I_{\mathrm{false}}(0,j)}(R_{\mathrm{false}})\rvert`$. Thus each weighted arrow is $`\theta^Y_{\vartheta,j}`$ and their composite sends $`R\phi`$ to $`\Theta^Y_{\vartheta,m}(R\phi)`$.

The same cardinality identity at $`j=m`$ identifies the factor in the diagonal-period identity with $`[K_0:K^Y_{\vartheta,m}]`$. Substituting the two integral identities into that identity gives the claimed formula with $`\alpha=C`$. The family $`\Phi`$, the point $`g`$, the scalar $`\alpha`$, and the map $`R`$ were all chosen before the arbitrary $`\vartheta`$, $`\Xi`$, and $`\phi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeRows.lean#L23-L40)

```lean
/-- There are tidy data Φ ϑ of order 4m on `Data.path` 0, and g, α, a surjection r:
`Data.gridLevelForms` m → `Data.principalForms` Y₀ free of ϑ, with i·∫Ξ·lift(rφ) =
α·`Data.gridPeriod` Φ (ϑ, Ξ, φ) g; i = [K₀ : `Data.levelY` ϑ m], lift composes the m maps
`Data.liftY` ϑ. -/
lemma Data.exists_isTidy_integral_eq_gridPeriod : ∃ Φ, (∀ ϑ, IsTidy (4 * D.m) (D.path 0) (Φ ϑ)) ∧
  ∃ g α, ∃ r : D.gridLevelForms D.m →ₗ[ℂ] _, r.range = ⊤ ∧ ∀ (ϑ : D.MFoldTwist) Ξ φ,
  stdLevelIndex (D.levelY ϑ D.m) * ∫ x, Ξ x * D.liftChainY ϑ _ (r φ)
  x ∂(spaceY ..).quotMeasure = α * gridPeriod Φ (ϑ, Ξ, φ) zero_le g := by
  obtain ⟨⟨g, S⟩, ι⟩ := D.eq_zero_of_orthogonal_gridLevelForms, D.gridLevelForms_eq_map_iotaPlus
  choose C Λ q K using D.exists_isTidy_diagonalPeriodForm_eq
  choose r H using D.exists_restrict_bordered g
  use Λ, q, g, C, r ∘ₗ (iotaPlus ..).restrict (ι.ge ⟨·, ·, rfl⟩), orthogonal_eq_bot_iff.1
    (bot_unique fun y hy ↦ Subtype.ext (Subtype.ext (S _ y.2 (ι ▸ Set.forall_mem_image.2 fun φ
    m ↦ by simpa [periodPairing] using! (H _ 1 _ (levelSpace_anti (levelY_le_chosenLevel ..)
    y.2)).symm.trans (inner_eq_zero_symm.1 (hy _ ⟨⟨φ, m⟩, rfl⟩)))))), fun ϑ Ξ φ ↦ K .. ▸ ?_
  obtain ⟨Z, Y⟩ := (H · ϑ (conjForm (isConjKernelPair_gridKernel (by simp) true).2 (iotaPlus ϑ _ 0
    Ξ)) (mem_levelSpace_formRep_iff.2 fun k a g ↦ congr(star ($(((D.iotaPlus_adjoint_weightedChain
    false ϑ D.nat_le_of_hasLogBound 0).1 one_ne_zero).1 _ _ ((LevelPlaces.ker_reductionK₀_eq _).ge
    (mem_levelOf.1 a).2)) g)))), (D.iotaPlus_adjoint_weightedChain _ ϑ .refl · |>.2 Ξ)
  simp +unfoldPartialApp [liftY, liftChainY, petersson, periodPairing, iotaPlus.eq_1 _ _ D.m,
    ← LevelPlaces.card_GL_levelModulus, -Subtype.forall] at *
  erw [Y, Z]; rfl
```
