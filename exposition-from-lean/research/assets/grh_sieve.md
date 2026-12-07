---
type: lemma
title: "A one-sided sieve bound for products of Bessel kernels"
status: draft
source:
  kind: note
depends_on: [grh_sum_frequencies_le, grh_one_sided_poisson, grh_sieve_system_pi, grh_root_discr_pos, grh_volud4_eq]
uses_definitions: [grh_weil_data, grh_sieve_system, grh_unit_or_one, grh_filling_g, grh_char_on_places, grh_fin_head_weight, grh_frequency_gain, grh_frame_scale_sq, grh_pad_tuple, grh_volud4, grh_bessel_degree, grh_damped_power, grh_rat_point, grh_filling_kappa, grh_denom_index, grh_filling_is_admissible, grh_band_const, grh_head_weight, grh_shape_2, grh_filling_2, grh_gen_index_2, grh_has_band_limits, grh_num_inf_places, grh_star_stable, grh_loc_prod_2, grh_uniformizer_2, grh_formalization_conventions, grh_rat_to_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sieve"
  module: "New.Filling.GlobalSieve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalSieve.lean"
  lines: "172-213"
  statement_hash: "006395706970"
  proof_hash: "7cde79935c61"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Fix a [shape](../definitions/grh_shape_2.md) $`\mathfrak s`$ with $`\rho`$ hyperbolic planes and a finite index set of cardinality $`k`$ with a distinguished element. Put $`n=\rho+1`$ and $`f=|V_E^\infty|`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$ and assume that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md). Write $`b`$ for the scale of $`S`$, $`N`$ for its level, $`g=g_0g_1`$ for the [product of the two level primes](../definitions/grh_filling_g.md), and $`J_v`$ and $`d_v`$ for the band-limit family and positive degree of its Bessel system at $`v`$. Set

```math
D=\prod_v d_v,\qquad V=\frac{2^{r_2(E)}}{\sqrt{|\mathrm{disc}(E)|}},\qquad \kappa_v=\mathrm{Re}\frac{g\Phi_v(\varpi)}{2\pi\mathrm i},\qquad L_{v,a}=\frac{\kappa_v^{2\max(\rho-a,0)}}{N}\quad(a\in\mathbb N).
```

