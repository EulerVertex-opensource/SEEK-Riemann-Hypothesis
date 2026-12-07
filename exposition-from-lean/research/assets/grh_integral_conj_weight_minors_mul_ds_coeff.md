---
type: lemma
title: "Lowest K-type projection of the Flensted–Jensen coefficient"
status: draft
source:
  kind: note
depends_on: [grh_eventually_exists_torus_entire_factor, grh_is_hol_of_weight_weight_minors, grh_conj_weight_minors, grh_is_accretive_block_diag_part_inv_mul, grh_ds_coeff_eq_flensted_jensen, grh_weight_minors_unitary_inv, grh_k_type_norm_sq_pos, grh_gap_analytic_at_ds_coeff, grh_gap_circle_mean_weight_minors, grh_exists_polar, grh_weight_minors_eq_det_zpow_mul_prod, grh_integrable_of_compact_space]
uses_definitions: [grh_weight_minors, grh_haar_k, grh_hc_param_has_gap, grh_lowest_k_type, grh_ds_coeff, grh_is_k_dominant, grh_max_compact_u, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_conj_weightMinors_mul_dsCoeff"
  module: "Lib.DiscreteSeries.FlenstedJensen.KTypeProjection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/KTypeProjection.lean"
  lines: "21-69"
  statement_hash: "466fc2471d3c"
  proof_hash: "f6a89144ebb7"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\{1,-1\}`$, and set $`J=J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$. Write $`G=U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$ for the indefinite unitary group and $`K=K_\varepsilon=\{k\in G:k^*k=I\}`$ for its maximal compact subgroup. Use the [Haar probability measure](../definitions/grh_haar_k.md) $`dk_\varepsilon`$ on $`K`$.

Let $`l\colon n\to\mathbb Z`$ and $`h\in\mathbb R`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$, that is, that $`l`$ is injective, that $`l_i+|n|-1`$ is even for every $`i`$, and that $`2h\le |l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. Define $`R_i=\#\{j:l_j< l_i\}-\#\{j:l_i< l_j\}`$ and $`R_{K,i}=\#\{j:\varepsilon_j=\varepsilon_i,\ l_j< l_i\}-\#\{j:\varepsilon_j=\varepsilon_i,\ l_i< l_j\}`$. Let $`(\lambda+\rho)_i=\lfloor(l_i+R_i)/2\rfloor`$ be the shifted parameter and $`\Lambda_i=(\lambda+\rho)_i-R_{K,i}`$ the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type, where $`\lambda=l/2`$.

For an integral weight $`u`$ and an invertible matrix $`M`$, write $`m_u(M)`$ for the [weight minors](../definitions/grh_weight_minors.md), the product over $`r\in\mathbb Z`$ of the principal minor on $`\{i:u_i\ge r\}`$, with each factor for $`r\le 0`$ divided by $`\det M`$. The empty principal minor is $`1`$, and all but finitely many of the resulting factors are $`1`$. Put $`c_\Lambda=\int_K|m_\Lambda(k)|^2\,dk_\varepsilon`$. For $`g\in G`$, let $`a(g)=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ be its block diagonal part for the signs $`\varepsilon`$. The [coefficient](../definitions/grh_ds_coeff.md) $`\psi_\lambda`$ is given on $`G`$ by

```math
\psi_\lambda(g)=\frac{1}{c_\Lambda}\int_K
\frac{m_\Lambda(a(g)k)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^{-1}a(g)^{-1}gk)}\,dk_\varepsilon.
```

Define the root cone $`\mathcal C_l`$ to consist of the integer vectors $`\beta`$ such that $`\sum_i o_i\beta_i\le 0`$ for every $`o\colon n\to\mathbb Z`$ satisfying $`l_j< l_i\Rightarrow o_i< o_j`$ for all $`i,j`$.

For every $`x,b\in G`$ and every $`\nu\colon n\to\mathbb Z`$, assume that $`\nu`$ is $`K`$-dominant for the order $`-l`$, that is, $`\nu_j\le\nu_i`$ whenever $`\varepsilon_i=\varepsilon_j`$ and $`-l_i<-l_j`$. If $`\nu=\Lambda`$ or $`\nu-\Lambda\notin\mathcal C_l`$, then

```math
\int_K\overline{m_\nu(k)}\,\psi_\lambda(xkb)\,dk_\varepsilon
=\begin{cases}
c_\Lambda\,\psi_\lambda(x)\psi_\lambda(b),&\nu=\Lambda,\\
0,&\nu\ne\Lambda.
\end{cases}
```

## Proof

Choose an integer vector $`o`$ satisfying $`l_j< l_i\Rightarrow o_i< o_j`$ and a nonnegative integer $`N=o\cdot(\nu-\Lambda)`$ with $`N=0`$ exactly when $`\nu=\Lambda`$. For $`\nu=\Lambda`$, take $`o=-l`$ and $`N=0`$. Otherwise, the failure of the defining inequality for $`\mathcal C_l`$ supplies such an $`o`$ with strictly positive dot product. Since $`l`$ is injective, $`o`$ is injective and induces the same order as $`-l`$. Thus $`\nu`$ is $`K`$-dominant for the order $`o`$. Also put $`w=-(\lambda+\rho)`$. If $`-o_i<-o_j`$, then $`l_i< l_j`$. For $`r_i=\#\{j:l_j< l_i\}`$ one has $`R_i=2r_i-(|n|-1)`$, so $`l_i< l_j`$ implies $`R_i< R_j`$ and $`(\lambda+\rho)_i\le(\lambda+\rho)_j`$. Hence $`w_j\le w_i`$. Thus $`w`$ is $`K`$-dominant for the order $`-o`$ with every sign equal to $`1`$.

