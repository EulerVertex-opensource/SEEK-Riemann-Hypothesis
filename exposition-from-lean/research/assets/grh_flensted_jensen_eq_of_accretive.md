---
type: lemma
title: "Flensted–Jensen invariance under accretive block-diagonal factorizations"
status: draft
source:
  kind: note
depends_on: [grh_weight_minors_neg, grh_fderiv_eq_on_block_diag_alg, grh_fderiv_eq_of_borel_equivariant, grh_conj_weight_minors, grh_ostrowski_taussky, grh_weight_minors_eq_det_zpow_mul_prod, grh_gap_is_k_dominant_lowest_k_type, grh_two_mul_param_add_rho, grh_is_hol_of_weight_weight_minors, grh_weight_minors_transpose]
uses_definitions: [grh_haar_k, grh_weight_minors, grh_hc_param_has_gap, grh_lowest_k_type, grh_flensted_jensen, grh_is_k_dominant, grh_max_compact_u, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flenstedJensen_eq_of_accretive"
  module: "Lib.DiscreteSeries.FlenstedJensen.FlenstedJensenInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean"
  lines: "67-116"
  statement_hash: "b51a495fcddb"
  proof_hash: "dc6c053df290"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon:I\to\{1,-1\}`$, let $`l:I\to\mathbb Z`$, put $`\lambda=l/2`$, and let $`h\in\mathbb R`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$, that is, that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$.

Let $`\mathfrak k_{\varepsilon,\mathbb C}\subseteq M_I(\mathbb C)`$ be the block-diagonal algebra of matrices whose $`(i,j)`$ entry is zero whenever $`\varepsilon_i\ne\varepsilon_j`$. A matrix $`Z`$ is accretive if $`Z+Z^*`$ is positive definite, where $`Z^*`$ is the conjugate transpose. Matrix inversion takes the value zero on singular matrices.

For any $`g,a,b\in M_I(\mathbb C)`$ satisfying $`a\in \mathfrak k_{\varepsilon,\mathbb C}`$, $`a^{-1}g`$ accretive, $`b\in \mathfrak k_{\varepsilon,\mathbb C}`$, and $`b^{-1}g`$ accretive, one has

```math
\mathrm{FJ}_\lambda(b,b^{-1}g)=\mathrm{FJ}_\lambda(a,a^{-1}g).
```

Here $`K_\varepsilon`$ is the maximal compact subgroup, the group of unitary matrices in $`\mathfrak k_{\varepsilon,\mathbb C}`$, with [Haar probability measure](../definitions/grh_haar_k.md) $`dk_\varepsilon`$. For a relation $`r`$ on $`I`$, let $`2\rho_r`$ be the signed count

```math
2\rho_r(i)=\#\{j:r(i,j),\ l_j< l_i\}-\#\{j:r(i,j),\ l_i< l_j\}.
```

Write $`\top`$ for the unrestricted relation and $`r_\varepsilon`$ for the relation $`\varepsilon_i=\varepsilon_j`$. Define the shifted parameter $`(\lambda+\rho)_i=\left\lfloor(l_i+2\rho_\top(i))/2\right\rfloor`$ and the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda_i=(\lambda+\rho)_i-2\rho_{r_\varepsilon}(i)`$. For an integer weight $`w:I\to\mathbb Z`$, let $`m_w`$ be the [weight-minor function](../definitions/grh_weight_minors.md)

```math
m_w(M)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}
\frac{\det M[\{i:w_i\ge t\},\{i:w_i\ge t\}]}{\begin{cases}\det M,&t\le0,\\1,&t>0.\end{cases}}
```

The product is over the factors different from $`1`$ when there are finitely many, and takes the value $`1`$ otherwise. The empty determinant is $`1`$, and complex division by zero is zero. With these conventions the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) is

```math
\mathrm{FJ}_\lambda(A,Z)=\frac{1}{c_\Lambda}\int_{K_\varepsilon}
\frac{m_\Lambda(Ak)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*Zk)}\,dk_\varepsilon,
\qquad c_\Lambda=\int_{K_\varepsilon} |m_\Lambda(k)|^2\,dk_\varepsilon.
```

Division and the Bochner integrals use items 2 and 16, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