Here $`\varpi`$ is the different generator of $`S`$, so that $`\kappa_v`$ is the [real frame parameter](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$. The [squared frame scale](../definitions/grh_frame_scale_sq.md) satisfies $`L_{v,a}=\lambda_v(e_a)^2`$ for $`a<\rho`$ and $`L_{v,\rho}=\lambda_v(z)^2=1/N`$ for the last frame vector $`z`$. For $`a>\rho`$ the exponent is zero, so the scalar is still $`1/N`$ beyond the last frame vector. Here $`V=\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ is the [volume constant](../definitions/grh_volud4.md), and $`D=\deg S`$ is the [global Bessel degree](../definitions/grh_bessel_degree.md).

Let $`T`$ be a finite set of finite places. Let $`A\subset E^\times`$ be finite and assume that for every $`t\in A`$, both $`t`$ and $`t^{-1}`$ are integral at every finite place outside $`T`$. Assume also that $`g^{-1}\in E`$ is integral outside $`T`$. Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ and suppose $`T`$ is stable under complex conjugation.

Write $`C=\prod_{w\in T} E_w`$, let $`O=\prod_{w\in T}\mathcal O_w`$, and give $`C`$ its additive Haar measure with $`O`$ of volume one. Write $`\iota_T:E\to C`$ for the diagonal map and $`\iota_T^\times`$ for its induced map on units. For an element $`z`$ of a ring, let $`u(z)=\mathrm{unit}(z)`$ be the [unit lift](../definitions/grh_unit_or_one.md): $`z`$ viewed as a unit if it is invertible, and the unit $`1`$ otherwise. On $`C`$ set $`\theta(x)=\iota_T(g^{-1})x^{-1}`$ for $`x\in C^\times`$ and $`\psi=\psi_{S,T}`$, the [pullback of the self-dual character](../definitions/grh_char_on_places.md): the finite adelic character $`z\mapsto\psi_f(-z/\varpi)`$ evaluated after extension by zero outside $`T`$. For $`\xi\in C^\times`$ let the [generalised index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_C(\xi)`$ be the reciprocal of the factor by which multiplication by $`\xi`$ scales additive Haar measure, and set $`\mathrm{ind}_C(\xi)=0`$ for nonunits. Write $`d_O(\xi)=[O:\{z\in O:\xi z\in O\}]`$ for the [additive denominator index](../definitions/grh_denom_index.md). For a sequence $`p`$ of units put $`P_j(p)=\prod_{a=0}^{j-1}p(a)`$ and define the [finite head weight](../definitions/grh_fin_head_weight.md) and the [frequency gain](../definitions/grh_frequency_gain.md)

```math
\Lambda^{\mathrm{fin}}_{n^6}(i,p)=\prod_{j=1}^i
\begin{cases}
(\sqrt{\mathrm{ind}_C(P_j(p))})^{n^6},&P_j(p)\in O,\\
0,&P_j(p)\notin O,
\end{cases}
\qquad
\beta_{S,T}(\xi)=\frac{(\sqrt{\mathrm{ind}_C(\xi)})^{\max(k-n^7,0)}}{d_O(\xi)^6}\,b^{n^9 f}.
```

The power with exponent zero has value $`1`$. Field inverses, division and natural-number subtraction use items 1, 2 and 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Let $`J'`$ be a family of complex kernels on pairs of sequences in $`C^\times`$, indexed by $`i\in\mathbb N`$. Let $`e\in\mathbb R`$ and let $`U\subset E^\times`$ be finite. Assume that $`(u,\theta,\rho,J',\psi,e,\Lambda^{\mathrm{fin}}_{n^6},\beta_{S,T})`$ is a [sieve system](../definitions/grh_sieve_system.md) and that $`U\subseteq A`$. Explicitly, the system requires $`\psi(0)=1`$. For every $`i\le\rho`$, sequences $`p,q`$ and $`\xi\in C`$, the function

```math
c\longmapsto \psi(\xi c)J'_{i+1}\bigl(p[i\leftarrow u(c)],q[i\leftarrow u(c)]\bigr)
```

is integrable. Its integral equals $`J'_i(p,q)`$ when $`\xi=0`$, and has modulus at most $`\beta_{S,T}(\xi)\Lambda^{\mathrm{fin}}_{n^6}(i,p)\Lambda^{\mathrm{fin}}_{n^6}(i,q)`$ when $`\xi`$ is a unit. Here the brackets replace just the indicated coordinate. The kernel $`J'_{\rho+1}`$ is jointly continuous and its matrix on every finite indexed family of sequences sharing a value at coordinate $`\rho`$ is positive semidefinite. For all $`p,q`$ one has $`|J'_0(p,q)|\le e`$. For every $`i<\rho`$ and all $`p,q`$, if $`\xi=\theta(p(i))-\theta(q(i))`$ is a unit, then $`|J'_{i+1}(p,q)|\le\beta_{S,T}(\xi)\Lambda^{\mathrm{fin}}_{n^6}(i+1,p)\Lambda^{\mathrm{fin}}_{n^6}(i+1,q)`$.

For $`p\in A^\rho`$ and $`t\in U`$, let $`p[t]=(p,t,1,1,\ldots)`$ be the [padded sequence](../definitions/grh_pad_tuple.md) of units of $`E`$ with entries $`p(a)`$ for $`a<\rho`$, $`t`$ at $`a=\rho`$, and $`1`$ for $`a>\rho`$. Define $`x_v(p,t)(a)=u(L_{v,a}\Phi_v(p[t](a)))`$ and $`y(p,t)(a)=\iota_T^\times(p[t](a))`$. Then

```math
\mathrm{Re}\sum_{t\in U}\sum_{p\in A^\rho}\sum_{q\in A^\rho}
\left(\prod_{v\in V_E^\infty} J_{v,n}(x_v(p,t),x_v(q,t))\right)J'_n(y(p,t),y(q,t))
\le
\left(\prod_{a=0}^{n-1}\frac{V}{\prod_{v\in V_E^\infty} L_{v,a}^2}\right)
\left(e\prod_{v\in V_E^\infty}\frac{1+b^{-10}}{d_v}+D^{-1}b^{-(6kf+10)}\right).
```

## Proof

Put $`m=\max(k-n^7,0)`$, $`R=\mathrm{rd}(E)`$ and $`\Theta=\Theta_{\mathfrak s}`$, the [band constant](../definitions/grh_band_const.md) of $`\mathfrak s`$. Set $`c_a=V/\prod_v L_{v,a}^2`$, and write $`\ell_j(s)=s^j\min(1,s)^6`$ for the [damped power](../definitions/grh_damped_power.md). We have $`b\ge1`$, $`0< R\le b`$, $`N\ge1`$, $`g\ge1`$ and $`1\le|\kappa_v|\le b^{23}`$. In particular all the $`L_{v,a}`$ and $`c_a`$ are positive. The constant $`\Theta`$ is positive by its formula in terms of the positive compact unitary volumes and a power of $`\pi`$.

By the [band limits](../definitions/grh_has_band_limits.md), each $`J_v`$ forms a sieve system at depth $`\rho`$. Its bottom bound is $`(1+b^{-10})/d_v`$, its weight at level $`i`$ on a sequence $`z`$ is the [head weight](../definitions/grh_head_weight.md) $`\Lambda^\infty_{n^6}(i,z)=\prod_{j=1}^i\ell_{n^6}(|P_j(z)|^{-1})`$, and its frequency factor is $`\Theta b^{2000n^9}\ell_m(|\xi|^{-1})`$. Its coordinate map is $`u`$, its other coordinate map is inversion followed by the inclusion of units into $`\mathbb C`$, and its character is $`z\mapsto\exp(z-\bar z)`$. The measure on the [finite product of completions](../definitions/grh_loc_prod_2.md) $`C`$ is the product of the local additive Haar measures, each normalized by $`\mu_w(\mathcal O_w)=1`$. For each $`w\in T`$, choose a [uniformizer](../definitions/grh_uniformizer_2.md) $`\pi_w`$. The compact open sets $`\pi_w^{-\nu}\mathcal O_w`$, $`\nu\ge0`$, increase to $`E_w`$ and have finite Haar measure. Since $`T`$ is finite, their products $`C_\nu=\prod_{w\in T}\pi_w^{-\nu}\mathcal O_w`$ increase to $`C`$ and have finite product measure. Restriction to $`C_0`$ and to the disjoint layers $`C_{\nu+1}\setminus C_\nu`$ therefore expresses this measure as a countable sum of finite measures, as required for s-finiteness. For $`T=\varnothing`$, $`C_0=C`$ is a singleton of mass one. Apply the [product of complex sieve systems with a measured-ring sieve system](grh_sieve_system_pi.md) to these systems and the assumed finite-place system. The resulting kernel $`J_i`$ is the product of the infinite-place kernels and $`J'_i`$, and its bottom bound is $`E_0=e\prod_v(1+b^{-10})/d_v`$. Denote its weight by $`\Lambda`$ and its frequency factor by $`\beta`$. They are the products of the corresponding infinite-place and finite-place factors. The weights are nonnegative because the damped powers have nonnegative arguments and the finite weights use nonnegative square roots or zero.

For the frequency-sum hypothesis of the [iterated one-sided adelic Poisson bound](grh_one_sided_poisson.md), fix $`a\in\mathbb N`$, complex numbers $`h_v`$ satisfying $`|h_v|^{-1}\le|\kappa_v|/g`$, and a finite set $`X`$ of nonzero elements of $`E`$ integral outside $`T`$. In terms of the [scaled adelic point](../definitions/grh_rat_point.md) attached to a field element, the frequency at $`z\in X`$ has infinite components $`(h_v/L_{v,a})\Phi_v(z)`$ and finite component $`\iota_T(z)`$. Set

```math
Q_v=\frac{|\kappa_v|^{2\rho+1}}{gN},\qquad B=b^{23(2\rho+1)}.
```

Since $`\max(\rho-a,0)\le\rho`$ and $`|\kappa_v|\ge1`$, we have $`|h_v/L_{v,a}|^{-1}=L_{v,a}|h_v|^{-1}\le Q_v`$. The identity also holds when $`h_v=0`$ under the stated inverse convention. Also $`Q_v\le B`$ because $`gN\ge1`$, and $`B\ge1`$. Apply the [bound for the damped frequency sum](grh_sum_frequencies_le.md) with exponent $`m`$, coefficients $`h_v/L_{v,a}`$ and bounds $`Q_v,B`$. The summand in that theorem, multiplied by $`\Theta^f b^{2001n^9 f}`$, is exactly the product frequency factor at $`z`$. The factor $`2001n^9 f`$ in the exponent combines the $`f`$ infinite factors and the finite factor. Thus the required frequency sum is at most

```math
\Theta^f\left(\prod_v Q_v^m\right)b^{2001n^9 f}(bB^2)^{3f}(bR)^{3f}
\le \varepsilon,\qquad
\varepsilon=\Theta^f\left(\prod_v Q_v^m\right)b^{2286n^9 f}.
```

Indeed $`B\le b^{46n}`$ and $`R\le b`$, so the two extra factors cost at most $`b^{(9+276n)f}\le b^{285n^9 f}`$. This also gives $`\varepsilon\ge0`$.

For the head-weight hypothesis of the one-sided Poisson bound, fix $`0\le i\le\rho`$. Let $`H_i(p,t)`$ be the combined sequence obtained by padding $`p\in A^i`$ with $`t`$ at coordinate $`i`$ and $`1`$ thereafter, then applying the scaled embeddings and $`u`$ at infinity and $`\iota_T^\times`$ at the finite places. For $`1\le j\le i`$, put $`z_j(p)=\prod_{a< j}p(a)\in E^\times`$ and $`F_{v,j}=\prod_{a< j}L_{v,a}`$. The scaled infinite coordinates are nonzero, so their product through coordinate $`j-1`$ is $`F_{v,j}\Phi_v(z_j(p))`$. The corresponding finite product is $`\iota_T(z_j(p))`$. Consequently the $`j`$th factor in $`\Lambda(i,H_i(p,1))`$ depends only on $`z=z_j(p)`$ and is bounded above by

```math
M_j(z)=\left(\prod_v\ell_{n^6}(|F_{v,j}\Phi_v(z)|^{-1})\right)
\frac{(\sqrt{\mathrm{ind}_C(\iota_T(z))})^{n^6}}{d_O(\iota_T(z))^6}.
```

If the finite partial product belongs to $`O`$, multiplication by it carries $`O`$ into $`O`$, so the denominator index is $`1`$ and the displayed bound is an equality. Otherwise the actual weight factor is zero and $`M_j(z)`$ is nonnegative. The index is finite and positive because the intersection of $`O`$ with the inverse image of $`O`$ under multiplication is an open subgroup of the compact additive group $`O`$.

Let $`X_j`$ be the finite image of $`z_j`$ on $`A^i`$. The map $`p\mapsto(z_1(p),\ldots,z_i(p))`$ is injective, since $`z_0=1`$ and $`p(a)=z_{a+1}/z_a`$. By nonnegativity, summing over its image is bounded by summing over the full Cartesian product of the $`X_j`$. Distributing this finite sum gives

```math
\sum_{p\in A^i}\Lambda(i,H_i(p,1))\le\prod_{j=1}^i\sum_{z\in X_j}M_j(z).
```

For $`i=0`$ this uses the single empty tuple and the empty product. For each $`j`$, the elements of $`X_j`$ are nonzero and integral outside $`T`$ by multiplicative closure. Since $`|\kappa_v|\ge1`$, we have $`L_{v,a}\ge N^{-1}`$ and hence $`|F_{v,j}|^{-1}\le N^j\le N^i`$. Apply the bound for the damped frequency sum to $`X_j`$ with exponent $`n^6`$, coefficients $`F_{v,j}`$ and both frequency bounds equal to $`N^i`$. This gives

```math
\sum_{z\in X_j}M_j(z)\le\left(N^{i(n^6+6)}b^3\right)^f(bR)^{3f}
\le b^{429n^8 f}.
```

The last inequality uses $`N\le b^{60n}`$, $`i\le n`$ and $`R\le b`$, so the exponent is at most $`(60n^8+360n^2+9)f\le429n^8 f`$. Multiplying at most $`n`$ such bounds and squaring gives $`b^{858n^9 f}`$ as an upper bound for the square of the head-weight sum.

To include the volume factors, the volume constant in terms of the root discriminant gives $`V=(R/2)^{-f}\ge b^{-f}`$. Also $`L_{v,a}\le b^{46\rho}`$ by the bound on $`|\kappa_v|`$ and $`N\ge1`$. It follows that

```math
\prod_{a< i}c_a\ge b^{-i(1+92\rho)f}\ge b^{-93n^9 f}.
```

Here $`i(1+92\rho)\le93n^2\le93n^9`$. We may therefore take $`\Gamma=b^{951n^9 f}`$ in the one-sided Poisson bound, since $`\Gamma\prod_{a< i}c_a\ge b^{858n^9 f}`$.

Apply the one-sided Poisson bound to the product system at $`i=\rho`$ and to $`U\subseteq A`$, using the integrality hypotheses on $`A`$ and $`g^{-1}`$. The sequences in that theorem are $`H_\rho(p,t)`$. Their infinite components are exactly $`x_v(p,t)`$, and their finite components are $`y(p,t)`$ because a ring homomorphism sends units to units and $`u`$ fixes a value that is already a unit. The resulting upper bound for the sum in the statement is

```math
\left(\prod_{a=0}^{n-1}c_a\right)\bigl(E_0+(2\rho+1)\Gamma\varepsilon\bigr).
```

Finally, admissibility gives the product bound for the local bands, which reads $`\Theta^f(\prod_v Q_v^m)b^{7kf}\le D^{-1}`$. The filling bounds $`1000(2\rho+2)\le k\le b`$ give $`2\rho+1\le b`$. The bound $`k\ge1000(2n)^9=512000n^9`$ and the fact $`f\ge1`$ give $`3237n^9 f+1\le kf-10`$. Thus

```math
(2\rho+1)\Gamma\varepsilon
\le \Theta^f\left(\prod_v Q_v^m\right)b^{3237n^9 f+1}
\le \Theta^f\left(\prod_v Q_v^m\right)b^{kf-10}
\le D^{-1}b^{-(6kf+10)}.
```

Substitution into the Poisson bound gives the stated inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalSieve.lean#L172-L213)

```lean
/-- The sieve, under `Filling.IsAdmissible`: for the forms J_v of the Bessel systems, a system J' at
T (bounds e, `finHeadWeight`, `Filling.frequencyGain`), finite sets U ⊂ A of T-units, g⁻¹ a
T-integer: Re ∑_{t∈U, p,q∈A^ϱ} J'∏J_v ≤ vol(Ô)^(ϱ+1)∏l(v,i)⁻²·(e∏_v((1+b⁻¹⁰)/deg_v) +
b^(−6kf−10)/deg).

Positive kernels and a sieve losing almost nothing. -/
lemma sieve [WeilData E] [T.StarStable]
    {J' e U} (h' : SieveSystem unitOrOne (ratToPlaces T S.g⁻¹ * ·⁻¹.1) 𝔰.ϱ J'
  (S.charOnPlaces T) e (finHeadWeight (𝔰.n ^ 6)) (S.frequencyGain T)) (hU : U ⊆ A) :
  let x v (p : Fin 𝔰.ϱ → A) t i := unitOrOne (S.frameScaleSq v i * Φ v (padTuple (p · |>.1) t i).1)
  let y p t := Units.map (ratToPlaces T) ∘ padTuple (p · |>.1) t
  (∑ t ∈ U, ∑ p, ∑ q, (∏ v, (S.besselSys v).bandLimit 𝔰.n (x v p t) (x v q t)) * J' 𝔰.n (y p t) (y q
  t)).re ≤ (∏ i ∈ range 𝔰.n, volÔ E / ∏ v, S.frameScaleSq v i ^ 2) * ((∏ v, (1 + S.b⁻¹ ^ 10) /
    (S.besselSys v).deg) * e + S.besselDegree⁻¹ / S.b ^ (6 * 𝔰.k * numInfPlaces E + 10)) := by
  obtain ⟨b, r, _, N, K, Z, h, θ⟩ := S.one_le_b, rootDiscr_pos E, (by simp : S.g ≠ 0).pos,
    S.N_prime.pos, S.one_le_abs_kappa, S.sum_frequencies_le T, (S.besselSys · |>.band_limits.1),
    (by simp [Shape.bandConst] : 0 < 𝔰.bandConst)
  unfold headWeight finHeadWeight dampedPower at *
  refine ((S.one_sided_poisson T hA hg (h'.pi h) (fun a c hc X hy ↦ by
    simp_rw [frequencyGain, ratPoint, prod_mul_distrib, mul_assoc, ← mul_sum, ← mul_assoc,
      ← sum_mul] at *
    grw [Z _ _ _ _ (S.kappa · ^ (2 * 𝔰.ϱ + 1) / (S.g * S.N)) _ (fun v ↦ ⟨by
      simp [div_eq_mul_inv]; grw [hc, Nat.sub_le] <;> simp [pow_succ, field, K], by
      grw [abs_div, abs_pow, abs_kappa_le, div_le_self] <;> norm_cast <;> bound⟩) hy]; bound)
    (by positivity) (by intros; positivity) (Γ := S.b ^ _) (fun i hi ↦ by
    let m (p : Fin i → A) j := ∏ a ∈ range j, (padTuple (p · |>.1) 1 a).1
    have L v a := (by grw [frameScaleSq, ← pow_abs_two_mul, Nat.sub_le, abs_kappa_le,
      div_le_self] <;> bound : S.frameScaleSq v a ≤ _)
    beta_reduce
    grw [(.trans ?_ ((prod_univ_sum ..).ge.trans (prod_le_prod₀ (by intros; positivity) fun (j :
      Fin i) _ ↦ Z (S.N ^ i) (𝔰.n ^ 6) (image (m · j.succ) univ) (∏ a ∈ range j.succ, S.frameScaleSq
      · a) (fun _ ↦ S.N ^ i) (by bound) (by simp; grw [← K]; simp; bound) (by simp [m, hA,
      prod_mem, apply_dite, dite_eq_iff, -Subring.mem_comap]))) : ∑ p, _ ≤ _),
      volÔ_eq, abs_of_pos (by bound), N_le, N_le, L, half_le_self, S.rd_le_b]
    simp [field, ← pow_mul, ← pow_add, mul_pow]; grw [hi]
    iterate 3 simp [r, -frameScaleSq, le_of_lt, prod_pos]
    grw [← image_subset_iff.2 fun p h ↦ mem_piFinset.2 fun _ ↦
      mem_image_of_mem _ h, sum_image fun p _ q _ e ↦ funext fun j ↦ ?_]
    · simp_rw [@prod_range _ _ i, @prod_comm (Fin i), ← prod_mul_distrib]
      gcongr 3 <;> simp [m]
      split <;> simp +contextual [denomIndex, relIndex_eq_one.2, IsConcreteLE.le_iff, div_nonneg, *]
    simpa [m, prod_range_succ] using congr($e j / $(@Fin.cases i (fun k ↦ m p k = m q k) (by bound)
      (congrFun e) j.castSucc))) 𝔰.ϱ le_rfl U hU).trans_eq' (by congr! <;> ext <;> simp)).trans ?_
  gcongr
  grw [← IsAdmissible.prod_band_le_inv_deg, show _ + 1 ≤ S.b by grw [← k_le_b, ← S.ϱ_le_k]; grind,
    S.rd_le_b]
  simp [abs_div, field, mul_pow, ← pow_mul, ← pow_add, ← pow_succ', mul_comm _ (∏ _, _), mul_assoc]
  gcongr; grind [Fintype.card_pos, mul_le_mul_right S.pow_le_k (numInfPlaces E)]
```
