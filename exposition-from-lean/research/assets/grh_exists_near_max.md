---
type: lemma
title: "First-minimum lower bound near the supremum of an adelic holomorphic form"
status: draft
source:
  kind: note
depends_on: [grh_mem_kf, grh_form_eq_zero_of_norm_mul_lt_one, grh_mem_gamma_iff_range, grh_std_form_vec_at_point]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_is_pos_first_order, grh_has_hol_gap, grh_rapid_of_level, grh_is_adelic_hol, grh_space_move, grh_u_sign, grh_is_hol_of_weight, grh_arch_coords, grh_g_of_mat, grh_std_form_2, grh_to_adele_2, grh_u_of, grh_vec_at_point, grh_a, grh_base_lattice, grh_first_minimum, grh_g, grh_g_mat, grh_kf, grh_place_embedding, grh_principal_level, grh_space_gamma, grh_space_is_rapid, grh_to_unitary]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "exists_near_max"
  module: "Lib.DiscreteSeries.Holomorphic.NearMaximum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/NearMaximum.lean"
  lines: "27-118"
  statement_hash: "af95afc5ad17"
  proof_hash: "fc8ee7c08110"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Write $`W`$ for the set of infinite places, $`\mathbb A_E`$ for the adele ring, $`\mathbb A_{E,f}`$ for the finite adele ring, and $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`n`$ be a nonempty finite index set and $`s:n\to\{+1,-1\}`$. Put $`D=\mathrm{diag}(s)`$ and let $`D_{\mathbb A}`$ be the adelic matrix with component $`D`$ at every infinite place and identity component at the finite adeles. Set $`G=\prod_{w\in W}U(D)(\mathbb C)\times G_f`$, where $`G_f=U(1)(\mathbb A_{E,f})`$ and $`U(H)`$ consists of invertible matrices $`m`$ satisfying $`m^*Hm=H`$.

Let $`V=(J,x)`$ be a pointed Hermitian space, with $`J`$ an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*Jx=D_{\mathbb A}`$, using the diagonal embedding for $`J`$. For $`g\in G`$ write $`V_g=(J,xg)`$. For a pointed space $`P=(J,p)`$ let $`L_P`$ consist of the vectors $`y\in E^n`$ for which the finite component of $`p^{-1}y`$ lies in $`\widehat{\mathcal O}_E^{\,n}`$. Write $`\mathrm{arch}_P(y)`$ for the vector of infinite coordinates of $`p^{-1}y`$, with the Euclidean norm over $`W\times n`$. Define the first minimum, capped at $`1`$, by

```math
\lambda(P)=\inf\bigl(\{1\}\cup\{\|\mathrm{arch}_P(y)\|_2:y\in L_P,\ y\ne0\}\bigr).
```

Fix $`o:n\to\mathbb Z`$, $`u:W\to\mathbb Z^n`$, and $`F:G\to\mathbb C`$. Let $`B,c\in\mathbb R`$ and $`\varsigma\in\mathcal O_E`$. Assume that $`o`$ is injective and that $`o(i)< o(j)`$ whenever $`s_i=+1`$ and $`s_j=-1`$. For every $`w\in W`$ and every $`i,j\in n`$ with $`s_i=+1`$ and $`s_j=-1`$, assume $`u_w(i)+1\le u_w(j)`$. Assume also that $`|u_w(i)|\le B`$ for all $`w\in W`$ and $`i\in n`$, that $`B\ge2`$ and $`c\ge1`$, that $`\overline\varsigma=-\varsigma`$, and that $`0<\mathrm{Im}\Phi_w(\varsigma)\le c`$ for every $`w\in W`$.

Assume that $`F`$ is continuous, left invariant under $`x^{-1}U(J)(E)x`$, and right invariant under some open subgroup of $`G_f`$, embedded as the finite factor of $`G`$. Assume that for every $`k\in\mathbb N`$ there is a real $`C_k`$ with $`|F(g)|\lambda(V_g)^{-k}\le C_k`$ for every $`g\in G`$. Here $`\lambda(V_g)^{-k}`$ is the $`k`$th power of the reciprocal of $`\lambda(V_g)`$, with the reciprocal at zero defined to be zero and the zeroth power equal to one. Require in addition that $`F`$ be right invariant under the principal level $`K(\varsigma)`$, the subgroup of $`G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ whose matrices are congruent to the identity entrywise modulo $`\varsigma\widehat{\mathcal O}_E`$.

