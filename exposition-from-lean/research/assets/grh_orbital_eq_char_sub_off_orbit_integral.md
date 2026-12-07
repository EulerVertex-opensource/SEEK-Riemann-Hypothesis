---
type: lemma
title: "The discrete-series orbital integral as a compact character term minus an off-orbit integral"
status: draft
source:
  kind: note
depends_on: [grh_lowest_k_type_neg, grh_integral_haar_eq_integral_open_orbit, grh_ds_coeff_eq_flensted_jensen, grh_is_hol_of_weight_weight_minors, grh_weight_minors_unitary_inv, grh_weight_minors_neg, grh_ds_coeff_of_mem_max_compact_u, grh_k_type_norm_sq_pos, grh_has_gap_neg, grh_gap_is_k_dominant_lowest_k_type, grh_gap_integral_mul_conj_weight_minors, grh_is_haar_measure_haar_u, grh_is_probability_measure_haar_u, grh_measure_preserving_haar_u, grh_ostrowski_taussky, grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_hc_param_has_gap, grh_ds_coeff, grh_compact_form, grh_off_orbit_integral, grh_weight_minors, grh_lowest_k_type, grh_haar_k, grh_haar_u, grh_is_hol_of_weight, grh_max_compact_u, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.orbital_eq_char_sub_offOrbitIntegral"
  module: "Lib.DiscreteSeries.Character.FormalDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/FormalDegree.lean"
  lines: "154-192"
  statement_hash: "63d30f4fbd0a"
  proof_hash: "13bb7bcb56c5"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon:I\to\{1,-1\}`$, let $`l:I\to\mathbb Z`$, and let $`h\in\mathbb N`$. Assume that $`l`$ is injective, that the integer $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ in $`\mathbb R`$ whenever $`\varepsilon_i\ne\varepsilon_j`$.

For a sign vector $`\eta`$, write $`J_\eta=\mathrm{diag}(\eta)`$ for the diagonal sign matrix, $`U(J_\eta)=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_\eta g=J_\eta\}`$, and $`K_\eta=U(J_\eta)\cap U(I)`$ for the maximal compact subgroup, where $`g^*`$ denotes conjugate transpose. Put $`J=J_\varepsilon`$, $`G=U(J_\varepsilon)`$, and $`C=U(I)`$. Use the [Cayley-chart measure](../definitions/grh_haar_u.md) $`d\mu_J`$ on $`G`$, written $`dg`$, and Haar probability on $`K_\eta`$ and $`C`$.

Let $`R_{\eta,i}`$ be the number of $`j\in I`$ with $`\eta_j=\eta_i`$ and $`l_j< l_i`$ minus the number with $`\eta_j=\eta_i`$ and $`l_i< l_j`$. Put $`R=R_{\mathbf 1}`$, where $`\mathbf 1`$ is the all-positive sign vector, and set $`\mu_i=\lfloor(l_i+R_i)/2\rfloor`$, $`\Lambda_\eta=\mu-R_\eta`$, and $`\beta=\Lambda_{\mathbf 1}`$.

For an integer weight $`w:I\to\mathbb Z`$, write $`m_w(M)`$ for the [weight minors](../definitions/grh_weight_minors.md) of $`M`$. At each $`t\in\mathbb Z`$, take the principal minor of $`M`$ on $`\{i\in I:w_i\ge t\}`$, dividing it by $`\det M`$ when $`t\le 0`$. Multiply the factors different from $`1`$, with the empty product equal to $`1`$ and the product defined to be $`1`$ if infinitely many factors differ from $`1`$. Complex division uses item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Set $`c_{\eta,w}=\int_{K_\eta}|m_w(k)|^2\,dk`$ and $`c=c_{\mathbf 1,\beta}`$. The compact class function on $`C`$ is

```math
\chi_\beta(D)=\frac{1}{c}\int_C m_\beta(y^{-1}Dy)\,dy.
```

For complex matrices $`a,z`$ indexed by $`I`$, define

```math
\mathcal J_\eta(a,z)=\frac{1}{c_{\eta,\Lambda_\eta}}\int_{K_\eta}
\frac{m_{\Lambda_\eta}(ak)\,\overline{m_{\Lambda_\eta}(k)}}{m_{-\mu}(k^*zk)}\,dk.
```

Put $`\lambda=l/2`$. The [coefficient](../definitions/grh_ds_coeff.md) $`\psi_\lambda`$ is defined as follows. For a matrix $`q`$, it is $`\mathcal J_\varepsilon(a,a^{-1}q)`$, where $`a_{ij}=q_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and $`a_{ij}=0`$ otherwise. The total matrix inverse has value zero on singular matrices.