An accretive matrix $`Z`$ is invertible, since a nonzero vector in its kernel would give a zero quadratic form for $`Z+Z^*`$. Its inverse is accretive because $`(Z^{-1})^*(Z+Z^*)Z^{-1}=Z^{-1}+(Z^{-1})^*`$. Thus the hypotheses on $`a^{-1}g`$ and $`b^{-1}g`$ imply that $`g,a,b`$ are invertible and that $`g^{-1}a`$ and $`g^{-1}b`$ are accretive. This is the invertibility and accretivity of the inverse product.

Consider the set $`\Omega=\{A\in \mathfrak k_{\varepsilon,\mathbb C}:g^{-1}A\text{ is accretive}\}`$. It contains $`a`$ and $`b`$ and is convex over $`\mathbb R`$, since $`A\mapsto g^{-1}A+(g^{-1}A)^*`$ is real linear and the positive definite cone is convex. Every $`A\in\Omega`$ is invertible. For $`A\in\Omega`$ and $`k\in K_\varepsilon`$, set

```math
\Phi(A,k)=\frac{m_\Lambda(Ak)m_\Lambda(k^{-1})}{m_{\lambda+\rho}(k^{-1}g^{-1}Ak)},
\qquad F(A)=\int_{K_\varepsilon}\Phi(A,k)\,dk_\varepsilon.
```

Put $`Z=k^{-1}g^{-1}Ak`$. Since $`k^{-1}=k^*`$, the quadratic form of $`Z+Z^*`$ on $`v\ne0`$ is that of $`g^{-1}A+(g^{-1}A)^*`$ on $`kv\ne0`$, so $`Z`$ is accretive. For each integer $`t`$, let $`S_t=\{i:(\lambda+\rho)_i\ge t\}`$ and let $`C=Z[S_t,S_t]`$. If $`S_t`$ is nonempty, extending a nonzero vector on $`S_t`$ by zero identifies its quadratic form for $`C+C^*`$ with that for $`Z+Z^*`$. Thus $`C+C^*`$ is positive definite. In particular $`\det C\ne0`$ by the preceding kernel argument, as also follows from the [Ostrowski–Taussky determinant inequality](grh_ostrowski_taussky.md) with $`H=C+C^*`$. Both $`H`$ and $`C+C^*-H=0`$ are positive semidefinite, so $`0<\det H\le 2^{|S_t|}|\det C|`$. If $`S_t`$ is empty, $`\det C=1`$. The full determinant $`\det Z`$ is nonzero by accretivity, so every normalized factor is nonzero. For sufficiently negative $`t`$ the factor is $`\det Z/\det Z=1`$, and for sufficiently positive $`t`$ it is $`1/1`$. Hence the denominator $`m_{\lambda+\rho}(Z)`$ is a finite product of nonzero factors. Since $`k^*=k^{-1}`$, [complex conjugation of the weight minors](grh_conj_weight_minors.md) gives $`\overline{m_\Lambda(k)}=m_\Lambda(k^{-1})`$. The inverse of $`k^*A^{-1}gk`$ is $`k^{-1}g^{-1}Ak`$, so [negation of the weight in the weight minors](grh_weight_minors_neg.md) identifies the original denominator with $`m_{\lambda+\rho}(k^{-1}g^{-1}Ak)`$. Consequently $`\mathrm{FJ}_\lambda(A,A^{-1}g)=F(A)/c_\Lambda`$. It suffices to show that $`F`$ is constant on $`\Omega`$.

The formula for $`\Phi(A,y)`$ is jointly complex analytic in the two matrix variables near each $`(A,k)`$ with $`A\in\Omega`$ and $`k\in K_\varepsilon`$. All the arguments of the weighted minors there are invertible, the denominator is nonzero, inversion is analytic at invertible matrices, and the [finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) gives analyticity there. Indeed, the weight is bounded on the finite index set, the principal minors are polynomials, and the integer power of the full determinant is analytic wherever that determinant is nonzero. We will use the following consequence of joint analyticity along a compact parameter family and the strong integral of point evaluations. When a matrix-parameter integrand is jointly analytic near every pair consisting of the base parameter and a point of $`K_\varepsilon`$, it defines, locally at the base parameter, an analytic map into $`C(K_\varepsilon,\mathbb C)`$. Evaluation at $`k`$ and integration over $`K_\varepsilon`$ are bounded linear maps on this space, with integration bounded by the supremum norm because $`dk_\varepsilon`$ has mass one. Composing the derivative with these maps gives the pointwise derivative and its integral. In particular, for fixed $`A\in\Omega`$, let $`D_k`$ be the derivative of $`A'\mapsto\Phi(A',k)`$ at $`A`$. Then $`dF_A(X)=\int_{K_\varepsilon} D_k(X)\,dk_\varepsilon`$.