Assume that for each $`g\in G`$ there is a function $`\phi_g:\prod_{w\in W}M_n(\mathbb C)\to\mathbb C`$ with the following property. For every family $`h=(h_w)_w`$ with $`h_w\in U(D)(\mathbb C)`$ and every family $`b=(b_w)_w`$ of invertible complex matrices upper triangular in the order $`o`$, the function $`\phi_g`$ is complex analytic at $`(h_wb_w)_w`$ and satisfies

```math
\phi_g((h_wb_w)_w)=\left(\prod_{w\in W}\prod_{i\in n}(b_w)_{ii}^{u_w(i)}\right)F(g(h,1)).
```

If $`F\ne0`$ as a function, then there is a $`z\in G`$ such that $`F(z)\ne0`$, $`|F(a)|\le2|F(z)|`$ for every $`a\in G`$, and, for every $`g\in G`$,

```math
|F(z)|\le |F(g)|\quad\Longrightarrow\quad \lambda(V_g)\ge\frac{1}{\sqrt{Bc}}.
```

## Proof

Taking $`k=0`$ in the rapid decay condition shows that $`M_F=\sup_{a\in G}|F(a)|`$ is finite. It is positive because $`F\ne0`$. Choose $`z\in G`$ with $`|F(z)|>M_F/2`$. Then $`F(z)\ne0`$ and $`|F(a)|\le M_F<2|F(z)|`$ for all $`a\in G`$. We show that every $`g`$ with $`\lambda(V_g)<1/\sqrt{Bc}`$ has $`|F(g)|< M_F/2`$.

We first prove the matrix estimate used at each infinite place. Fix the weight vector $`u_w`$, written $`u_i`$ in this calculation. For an upper triangular invertible matrix $`b`$, write $`\chi_u(b)=\prod_i b_{ii}^{u_i}`$. Suppose $`v\in\mathbb C^n`$ satisfies $`v^*Dv=0`$, put $`S=\sum_i|v_i|^2`$, and let $`A=1-tvv^*D`$ for $`t\in\mathbb C`$. Suppose that $`1-\mathrm{Re}(t)S=Y-\eta`$, where $`Y>1`$ and $`0<\eta\le1/2`$. We will factor $`A=hb`$, with $`h\in U(D)(\mathbb C)`$ and $`b`$ upper triangular and invertible, so that

```math
|\chi_u(b)|\le \frac{e^{2B\eta}}{\sqrt Y}.
```

List the indices in increasing order of $`o`$, using $`1,\dots,N`$ for their positions. Set $`x_i=s_i|v_i|^2`$, $`\tau=2\mathrm{Re}(t)`$, and $`P_i=1-\tau\sum_{k< i}x_k`$ for $`1\le i\le N+1`$. The signed sum is zero, and all positive signs occur first. Consequently every partial sum of the $`x_k`$ lies in $`[0,S/2]`$, and the sum on the positive-sign block is $`S/2`$. For $`\tau\le0`$ this gives $`P_i\ge1`$. For $`\tau>0`$ it gives $`P_i\ge1-\tau S/2=Y-\eta>1/2`$. In particular all the logarithms in the following construction have positive arguments. Put

```math
L_i=\log P_{i+1}-\log P_i,\qquad r_i=\frac{e^{-L_i/2}}{P_i},\qquad \beta_i=s_i\overline{v_i}\,r_i,\qquad d_i=r_iP_i.
```