With all auxiliary signs equal to $`1`$, the auxiliary sign matrix is $`I`$, so every matrix commutes with it. Since $`b\in G`$, [polar decomposition](grh_exists_polar.md) in $`U(J)`$ gives $`b=k\exp Y`$ with $`k\in K`$ and $`Y\in\mathfrak u(J)=\{Z:Z^*J+JZ=0\}`$. As in [Claim 1 of the circle-mean proof](grh_gap_circle_mean_weight_minors.md), $`k^*k=I`$ and $`k^*Jk=J`$ imply $`Jk=kJ`$. On each sign eigenspace of $`J`$, diagonalize the unitary restriction of $`k`$ and replace each eigenvalue $`e^{i\theta}`$ by $`i\theta`$ for a real argument $`\theta`$. The resulting block diagonal matrix $`X`$ is skew-Hermitian, commutes with $`J`$, and satisfies $`\exp X=k`$, so $`X^*J+JX=0`$. For every real $`t`$, both $`tX`$ and $`tY`$ lie in $`\mathfrak u(J)`$, hence $`c(t)=\exp(tX)\exp(tY)`$ lies in $`G`$. Its entries are real analytic by the matrix exponential series, and $`c(0)=I`$ and $`c(1)=b`$. Let $`L(t)=\int_K\overline{m_\nu(k)}\,\psi_\lambda(xkc(t))\,dk_\varepsilon`$. Both $`L(t)`$ and the proposed right-hand side with $`c(t)`$ in place of $`b`$ are real analytic on $`\mathbb R`$. For the integral, fix $`t_0`$ and use the ambient complex matrix function $`(u,v,Z)\mapsto v\,\psi_\lambda(Zu)`$. It is analytic at $`(c(t_0),\overline{m_\nu(k)},xk)`$ for each $`k`$, since $`xkc(t_0)\in G`$ and the [ambient coefficient is complex analytic at points](grh_gap_analytic_at_ds_coeff.md) of $`G`$. The map $`k\mapsto(\overline{m_\nu(k)},xk)`$ is continuous by continuity of the weight minors on invertible matrices and of matrix multiplication. Compactness of $`K`$ and finiteness of its Haar measure allow joint analyticity along a compact parameter family and analyticity of the integral of an analytic family to give analyticity of the integral in $`u`$ at $`c(t_0)`$. Restrict scalars to $`\mathbb R`$ and compose with $`c`$. The right-hand side is analytic by the same coefficient analyticity and composition with $`c`$. By the identity theorem for real-analytic functions on the connected line, it suffices to establish the formula for $`t`$ near $`0`$.