To check dominance for the order $`-l`$, take $`i,j`$ with $`l_i< l_j`$. Let $`R`$ be the number of indices $`k`$ with $`l_i< l_k\le l_j`$, the difference of the ranks of $`j`$ and $`i`$ in increasing order of $`l`$. The unrestricted signed count increases by $`2R`$, since the number of smaller entries increases by $`R`$ and the number of larger entries decreases by $`R`$. As $`l`$ has gap $`h`$, [exact division by two in the rho shift](grh_two_mul_param_add_rho.md) gives $`(\lambda+\rho)_j-(\lambda+\rho)_i=(l_j-l_i)/2+R>0`$. Now suppose $`\varepsilon_i=\varepsilon_j`$, and let $`S`$ count the indices among those $`R`$ with sign $`\varepsilon_i`$. The same-sign signed count increases by $`2S`$ by the same rank calculation. Thus

```math
\Lambda_j-\Lambda_i=\frac{l_j-l_i}{2}+R-2S.
```

The gap hypothesis makes the entries of $`l`$ distinct and of common parity, so each of the $`R`$ successive rank steps from $`l_i`$ to $`l_j`$ increases the value by at least two. Hence $`(l_j-l_i)/2\ge R`$, and $`S\le R`$ gives $`\Lambda_j-\Lambda_i\ge 2(R-S)\ge0`$. This proves the [dominance of the lowest](grh_gap_is_k_dominant_lowest_k_type.md) $`K`$-type. Both weights therefore satisfy the required inequality for the injective order $`-l`$. Let $`M`$ be invertible and let $`B\in\mathfrak k_{\varepsilon,\mathbb C}`$ be invertible and upper triangular for $`-l`$, so $`B_{ij}=0`$ whenever $`(-l)_j<(-l)_i`$. For either weight $`w`$, a threshold set $`S_t=\{i:w_i\ge t\}`$ is an initial segment within each sign block in the order $`-l`$, by the dominance just proved. The [threshold-minor calculation for right multiplication](grh_is_hol_of_weight_weight_minors.md) therefore applies. Indeed, block diagonality and triangularity give $`B[S_t^c,S_t]=0`$, so $`(MB)[S_t,S_t]=M[S_t,S_t]B[S_t,S_t]`$. The determinant of the restricted triangular matrix is $`\prod_{i\in S_t}B_{ii}`$. The full determinant contributes $`\prod_i B_{ii}`$ to the normalization at each $`t\le0`$. Since every $`B_{ii}`$ is nonzero, the resulting multiplier is $`\mathrm{diag}(B)^w=\prod_i B_{ii}^{w_i}`$, with exponent $`\sum_{t\in\mathbb Z}(\mathbf 1_{w_i\ge t}-\mathbf 1_{0\ge t})=w_i`$ at index $`i`$. Thus $`m_w(MB)=m_w(M)\mathrm{diag}(B)^w`$.

If $`B`$ is instead upper triangular for $`l`$, then $`B^{\mathsf T}`$ is invertible, block diagonal and upper triangular for $`-l`$, with the same diagonal as $`B`$. Applying the right identity to $`M^{\mathsf T}B^{\mathsf T}`$ and using [invariance of the weight minors under transposition](grh_weight_minors_transpose.md) gives $`m_w(BM)=\mathrm{diag}(B)^w m_w(M)`$.