Let $`C`$ have diagonal entries $`d_i`$, entries $`C_{ij}=\tau v_i\beta_j`$ for $`i< j`$, and zero entries for $`i>j`$. Its diagonal entries are positive, so it is invertible. In column $`j`$ one has

```math
(v^*DC)_j=\beta_j\left(\tau\sum_{k< j}x_k+P_j\right)=\beta_j.
```

Since $`v^*Dv=0`$, multiplication gives $`A^*DA=D-\tau Dvv^*D`$. Hence $`(AC)^*D(AC)=C^*DC-\tau\beta^*\beta`$, with $`\beta`$ viewed as a row. For $`i< j`$, the $`(i,j)`$ entry of $`C^*DC`$ is

```math
\tau^2\overline{\beta_i}\beta_j\sum_{k< i}x_k+d_is_i\tau v_i\beta_j
=\tau\overline{\beta_i}\beta_j\left(\tau\sum_{k< i}x_k+P_i\right)
=\tau\overline{\beta_i}\beta_j.
```

Thus the off-diagonal entries of $`(AC)^*D(AC)`$ vanish, using Hermitian symmetry for the entries below the diagonal. Its $`i`$th diagonal entry is

```math
s_i d_i^2-\tau P_i|\beta_i|^2
=s_i r_i^2P_i(P_i-\tau x_i)
=s_i r_i^2P_iP_{i+1}=s_i.
```

The last equality follows from the definition of $`L_i`$. Therefore $`h=AC`$ preserves the invertible form $`D`$ and is invertible, and $`b=C^{-1}`$ is upper triangular with diagonal entries $`d_i^{-1}=e^{L_i/2}`$.

The logarithmic increments telescope over all indices and over the initial positive-sign block, giving

```math
\sum_i L_i=0,\qquad \sum_{s_i=+1}L_i=\log(Y-\eta),\qquad 2\log|\chi_u(b)|=\sum_i u_iL_i.
```

For $`\tau\le0`$, the increments are nonnegative on the positive-sign block and nonpositive on the negative-sign block. Take an integer $`a`$ with $`u_i+1\le a`$ on the positive-sign block and $`a\le u_i`$ on the negative-sign block. When the positive-sign block is nonempty, its maximum weight plus one works by the gap hypothesis. When it is empty, the minimum weight of the negative-sign block works. Multiplying the weight inequalities by the corresponding increments and summing gives $`\sum_i u_iL_i\le-\log(Y-\eta)`$. For $`\tau>0`$ the signs of the increments are reversed, so $`|u_i|\le B`$ gives $`\sum_i u_iL_i\le B\sum_i|L_i|=-2B\log(Y-\eta)`$. In both cases use

```math
\log Y-\log(Y-\eta)=\log\left(1+\frac{\eta}{Y-\eta}\right)\le\frac{\eta}{Y-\eta}\le2\eta.
```

The first case gives $`\sum_i u_iL_i\le -\log Y+2\eta\le -\log Y+4B\eta`$. The second gives $`\sum_i u_iL_i\le -2B\log Y+4B\eta\le-\log Y+4B\eta`$, since $`Y>1`$ and $`2B\ge1`$. Exponentiating proves the claimed matrix estimate.

Now fix $`g`$ with $`\lambda(V_g)<1/\sqrt{Bc}`$. Since $`Bc\ge2`$, the threshold is at most $`1`$. By the [characterization of lower bounds for the capped first minimum](grh_le_first_minimum_iff.md), there is a nonzero $`y\in L_{V_g}`$ with $`\|\mathrm{arch}_{V_g}(y)\|_2<1/\sqrt{Bc}`$. Write $`p=xg`$, $`Z=p^{-1}y`$ as an adelic column, and $`v_w=Z_w`$ at the infinite place $`w`$. The square of the Euclidean length is $`\sum_w\|v_w\|_2^2<1/(Bc)<1`$. Applying the [Hermitian pairing vanishing criterion for lattice vectors with length product below one](grh_form_eq_zero_of_norm_mul_lt_one.md) to $`y`$ twice gives $`y^*Jy=0`$. The [identity pulling back the standard form](grh_std_form_vec_at_point.md) to $`J`$ on rational vectors then gives $`Z^*D_{\mathbb A} Z=0`$, so $`v_w^*Dv_w=0`$ for each $`w`$.