Set $`a=a(x)`$, $`z=a^{-1}x`$, and $`Z_j=j^{-1}zj`$ for $`j\in K`$. By [invertibility and accretivity for the sign-block diagonal part](grh_is_accretive_block_diag_part_inv_mul.md), $`a`$ is invertible and $`z`$ is accretive, meaning $`z+z^*`$ is positive definite. Each $`Z_j`$ is accretive by conjugation. The accretive matrices form an open set. Applying the tube lemma for a compact slice to $`(y,j)\mapsto Z_jy`$ gives a neighborhood $`P`$ of $`I`$ such that $`Z_jy`$ is accretive for every $`j\in K`$ and $`y\in P`$.

For $`|s|=1`$ put $`T_s=\mathrm{diag}(s^{o_i})\in K`$, a diagonal torus element, and for a matrix $`B`$ with nonzero diagonal entries let $`\mathrm{diag}(B)^{w}=\prod_i B_{ii}^{w_i}`$ be the diagonal character. Apply the [local entire factorization along the unit circle](grh_eventually_exists_torus_entire_factor.md) with order $`-o`$, weight $`w`$, all signs equal to $`1`$, and neighborhood $`P`$. All matrices lie in the block diagonal algebra for these auxiliary signs. Since $`Y_k=k^{-1}c(t)k`$ is jointly continuous in $`(t,k)`$ and equals $`I`$ at $`t=0`$ for every $`k`$, compactness and the tube lemma let us take $`t`$ sufficiently near $`0`$ that every $`Y_k`$ lies in the neighborhood furnished by the factorization lemma and in $`P`$. We also take $`t`$ small enough that $`c(t)`$ is accretive. For each $`k`$ the factorization gives an entire matrix function $`A_k`$ and an invertible matrix $`C_k`$ upper triangular for the order $`-o`$. They satisfy $`A_k(0)=I`$, $`A_k(s)\in P`$ for $`|s|\le 1`$, and

```math
m_w(Y_k)=\mathrm{diag}(C_k)^{w},\qquad T_s^{-1}Y_k=A_k(s)T_s^{-1}C_k\quad (|s|=1).
```

Fix such a $`t`$. For $`j,k\in K`$ write

```math
G_{j,k}(y)=\frac{m_\Lambda(aj)\,\overline{m_\Lambda(k)}}{m_w(Z_jy)}.
```

To expand $`\psi_\lambda(xrc(t))`$ for $`r\in K`$, use the [independence of the accretive splitting in the Flensted–Jensen formula](grh_ds_coeff_eq_flensted_jensen.md) with block diagonal factor $`ar`$. This matrix is block diagonal because $`a`$ and $`r`$ commute with $`J`$. The normalized second argument is $`(ar)^{-1}xrc(t)=Z_rc(t)`$, which is accretive because $`c(t)=Y_I\in P`$. In the defining integral with variable $`u\in K`$, make the change of variables $`j=ru`$, $`k=u`$. Then $`r=jk^{-1}`$ and $`u^{-1}Z_rc(t)u=Z_jY_k`$. Also $`\overline{m_\nu(jk^{-1})}=m_\nu(kj^{-1})`$ by the [weight minors of a sign-unitary inverse](grh_weight_minors_unitary_inv.md). Haar invariance and Fubini now give