Fix $`A\in\Omega`$ and $`X\in \mathfrak k_{\varepsilon,\mathbb C}`$. For each $`k\in K_\varepsilon`$, write $`Y_k=(Ak)^{-1}Xk`$ and $`C_k(B)=AkBk^{-1}`$. Then $`Y_k\in \mathfrak k_{\varepsilon,\mathbb C}`$ because $`\mathfrak k_{\varepsilon,\mathbb C}`$ is closed under products and inversion of its invertible elements. Denote the matrix units by $`E_{ij}`$ and put $`w=\Lambda-(\lambda+\rho)`$. For $`\varepsilon_i=\varepsilon_j`$ and $`l_j\le l_i`$, the matrix $`B(t)=1+tE_{ij}`$ is in $`\mathfrak k_{\varepsilon,\mathbb C}`$, upper triangular for $`-l`$, and invertible for small complex $`t`$. The right multiplication formula applied to $`Ak`$ and $`k^{-1}g^{-1}Ak`$ gives

```math
\Phi(C_k(B(t)),k)=\mathrm{diag}(B(t))^{w}\Phi(A,k).
```

For every invertible sign-block matrix $`B`$ upper triangular for $`-l`$ with $`C_k(B)`$ near $`A`$, the same two right multiplication identities give $`\Phi(C_k(B),k)=\mathrm{diag}(B)^w\Phi(A,k)`$. In this neighborhood the denominator is nonzero, and the diagonal entries of $`B`$ are nonzero by triangularity and invertibility, so the quotient of the two characters has weight $`w`$. Since $`C_k(1+tE_{ij})=A+tC_k(E_{ij})`$, the [directional derivative from local Borel equivariance](grh_fderiv_eq_of_borel_equivariant.md) gives $`D_k(C_k(E_{ij}))=0`$ for $`i\ne j`$ and $`D_k(C_k(E_{ii}))=w_i\Phi(A,k)`$.

It remains to compute the integrated contribution of the pairs in $`S=\{(i,j):\varepsilon_i=\varepsilon_j,\ l_i< l_j\}`$. For each such pair define

```math
P_{ij}(y)=\Phi(A,y)\big[(Ay)^{-1}Xy\big]_{ij},
\qquad G_{ij}(T)=\int_{K_\varepsilon} P_{ij}(kT)\,dk_\varepsilon.
```

The same analyticity argument applies to $`G_{ij}`$ at the identity, using the joint analyticity of $`(T,y)\mapsto P_{ij}(yT)`$ at $`(1,k)`$ for every $`k\in K_\varepsilon`$. If $`H\in \mathfrak k_{\varepsilon,\mathbb C}`$ satisfies $`H^*=-H`$, then $`\exp(tH)`$ is block diagonal and unitary for real $`t`$. Right invariance of Haar measure gives $`G_{ij}(\exp(tH))=G_{ij}(1)`$. Differentiation at $`t=0`$ yields $`d(G_{ij})_1(H)=0`$. The skew-Hermitian matrices in $`\mathfrak k_{\varepsilon,\mathbb C}`$ span $`\mathfrak k_{\varepsilon,\mathbb C}`$ over $`\mathbb C`$, since any $`W\in \mathfrak k_{\varepsilon,\mathbb C}`$ decomposes as $`(W-W^*)/2+i(W+W^*)/(2i)`$ with both summands before multiplication by their respective scalar coefficients skew-Hermitian. As $`d(G_{ij})_1`$ is complex linear, it vanishes on $`\mathfrak k_{\varepsilon,\mathbb C}`$, in particular on $`E_{ij}`$.

For $`(i,j)\in S`$ put $`Q(t)=1+tE_{ij}`$. Since $`i\ne j`$, its inverse is $`1-tE_{ij}`$. This inverse is block diagonal and upper triangular for $`l`$, with all diagonal entries equal to $`1`$. In $`\Phi(A,kQ(t))`$, the first minor has argument $`AkQ(t)`$. The other two have arguments $`Q(t)^{-1}k^{-1}`$ and $`Q(t)^{-1}(k^{-1}g^{-1}Ak)Q(t)`$. The left multiplication formula for $`Q(t)^{-1}`$ removes that factor from both minors, so near zero

```math
\Phi(A,kQ(t))=\Phi(C_k(Q(t)),k).
```

Also $`(AkQ(t))^{-1}XkQ(t)=Q(t)^{-1}Y_kQ(t)`$. Its $`(i,j)`$ entry is $`(Y_k)_{ij}+t((Y_k)_{ii}-(Y_k)_{jj})-t^2(Y_k)_{ji}`$ by multiplication of the two elementary matrices. The product rule therefore gives