Let $`\mathcal O`$ consist of the matrices $`gb`$ with $`g\in G`$ and $`b`$ invertible and satisfying $`b_{ij}=0`$ whenever $`l_j< l_i`$. Define the [off-orbit integral](../definitions/grh_off_orbit_integral.md) $`\mathrm{off}_l`$ using restricted Haar probability on $`C`$ by

```math
\mathrm{off}_l(A)=\int_{\{y\in C:y\notin\mathcal O\}}
\frac{m_{-\beta}(y^*Jy)}{m_{-\mu}(y^*Ay)}\,dy.
```

There exists $`\sigma\in\mathbb C`$ with $`|\sigma|=1`$ such that for every $`x:I\to\{z\in\mathbb C:|z|=1\}`$, if $`D=\mathrm{diag}(x)`$ and $`A=JD`$ satisfy that $`A+A^*`$ is positive definite, then

```math
\sigma\int_G\psi_\lambda(g^{-1}Dg)\,dg=c\,\chi_\beta(D)-\mathrm{off}_l(A).
```

## Proof

Write $`\Lambda=\Lambda_\varepsilon`$ and choose $`\sigma=m_{-\beta-\Lambda}(J)`$. By the formula for the weight minors of a diagonal matrix, $`m_w(J)=\prod_{i\in I}\varepsilon_i^{w_i}`$ for every integer weight $`w`$. Hence $`|\sigma|=1`$ and $`\sigma m_\Lambda(J)=m_{-\beta}(J)`$.

Fix $`x`$ for which $`A=JD`$ is accretive, and define on the general linear group

```math
F(y)=\frac{m_{-\beta}(y^*Jy)}{m_{-\mu}(y^*Ay)}.
```

The matrices $`y^*Jy`$ and $`y^*Ay`$ are invertible because $`J`$, $`A=JD`$, and $`y`$ are invertible. Put $`M=y^*Ay`$. Since $`y`$ is invertible, $`M+M^*=y^*(A+A^*)y`$ is positive definite. For each nonempty threshold set $`S=\{i:-\mu_i\ge t\}`$, put $`B=M_{S,S}`$. Then $`H=B+B^*`$ is positive definite by restriction to the coordinate subspace on $`S`$. The [Ostrowski–Taussky determinant inequality](grh_ostrowski_taussky.md) applies since $`H`$ is positive semidefinite and $`B+B^*-H=0`$. It gives $`0<|\det H|\le 2^{|S|}|\det B|`$, so $`\det B\ne0`$. The empty minor is $`1`$, and $`\det M\ne0`$ by invertibility. Thus every normalized threshold factor is nonzero, giving $`m_{-\mu}(M)\ne0`$. For either weight, choose integer bounds on its entries, which exist since $`I`$ is finite. On invertible matrices the [finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) then expresses the weight minor as an integer power of the nonzero determinant times a finite product of principal minors. Both weight minors are therefore continuous in $`y`$, and their quotient $`F`$ is continuous since its denominator never vanishes.

The gap hypothesis also holds for the all-positive parameter and [for its negative](grh_has_gap_neg.md). [For a parameter with a gap, the lowest](grh_gap_is_k_dominant_lowest_k_type.md) $`K`$-type is $`K`$-dominant; apply this to the negative all-positive parameter. By [negation of the lowest](grh_lowest_k_type_neg.md) $`K`$-type, its lowest weight is $`-\beta`$, so $`-\beta`$ is dominant for the order $`l`$ and the all-positive signs. For the denominator weight, put $`r_i=\#\{k\in I:l_k< l_i\}`$. By injectivity, exactly $`|I|-1-r_i`$ entries exceed $`l_i`$, so $`R_i=2r_i-(|I|-1)`$. If $`l_i< l_j`$, every index counted by $`r_i`$ is counted by $`r_j`$, which also counts $`i`$. Thus $`R_j\ge R_i+2`$ and $`l_j+R_j\ge l_i+R_i+3`$. Dividing by two and taking floors gives $`\mu_j>\mu_i`$, hence $`(-\mu)_j\le(-\mu)_i`$ as required for all-positive $`K`$-dominance in the order $`l`$.

