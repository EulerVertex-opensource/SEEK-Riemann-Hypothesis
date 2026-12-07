---
type: lemma
title: "A bound for a form at a point with small first minimum"
status: draft
source:
  kind: note
depends_on: [grh_one_le_cusp_const, grh_minkowski_second, grh_idele_abs_det_x, grh_form_eq_zero_of_norm_mul_lt_one, grh_exists_rat_near_of_mem_different_ideal, grh_radical_elem_spec, grh_mul_and_sub, grh_is_int_bounded_star, grh_nsmul, grh_gap_norm_le_of_dist_le, grh_le_first_minimum_iff, grh_is_unit_j, grh_mem_gamma_iff_range, grh_mem_kf, grh_root_discr_pos]
uses_definitions: [grh_space_is_form, grh_is_cusp_kernel, grh_space_move, grh_cusp_const, grh_to_adele_2, grh_std_form_2, grh_is_int_bounded, grh_g_of_mat, grh_radical_elem, grh_first_minimum, grh_arch_coords, grh_base_lattice, grh_dilation_group, grh_is_level_2, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsForm.norm_le_of_firstMinimum_lt"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "78-149"
  statement_hash: "3ab25852655f"
  proof_hash: "2296c907846a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set, put $`d=|n|`$, and let $`s:n\to\mathbb Z^\times`$. Write $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) using these choices. Let $`H=J_{s,\mathbb A}`$ be the [standard adelic form](../definitions/grh_std_form_2.md), with matrix $`\mathrm{diag}(s)`$ at every infinite place and identity matrix at the finite places. Write $`G=G_\infty\times G_f`$ for its unitary group, where $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G_f=U(I)(\mathbb A_{E,f})`$. On $`G_\infty`$, use the distance induced by the complex matrix operator norm in each factor and the maximum over the factors.

Let $`V=(J,P_0)`$ be a space of signs $`s`$, so $`J`$ is an $`n\times n`$ matrix over $`E`$, $`P_0\in\mathrm{GL}_n(\mathbb A_E)`$, and $`P_0^*\iota(J)P_0=H`$. Here and below $`*`$ denotes conjugate transpose and $`\iota`$ acts entrywise on vectors and matrices. Let $`F:G\to\mathbb C`$, $`B\in\mathbb N`$, and $`e:G_\infty\to\mathbb C`$. Assume that $`F`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`V`$. Thus $`F`$ is continuous, bounded, left invariant under $`P_0^{-1}\iota(U(J)(E))P_0`$, and right invariant under some open subgroup of $`G_f`$. If $`e`$ is integrable, it also satisfies $`\int_{G_\infty}e(x)F(h(x,1))\,dx=F(h)`$ for every $`h\in G`$.

Assume that $`e`$ is a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$. In the measure used for the archimedean convolution, this means that $`e`$ is continuous and integrable, $`e(x^{-1})=\overline{e(x)}`$ for every $`x`$, $`e(1)\ne0`$, and for every $`x,y\in G_\infty`$,

```math
\int_{G_\infty}e(z)e((zx)^{-1}y)\,dz=\frac{e(x^{-1})}{e(1)}e(y).
```

Writing $`p(x)=\prod_{w\mid\infty}\|x_w\|_{\mathrm{op}}`$, the cusp-kernel conditions also require $`x\mapsto |e(x)|p(x)^{B+1}`$ to be integrable, $`x\mapsto |e(x)|p(x)^B`$ to be bounded above, and the existence of an $`\alpha\in C_c(G_\infty,\mathbb C)`$ with $`\int_{G_\infty}\alpha(x)e(x^{-1}y)\,dx=e(y)`$ for every $`y\in G_\infty`$.

Let $`N\in\mathbb N`$ be nonzero and assume its image in $`\mathcal O_E`$ belongs to the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$. Let $`M\in\mathbb N`$ be nonzero and assume $`F`$ is right invariant under the principal level $`K(M)`$. Explicitly, if $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place, then $`K(M)`$ consists of the elements of $`G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ whose matrix differs from $`I`$ by an element of $`M\mathrm{Mat}_n(\widehat{\mathcal O}_E)`$. The level condition is $`F(h(1,k))=F(h)`$ for every $`k\in K(M)`$ and $`h\in G`$.

Let $`\delta\in\mathbb R`$ satisfy $`0<\delta\le1`$, and let $`g\in G`$ and $`C\in\mathbb R`$. Put $`W=V\cdot g=(J,P_0g)`$, the [translate](../definitions/grh_space_move.md) of $`V`$ by $`g`$, with $`g`$ viewed as an adelic matrix in the expression for the point. For a space $`W=(J,P)`$, let $`\lambda_W`$ be the [first minimum capped at one](../definitions/grh_first_minimum.md): the infimum of the set consisting of $`1`$ and the Euclidean lengths of the archimedean coordinates of $`P^{-1}\iota(v)`$ for all nonzero $`v\in E^n`$ whose transformed finite coordinates lie in $`\widehat{\mathcal O}_E^n`$. With $`f`$ the number of infinite places of $`E`$, put

```math
\kappa=C_{\mathrm{cusp}}(N)=8fd\,\mathrm{rd}(E)+48d^6f^2N+1,
```

the [cusp constant](../definitions/grh_cusp_const.md), where $`\mathrm{rd}(E)`$ is the root discriminant. If

```math
\lambda_W<\left(\frac{\delta}{M\kappa^2}\right)^d
```

and for every $`x\in G_\infty`$ with $`\mathrm{dist}(x,1)\le\delta`$ one has $`|F(g(x,1))-F(g)|\le C`$, then $`|F(g)|\le C`$.

## Proof

Write $`W=(J,P)`$ and let $`\ell(v)=\|(P^{-1}v)_\infty\|`$ be the length of the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`v`$ in $`W`$. Put $`a=\delta/(M\kappa^2)`$ and $`t=a\kappa`$. Since $`M\ge1`$, $`0<\delta\le1`$, and $`\kappa\ge1`$ because [the cusp constant is at least one](grh_one_le_cusp_const.md), both $`a`$ and $`t`$ lie in $`(0,1]`$. In particular $`a^d\le1`$. The [characterization of lower bounds for the first minimum](grh_le_first_minimum_iff.md) now gives a nonzero $`\xi`$ in the [base lattice](../definitions/grh_base_lattice.md) $`L_W`$ with $`\ell(\xi)< a^d`$. Indeed, if all nonzero lattice vectors had length at least $`a^d`$, then $`a^d\le\lambda_W`$. The existence of $`\xi`$ implies $`d\ge1`$.

Apply the [adelic Minkowski second theorem](grh_minkowski_second.md) to $`P`$. It gives an invertible matrix over $`E`$ with rows $`v_j`$, indexed by $`j\in n`$, and integers $`b_j`$ such that the $`v_j`$ lie in $`L_W`$ and $`\ell(v_j)\le2^{b_j}`$. The determinant factor in its estimate is $`1`$, since [the adelic point has determinant of idelic absolute value one](grh_idele_abs_det_x.md). With $`Q=8fd\,\mathrm{rd}(E)`$, the estimate therefore gives

```math
\left(\prod_{j\in n}2^{b_j}\right)^{2f}\le Q^{fd}\le\kappa^{fd}\le(\kappa^d)^{2f}.
```

The first expression follows by multiplying the integer powers of $`2`$. The remaining bounds use $`0\le Q\le\kappa`$ and $`\kappa\ge1`$. Since $`f>0`$, taking the $`2f`$-th root yields $`\prod_j\ell(v_j)\le\kappa^d`$.

Sort the list consisting of $`\xi`$ and the $`d`$ rows $`v_j`$ by length, retaining all labels even if vectors coincide. Denote the vector in position $`k\in\{0,\ldots,d\}`$ by $`z_k`$ and its length by $`m_k`$. Then $`m_0\le\cdots\le m_d`$ and

```math
\prod_{k=0}^d m_k=\ell(\xi)\prod_{j\in n}\ell(v_j)< t^d.
```

The product of the $`d+1`$ pairs $`m_km_{d-k}`$ is the square of this product, so it is strictly less than $`t^{2d}\le t^{d+1}`$. Consequently at least one pair is strictly less than $`t`$. Exchanging the two positions in that pair if needed, choose $`i`$ and $`j=d-i`$ such that $`m_i\le m_j`$ and $`m_im_j< t`$.

For each sorted position $`k`$, define a square matrix $`X_k`$ over $`E`$ as follows. If $`p_b`$ is the sorted position of the label of row $`v_b`$, the column of $`X_k`$ indexed by $`b\in n`$ is $`z_{\min(k,p_b)}`$. Every column is a nonzero vector of $`L_W`$ of length at most $`m_k`$. If $`m_k\le m_j`$, the product of the lengths of any column of $`X_i`$ and any column of $`X_k`$ is at most $`m_im_j< t\le1`$. The [vanishing of the Hermitian pairing for lattice vectors with length product below one](grh_form_eq_zero_of_norm_mul_lt_one.md) then gives

```math
X_i^*JX_k=0.
```

In particular this holds for $`k=i`$ and $`k=j`$. Also $`\mathrm{rank}(X_k)\ge k`$. Among the first $`k+1`$ labels at most one is the label of $`\xi`$. Each of the other labels contributes its original row vector as a column of $`X_k`$, because its position is at most $`k`$. These vectors are linearly independent since the matrix of rows $`v_b`$ is invertible. Transpose and the field involution preserve rank, and $`J`$ [is invertible](grh_is_unit_j.md), so $`\mathrm{rank}(X_i^*J)\ge i`$. Thus $`\ker(X_i^*J)`$ has dimension at most $`d-i=j`$, whereas $`\mathrm{im}X_j`$ has dimension at least $`j`$ and is contained in that kernel. They are equal. Set $`Y=X_i^*J`$, viewed as an $`E`$-linear map $`E^n\to E^n`$. Since $`Y:E^n\to\mathrm{im}Y`$ is surjective over the field $`E`$, it admits an $`E`$-linear right inverse $`\psi:\mathrm{im}Y\to E^n`$ (for instance, the inverse of $`Y`$ restricted to a complement of $`\ker Y`$ in $`E^n`$). Extending $`\psi`$ linearly from $`\mathrm{im}Y`$ to all of $`E^n`$ via a complement of $`\mathrm{im}Y`$ yields an $`E`$-linear endomorphism with matrix $`Q_0`$ over $`E`$ satisfying $`YQ_0Y=Y`$. Then $`Y(I-Q_0Y)=0`$, so every column of $`I-Q_0Y`$ lies in $`\ker Y=\mathrm{im}X_j`$. Choosing a preimage in $`E^n`$ under $`X_j`$ for each column of $`I-Q_0Y`$ and taking these preimages as the columns of a matrix $`D_0`$ over $`E`$ gives $`X_jD_0=I-Q_0Y`$, hence

```math
X_jD_0+Q_0X_i^*J=I.
```

Set $`A_k=P^{-1}\iota(X_k)`$. The Gram identity $`P^*\iota(J)P=H`$, together with compatibility of $`\iota`$ with conjugate transpose, gives $`A_i^*HA_i=A_i^*HA_j=0`$. Each $`A_k`$ is integral at all finite places by the base-lattice condition. Each archimedean entry has absolute value at most $`m_k`$, since it is a coordinate of a vector of Euclidean length at most $`m_k`$. Hence the entrywise bound for the Euclidean operator norm gives $`\|(A_k)_w\|_{\mathrm{op}}\le d^2m_k`$ for every infinite place $`w`$. Moreover, $`A_i`$ has nonzero evaluation at every infinite place. If one evaluation were zero, taking any column would contradict the fact that a rational vector with zero point coordinates at one infinite place must itself be zero.

Let $`\mathcal N`$ be the subgroup of $`G`$ consisting of the elements $`u`$ for which $`(u,1)`$ belongs, under the unitary matrix identification, to the [dilation subgroup](../definitions/grh_dilation_group.md) $`\mathrm{Dil}_H(A_i)`$. Thus $`u`$ fixes $`A_i`$ and satisfies $`L^*H u R=L^*H R`$ for all square adelic matrices $`R,L`$ with $`A_i^*HR=A_i^*HL=0`$. Let $`K=\overline B_{G_\infty}(1,\delta)\times K(M)`$. The first factor is compact by properness of the archimedean unitary groups and their finite product. The second is compact because the principal congruence subgroup is open and contained in the integral unitary subgroup, and an open subgroup of the standard compact level is compact. Openness applies because the image of $`M`$ in $`\mathcal O_E`$ is nonzero. If $`(x,k)\in K`$, level invariance gives $`F(g(x,k))=F(g(x,1))`$, so $`|F(g(x,k))-F(g)|\le C`$.

We apply the [compact-set criterion for bounding a bounded automorphic form by its oscillation](grh_gap_norm_le_of_dist_le.md) to $`V`$, the matrix $`A_i`$, and the compact set $`K`$. Its nonempty-index, cusp-kernel, isotropy, nonvanishing, and oscillation requirements have been verified or assumed. Its remaining hypothesis is that for each $`u\in\mathcal N`$ there is a $`\gamma\in\Gamma_W\cap\mathcal N`$ with $`\gamma u\in K`$, where $`\Gamma_W=P^{-1}\iota(U(J)(E))P`$. Fix $`u\in\mathcal N`$.

By [simultaneous archimedean approximation with an integral finite adelic remainder](grh_exists_rat_near_of_mem_different_ideal.md), for each adele $`z`$ we may choose $`\eta(z)\in E`$ such that $`z-\iota(\eta(z))`$ is integral at the finite places and its component at every infinite place has absolute value at most $`4f^2N`$. The bound follows from $`(2f)^2|\Phi_w(N)|=4f^2N`$. For an adelic matrix $`D`$, write $`\eta[D]`$ for entrywise application and $`\rho(D)=\iota(\eta[D])`$. Then $`D-\rho(D)`$ is integral at all finite places, and the entrywise operator-norm bound bounds each archimedean operator norm of this difference by $`q=4d^2f^2N`$.

Write $`Q_0=2M Q_1`$ over $`E`$, using $`M\ne0`$. Conjugating the identity for $`D_0,Q_0`$ by $`P`$ gives

```math
A_j\bigl(\iota(D_0)P\bigr)+2\bigl(P^{-1}\iota(Q_1)\bigr)M A_i^*H=I.
```

Here $`A_i^*H=\iota(X_i)^*\iota(J)P`$. For a form matrix $`J'`$ write $`\mathcal R_{J'}(T)=I+2(T-T^*-T^*J'T)J'`$ for the [radical element](../definitions/grh_radical_elem.md). Apply the [unitary radical correction in the dilation group](grh_radical_elem_spec.md) with the matrices $`A_i,A_j`$, scale $`MI`$, and map $`\rho`$. The required two zero pairings and the displayed decomposition have been proved, and $`H`$ is Hermitian and invertible. The lemma supplies adelic matrices $`c_0,d_0`$ for which the matrix

```math
\mathcal R_H\bigl((A_i\rho(d_0)-A_j\rho(c_0))M A_i^*\bigr)
```

is unitary and represents an element $`\gamma\in\mathcal N`$, and for which the matrix of $`\gamma u`$ is $`\mathcal R_H(M L)`$ with

```math
L=\bigl(A_j(c_0-\rho(c_0))-A_i(d_0-\rho(d_0))\bigr)A_i^*.
```

To see that $`\gamma`$ is rational in the coordinates of $`W`$, put $`T_0=(X_i\eta[d_0]-X_j\eta[c_0])M X_i^*`$. The input to $`\mathcal R_H`$ in the formula for $`\gamma`$ is $`P^{-1}\iota(T_0)(P^{-1})^*`$. Substituting this expression in the defining polynomial, and using $`(P^{-1})^*HP^{-1}=\iota(J)`$, gives, for the matrix of $`\gamma`$,

```math
\gamma=P^{-1}\iota\bigl(\mathcal R_J(T_0)\bigr)P.
```

Thus the entries of $`P\gamma P^{-1}`$ lie in the range of the diagonal embedding, and the [entrywise rationality criterion for membership in the conjugated rational unitary subgroup](grh_mem_gamma_iff_range.md) gives $`\gamma\in\Gamma_W`$.

The matrix $`L`$ is integral at all finite places. This follows from the integrality of $`A_i,A_j`$, the two approximation differences, and the fact that [conjugate transpose preserves finite-place integrality and archimedean norm bounds](grh_is_int_bounded_star.md). At each infinite place, submultiplicativity and the triangle inequality give

```math
\|L_w\|_{\mathrm{op}}\le d^4q(m_i m_j+m_i^2)\le 8d^6f^2N\,m_im_j\le\frac{\delta}{6M}.
```

For the last bound use $`m_im_j< t=\delta/(M\kappa)`$ and $`48d^6f^2N\le\kappa`$. Let $`r=\delta/(6M)`$. Expanding the expression $`\mathcal R_H(M L)`$, and using that the integer scalar $`M`$ is fixed by conjugation, gives, for the matrix of $`\gamma u`$,

```math
\gamma u-I=MZ,\qquad Z=2(L-L^*-M L^*HL)H.
```

The standard form $`H`$ is integral at the finite places and has archimedean operator norm at most $`1`$ at every place. Therefore $`Z`$ is integral at all finite places, and at each infinite place $`w`$,

```math
\|MZ_w\|_{\mathrm{op}}\le 2M(2r+Mr^2)=\frac{2\delta}{3}+\frac{\delta^2}{18}\le\delta.
```

The archimedean component of $`\gamma u`$ lies in the prescribed closed ball. Its finite matrix has integral entries by the identity $`I+MZ`$. Since it belongs to $`G_f`$, the entrywise membership criterion for the maximal compact subgroup puts it in $`G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. The same identity makes the difference from $`I`$ entrywise divisible by $`M`$ in $`\widehat{\mathcal O}_E`$, so the finite component belongs to $`K(M)`$. Hence $`\gamma u\in K`$ for the required $`\gamma\in\Gamma_W\cap\mathcal N`$. The compact-set criterion now yields $`|F(g)|\le C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L78-L149)

```lean
/-- Let F be a form of level K(M), its type a cusp kernel, N ≠ 0 in the different, κ =
`cuspConst`, 0 < δ ≤ 1, λ(g) < (δ/(Mκ²))ⁿ. If |F(gx) − F(g)| ≤ C for real x with all ‖x_w −
1‖ ≤ δ, then |F(g)| ≤ C. -/
lemma _root_.Space.IsForm.norm_le_of_firstMinimum_lt (hF : V.IsForm e F) (he :
  IsCuspKernel B e) {N} [NeZero N] (hN' : ↑N ∈ differentIdeal ℤ (𝓞 E)) {M : ℕ} (hM : M ≠ 0) (hK :
  HasLevel F (principalLevel n M)) {δ} (h0 : 0 < δ) (h1 : δ ≤ 1) {g C} (h :
  (V.move g).firstMinimum < (δ / (M * cuspConst E n N ^ 2)) ^ card n)
  (c : ∀ x, dist x 1 ≤ δ → ‖F (g * (x, 1)) - F g‖ ≤ C) : ‖F g‖ ≤ C := by
  have z := one_le_cuspConst E n N
  set W := V.move g
  set κ := cuspConst E n N with q
  have ⟨u, v⟩ : δ / (M * κ ^ 2) * κ ∈ Set.Icc 0 1 :=
    ⟨by bound, by grw [h1]; field_simp; bound [hM.pos]⟩
  -- The cusp, from a short vector and the sorted basis of Minkowski's second theorem.
  obtain ⟨p, ⟨Y, x, ⟨d, hy⟩, hx⟩, ξ, hξ, h₀, h⟩ := rootDiscr_pos E, minkowski_second W.x, by
    simpa using mt W.le_firstMinimum_iff.2 h.not_ge ∘ .intro (by grw [h1]; bound [hM.pos])
  have P := (Function.ne_iff.1 h₀).nonempty
  grw [Space.ideleAbs_det_x, one_mul, show _ * _ ≤ κ by rw [q, cuspConst]; bound, ← zpow_natCast,
    zpow_comm, le_self_pow₀ z two_ne_zero, ← pow_mul, ← mul_assoc, pow_mul'] at hx
  have I (f : E ≃+* E) := linearIndependent_rows_of_det_ne_zero (mt (f.map_det Y).trans (by simpa))
  let Z : _ → {y ∈ W.baseLattice | y ≠ 0} := Option.elim' ⟨ξ, hξ, h₀⟩ fun j ↦
    ⟨_, (hy j).1, (I 1).ne_zero j⟩
  let l o := ‖W.archCoords (Z o).1‖
  have ⟨σ, μ⟩ : ∃ σ : _ ≃ _, Monotone (l <| σ ·) :=
    ⟨.trans _ (Fintype.equivFinOfCardEq card_option).symm, Tuple.monotone_sort (l ∘ _)⟩
  set m := (l <| σ ·)
  have ⟨i, o, r⟩ : ∃ i, m i ≤ m i.rev ∧ m i * m i.rev < δ / (M * κ ^ 2) * κ := by
    obtain ⟨i, hi⟩ : ∃ i, m i * m i.rev < δ / (M * κ ^ 2) * κ := by
      simpa using mt (prod_le_prod₀ (s := univ) (g := fun i ↦ m i * m i.rev) fun _ _ ↦ u) (by
        grw [not_le, prod_mul_distrib, Fin.rev_bijective.prod_comp, ← sq, σ.prod_comp l,
          Fin.prod_const, prod_option, @id (l (some _) ≤ _) (hy _).2, ← zpow_sum_of_ne_zero,
          le_of_pow_le_pow_left₀ _ _ hx, @id (l none < _) h, ← mul_pow, ← pow_mul,
          pow_le_pow_of_le_one u v] <;> first | positivity | grind [card_pos_iff])
    exact (le_total ..).elim (⟨i, ·, hi⟩) fun h ↦ ⟨i.rev, by simpa, by simpa [mul_comm] using hi⟩
  let X k := (of fun a ↦ (Z (σ (k ⊓ σ.symm (some a)))).1)ᵀ
  have L k (o : m k ≤ m i.rev) : (X i)ᴴ * (W.J * X k) = 0 := funext₂ fun _ _ ↦
    Space.form_eq_zero_of_norm_mul_lt_one (Z _).2.1 (Z _).2.1 (by grw [← v, ← r, ← o]; bound)
  have R (f : E ≃+* E) k : k ≤ ((X k)ᵀ.map f).rank := by
    grw [← rank_submatrix_le _ ((↑) : (σ.finsetCongr (Iic k)).eraseNone → n) id,
      LinearIndependent.rank_matrix, card_coe, card_eraseNone_eq_card_erase, card_erase_eq_ite]
    bound; convert! (I f).comp _ (@Subtype.ext _ _); clear * -; aesop (add simp min_eq_right)
  have ⟨e, b, hb⟩ := exists_mul_add_mul_eq (x := (X i)ᴴ * W.J) (y :=
    X i.rev) (eq_of_le_of_finrank_le (by simp [L, IsConcreteLE.le_iff]) (by
    simpa [Nat.sub_add_cancel i.is_le, ↓← isUnit_iff_isUnit_det,
      ↓← card_sub_rank] using! add_le_add (R 1 i.rev) (R starRingAut i))).ge
  let A k := W.x⁻¹.1 * (X k).map toAdele
  have S k o := (by simpa [A] using congr($(L k o).map toAdele) : (A i)ᴴ * (stdForm E s * A k) = 0)
  have T k : IsIntBounded _ (A k) := ⟨fun _ _ ↦ (Z _).2.1 _, fun w ↦
    l2_opNorm_le_of_apply fun b a ↦ (PiLp.norm_apply_le _ (w, b)).trans (μ inf_le_left)⟩
  -- Reduction in the radical of the cusp.
  obtain ⟨b, rfl⟩ := ((by simpa : IsUnit (2 * M : E)).map (algebraMap ..)).dvd (a := b)
  refine hF.norm_le_of_dist_le he (S i o) (fun _ e ↦ (Z _).2.2
    (W.eq_zero_of_vecAtPoint_fst congr($eᵀ P.some))) (.prod (isCompact_closedBall 1 δ) (IsLevel.mk
    principalLevel_le_Kf (isOpen_principalLevel (a := M) (by simpa))).isCompact) (fun _ ⟨b,
    d⟩ ↦ by simpa [dist_eq_norm, ← hK _ d (g * (_, 1))] using c _ b) fun u ↦ ?_
  choose f ha hf using Prod.forall'.2 (exists_rat_near_of_mem_differentIdeal NeZero.out hN')
  have k c : IsIntBounded (n := n) _ (c - c.map (toAdele ∘ f)) :=
    ⟨(ha <| c · ·), fun _ ↦ l2_opNorm_le_of_apply fun _ _ ↦ by simpa using hf ..⟩
  have ⟨c, d, h₁, h₂, h₃⟩ :=
    radicalElem_spec u.2 (by simp) (by simp) (W.x⁻¹ * b.map toAdele) M (·.map (toAdele ∘ f))
    (S i o) (S _ le_rfl) (by simpa [A, M.cast_comm] using congr(W.x⁻¹ * ($hb).map toAdele * W.x))
  have hs : IsIntBounded 1 (stdForm E s) := by simp [stdForm, pi_norm_le_iff_of_nonneg]
  refine ⟨⟨ofMat _ h₁, h₂⟩, W.mem_Γ_iff_range.2 (mem_ratMatrices.1 ⟨radicalElem W.J ((X i * d.map f
    - X i.rev * c.map f) * M * (X i)ᴴ), by simp [A, ↓Subgroup.coe_subtype, ← Matrix.map_map]⟩), ?_⟩
  set x := _ * u.1
  have h : IsIntBounded (δ / 6 / M) _ := ((((T i.rev).mul_and_sub (k c)).1.mul_and_sub
    ((T i).mul_and_sub (k d)).1).2.mul_and_sub (T i).star).1.imp id (· · |>.trans ?_)
  grw [o]; field_simp at *
  grw [← r, q, cuspConst, ← p]; ring_nf; bound
  have ⟨Z, hZ, e⟩ : ∃ Z, IsIntBounded _ Z ∧ x.mat - 1 = M • Z := ⟨_,
    (((h.mul_and_sub h.star).2.mul_and_sub ((h.star.mul_and_sub hs).1.mul_and_sub
    (h.nsmul M)).1).2.mul_and_sub hs).1.nsmul 2, by erw [mat_mul, h₃]; simp [M.cast_comm]⟩
  obtain ⟨k, t⟩ := by simpa [← dist_eq_norm, ← e] using hZ.nsmul M
  use dist_pi_le_iff'.2 (t · |>.trans (by field_simp; bound)), by simpa [mem_Kf] using! (add_mem
    k (one_mem _)), fun i j ↦ ⟨_, hZ.1 i j, by simpa [apply_ite] using congr(($e i j).2)⟩
```