Let $`T`$ be the adelic matrix $`1-\varsigma ZZ^*D_{\mathbb A}`$, with $`\varsigma`$ diagonally embedded. The matrix $`ZZ^*D_{\mathbb A}`$ squares to zero. Its conjugate transpose multiplied on the right by $`D_{\mathbb A}`$ equals its product on the left by $`D_{\mathbb A}`$. The relation $`\overline\varsigma=-\varsigma`$ therefore makes the linear terms in $`T^*D_{\mathbb A}T`$ cancel, and isotropy kills the quadratic term. Thus $`T`$ lies in $`G`$ because an adelic matrix preserving the standard form [defines an element of the adelic unitary group](../definitions/grh_g_of_mat.md). Also $`p^*Jp=D_{\mathbb A}`$, so $`pTp^{-1}=1-\varsigma yy^*J`$ has entries in the diagonal image of $`E`$. By the [entrywise rationality criterion](grh_mem_gamma_iff_range.md), $`T`$ belongs to $`p^{-1}U(J)(E)p`$. Since $`p=xg`$, conjugating by $`g`$ gives $`gTg^{-1}\in x^{-1}U(J)(E)x`$.

The finite column $`Z_f`$ is integral. Conjugation preserves $`\widehat{\mathcal O}_E`$, since it permutes the finite places and carries each local ring of integers to the corresponding local ring. The finite component $`T_f`$ is therefore integral and $`T_f-1`$ has all entries in $`\varsigma\widehat{\mathcal O}_E`$. By the [entrywise integrality criterion for membership](grh_mem_kf.md) in $`K_f`$ and the definition of the [principal level](../definitions/grh_principal_level.md), $`T_f\in K(\varsigma)`$. Write $`T=(T_\infty,T_f)`$ with $`T_\infty=(T_w)_{w\in W}`$. For each $`h\in\prod_w U(D)(\mathbb C)`$, the identity

```math
g(T_\infty h,1)=(gTg^{-1})\,g(h,1)\,(1,T_f^{-1})
```

and the two invariances of $`F`$ give $`F(g(T_\infty h,1))=F(g(h,1))`$.

Put $`a_w=\|v_w\|_2^2\mathrm{Im}\Phi_w(\varsigma)`$. Each $`a_w`$ is positive because the imaginary part is positive and $`v_w`$ can vanish only if $`y=0`$. Indeed, $`v_w=p_w^{-1}\Phi_w(y)`$, and $`p_w`$ is invertible and $`\Phi_w`$ is injective. Their sum satisfies

```math
\sum_{w\in W}a_w\le c\sum_{w\in W}\|v_w\|_2^2<\frac1B\le\frac12.
```

For $`\zeta`$ in the upper half-plane let

```math
X_w(\zeta)=1-\Phi_w(\varsigma)(\zeta-i)v_wv_w^*D.
```

The embedding $`\Phi_w`$ carries CM conjugation to complex conjugation, so $`\Phi_w(\varsigma)`$ is purely imaginary. For $`t=\Phi_w(\varsigma)(\zeta-i)`$ one has

```math
1-\mathrm{Re}(t)\|v_w\|_2^2=1+(\mathrm{Im}\zeta-1)a_w=(1+a_w\mathrm{Im}\zeta)-a_w.
```