```math
\left.\frac{d}{dt}P_{ij}(kQ(t))\right|_{t=0}
=(Y_k)_{ij}D_k(C_k(E_{ij}))
+\big((Y_k)_{ii}-(Y_k)_{jj}\big)\Phi(A,k).
```

The integral of this expression is $`d(G_{ij})_1(E_{ij})=0`$. This supplies the integrated contribution of every pair in $`S`$.

Now $`X=C_k(Y_k)=\sum_{i,j}(Y_k)_{ij}C_k(E_{ij})`$. The cross-block coefficients are zero. Using the pointwise triangular derivative formula for the diagonal and the other same-block pairs, and the integrated formula for $`S`$, yields

```math
dF_A(X)=\int_{K_\varepsilon}\Phi(A,k)\left[
\sum_i w_i(Y_k)_{ii}-\sum_{(i,j)\in S}\big((Y_k)_{ii}-(Y_k)_{jj}\big)
\right]dk.
```

The coefficient of $`(Y_k)_{ii}`$ in the sum over $`S`$ is the number of same-sign indices with larger $`l`$-value minus the number with smaller $`l`$-value. This is $`-2\rho_{r_\varepsilon}(i)=w_i`$. Thus the bracket vanishes for every $`k`$, and $`dF_A(X)=0`$ for every $`A\in\Omega`$ and $`X\in \mathfrak k_{\varepsilon,\mathbb C}`$.

The segment $`A(t)=(1-t)a+tb`$, $`0\le t\le1`$, lies in $`\Omega`$. The function $`F(A(t))`$ is continuous on the closed segment and has derivative $`dF_{A(t)}(b-a)=0`$ in its interior. Applying the real mean-value theorem to its real and imaginary parts gives $`F(b)=F(a)`$. Dividing both values by the common normalization $`c_\Lambda`$ gives the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean#L67-L116)