```math
c_\Lambda L(t)=\int_{K\times K}m_\nu(kj^{-1})\,G_{j,k}(Y_k)\,dj\,dk_\varepsilon.
```

The change of variables preserves product Haar measure because $`r\mapsto ru`$ preserves Haar measure for each fixed $`u`$. The integrands are continuous on the compact product. In particular, $`Z_jY_k`$ is accretive, so its denominator is nonzero, since the weight minors of an accretive matrix are nonzero.

Average the last integrand over $`k\mapsto kT_s`$ with $`s`$ distributed by Haar probability measure on the unit circle. The integral stays the same by right invariance, since circle averaging preserves the integral. To compute the circle mean at fixed $`(j,k)`$, observe that $`Y_{kT_s}=T_s^{-1}Y_kT_s=A_k(s)T_s^{-1}C_kT_s`$. Put $`X=Z_jA_k(s)`$ and $`B=T_s^{-1}C_kT_s`$, so $`XB=Z_jY_{kT_s}`$. The matrix $`X`$ is invertible by accretivity. Diagonal conjugation preserves triangularity and diagonal entries, so $`B`$ is invertible and upper triangular for $`-o`$, with $`B_{ii}=(C_k)_{ii}`$. For each integer $`r`$, dominance of $`w`$ for $`-o`$ with all signs equal makes $`S_r=\{i:w_i\ge r\}`$ an initial segment. Hence $`B_{S_r^c,S_r}=0`$ and $`(XB)_{S_r,S_r}=X_{S_r,S_r}B_{S_r,S_r}`$. Taking determinants multiplies the principal minor of $`X`$ on $`S_r`$ by $`\prod_{i\in S_r}B_{ii}`$. Put $`M=\sum_i|w_i|`$. Since $`X`$ and $`XB`$ are invertible and $`-M\le w_i\le M`$, the [finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) applies to both. The full determinant contributes $`(\det B)^{-M}=\prod_i B_{ii}^{-M}`$, and the minors contribute one factor $`B_{ii}`$ for each $`-M< r\le w_i`$. The total exponent is $`-M+(w_i+M)=w_i`$, giving

```math
m_w(Z_jY_{kT_s})=m_w(Z_jA_k(s))\,\mathrm{diag}(C_k)^{w}.
```

Right multiplication by $`T_s`$ scales each principal minor by the product of the corresponding diagonal entries. After the determinant normalization in $`m_\Lambda`$, this gives $`m_\Lambda(kT_s)=s^{o\cdot\Lambda}m_\Lambda(k)`$. Conjugating on the unit circle replaces the factor by $`s^{-o\cdot\Lambda}`$. Since $`N=o\cdot(\nu-\Lambda)`$, the translated integrand becomes

```math
m_\nu(kT_sj^{-1})\,s^{-o\cdot\nu}\,q_{j,k}(s),
\qquad q_{j,k}(s)=\frac{s^N G_{j,k}(A_k(s))}{\mathrm{diag}(C_k)^{w}}.
```

Here $`q_{j,k}`$ is analytic on a neighborhood of the closed unit disk. The power $`s^N`$ is a polynomial. At each point of the disk, $`Z_jA_k(s)`$ is accretive, so its determinant and its weight minor are nonzero. Thus analyticity of the weight minors at invertible matrices and analytic division apply there. The constant $`\mathrm{diag}(C_k)^{w}`$ is nonzero because $`C_k`$ is invertible and triangular. This verification is pointwise in $`(j,k)`$, and the circle averaging uses the continuous translated integrand.

For the single weight $`\nu`$, the [holomorphic extension of left-translated weight minors](grh_is_hol_of_weight_weight_minors.md) applies to $`g\mapsto m_\nu(kg)`$ with order $`o`$ and auxiliary signs $`\varepsilon`$. Its hypotheses follow from the injectivity of $`o`$, the $`K`$-dominance of $`\nu`$, and the invertibility of $`k`$. The element $`j^{-1}`$ lies in $`K`$ and commutes with $`J`$. Hence the [circle-mean formula for such holomorphic extensions](grh_gap_circle_mean_weight_minors.md), evaluated at $`j^{-1}`$ with the analytic factor $`q_{j,k}`$, gives the circle mean