The matrix estimate consequently applies with $`Y=1+a_w\mathrm{Im}\zeta`$ and $`\eta=a_w`$. For each $`\zeta`$ and $`w`$ it gives $`X_w(\zeta)=h_wb_w`$ and the stated character bound. Taking $`\Psi(\zeta)=\phi_g((X_w(\zeta))_w)`$, the analytic property at these products and the holomorphic dependence of $`X_w`$ on $`\zeta`$ give holomorphy of $`\Psi`$. The transformation law and the global bound on $`F`$ give

```math
|\Psi(\zeta)|\le M_F\prod_{w\in W}\frac{e^{2Ba_w}}{\sqrt{1+a_w\mathrm{Im}\zeta}}\le M_Fe^2.
```

The product bound tends to zero as $`\mathrm{Im}\zeta\to\infty`$. Indeed, $`W`$ is finite and nonempty, and every $`a_w`$ is positive.

Since $`(v_wv_w^*D)^2=0`$, one has $`X_w(\zeta+1)=T_wX_w(\zeta)`$. If $`X_w(\zeta)=h_wb_w`$, the product at $`\zeta+1`$ can thus be evaluated with unitary factor $`T_wh_w`$ and unchanged triangular factor $`b_w`$. The invariance just proved and the transformation law for $`\phi_g`$ give $`\Psi(\zeta+1)=\Psi(\zeta)`$.

With $`q=e^{2\pi i\zeta}`$, periodicity defines a function $`f(q)=\Psi(\zeta)`$ on the punctured unit disk. The exponential map has local holomorphic inverses there, giving holomorphy of $`f`$, and all lifts have imaginary part $`-\log|q|/(2\pi)`$. The decay bound gives $`f(q)\to0`$ as $`q\to0`$. Thus $`f`$ extends holomorphically at $`0`$ by the removable singularity theorem with $`f(0)=0`$. On the disk $`|f|\le M_Fe^2`$. The quotient $`f(q)/q`$ extends holomorphically at zero and has modulus at most $`M_Fe^2/r`$ on each circle of radius $`0< r<1`$. The maximum modulus principle and $`r\uparrow1`$ yield $`|f(q)|\le M_Fe^2|q|`$ throughout the disk.

At $`\zeta=i`$, all $`X_w(i)`$ are the identity, so the transformation law at $`h=b=1`$ gives $`\Psi(i)=F(g)`$. We obtain

```math
|F(g)|=|f(e^{-2\pi})|\le M_Fe^{2-2\pi}<\frac{M_F}{2},
```

where the strict inequality follows from $`\pi\ge2`$ and $`e>2`$. Since the chosen $`z`$ has $`|F(z)|>M_F/2`$, every $`g`$ with $`|F(g)|\ge|F(z)|`$ has $`\lambda(V_g)\ge1/\sqrt{Bc}`$, as required.

The proof uses the following results and constructions.

- [Vanishing of the Hermitian pairing for lattice vectors with length product below one](grh_form_eq_zero_of_norm_mul_lt_one.md)
- [Pullback of the standard form](grh_std_form_vec_at_point.md) to $`J`$ on rational vectors
- Conjugation of the rational unitary subgroup when the adelic point is moved
- [Entrywise rationality criterion for membership in the conjugated rational unitary subgroup](grh_mem_gamma_iff_range.md)
- Vanishing of the original vector when its coordinates at one infinite place vanish
- Compatibility of conjugation with the inclusion of the ring of integers in $`E`$
- Diagonal-product formula for the determinant of a block triangular matrix with injective integer labels
- Invertibility of a Hermitian involution
- Preservation of block upper triangularity under inversion
- Reciprocal diagonal entries of the inverse of an invertible upper triangular matrix
- Diagonal matrix of signs
- Invertible block upper triangular matrices for an integer labeling
- Diagonal character of a complex square matrix
- [Archimedean coordinates of a vector in a pointed Hermitian space](../definitions/grh_arch_coords.md)
- [Adelic coordinates of a vector at a chosen point](../definitions/grh_vec_at_point.md)
- [Construction of an adelic unitary group element from a matrix preserving the standard form](../definitions/grh_g_of_mat.md)
- [Diagonal embedding](../definitions/grh_to_adele_2.md) of $`E`$ into its adele ring using the chosen complex embeddings at the infinite places
- [Standard diagonal matrix over the adelic coefficient ring](../definitions/grh_std_form_2.md)
- [Construction of an element of the unitary group of a matrix](../definitions/grh_u_of.md)


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/NearMaximum.lean#L27-L118)