For an invertible matrix $`b`$ upper triangular in the order $`l`$, its conjugate transpose $`b^*`$ is upper triangular in the order $`-l`$. The block-diagonal algebra for the all-positive signs contains every matrix. Thus for $`(w,M)=(-\beta,y^*Jy)`$ or $`(-\mu,y^*Ay)`$, the right equivariance of weight minors under upper triangular matrices and the left equivariance under opposite Borel matrices, applied on the right by $`b`$ and on the left by $`b^*`$, give

```math
m_w(b^*Mb)=\left|\prod_{i\in I}b_{ii}^{w_i}\right|^2m_w(M).
```

The two diagonal characters are complex conjugates, and each $`b_{ii}`$ is nonzero by the nonvanishing of the diagonal entries of a Borel matrix, since $`l`$ is injective. Taking the quotient of the two transformation laws and using $`\mu-\beta=R`$ gives

```math
F(yb)=\left|\prod_{i\in I}b_{ii}^{R_i}\right|^2 F(y).
```

Extend $`F`$ to a function $`\widetilde F\colon\mathrm{Mat}_{I\times I}(\mathbb C)\to\mathbb C`$ on the full matrix space by setting $`\widetilde F(y)=F(y)`$ for $`y\in\mathrm{GL}_I(\mathbb C)`$ and $`\widetilde F(y)=0`$ for singular $`y`$. Then $`\widetilde F`$ is continuous on $`\mathrm{GL}_I(\mathbb C)`$, and for every $`y\in\mathrm{GL}_I(\mathbb C)`$ and invertible upper-triangular $`b`$ in the order $`l`$, both $`y`$ and $`yb`$ are invertible so $`\widetilde F(yb)=\left|\prod_{i\in I}b_{ii}^{R_i}\right|^2\widetilde F(y)`$. This is the covariance by the squared norm of the diagonal character of $`R=2\rho_\top`$, the signed count for the always-true relation, required by [Haar integration via the compact open orbit](grh_integral_haar_eq_integral_open_orbit.md) applied to $`\widetilde F`$. Since $`G,C\subseteq\mathrm{GL}_I(\mathbb C)`$, all three integrals evaluate $`\widetilde F`$ only at invertible matrices, where $`\widetilde F=F`$. That theorem therefore gives integrability of $`F`$ on $`G`$ and

```math
\int_G F(g)\,dg=\int_C F(y)\,dy-\mathrm{off}_l(A).
```

The all-positive group in the open-orbit theorem is $`C`$. Its form is the identity, a Hermitian involution, so its volume measure is [Haar](grh_is_haar_measure_haar_u.md) and [has total mass one](grh_is_probability_measure_haar_u.md). By uniqueness it agrees with the [normalized Haar measure](../definitions/grh_haar_k.md) $`dk_{\mathbf 1}`$ under the identification $`K_{\mathbf 1}=C`$.

For $`g\in G`$, put $`q=g^{-1}Dg`$. The diagonal matrix $`D`$ belongs to $`G`$, so $`q\in G`$. Since $`g^{-1}=Jg^*J`$ and $`J^{-1}=J`$, we have $`J^{-1}q=g^*Ag`$, which is accretive. Also, $`J`$ belongs to the sign-block diagonal algebra because it commutes with itself. The [independence of the accretive splitting in the Flensted–Jensen formula](grh_ds_coeff_eq_flensted_jensen.md) therefore gives $`\psi_\lambda(q)=\mathcal J_\varepsilon(J,g^*Ag)`$. For $`k\in K_\varepsilon`$, the rule for weight minors under left multiplication by a diagonal matrix gives $`m_\Lambda(Jk)=m_\Lambda(J)m_\Lambda(k)`$. Since $`gk\in G`$, we also have $`(gk)^*J(gk)=J`$. Substituting these facts and the chosen phase into the defining integral yields

```math
\sigma\psi_\lambda(g^{-1}Dg)=\int_{K_\varepsilon}
\frac{|m_\Lambda(k)|^2}{c_{\varepsilon,\Lambda}}F(gk)\,dk.
```