```math
q_{j,k}(0)\,m_\nu(j^{-1})\,m_\nu(k).
```

If $`\nu\ne\Lambda`$, then $`N>0`$ and this mean is zero. If $`\nu=\Lambda`$, then $`N=0`$, and $`A_k(0)=I`$ and $`\mathrm{diag}(C_k)^{w}=m_w(Y_k)`$ give the mean as

```math
\frac{m_\Lambda(aj)\,\overline{m_\Lambda(j)}}{m_w(Z_j)}
\frac{|m_\Lambda(k)|^2}{m_w(Y_k)}.
```

The integral of the first factor is $`c_\Lambda\psi_\lambda(x)`$ by the definition. The integral of the second is $`c_\Lambda\psi_\lambda(c(t))`$ by the independence of the accretive splitting with block diagonal factor $`I`$, since $`c(t)`$ is accretive. Thus in the matching case $`c_\Lambda L(t)=c_\Lambda^2\psi_\lambda(x)\psi_\lambda(c(t))`$, and in the other case $`c_\Lambda L(t)=0`$. The constant $`c_\Lambda`$ is strictly positive by [strict positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm. Dividing by it gives the required local identity, which extends to $`t=1`$ by real analyticity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/KTypeProjection.lean#L21-L69)

```lean
/-- Let l = 2λ be a parameter of some gap, x, b in U(diag ε), ν K-dominant. Then ∫_K
conj(m_ν(k)) ψ_λ(xkb) dk is c_Λ ψ_λ(x)ψ_λ(b), c_Λ = ∫_K |m_Λ|², if ν = Λ, and 0 if ν ≠ Λ and
ν − Λ lies outside `HCParam.rootCone`.

Known result: Flensted-Jensen's function: coefficient of the lowest K-type of a discrete series. -/
lemma integral_conj_weightMinors_mul_dsCoeff {n} [Fintype n] {ε l h} (hg : @HasGap n _ ε l h) (x b :
  USign ε) {ν} (hν : IsKDominant ε (-l) ν) (hz : ν = l.lowestKType ∨ ν - l.lowestKType ∉
  l.rootCone) : ∫ k, conj (weightMinors ν k.1) * l.dsCoeff ↑(x * k * b) ∂haarK ε = if ν =
  l.lowestKType then l.lowestKType.kTypeNormSq * (l.dsCoeff x * l.dsCoeff b) else 0 := by
  obtain ⟨o, ho, N, hN, hz⟩ : ∃ o, _ ∧ ∃ N : ℕ, N = o ⬝ᵥ (ν - l.lowestKType) ∧
    (N = 0 ↔ ν = l.lowestKType) := hz.elim (⟨-l, by simp [·]⟩) (not_forall₂.1 · |>.imp fun o h ↦
    ⟨h.1, _, Int.toNat_of_nonneg (by lia), by aesop⟩)
  have oj : o.Injective | i => by have := ho i; grind [HasGap]
  obtain ⟨⟨T, D⟩, c, _, rfl, ca, _⟩ := (by grind [IsKDominant, mt (ho _ _), HasGap, Pi.neg_apply,
    paramAddRho] : (Unit → IsKDominant ε o ν) ∧ IsKDominant 1 (-o) (-paramAddRho l)),
    exists_analytic_path (.inl rfl) b (by simp)
  let S y (k : maxCompactU ε) := k.1.1.1ᴴ * y * k
  obtain ⟨I, p, Z⟩ := neg_injective.comp oj, l.analyticAt_dsCoeff,
    isCompact_univ.eventually_forall_mem (x₀ := 1) (fun y k ↦ S ((blockDiagPart ε x)⁻¹ * x) k * y)
    {z | z.IsAccretive} (by simp [S, IsAccretive.setOf_mem_nhds])
  rw [← mul_boole]; generalize (1 : ℝ) = t; revert t
  refine congrFun (AnalyticOnNhd.eq_of_eventuallyEq (fun t _ ↦
    ((IsAnalyticFamily.of_analyticAt (.prodMk ?_ ?_) (fun (b, y, z) ↦
    y * l.dsCoeff (z * b)) fun k ↦ have := p (x * ↑k * c t); ?_).analyticAt_integral
    _).restrictScalars.comp (ca t)) (fun t _ ↦ have := (p (c t)).restrictScalars (𝕜 := ℝ); ?_)
    (.mono ((ca 0).continuousAt (isCompact_univ.eventually_forall_mem S _ fun k _ ↦ (Z.and (.and
    PosDef.one.isAccretive.setOf_mem_nhds (eventually_exists_torus_entire_factor I D
    Z))).filter_mono (by simp [*, S, ← maxCompactU.coe_inv])))
    fun t h ↦ ?_)) <;> try fun_prop (disch := simp)
  choose U W A C tC _ _ P _ e using by simpa [S, -Subtype.forall] using h
  let G (j k : maxCompactU ε) y := weightMinors l.lowestKType (blockDiagPart ε x * j) * conj
    (weightMinors l.lowestKType k) / weightMinors (-paramAddRho l) (S ((blockDiagPart ε x)⁻¹ *
    x) j * y); have : Continuous (fun j k ↦ weightMinors ν (k * j⁻¹).1 * G j k
    (S (c t) k)).uncurry := by unfold G S; fun_prop (disch := simp [U])
  simp only; rw [dsCoeff, dsCoeff_eq_flenstedJensen hg (one_mem _) (by simpa using W 1),
    flenstedJensen, flenstedJensen]; field_simp
  simp_rw [← integral_prod_mul, ← integral_mul_const]
  refine .trans ?_ (((measurePreserving_mul_prod ..).fubini (integrable_of_compactSpace
    this)).2.trans (integral_eq_of_circle_mean (fun θ ↦ map_mul_right_eq_self _ (1,
    diagTorusK (θ.toCircle ^ o ·))) (integrable_of_compactSpace this) fun (j, k) ↦ .trans ?_
    (((isHolOfWeight_weightMinors oj k T).circle_mean_weightMinors oj T (fun _ ↦ mem_maxCompactU.1
    j⁻¹.2) (fun s ↦ s ^ N * G j k (A k s) / diagChar (-paramAddRho l) (C k)) ?_).trans ?_)))
  · congr with k; rw [dsCoeff_eq_flenstedJensen hg (mul_mem (blockDiagPart_mem x) (mem_maxCompactU.1
      k.2)), flenstedJensen] <;> simp [G, S, mul_assoc, ← maxCompactU.coe_inv]
    simpa [S, mul_assoc, ← maxCompactU.coe_inv] using U 1 k
  · congr with θ; set s := θ.toCircle; have :=
      D.weightMinors_mul_borel I (P k s s.norm_coe.le j).det_ne_zero
      (by simp) (((isBorelMatrix_diagonal s).mul (tC k)).mul (isBorelMatrix_diagonal s⁻¹))
    simp at this; rw [mul_assoc, ← (A k s).mul_assoc, ← e] at this
    simp [G, S, mul_assoc, conj_weightMinors, dotProduct, diagChar, hN, ← _root_.zpow_mul,
      ← zpow_sum_of_ne_zero,
      mul_sub, zpow_sub₀, ← s.coe_inv_eq_conj, ← zpow_natCast s.1] at *; simp [*]; field_simp; simp
  simp_intro s r; fun_prop (disch := simp [*, S, -det_mul, IsAccretive.det_ne_zero])
  simp [zero_pow_eq]; grind
```