```lean
/-- Let F ≠ 0 be rapidly decreasing, automorphic of level ς = −ς̄, Im Φ_wς ∈ (0,c], c ≥ 1,
holomorphic of weight in [−B,B], B ≥ 2, gap 1. Some z has F(z) ≠ 0, |F| ≤ 2|F(z)|, and
|F(g)| ≥ |F(z)| implies `Space.firstMinimum`(g) ≥ (Bc)^{−½}.

Known result: A cusp form is large only away from the cusps (Siegel's argument). -/
lemma exists_near_max {E n} [Field E] [CMType E] [Fintype n] {s : n → _} [Nonempty n] {V : Space E n
  s} {o u F} (B c) {ς : 𝓞 E} (ho : IsPosFirstOrder s o) (hu : ∀ w, HasHolGap s (u w) 1) (hu' :
  ∀ w i, |↑(u w i)| ≤ B) (h2 : 2 ≤ B) (c1 : 1 ≤ c) (hς : star ς = -ς) (hc : ∀ w, (Φ w ς.val).im ∈
  Set.Ioc 0 c) (hF : F ∈ rapidOfLevel V ς) (hH : IsAdelicHol o u F) (h0 : F ≠ 0) : ∃ z, F z ≠ 0 ∧
  (∀ x, ‖F x‖ ≤ 2 * ‖F z‖) ∧ ∀ g, ‖F z‖ ≤ ‖F g‖ → (√(B * c))⁻¹ ≤ (V.move g).firstMinimum := by
  have K w {η v t} y M (e : M = 1 - t • vecMulVec v (star v) * signMatrix s) (hv :
    star v ⬝ᵥ signMatrix s *ᵥ v = 0) (_ : 1 - Complex.re t * ∑ i, ‖v i‖ ^ 2 =
    y - η) (y0 : 1 < y) (_ : 0 < η) (_ : η ≤ 2⁻¹) : ∃ h b, IsBorelMatrix o b ∧ M =
    (h : USign s) * b ∧ ‖diagChar (u w) b‖ ≤ (2 * B * η).exp / √y := ?_
  have hB := le_ciSup ⟨_, Set.forall_mem_range.2 hF.1.2.bounded.choose_spec⟩
  have h1 := (norm_pos_iff.2 (ne_iff.1 h0).choose_spec).trans_le (hB _)
  peel exists_lt_of_lt_ciSup (half_lt_self h1)
  use by grind [norm_zero], by grind, fun g z ↦ le_firstMinimum_iff.2 ⟨?l, fun y hy _ ↦ ?_⟩
  simp [field]; bound
  by_contra! H
  have iso := form_eq_zero_of_norm_mul_lt_one hy hy (by simp [← sq, H.trans_le, field, ?l]) ▸
    stdForm_vecAtPoint ..
  simp [lt_sqrt, Space.archCoords, PiLp.norm_sq_eq_of_L2, Fintype.sum_prod_type, field] at H hy hc
  set Y := vecAtPoint _ y
  let t : G E s :=
    ofMat (1 - toAdele ς.val • vecMulVec Y (star Y) * stdForm _ s) (by simp [add_mul, *])
  have hp h := by simpa [↓mul_assoc, t.mul_def] using ((hF.1.1.2 (g * t * g⁻¹) (by
    simp [← V.mem_move_Γ, mem_Γ_iff_range, t, Y, Space.vecAtPoint, star_mulVec, -coe_units_inv,
      -mul_assoc, vecMul_apply_eq_sum, ← map_mul]) _).trans (congrFun (hF.2 ⟨t.2, by
    use ?_, (⟨-Y · * star Y · |>.2, ?_⟩) <;> simp (maxDischargeDepth := 4) [t, *, mem_Kf, stdForm,
      apply_ite snd, mul_mem]; rfl⟩⁻¹) (g * (h, 1))) :)
  let x ζ w := 1 - (Φ w ↑ς * (ζ - .I)) • vecMulVec (Y · |>.1 w) (star (Y · |>.1 w)) * signMatrix s
  let a w := (∑ i, ‖(Y i).1 w‖ ^ 2) * (Φ w ς).im
  have a0 w : 0 < a w := by simpa [ne_iff, a, *, sq_pos_iff] using eq_zero_of_vecAtPoint_fst.mt ‹_›
  grw [sum_mul, ← sum_le_sum fun _ _ ↦ by grw [← (hc _).2]] at H
  choose φ hol hF' using by simpa [IsHolOfWeight] using hH g
  choose h b T eq le using fun (z : ℍ) w ↦ K w (1 + z.im * a w) (x z w) rfl (by simp [*]) (by
    simp [by simpa [coe_star_ringOfIntegers, self_eq_neg] using congr((Φ w $hς).re)]; ring)
    (by simp [im_pos, *]) (a0 w) (by nlinarith [le_hasSum (hasSum_fintype a) w (by grind)])
  have hf (z : ℍ) := show ‖φ (x z)‖ ≤ _ by simp [funext (eq z), *]; grw [mul_comm, hB, le]
  have z0 : IsZeroAtImInfty _ := squeeze_zero_norm hf (((tendsto_finsetProd _ fun w _ ↦
    (tendsto_sqrt_atTop.comp (tendsto_const_nhds.add_atTop (.atTop_mul_const (a0 w)
    Filter.map_comap_le))).const_div_atTop _).const_mul _).trans (by simp))
  apply (Complex.dist_le_div_mul_dist_of_mapsTo_ball (differentiableOn_cuspFunction_ball one_pos
    ?P (fun z ↦ ((funext (eq z) ▸ hol _ _ (T z)).differentiableAt.comp _
    (by fun_prop)).comp_mdifferentiableAt z.mdifferentiable_coe) z0.boundedAtFilter) (fun q _ ↦ by
    by_cases! q ≠ 0 <;> simp [*, z0.cuspFunction_apply_zero]
    grw [cuspFunction, Periodic.cuspFunction_eq_of_nonzero, comp_def, hf, ← a0, mul_zero]
    repeat positivity) (by simpa using norm_qParam_lt_one 1 .I)).not_gt
  erw [eq_cuspFunction .I one_ne_zero ?P]
  simp [↓z0.cuspFunction_apply_zero, x,
    Periodic.norm_qParam, by simpa [diagChar, IsBorelMatrix] using hF' 1 1]
  grw [← z, ← this, ← mul_one_div, ← exp_neg_one_lt_half]
  bound [two_le_pi]
  intro z; by_cases 0 < z.im; simpa [*, ofComplex_apply_eq_ite, ← eq, ← hF', fun w ↦ show t.1 w *
    x z w = x (z + 1) w by simp [show t.1 w = x (1 + .I) w by ext; simp [t, x, stdForm, signMatrix,
    apply_ite, ite_apply, -mul_sub], x, *]; module] using hF' (t.1 * h ⟨z, ‹_›⟩) (b ⟨z, ‹_›⟩)
  simp [*, ofComplex_apply_eq_ite]
  clear! F; obtain ⟨⟨hi, _⟩, s1, _, m, _⟩ := ho, (Int.units_eq_one_or <| s ·), (sq_nonneg ‖v ·‖),
    Finite.exists_max fun k ↦ s k * u w k
  let x k := ite (s k = 1) (‖v k‖ ^ 2) (-‖v k‖ ^ 2)
  have hx k : x k = conj (v k) * (s k * v k) := by cases s1 k <;> simp [*, x, RCLike.conj_mul]
  have X0 := by simpa [← Complex.ofReal_sum, ← hx, signMatrix, dotProduct] using hv
  let τ := 2 * t.re
  let p a := 1 - τ * ∑ l with o l < a, x l
  have p0 a : 0 < p a := sub_pos.2 (by
    grw [sum_filter, le_max_left τ 0, sum_le_sum (g := (‖v ·‖ ^ 2)) (by grind), max_def]
    exacts [by bound, (em _).elim sum_nonneg fun _ ↦ X0 ▸ sum_le_sum (by grind)])
  have pq k : p (o k + 1) = p (o k) - τ * x k := by simp [p, le_iff_eq_or_lt, hi.eq_iff]; ring
  let L k := (p (o k + 1)).log - (p (o k)).log
  let r k := (-L k / 2).exp / p (o k)
  let β l := s l * conj (v l) * r l
  let c := of fun k l ↦ ite (o k < o l) (v k * τ * β l) (ite (k = l) (r l * p (o l)) 0)
  have d : IsBorelMatrix o c := ⟨?D,
    det_eq_prod_diag_of_blockTriangular hi ?D ▸ by simp [prod_ne_zero_iff, c, r, *]⟩
  use U.of IsHermInvolution.isUnit (M * c) (ext fun i l ↦ ?_), c⁻¹, d.inv, by simp [d.2]
  have K := univ.sum_nonneg fun k _ ↦ show 0 ≤ L k * (ite (τ ≤ 0) ↑(u w m + (s m).1.toNat) B -
    ite (s k = 1) (ite (τ ≤ 0) 1 (2 * B)) 0 - u w k) by
    simp [L, ↓mul_nonneg_iff, p0, log_le_log_iff]; split <;> simp [*, mul_nonneg_iff,
      mul_nonpos_iff] <;> norm_cast <;> grind [HasHolGap, Units.val_one, Units.val_neg]
  have tel T : (∀ l ∉ T, ∀ k ∈ T, o k < o l) → Finset.sum T L = (1 - τ * T.sum x).log :=
    T.induction_on_max_value o (by simp) fun a S ↦ by
    intros; grind [show univ.filter (o · < o a) = S by grind]
  simp [diagChar, ↓d.inv_apply_diag hi, c, r, *, sqrt_eq_rpow, rpow_def_of_pos, y0.trans',
    (tel {k | s k = 1} (by grind)).trans (congrArg _ (by
    simp [x, filter_filter] at *; grind [sum_filter_add_sum_filter_not] : _ = y - η))] at K ⊢
  split at K <;> nlinarith [log_pos y0, show y.log ≤ (y - η).log + 2 * η by
    grw [log_le_iff_le_exp, exp_add, exp_log, ← add_one_le_exp] <;> nlinarith]
  wlog! a : o i ≤ o l generalizing i l
  simpa [← conjTranspose_apply] using congr(star $(this l i a.le))
  rw [show _ * _ = cᴴ * (signMatrix s * (c - (τ : ℂ) • vecMulVec v β)) by
    simp [← show star v ᵥ* (signMatrix s * c) = β by
      ext; simp [vecMul_eq_sum, signMatrix, c, p, ← mul_assoc, *]
      ring, *, τ, t.re_eq_add_conj]; module, mul_apply, sum_eq_single l] <;> simp [c, signMatrix,
    diagonal_apply, β, apply_ite conj] <;> grind -zetaDelta [(mod_cast by simp [r, L,
    exp_sub, p0, ← pq] : (r l * p (o l) * r l * (p (o l) - τ * x l) : ℂ) = 1)]
  grind [BlockTriangular, of_apply]
```