```lean
/-- Let l be a parameter of some gap (hypothesis `hg`), a and b block diagonal for ε with a⁻¹g and
b⁻¹g of positive definite hermitian part. Then Ξ(b, b⁻¹g) = Ξ(a, a⁻¹g), Ξ = `flenstedJensen` (for
any matrix g). -/
lemma flenstedJensen_eq_of_accretive {g a b} (ha : a ∈ blockDiagAlg ε) (h1 :
  (a⁻¹ * g).IsAccretive) (hb : b ∈ blockDiagAlg ε) (h2 : (b⁻¹ * g).IsAccretive) :
  l.flenstedJensen b (b⁻¹ * g) = l.flenstedJensen a (a⁻¹ * g) := by
  have x s (F : Matrix n n ℂ → _ → ℂ) (h : ∀ k : maxCompactU ε, AnalyticAt ℂ F.uncurry (s,
    k.1.1.1) := by fun_prop (disch := simp [*, maxCompactU.coe_inv])) : ∃ d, HasFDerivAt (∫ k,
    F · k ∂haarK ε) (strongIntegral (haarK ε) (evalCLM ℂ) ∘L d) s ∧ ∀ k, HasFDerivAt (F · k.1)
    (evalCLM ℂ k ∘L d) s := have ⟨_, ⟨_, h⟩, e⟩ := IsAnalyticFamily.of_analyticAt (by fun_prop) _ h
    ⟨_, by constructor <;> intros <;> exact ((ContinuousLinearMap.hasFDerivAt _).comp _
      h.hasFDerivAt).congr_of_eventuallyEq (e.mono (by simp_all [strongIntegral_eval]))⟩
  obtain ⟨H, I, _, _, h1, h2⟩ := @IsAccretive.det_ne_zero_and_inv_mul (k := g), hg.neg.1,
    hg.isKDominant_lowestKType, (by simp_all [IsKDominant, hg.paramAddRho_lt_iff] :
    IsKDominant ε (-l) (paramAddRho l)), h1.det_ne_zero_and_inv_mul, h2.det_ne_zero_and_inv_mul
  let Φ a y := weightMinors l.lowestKType (a * y) * weightMinors l.lowestKType y⁻¹ / weightMinors
    (paramAddRho l) (y⁻¹ * (g⁻¹ * a) * y)
  simp [flenstedJensen, weightMinors_neg, *, ← maxCompactU.coe_inv, ← mul_assoc _ (_ * _)]; congr 1
  refine (LipschitzOnWith.zero_iff _).1 ((convex_iff_forall_pos.2 fun _ x _ y _ _ a b _ ↦ by
    simpa [IsAccretive, mul_add, add_add_add_comm] using! (x.smul a).add (y.smul b) :
    Convex ℝ {a : blockDiagAlg ε |
    (g⁻¹ * a).IsAccretive}).lipschitzOnWith_of_nnnorm_hasFDerivWithin_le (f' := 0) (fun a (h :
    IsAccretive _) ↦ (x a.1 Φ).elim fun d ⟨f, e⟩ ↦ (f.comp_hasFDerivWithinAt a (blockDiagAlg
    ε).toSubmodule.subtypeL.hasFDerivWithinAt).congr_fderiv ?_) (by simp)) ⟨_, hb⟩ h2.2 ⟨_, ha⟩ h1.2
  ext ⟨X, m⟩; let s : Finset _ := {(i, j) | ε i = ε j ∧ l i < l j}
  let P := fun (i, j) y ↦ Φ a y * (entryLinearMap ℂ ℂ i j).toContinuousLinearMap ((a * y)⁻¹ * X * y)
  choose D G E using (x 1 fun x y ↦ P · (y * x))
  simp; erw [(_ : d X = ∑ p ∈ s, D p (single p.1 p.2 1)), map_sum, sum_eq_zero fun p o ↦
    fderiv_eq_on_blockDiagAlg (G p) 0 (fun _ h ↦ funext (integral_mul_right_eq_self
    (μ := haarK ε) (P p ·) ⟨_, h ·⟩) ▸ deriv_const ..) (by simp; grind)]
  ext k; simp; have y := mem_blockDiagAlg.1 (mul_mem (mul_mem (blockDiagAlg.inv_mem
    (mul_mem a.2 (mem_maxCompactU.1 k.2))) m) (mem_maxCompactU.1 k.2)); set Y := _ * X * _
  let c := LinearMap.mulLeftRight ℂ (a.1 * k, k⁻¹)
  have h4 i j (o : (i, j) ∈ s) := ((E (i, j) k).hasLineDerivAt (single i j 1)).unique
    (((((hasDerivAt_id 0).mul ((hasDerivAt_mul_const (Y j i)).const_sub (Y i i - Y j j))).add_const
    (Y i j)).mul ((e k).hasLineDerivAt (c (single i j 1)))).congr_of_eventuallyEq (
    .of_forall fun t ↦ by
    have ⟨q, _⟩ : (1 + single i j t) * (1 - single i j t) = 1 ∧ ∀ x, ¬(i = x ∧ j = x) := by
      simp [mul_sub, (by grind : j ≠ i)]
    simp +zetaDelta [mul_assoc, *, det_ne_zero_of_right_inverse q, inv_eq_right_inv q,
      IsKDominant.weightMinors_oppBorel_mul
      (ε := ε) I _ _ (by simp; grind) ⟨by simp; grind, det_ne_zero_of_left_inverse q⟩]
    simp [mul_add, sub_mul]; simp [← mul_assoc, ← mul_smul_comm]; ring))
  rw [sum_congr rfl (h4 ·.1 _), (by simp +zetaDelta [mul_assoc, *, ← matrix_eq_sum_single] : X =
    c (∑ ⟨i, j⟩ : n × n, Y i j • single i j 1)), map_sum, map_sum, ContinuousMap.sum_apply,
    ← s.sum_compl_add_sum]
  simp +contextual [sub_mul, -smul_single, s, sum_filter, ↓not_and_or, ite_or, by
    simpa using fun i j (o : l j ≤ l i) q ↦
      fderiv_eq_of_borel_equivariant ε (w := l.lowestKType - paramAddRho l) (v := c (single i j 1))
      (e k) o q c (by simp +contextual +zetaDelta [← mul_assoc, zpow_sub₀,
      IsBorelMatrix.diag_ne_zero I, *, field, IsKDominant.weightMinors_mul_borel (ε := ε) I])
      (by simp [c, ↓map_add, ↓map_smul]), y, lowestKType, mul_sub]
  nth_rw 3 [sum_comm]; simp [sum_ite, eq_comm, mul_left_comm (Y ..)]
```