The normalizer $`c_{\varepsilon,\Lambda}`$ is positive by the [positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm, and the density $`|m_\Lambda(k)|^2/c_{\varepsilon,\Lambda}`$ has integral one. Its product with $`F(g)`$ is integrable on $`K_\varepsilon\times G`$, since $`F`$ is integrable on $`G`$. The map $`(k,g)\mapsto gk`$ is continuous, and each right translation $`g\mapsto gk`$ preserves the specified measure on $`G`$ by [measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md). Indeed, $`J`$ is a Hermitian involution, $`k^*Jk=J`$, and right translation by $`k`$ is a bijection with inverse right translation by $`k^{-1}`$. Applying Fubini's theorem for a measure-preserving skew product gives integrability of the inner average as a function of $`g`$ and identifies its integral with the product integral before right translation. Integrating the density gives

```math
\sigma\int_G\psi_\lambda(g^{-1}Dg)\,dg=\int_G F(g)\,dg.
```

To compute the compact integral, put $`B_t=t^{-1}Jt`$ for $`t\in C`$. Expand $`\mathcal J_{\mathbf 1}(y^{-1}Jy,y^{-1}Ay)`$ and set $`t=yk`$ for each fixed $`k\in C`$. In the first numerator factor, $`y^{-1}Jyk=kB_t`$. In the denominator, $`k^*y^{-1}Ayk=t^{-1}At`$. The integrand on $`C\times C`$ is continuous because the numerator matrix arguments are invertible and the denominator is a weighted minor of an accretive matrix. Thus it is integrable on the compact product. Haar right invariance, Fubini's theorem, and $`c>0`$ by the [positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm give

```math
\int_C\mathcal J_{\mathbf 1}(y^{-1}Jy,y^{-1}Ay)\,dy
=\frac{1}{c}\int_C
\frac{\displaystyle\int_C m_\beta(kB_t)\,\overline{m_\beta(k)}\,dk}{m_{-\mu}(t^{-1}At)}\,dt.
```

For fixed $`t`$, substitute $`u=k^{-1}`$ in the inner integral. Inversion preserves Haar probability on $`C`$, and [negating the weight](grh_weight_minors_neg.md) rewrites the integrand as $`m_{-\beta}(B_t^{-1}u)\,\overline{m_{-\beta}(u)}`$. The function $`u\mapsto m_{-\beta}(B_t^{-1}u)`$ is continuous by continuity of weight minors. It is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`-\beta`$ for the order $`l`$ and all-positive signs, by the [holomorphic extension of left-translated products of weight minors](grh_is_hol_of_weight_weight_minors.md) with a singleton index, using the dominance proved above and the invertibility of $`B_t`$. The [averaging identity for functions holomorphic of a given weight](grh_gap_integral_mul_conj_weight_minors.md) evaluates the inner integral as $`c_{\mathbf 1,-\beta}m_{-\beta}(B_t^{-1})`$. Again by [negating the weight](grh_weight_minors_neg.md) and invariance under inversion, $`c_{\mathbf 1,-\beta}=c`$. Since $`B_t^2=1`$, we have $`B_t^{-1}=B_t`$. After cancellation the integrand is $`F(t)`$, so

```math
\int_C F(y)\,dy=\int_C\mathcal J_{\mathbf 1}(y^{-1}Jy,y^{-1}Ay)\,dy.
```

For each $`y\in C`$, take $`a=y^{-1}Jy`$ and $`q=y^{-1}Dy`$. In the all-positive case the block-diagonal algebra contains $`a`$, and $`a^{-1}q=y^{-1}Ay`$ is accretive by congruence. The compact instance of the [independence of the accretive splitting](grh_ds_coeff_eq_flensted_jensen.md) identifies the last integrand with the coefficient for the compact parameter at $`q`$. Since $`q\in K_{\mathbf 1}`$, the [formula for the coefficient on the maximal compact subgroup](grh_ds_coeff_of_mem_max_compact_u.md) identifies that coefficient with $`m_\beta(y^{-1}Dy)`$. Its integral is $`c\,\chi_\beta(D)`$ by definition. Combining the integral identities proves the formula. The phase was chosen independently of $`x`$, so it works for every torus point satisfying the accretivity hypothesis.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/FormalDegree.lean#L154-L192)

```lean
/-- For λ of gap h some σ, |σ| = 1, has σ∫_G ψ_λ(g⁻¹xg)dg = cχ(x) − `Orbital.offOrbitIntegral`(Jx)
for all torus points x with Jx accretive; J = diag ε, χ = `HCParam.kTypeChar` of λ−ρ for U(n), c =
∫_{U(n)}|m_{λ−ρ}|². -/
lemma Orbital.orbital_eq_char_sub_offOrbitIntegral (hg : l.HasGap h) : ∃ σ, ‖σ‖ = 1 ∧
  ∀ x, let A := signMatrix ε * diagTorus ε x; A.IsAccretive → σ * ∫ g,
    l.dsCoeff (g⁻¹ * diagTorus ε x * g :) = l.compactForm.lowestKType.kTypeNormSq *
    l.compactForm.lowestKType.kTypeChar (diagTorusK x) - offOrbitIntegral l A :=
  have K := by simpa [lowestKType_neg hg.signs_one] using hg.signs_one.neg.isKDominant_lowestKType
  ⟨weightMinors (-l.compactForm.lowestKType - l.lowestKType)
    (signMatrix ε), by simp [signMatrix], by
  intro x A hA
  have ⟨i, O⟩ := integral_haar_eq_integral_openOrbit hg.1 ε (F := fun y ↦ weightMinors
    (-l.compactForm.lowestKType) (yᴴ * signMatrix ε * y) / weightMinors (-paramAddRho l) (yᴴ
    * A * y)) (fun y b hb ↦ by simp [← mul_assoc _ y.1, mul_assoc bᴴ, hb.2, hb.diag_ne_zero hg.1,
    lowestKType, twoRho, *, IsKDominant.weightMinors_oppBorel_mul (ε := 1) hg.1,
    IsKDominant.weightMinors_mul_borel (ε := 1) hg.1, hg.isKDominant_neg_paramAddRho, diagChar,
    field,
    show IsBorelMatrix (-l) bᴴ by simp_all [IsBorelMatrix, BlockTriangular], ↓← conj_mul']) ?_
  rw [← ((maxCompactU 1).subtype.measurePreserving (by fun_prop) (μ := haarK 1) (fun _ ↦ by
    simp [mem_maxCompactU]) (by simp)).hasLaw.integral_comp (integrable_of_compactSpace ?_).1] at O
  erw [← integral_const_mul, ContinuousMap.coe_mk, congrArg (integral _) (funext fun y :
    @maxCompactU n _ 1 ↦ (?_ : _ = l.compactForm.flenstedJensen (y⁻¹ * (signMatrix ε)⁻¹ * y)
    (y⁻¹ * A * y))), integral_div, integral_integral
    (integrable_of_compactSpace ?_), ← (((measurePreserving_mul_prod_inv ..).comp
    Measure.measurePreserving_swap).fubini (integrable_of_compactSpace ?_)).2]
  any_goals fun_prop (disch := simp (disch := simp [*]) [maxCompactU.coe_inv])
  convert! (integral_skew_product (map_mul_right_eq_self _ ·.1) (integrable_of_compactSpace (ν :=
    haarK ε) (f := (ofReal <| ‖weightMinors l.lowestKType ·‖ ^ 2 /
    l.lowestKType.kTypeNormSq)).mul_prod i)).2 with _ g
  rw [dsCoeff_eq_flenstedJensen hg (mem_blockDiagAlg_iff_commute.2 rfl), flenstedJensen,
    ← integral_div, ← integral_const_mul]; congr with k
  simp [↓mem_U.1 (g * k).2, U.inv_mat, ↓A, mul_assoc, signMatrix, field, mul_conj']
  simpa [mul_assoc, U.inv_mat, A] using hA.conjTranspose_mul_mul (k := g)
  have H a h :=
    (isHolOfWeight_weightMinors hg.1 a⁻¹ (fun _ ↦ K) h).integral_mul_conj_weightMinors hg.1
  simp_all [-ofReal_pow, integral_complex_ofReal, offOrbitIntegral, weightMinors_unitary_inv,
    kTypeNormSq, mul_assoc,
    ↓← maxCompactU.coe_inv, weightMinors_neg, mul_div_cancel₀, ← mul_div (ofReal _), ne_of_gt]
  rw [← dsCoeff_of_mem_maxCompactU hg.signs_one, dsCoeff_eq_flenstedJensen
    hg.signs_one] <;> congr 1 <;> simp [A, diagTorus, mul_assoc, mem_maxCompactU,
    maxCompactU.coe_inv]
  simpa [A, diagTorus, mul_assoc, maxCompactU.coe_inv] using hA.conjTranspose_mul_mul (k := y)⟩
```
