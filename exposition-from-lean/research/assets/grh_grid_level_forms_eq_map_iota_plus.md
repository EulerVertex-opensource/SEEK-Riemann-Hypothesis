---
type: lemma
title: "Surjectivity of untwisted descent at principal level in the Z grid"
status: draft
source:
  kind: note
depends_on: [grh_finite_level_space, grh_is_conj_kernel_pair_grid_kernel, grh_iota_plus_adjoint_weighted_chain, grh_nat_le_of_has_log_bound, grh_mem_principal_level_iff, grh_grid_modulus_one_ideal, grh_exists_is_triangle, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_pi_g_bar_ne_zero, grh_gap_inner_weighted_chain_eq]
uses_definitions: [grh_data_2, grh_grid_level_forms, grh_iota_plus, grh_tri_base, grh_grid_space, grh_grid_index, grh_grid_signs, grh_grid_kernel, grh_grid_param, grh_pi_g_bar, grh_point_descent, grh_triangle_modulus, grh_grid_modulus, grh_weighted_chain, grh_triangle_order, grh_tri_lift, grh_space_quot_measure, grh_tri_neg_equiv, grh_data_b1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridLevelForms_eq_map_iotaPlus"
  module: "New.Exchange.RowsReached"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RowsReached.lean"
  lines: "39-56"
  statement_hash: "69fd3749e210"
  proof_hash: "15bd633b8c1f"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter datum, so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`D`$ be any [admissible datum](../definitions/grh_data_2.md) for $`P`$, and write $`E`$ for its CM field and $`m`$ for its number of theta lifts.

For $`j\in\mathbb N`$, let $`S_j=V_{\mathrm{true}}(0,j)`$ be the pointed [Hermitian space at the grid node](../definitions/grh_grid_space.md) $`Z_{j,0}`$. Its [index set](../definitions/grh_grid_index.md) and [signs](../definitions/grh_grid_signs.md) are $`I_j=I_{\mathrm{true}}(0,j)`$ and $`s_j=\epsilon^{0}_{\mathrm{true},0,j}`$. Let $`\mathcal F_j^-`$ be the complex space of automorphic forms on $`S_j`$ of kernel type $`e^-_{\mathrm{true}}(0,j)`$, the [archimedean kernel](../definitions/grh_grid_kernel.md) for the doubled parameter $`-l^{0}_{\mathrm{true},0,j}`$ (the negative of the [grid parameter](../definitions/grh_grid_param.md)). Here a form is a bounded continuous complex-valued function on $`G(E,s_j)`$, left invariant under the rational subgroup $`\Gamma_{S_j}`$ and right invariant under some open subgroup of the finite adelic unitary group. It is fixed by right archimedean convolution with its kernel whenever that kernel is integrable.

Set $`a=\overline{\pi_G}^{\,b_1}\in\mathcal O_E`$, where $`\overline{\pi_G}`$ is the [conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ and $`b_1`$ is the [thick-place base weight](../definitions/grh_data_b1.md) of $`D`$. Write $`x=\exp(\log x)`$ and $`b=\exp(\log b)`$ for its first and weight scales, $`s`$ for its tower exponent, and $`N_1=N_1(s)`$ for its cyclotomic order. Its rounded scale parameter is $`a_D=N_1\lceil xb/N_1\rceil`$, and $`b_1`$ is the least natural multiple of $`N_1`$ at least $`a_D/x`$. Let $`K_j`$ be the principal congruence subgroup of level $`a`$ at $`I_j`$. It consists of the elements of the standard lattice stabilizer whose difference from the identity has all entries in $`a\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. Write $`V_j=(\mathcal F_j^-)^{K_j}`$ for the subspace fixed under right translation. Let $`A=\iota^+_{1,\mathrm{true},0}\colon\mathcal F_m^-\to\mathcal F_0^-`$ be the [iterated point descent](../definitions/grh_iota_plus.md), the composite of the successive [point descents](../definitions/grh_point_descent.md) $`\delta_{1,\mathrm{true},k}`$ ($`0\le k< m`$) from $`(0,m)`$ to $`(0,0)`$ in the $`Z`$ grid, with the trivial $`m`$-fold twist. Then, as complex subspaces of $`\mathcal F_0^-`$,

```math
V_0=A(V_m).
```

## Proof

For each $`j`$, let $`A_j=\iota^+_{1,\mathrm{true},j}`$, so $`A_0=A`$ and $`A_m`$ is the identity by definition. The upper logarithmic exponent of $`1`$ is $`0`$ by [part 3 of the logarithmic-bound rules](grh_has_log_bound_rules.md), and the lower exponent of $`m`$ is $`(\log x)/2`$ by [part 4 of the scale bounds](grh_has_log_bound_scales.md). Admissibility gives $`s=22(e+1)\ge 22`$ for some $`e\in\mathbb N`$ and $`s\le 32\log x`$. Thus $`\log x>0`$ and $`0<(\log x)/2`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le m`$. The [triangle modulus](../definitions/grh_triangle_modulus.md) $`\mathfrak m=\mathfrak m^{\triangle}_{\mathrm{true},1}`$ is the [grid modulus](../definitions/grh_grid_modulus.md) $`\mathfrak m_1`$ by definition. By [the principal ideal of the grid modulus for the trivial twist](grh_grid_modulus_one_ideal.md) its ideal is $`(a)`$. Therefore, since [principal level membership is equivalent to reduction to the identity](grh_mem_principal_level_iff.md), $`K_j`$ is identified with the kernel of reduction modulo $`\mathfrak m`$ on the standard lattice stabilizer at $`I_j`$.

Apply the first level assertion of the [bilinear adjointness and principal-level invariance for the weighted theta-lift chain](grh_iota_plus_adjoint_weighted_chain.md) with grid flag $`\mathrm{true}`$, twist $`1`$, index $`1`$, and base form zero. Since $`1\ne 0`$, the assertion gives that $`A_{1-1}\phi=A\phi`$ is fixed by every element of the standard lattice stabilizer at $`I_0`$ that reduces to the identity modulo $`\mathfrak m`$, for every $`\phi\in\mathcal F_m^-`$. The preceding description of $`K_0`$ and the fact that the level subspace of forms consists of the right-invariant forms give $`A(V_m)\subseteq V_0`$.

The bounds $`0\le m`$ and $`m\le m`$ let us apply the fact that [the two kernels at a bounded grid node are conjugate cusp kernels](grh_is_conj_kernel_pair_grid_kernel.md) at $`(0,m)`$. In particular the kernel defining $`\mathcal F_m^-`$ is a cusp kernel of order zero. For the admissible datum $`D`$, the [conjugate of the level element is nonzero](grh_pi_g_bar_ne_zero.md), so $`a=\overline{\pi_G}^{\,b_1}\ne0`$. The principal congruence subgroup $`K_m`$ is open because the integral finite adeles are open and multiplication by the nonzero scalar $`a`$ is a homeomorphism of the finite adeles. Thus [finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md) makes $`V_m`$ finite-dimensional over $`\mathbb C`$. Its image $`W=A(V_m)`$ is finite-dimensional as well. In the Petersson inner product on $`\mathcal F_0^-`$, $`W`$ admits an orthogonal projection, obtained by summing the projections onto the vectors of any orthonormal basis of $`W`$. Since $`W\subseteq V_0`$, subtracting this projection from an element of $`V_0`$ leaves an element of $`V_0\cap W^\perp`$. It suffices to show that this intersection is zero.

Take $`f\in V_0\cap W^\perp`$ and put $`y=\overline f`$ pointwise. At every node $`(0,j)`$ with $`0\le j\le m`$, the conjugate kernel pair property identifies the positive-parameter kernel with the complex conjugate of the negative-parameter kernel. Conjugating the convolution identity gives the identity with the conjugate kernel, so pointwise complex conjugation $`F\mapsto\overline F`$ sends $`f`$ to a form of the positive-parameter type at $`(0,0)`$. Conjugation preserves the right-invariance equation $`f(g(1,k))=f(g)`$, so $`y`$ is fixed by $`K_0`$. This places $`y`$ in the [base subspace of the triangle](../definitions/grh_tri_base.md) $`\mathcal B_{\mathrm{true}}`$, whose level at the base is precisely $`K_0`$.

Let $`U=C_{1,0,m}(y)`$ be the length-$`m`$ [weighted lift](../definitions/grh_weighted_chain.md) of $`y`$ in row zero, for the [orders of the general linear groups](../definitions/grh_triangle_order.md) $`\lvert\mathrm{GL}_{I_{\mathrm{true}}(0,n)}(R_{\mathrm{true}})\rvert`$, the [triangle theta lifts](../definitions/grh_tri_lift.md) $`\theta^{\triangle}_{\mathrm{true},0,n}`$, and twist $`1`$. Each step from $`(0,j)`$ to $`(0,j+1)`$ is multiplied by the order of the general linear group on $`I_j`$ over the residue ring of $`\mathfrak m`$. The result $`U`$ is a form of the positive-parameter type on $`S_m`$. Apply the adjointness result for the weighted chain with index $`m`$ and base form $`y`$. Since $`m\ne 0`$, its second level assertion gives invariance of $`U`$ under the elements of the lattice stabilizer that reduce to the identity, hence under $`K_m`$. Consequently $`\overline U\in V_m`$, by conjugation of forms at $`(0,m)`$ and the same pointwise invariance argument.

Let $`d\mu_j=d\mu_{S_j}`$ be the [cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md) for $`S_j`$. The integral identity in the adjointness result for the weighted chain, applied to an arbitrary $`\phi\in\mathcal F_m^-`$ and using $`A_m=\mathrm{id}`$, is

```math
\int \phi(g)U(g)\,d\mu_m(g)
=
\int (A\phi)(g)y(g)\,d\mu_0(g).
```

Taking $`\phi=\overline U`$ and using the Petersson formula, with the first argument conjugated, yields

```math
\langle U,U\rangle_m
=\int \overline{U(g)}U(g)\,d\mu_m(g)
=\int \overline{f(g)}(A\overline U)(g)\,d\mu_0(g)
=\langle f,A\overline U\rangle_0
=0.
```

The final equality follows from $`A\overline U\in W`$ and $`f\in W^\perp`$, using conjugate symmetry to exchange the arguments if needed. Positive definiteness gives $`U=0`$.

Now use the triangle supplied by the [existence of a triangle of theta lifts and descents](grh_exists_is_triangle.md) for $`D`$ with flag $`\mathrm{true}`$ and twist $`1`$. Write $`a_{i,n}`$ and $`d_{i,n}`$ for its lift and descent, $`j_i`$ for its isometric base embedding, and $`w_n`$ for its weight at step $`n`$. Each $`w_n`$ is nonzero because the finite general linear group contains the identity. For $`u\in\mathcal B_{\mathrm{true}}`$, let $`C_{i,n}(u)`$ be the length-$`n`$ weighted chain starting at $`j_i u`$. For $`i< m`$ the length-one law gives $`v\in\mathcal B_{\mathrm{true}}`$ with $`j_{i+1}v=d_{i,0}a_{i,0}j_i u`$ and $`v=0\Rightarrow u=0`$.

For this $`v`$, if $`i+n< m`$ there is a scalar $`\lambda_{i,n}`$ such that

```math
C_{i+1,n}(v)=\lambda_{i,n}\,d_{i,n}C_{i,n+1}(u).
```

For $`n=0`$ this is the length-one identity with $`\lambda_{i,0}=1/w_0`$. For the step from $`n`$ to $`n+1`$, apply $`w_n a_{i+1,n}`$ to the identity, using $`i+n+1< m`$. The square law and nondegeneracy of the Petersson inner product give $`a_{i+1,n}d_{i,n}=\gamma\,d_{i,n+1}a_{i,n+1}`$ for a scalar $`\gamma`$, since $`w_n\ne0`$. Using the next lift weight $`w_{n+1}`$ in row $`i`$ yields the displayed identity at $`n+1`$ with $`\lambda_{i,n+1}=\lambda_{i,n}\gamma w_n/w_{n+1}`$.

Induct on length in all rows with $`i+n\le m`$ to show that $`C_{i,n}(u)=0`$ implies $`u=0`$. At length zero this follows from the isometry $`j_i`$. If $`C_{i,n+1}(u)=0`$, the displayed identity gives $`C_{i+1,n}(v)=0`$. Since $`(i+1)+n\le m`$, induction gives $`v=0`$, and the length-one law gives $`u=0`$. At row zero the [isometric transport](../definitions/grh_tri_neg_equiv.md) is the identity, so $`j_0`$ is inclusion and $`U=C_{0,m}(y)`$. Apply [Claim 2 (injectivity) in the proof of the Gram form of the weighted chains of a triangle](grh_gap_inner_weighted_chain_eq.md) to this triangle at the trivial twist. Its weights are nonzero, $`y\in\mathcal B_{\mathrm{true}}`$, and $`0+m\le m`$, so the vanishing of $`U=C_{0,m}(y)`$ gives $`y=0`$. Pointwise conjugation is involutive, so $`f=0`$. This proves $`V_0\cap W^\perp=\{0\}`$ and hence $`V_0=W=A(V_m)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RowsReached.lean#L39-L56)

```lean
/-- The untwisted descent `Data.iotaPlus` from Z_{m,0} to Z_{0,0} (nodes (0, m) and (0, 0) of the
grid Z, `Data.gridSpace`) is onto on forms of principal level
`Data.gridLevelGen`. -/
lemma Data.gridLevelForms_eq_map_iotaPlus {P} (D : Data P) : D.gridLevelForms 0 = (D.gridLevelForms
  _).map (D.iotaPlus 1 _ 0) := have : Module.Finite ℂ (D.gridLevelForms D.m) := (finite_levelSpace
    (isConjKernelPair_gridKernel (by simp) _).1 ⟨_, isOpen_principalLevel Fact.out⟩)
  (sup_orthogonal_inf_of_hasOrthogonalProjection
    (K₁ := (D.gridLevelForms _).map (D.iotaPlus 1 _ 0)) (K₂ := D.gridLevelForms 0)
    (map_le_iff_le_comap.2 fun _ _ ⟨k, h⟩ ↦
    (((D.iotaPlus_adjoint_weightedChain _ 1 D.nat_le_of_hasLogBound 0).1 one_ne_zero).1 _ ⟨k,
    h.1⟩ ((Modulus.mem_principalLevel_iff gridModulus_one_ideal _).1 h)).trans
    (by simp))).symm.trans (sup_of_le_left (bot_le.trans' fun z ⟨hz, hy⟩ ↦ by
    let y : triBase .. := ⟨conjForm (isConjKernelPair_gridKernel (by simp) true).2 z,
      mem_levelSpace_formRep_iff.2 (by simp [mem_levelSpace_formRep_iff.1 hy · ·])⟩; have ⟨L, H⟩ :=
      D.iotaPlus_adjoint_weightedChain true 1 le_rfl y; rw [iotaPlus] at H; simp at H
    exact Subtype.ext (star_eq_zero.1
      congr($((exists_isTriangle ..).choose_spec.eq_zero_of_weightedChain _ 0 (by omega) y
      (inner_self_eq_zero.1 ((H (conjForm (isConjKernelPair_gridKernel (by simp) false).2 _)).trans
      (congr(integral _ $(mul_comm ..)).trans (inner_eq_zero_symm.1 (hz _ ⟨_,
      mem_levelSpace_formRep_iff.2 fun k h g ↦ congrArg (star <| · g) ((L NeZero.out).2 ⟨k,
      h.1⟩ ((Modulus.mem_principalLevel_iff gridModulus_one_ideal _).1 h)), rfl⟩)))))).1))))
```
