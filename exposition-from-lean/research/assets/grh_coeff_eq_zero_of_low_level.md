---
type: lemma
title: "Vanishing of Laurent coefficients below the off-orbit threshold"
status: draft
source:
  kind: note
depends_on: [grh_is_open_open_orbit_and_lintegral_le, grh_le_norm_weight_minors_two_pow_diag_conj, grh_ostrowski_taussky]
uses_definitions: [grh_hc_param_has_gap, grh_off_orbit_integral, grh_weight_minors, grh_compact_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.coeff_eq_zero_of_low_level"
  module: "Lib.DiscreteSeries.Character.FormalDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/FormalDegree.lean"
  lines: "199-243"
  statement_hash: "5f0d4835885b"
  proof_hash: "ee73c808e045"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\{1,-1\}`$ and $`\ell\colon I\to\mathbb Z`$, and let $`h\in\mathbb N`$. Assume that $`\ell`$ is injective, that $`\ell_i+|I|-1`$ is even for every $`i`$, and that $`2h\leq |\ell_i-\ell_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ for the diagonal sign matrix and set

```math
\rho^{(2)}_i=\#\{j\in I\mid \ell_j<\ell_i\}-\#\{j\in I\mid \ell_i<\ell_j\},\qquad
\mu_i=\left\lfloor\frac{\ell_i+\rho^{(2)}_i}{2}\right\rfloor,\qquad
\kappa_i=\mu_i-\rho^{(2)}_i.
```

Here $`\mu=\lambda+\rho`$ (with $`\lambda=\ell/2`$ and $`\rho=\rho^{(2)}/2`$) is the shifted and rounded parameter of $`\ell`$, and $`\kappa`$ is the lowest $`K`$-type of the [compact form](../definitions/grh_compact_form.md) of $`\ell`$. For $`w\in\mathbb Z^I`$ and an invertible complex matrix $`B`$ indexed by $`I`$, let $`m_w(B)`$ be the [weight minors](../definitions/grh_weight_minors.md) of $`B`$. It is the product over $`t\in\mathbb Z`$ of the principal minor of $`B`$ on $`\{i\in I\mid t\leq w_i\}`$, with each factor for $`t\leq0`$ divided by $`\det B`$. The empty principal minor is $`1`$, and all but finitely many of these factors are $`1`$.

Put $`U(J_\varepsilon)=\{g\in\mathrm{GL}_I(\mathbb C)\mid g^*J_\varepsilon g=J_\varepsilon\}`$ and write $`U(I_{\mathrm{mat}})`$ for the ordinary unitary group, where $`I_{\mathrm{mat}}`$ is the identity matrix. Let $`K`$ consist of the matrices $`k`$ in the ordinary unitary group that cannot be written as $`k=gb`$ with $`g\in U(J_\varepsilon)`$ and $`b`$ an invertible matrix satisfying $`b_{ij}=0`$ whenever $`\ell_j<\ell_i`$. For a complex matrix $`A`$ with $`A+A^*`$ positive definite, write

```math
\mathrm{off}_\ell(A)=\int_K\frac{m_{-\kappa}(k^*J_\varepsilon k)}{m_{-\mu}(k^*Ak)}\,d\nu(k),
```

where $`\nu`$ is the normalized Haar measure on the ordinary unitary group. This is the [off-orbit integral](../definitions/grh_off_orbit_integral.md) of $`\ell`$ at $`A`$, on the accretive domain used below.

Let $`P,Q\in\mathbb C[\mathbb Z^I]`$ be Laurent polynomials, with coefficients $`P_\alpha,Q_\alpha`$ indexed by $`\alpha\in\mathbb Z^I`$. For $`x\in(S^1)^I`$, let $`P(x),Q(x)`$ denote evaluation with $`x^\alpha=\prod_{i\in I}x_i^{\alpha_i}`$. Suppose that for every such $`x`$, with $`A=J_\varepsilon\mathrm{diag}(x_i)`$, if $`A+A^*`$ is positive definite then $`P(x)=Q(x)\mathrm{off}_\ell(A)`$.

Let $`o\in\mathbb Z^I`$ satisfy $`o_i< o_j`$ whenever $`\ell_j<\ell_i`$. For every $`\gamma\in\mathbb Z^I`$ such that

```math
o\cdot\gamma< o\cdot\mu+o\cdot\beta+h
\qquad\text{for every }\beta\in\mathbb Z^I\text{ with }Q_\beta\ne0,
```

one has $`P_\gamma=0`$. Here $`o\cdot\alpha=\sum_{i\in I}o_i\alpha_i`$.

## Proof

Suppose $`P_\gamma\ne0`$. Choose $`\delta\in\mathrm{supp}P`$ at which $`o\cdot\alpha`$ is minimal on $`\mathrm{supp}P`$, and put $`d=o\cdot\delta`$ and $`L=o\cdot\mu+h`$. Then $`d\leq o\cdot\gamma`$, so

```math
o\cdot\alpha-d\geq0\quad(\alpha\in\mathrm{supp}P),\qquad
o\cdot\beta+L-d>0\quad(\beta\in\mathrm{supp}Q).
```

The second assertion is vacuous when $`Q=0`$.

For an index $`i`$, put $`r_i=\#\{j\in I\mid\ell_j<\ell_i\}`$. Injectivity gives $`\rho^{(2)}_i=2r_i-(|I|-1)`$, and the parity assumption therefore gives $`\mu_i=(\ell_i+\rho^{(2)}_i)/2`$. If $`\ell_i>\ell_j`$, then $`r_i>r_j`$ and

```math
\mu_i-\mu_j=\frac{\ell_i-\ell_j}{2}+r_i-r_j>0.
```

Thus $`\mu`$ and $`\ell`$ have the same strict order. Applying the displayed formula in the appropriate order also gives $`|\mu_i-\mu_j|\geq h`$ whenever $`\varepsilon_i\ne\varepsilon_j`$.

The set $`K`$ is compact. Indeed, the openness assertion of the [relative openness of triangular orbits](grh_is_open_open_orbit_and_lintegral_le.md), applied to the injective ordering vector $`\ell`$ and to the ordinary unitary group, gives that the open-orbit portion of that group is open. Its complement $`K`$ is closed in the compact unitary group. Every $`k\in K`$ has some $`k_{ij}\ne0`$ with $`\varepsilon_i\ne\varepsilon_j`$. If all such entries vanished, then $`J_\varepsilon k=kJ_\varepsilon`$ and hence $`k^*J_\varepsilon k=k^*kJ_\varepsilon=J_\varepsilon`$. The factorization $`k=kI_{\mathrm{mat}}`$ would then put $`k`$ in the open orbit, since the identity matrix is invertible and triangular for the order $`\ell`$.

The function $`\mathrm{off}_\ell`$ is holomorphic on the open set of accretive matrices. To see this, write $`N(k)=m_{-\kappa}(k^*J_\varepsilon k)`$. The matrix $`k^*J_\varepsilon k`$ is invertible, so the analyticity of weight minors at invertible matrices gives continuity of $`N`$ in $`k`$. Put $`B=k^*Ak`$. If $`A`$ is accretive, then $`B+B^*=k^*(A+A^*)k`$ is positive definite since $`k`$ is unitary. For each nonempty threshold set $`S=\{i\in I\mid t\leq-\mu_i\}`$, extend any nonzero vector on $`S`$ by zero on $`I\setminus S`$. Its quadratic form for $`B+B^*`$ equals that of the original vector for $`B[S]+B[S]^*`$, so this principal submatrix sum is positive definite. Take $`M=B`$ or $`M=B[S]`$ and put $`H=M+M^*`$. Both $`H`$ and $`M+M^*-H=0`$ are positive semidefinite, so the [Ostrowski–Taussky determinant inequality](grh_ostrowski_taussky.md) gives $`0<|\det H|\leq 2^n|\det M|`$, where $`n`$ is the size of $`M`$ and the strict inequality follows from positive definiteness. The empty principal minor is $`1`$. Thus every threshold minor and the full determinant used for $`t\leq 0`$ are nonzero, giving $`m_{-\mu}(B)\ne 0`$. For fixed $`k`$ the map $`A\mapsto k^*Ak`$ is complex linear. The quotient defining the integrand is consequently holomorphic in $`A`$ and jointly continuous in $`(A,k)`$ on the accretive domain times the unitary group. The domain is open because $`A\mapsto A+A^*`$ is continuous and the positive definite cone is open in the space of Hermitian matrices. The analyticity of a family of complex-differentiable functions on a compact space and the analyticity of the integral of an analytic family now apply on the compact unitary group with the finite measure $`\nu`$ restricted to $`K`$. They give the asserted holomorphy. Continuity in $`k`$ on the compact group also gives integrability for each accretive $`A`$.

Fix $`e\in\mathbb Z^I`$, and choose a nonnegative integer $`C`$ with $`2|e_i|\leq C`$ for every $`i`$. There exists $`r>0`$ such that for every $`k\in K`$ there is a pair $`i,j`$ of opposite signs with

```math
r|N(k)|<2^{e\cdot\mu-Ch}|k_{ij}|^{2h}.
```

For each $`k\in K`$, choose an opposite-sign pair with $`k_{ij}\ne0`$. The right-hand side is positive, so a sufficiently small positive constant gives the strict inequality at $`k`$. By continuity the same pair and constant work on a neighborhood of $`k`$ in $`K`$. Take a finite subcover and the minimum of its positive constants. If $`K`$ is empty, any $`r>0`$ works. The chosen constant is independent of the integer $`s`$ used below.

For each integer $`s>C`$, put $`a=so+e`$ and, for $`z\ne0`$, set $`D_s(z)=\mathrm{diag}(z^{a_i})`$. For a Laurent polynomial $`R`$, define

```math
R_s(z)=\sum_{\alpha\in\mathrm{supp}R}R_\alpha\,m_\alpha(J_\varepsilon)\,z^{a\cdot\alpha}.
```

By the formula for the weight minors of a diagonal matrix, $`m_\alpha(J_\varepsilon)=\prod_i\varepsilon_i^{\alpha_i}`$. Hence $`R_s(z)`$ is the Laurent evaluation at $`(\varepsilon_i z^{a_i})_{i\in I}`$. For $`z`$ on the unit circle near $`1`$, this tuple is in $`(S^1)^I`$, and multiplying its diagonal matrix by $`J_\varepsilon`$ gives $`D_s(z)`$. Since $`D_s(1)=I_{\mathrm{mat}}`$, the matrices $`D_s(z)`$ on a sufficiently small such arc are accretive. The assumed identity therefore gives $`P_s(z)=Q_s(z)\mathrm{off}_\ell(D_s(z))`$ on the arc.

Both sides are holomorphic on the open set of nonzero $`z`$ for which $`D_s(z)`$ is accretive. This set contains the positive real ray because $`z^{a_i}>0`$ there. The ray lies in a single connected component, which contains $`1`$ and a neighborhood of $`1`$. The equality on the arc has $`1`$ as an accumulation point, so the identity theorem for holomorphic functions gives

```math
P_s(1/2)=Q_s(1/2)\mathrm{off}_\ell(D_s(1/2)).
```

To bound this integral, put $`w=-\mu`$ and $`f=-a`$. If $`w_v< w_u`$, then $`\ell_u<\ell_v`$ and thus $`o_v< o_u`$. Since the entries of $`o`$ are integers and $`|e_u-e_v|\leq C`$, we have

```math
f_v-f_u=s(o_u-o_v)+e_u-e_v\geq s-C=|s-C|.
```

For each $`k\in K`$, use the opposite-sign pair $`i,j`$ supplied by the uniform inequality for $`r`$. Then $`|w_i-w_j|\geq h`$, and $`k^*=k^{-1}`$. Apply the [lower bound for weighted principal minors of a unitary conjugate](grh_le_norm_weight_minors_two_pow_diag_conj.md) with weight $`w`$, exponent vector $`f`$, matrix $`k`$, and integer separation $`s-C`$. The diagonal matrix in that estimate is $`\mathrm{diag}(2^{f_i})=D_s(1/2)`$. Its diagonal weight minor has absolute value $`2^{a\cdot\mu}`$. The estimate gives

```math
\begin{aligned}
|m_{-\mu}(k^*D_s(1/2)k)|
&\geq 2^{a\cdot\mu}\bigl(|k_{ij}|^2 2^{s-C}\bigr)^h\\
&=2^{sL}2^{e\cdot\mu-Ch}|k_{ij}|^{2h}.
\end{aligned}
```

Combining this with the choice of $`r`$ bounds the absolute value of the integrand on $`K`$ by $`2^{-sL}/r`$. The triangle inequality for the integral and $`\nu(K)\leq1`$ give $`|\mathrm{off}_\ell(D_s(1/2))|\leq2^{-sL}/r`$.

Set $`t=2^{-s}`$. In the identity at $`1/2`$, use this bound and multiply the resulting norm inequality by $`t^{-d}>0`$. Expanding the two Laurent evaluations gives

```math
\left|\sum_{\alpha\in\mathrm{supp}P}P_\alpha m_\alpha(J_\varepsilon)\,2^{-e\cdot\alpha}t^{o\cdot\alpha-d}\right|
\leq\frac1r\left|\sum_{\beta\in\mathrm{supp}Q}Q_\beta m_\beta(J_\varepsilon)\,2^{-e\cdot\beta}t^{o\cdot\beta+L-d}\right|.
```

As $`s\to\infty`$, $`t\to0`$ through positive values. All powers of $`t`$ on the right are strictly positive, so the right-hand side tends to zero. On the left, every term with positive exponent tends to zero and every term with exponent zero stays constant. The sums are finite. Since $`e`$ was arbitrary, this proves

```math
\sum_{\substack{\alpha\in\mathrm{supp}P\\o\cdot\alpha=d}}P_\alpha m_\alpha(J_\varepsilon)\,2^{-e\cdot\alpha}=0
\qquad(e\in\mathbb Z^I).
```

The functions $`\chi_\alpha(e)=2^{-e\cdot\alpha}`$ are multiplicative characters of the additive group $`\mathbb Z^I`$. Distinct exponents give distinct characters by evaluation at a coordinate unit vector where the exponents differ. These characters are linearly independent, by Dedekind's independence of characters. Indeed, a nontrivial relation with the fewest nonzero terms must have at least two terms because every character takes value $`1`$ at zero. Choose two characters in that relation and a vector $`v`$ on which their values differ. Evaluate the relation at $`e+v`$ and subtract the relation at $`e`$ multiplied by the value at $`v`$ of the first character. Multiplicativity eliminates its term and leaves the second term with nonzero coefficient, contradicting minimality. The displayed relation therefore forces $`P_\delta m_\delta(J_\varepsilon)=0`$. But $`P_\delta\ne0`$ by choice, and $`m_\delta(J_\varepsilon)=\prod_i\varepsilon_i^{\delta_i}`$ is nonzero. This contradiction proves $`P_\gamma=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/FormalDegree.lean#L199-L243)

```lean
/-- Let λ have gap h∈ℕ, Laurent polynomials P(x) = Q(x)·`Orbital.offOrbitIntegral`(Jx) at torus
points with Jx accretive, o_i < o_j whenever λ_j < λ_i. If k < ⟨o,λ+ρ+β⟩+h for all exponents β of Q,
then P has no exponent γ with ⟨o,γ⟩ ≤ k. -/
lemma Orbital.coeff_eq_zero_of_low_level (hg : l.HasGap h) {P Q} (hP : ∀ x,
    let A := signMatrix ε * diagTorus ε x; A.IsAccretive → torusEval x P =
      torusEval x Q * offOrbitIntegral l A) {o} (ho : ∀ i j, l j < l i → o i
  < o j) γ (hk : ∀ β, Q.1 β ≠ 0 → o ⬝ᵥ γ < o ⬝ᵥ paramAddRho l + o ⬝ᵥ β + h) : P.1 γ = 0 := by
  by_contra; have ⟨β, m, H⟩ := P.1.support.exists_min_image (o ⬝ᵥ ·) ⟨γ, by simpa⟩
  let S e (R : ℂ[_]) m z t := ∑ γ ∈ R.1.support, R.1 γ * weightMinors γ (signMatrix ε) *
    t ^ (o ⬝ᵥ γ - (o ⬝ᵥ β - m)) * z ^ (e ⬝ᵥ γ); have z : 0 < circleMap 0 1 0 := by simp [circleMap]
  refine absurd (_root_.linearIndependent_iff'.1 ((linearIndependent_monoidHom (Multiplicative
    _) ℂ).comp (fun γ ↦ ⟨⟨fun e ↦ 2⁻¹ ^ (e.toAdd ⬝ᵥ γ), by simp⟩, by simp⟩) fun a b h ↦
    funext fun i ↦ by simpa using congr(‖$h (.ofAdd (Pi.single i 1))‖)) _ _ (funext fun e : n → ℤ ↦
    (Finset.sum_apply ..).trans (?_ : S e P 0 _ 0 = 0)) β m) (by simp_all [signMatrix])
  have ⟨C, _⟩ := Finite.exists_le (2 * |e ·|); let L := o ⬝ᵥ paramAddRho l + h
  have ⟨r, _, hr⟩ := ((isOpen_openOrbit_and_lintegral_le hg.1 ε
    1).1.isClosed_compl.isCompact.eventually_forall_of_forall_eventually (P := fun r k ↦ ∃ i j, ε
    i ≠ ε j ∧ r * ‖weightMinors (-l.compactForm.lowestKType) (k.1.1ᴴ * signMatrix ε * k)‖ < ‖k.1 i
    j ^ 2‖ ^ h / 2 ^ (C * h - e ⬝ᵥ paramAddRho l)) fun k ↦ Not.imp_symm fun y ↦
    have c := mem_blockDiagAlg_iff_commute.1 (mem_blockDiagAlg (x := k).2 fun i j p ↦ y.imp_symm
      fun _ ↦ (ContinuousAt.eventually_lt ?_ ?_ (by simp; positivity)).mono fun _ h ↦ ⟨i, j, p, h⟩);
      ⟨⟨k, by simp [U, c.right_comm, by simpa [U] using
      k.2]⟩, 1, by simp [IsBorelMatrix]⟩).exists_gt (a := 0)
  refine norm_le_zero_iff.1 (((isClosed_le ?_ ?_ : IsClosed {t : ℝ | ‖S e P 0 _ t‖ ≤ ‖S e Q L 2⁻¹ t‖
    / r}).mem_of_tendsto summable_geometric_two.tendsto_atTop_zero ((eventually_gt_atTop C.toNat
    ).mono fun s u ↦ ?_)).trans_eq (by simp [S, _root_.zero_zpow_eq]; grind [Finset.sum_eq_zero]))
  rotate_left 2; let D (z : ℂ) := diagonal (z ^ (s • o + e) ·)
  have A {z} h := (PosDef.diagonal fun _ ↦ zpow_pos h _).isAccretive.setOf_mem_nhds (z := D z)
  have E := AnalyticOnNhd.eqOn_of_preconnected_of_frequently_eq (f := fun z ↦ S e P 0 z (z ^ s)) (g
    := (fun z ↦ S e Q L z (z ^ s) / z ^ (s * L)) * offOrbitIntegral l ∘ D) (fun _ z ↦ ?_) (fun _ z ↦
    .mul ?_ (((isAnalyticFamily_of_differentiable (.mono (A z) fun _ _ _ ↦
    ⟨?_, ?_⟩)).analyticAt_integral _).comp (((diagonalLinearMap n
    ℂ ℂ).toContinuousLinearMap.analyticAt _).comp (.pi ?_)))) (convex_Ioi _).isPreconnected z
    (((hasDerivAt_circleMap ..).tendsto_nhdsNE (by simp)).frequently (.mono (Eventually.frequently
    ((?_ : ContinuousWithinAt (D ∘ _) ..) (A z))) fun z _ ↦ ?_)) (one_half_pos (α := ℂ))
  any_goals fun_prop (disch := first | grind | simp [ne_zero_of_re_pos z.1, *])
  simp [D] at E; simp [E]; grw [offOrbitIntegral, norm_setIntegral_le_of_norm_le_const
    (C := 2 ^ (-s * L) / r) (by simp) fun k ↦ ?_ ∘ hr k, measureReal_le_one]
  simp [field]; rintro ⟨i, j, p, q⟩
  grw [le_div_iff₀', norm_div, mul_div, q, div_le_of_le_mul₀] <;> try positivity
  have := le_norm_weightMinors_twoPowDiagConj h k (-paramAddRho l) (-(s • o + e)) i j (s - C)
    (by simp [U.inv_mat]) (by simp [hg.paramAddRho_lt_iff]; intro a c k; grind
    [Int.mul_le_mul_of_nonneg_left (ho _ _ k) s.cast_nonneg])
    (by simp; grind [paramAddRho, by exact_mod_cast hg.3 i j p])
  simp [L, mul_pow, div_pow, field, dotProduct] at *; grind
  specialize hP fun i ↦ ⟨ε i * circleMap 0 1 z ^ (s • o + e) i, by simp [Submonoid.unitSphere]⟩
  simp_all [torusEval, signMatrix, diagTorus, ← mul_assoc, ← Int.cast_mul, S, D, dotProduct,
    mul_div, ← sum_div, lift_apply', div_mul_eq_mul_div, field]
```
