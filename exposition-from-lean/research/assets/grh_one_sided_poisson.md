---
type: lemma
title: "Iterated one-sided adelic Poisson bound for a sieve system"
status: draft
source:
  kind: note
depends_on: [grh_step_sum, grh_nonneg_and_lower_semicontinuous, grh_sum_le_of_fourier, grh_varpi_ne_zero, grh_abs_kappa_eq, lib_finite_adele_character_annihilator_inverse_different, lib_haar_measure_uniqueness]
uses_definitions: [grh_sieve_system, grh_unit_or_one, grh_filling_g, grh_wave, grh_char_on_places, grh_filling_kappa, grh_rat_point, grh_frame_scale_sq, grh_pad_tuple, grh_volud4, grh_a, grh_shape_2, grh_filling_is_admissible, grh_filling_2, grh_self_dual_char, grh_std_add_char, grh_eval_places, grh_rat_integral_off, grh_formalization_conventions, grh_rat_to_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.one_sided_poisson"
  module: "New.Filling.GlobalSieve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalSieve.lean"
  lines: "92-164"
  statement_hash: "d52e38a42be7"
  proof_hash: "db99374184a0"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_v:E\to\mathbb C`$ at each infinite place $`v`$. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md), with natural number $`\varrho`$, finite index set $`\kappa`$, and distinguished element $`k_0\in\kappa`$. Let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, with level $`N`$. Let $`T`$ be a finite set of finite places. Put $`E_T=\prod_{w\in T}E_w`$, let $`\iota_T:E\to E_T`$ be the diagonal map, and write $`\mathcal O_{E,T}`$ for the ring of $`T`$-integers, the elements of $`E`$ integral at every finite place outside $`T`$. Let $`A\subseteq E^\times`$ be finite. Assume that $`t,t^{-1}\in\mathcal O_{E,T}`$ for every $`t\in A`$ and that $`g^{-1}\in\mathcal O_{E,T}`$, where $`g=g_0g_1`$ is the [product of the two level primes](../definitions/grh_filling_g.md) of $`S`$.

Write $`C=\mathbb C^{V_E^\infty}\times E_T`$, with the product of Lebesgue measures at the infinite places and the additive Haar measures giving the local integer rings volume one at the finite places. Write $`U=(\mathbb C^\times)^{V_E^\infty}\times E_T^\times`$, with its product topology. Define $`u:C\to U`$ by applying the [unit lift](../definitions/grh_unit_or_one.md) $`\mathrm{unit}`$ to each complex coordinate and to the finite component as a single element of $`E_T`$. Here $`\mathrm{unit}`$ returns the given element as a unit when it is invertible and the identity unit otherwise. Define $`\theta:U\to C`$ and $`\Psi:C\to\mathbb C`$ by

```math
\theta(z,d)=\bigl((z_v^{-1})_v,\iota_T(g^{-1})d^{-1}\bigr),\qquad
\Psi(z,d)=\prod_v\exp(z_v-\overline{z_v})\,\psi_{S,T}(d).
```

Here $`\psi_{S,T}(d)=\psi_f(-s_T(d)/\varpi)`$ is the [pullback of the self-dual character to the places](../definitions/grh_char_on_places.md) in $`T`$, where $`\varpi`$ is the different generator of $`S`$, $`s_T`$ extends by zero outside $`T`$, and $`\psi_f`$ is the standard finite adelic character. In this normalization, $`\psi_f(x)=\exp(2\pi\mathrm{i}\mathrm{Tr}_{E/\mathbb Q}(r))`$ for any $`r\in E`$ with $`x-r`$ an integral finite adele. All embeddings and scalar inclusions in the formulas are understood.

Let $`n\in\mathbb N`$, $`\mathrm{En}\in\mathbb R`$, $`J:\mathbb N\times U^{\mathbb N}\times U^{\mathbb N}\to\mathbb C`$, $`\Lambda:\mathbb N\times U^{\mathbb N}\to\mathbb R`$, and $`\beta:C\to\mathbb R`$. Suppose that $`(u,\theta,n,J,\Psi,\mathrm{En},\Lambda,\beta)`$ is a [sieve system](../definitions/grh_sieve_system.md). Explicitly, $`\Psi(0)=1`$, and for every $`j\le n`$, $`P,Q\in U^{\mathbb N}`$, and $`\xi\in C`$, the function

```math
x\longmapsto \Psi(\xi x)J_{j+1}(P[j\leftarrow u(x)],Q[j\leftarrow u(x)])
```

is integrable. Its integral is $`J_j(P,Q)`$ when $`\xi=0`$, and its integral has norm at most $`\beta(\xi)\Lambda_j(P)\Lambda_j(Q)`$ whenever $`\xi\in C^\times`$. The function $`J_{n+1}`$ is jointly continuous, and for every family $`(P_r)`$ indexed by a finite set whose sequences share a common entry at $`n`$, the matrix $`(J_{n+1}(P_r,P_s))_{r,s}`$ is positive semidefinite. For all $`P,Q`$, $`|J_0(P,Q)|\le\mathrm{En}`$. For $`j< n`$ and all $`P,Q`$, if $`\xi=\theta(P(j))-\theta(Q(j))`$ is a unit of $`C`$, then $`|J_{j+1}(P,Q)|\le\beta(\xi)\Lambda_{j+1}(P)\Lambda_{j+1}(Q)`$. The notation $`P[j\leftarrow b]`$ replaces entry $`j`$ of $`P`$ by $`b`$.

For $`a\in\mathbb N`$ write

```math
\ell_{v,a}=\frac{\kappa_v^{2\max(\varrho-a,0)}}{N},\qquad
R_T(b,y)=\bigl((b_v\Phi_v(y))_v,\iota_T(y)\bigr),
```

where $`b:V_E^\infty\to\mathbb C`$ and $`y\in E`$. Here $`\ell_{v,a}`$ is the [squared frame scale](../definitions/grh_frame_scale_sq.md). It equals $`\lambda_v(e_a)^2`$ for $`a<\varrho`$ and $`1/N`$ for $`a\ge\varrho`$. The quantity $`\kappa_v`$ is the [real frame parameter](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$, and $`R_T(b,\cdot)`$ is the [scaled adelic point](../definitions/grh_rat_point.md) attached to a field element. Let $`\Gamma,\varepsilon\in\mathbb R`$. Assume that for every $`a\in\mathbb N`$ and every $`b:V_E^\infty\to\mathbb C`$ such that $`|b_v|^{-1}\le |\kappa_v|/g`$ for every $`v`$, every finite $`X\subseteq\mathcal O_{E,T}\setminus\{0\}`$ satisfies

```math
\sum_{y\in X}\beta\bigl(R_T((b_v/\ell_{v,a})_v,y)\bigr)\le\varepsilon.
```

The exponent in $`\ell_{v,a}`$ uses natural-number subtraction as in item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). By item 1, a coordinate $`b_v=0`$ satisfies the reciprocal-norm bound, since its left side is zero. Assume also that $`\varepsilon\ge0`$ and that $`\Lambda_j(P)\ge0`$ for every $`j\in\mathbb N`$ and $`P\in U^{\mathbb N}`$.

For $`p:\{0,\ldots,i-1\}\to A`$ and $`t\in E^\times`$, let $`r_{i,p,t}=(p,t,1,1,\ldots)`$ be the [padded sequence](../definitions/grh_pad_tuple.md): $`r_{i,p,t}(a)`$ is $`p(a)`$ for $`a< i`$, $`t`$ for $`a=i`$, and $`1`$ for $`a>i`$. Set

```math
D_i(p,t)(a)=u\bigl(R_T((\ell_{v,a})_v,r_{i,p,t}(a))\bigr),\qquad
c_a=\frac{\mathrm{vol}_{\widehat{\mathcal O}}(E)}{\prod_v\ell_{v,a}^{2}},
```

where $`\mathrm{vol}_{\widehat{\mathcal O}}(E)=2^{r_2(E)}/\sqrt{|\mathrm{disc}E|}`$ is the [volume constant](../definitions/grh_volud4.md), the volume of the ring of integral finite adeles in the adelic normalization. Let $`A^i`$ denote the set of tuples $`p`$ just described, with $`A^0`$ consisting of the empty tuple. If

```math
\left(\sum_{p\in A^i}\Lambda_i(D_i(p,1))\right)^2\le\Gamma\prod_{a=0}^{i-1}c_a
\qquad\text{for every }i\in\mathbb N\text{ with }i\le n,
```

then for every $`i\in\mathbb N`$ with $`i\le n`$ and every finite subset $`V\subseteq A`$,

```math
\mathrm{Re}\sum_{t\in V}\sum_{p,q\in A^i}J_{i+1}(D_i(p,t),D_i(q,t))
\le \left(\prod_{a=0}^{i}c_a\right)\bigl(\mathrm{En}+(2i+1)\Gamma\varepsilon\bigr).
```

Empty products are one and empty sums are zero.

## Proof

Put $`P_i=\prod_{a< i}c_a`$ and $`W_i=\sum_{p\in A^i}\Lambda_i(D_i(p,1))`$. The two level primes are positive, so $`g>0`$. Admissibility gives $`|\kappa_v|\ge1`$, and $`N`$ is prime, so $`\ell_{v,a}>0`$ for every $`v,a`$. In particular $`c_a\ge0`$.

Fix $`i\le n`$. For $`p\in A^i`$ let $`B_p(x)=D_i(p,1)[i\leftarrow u(x)]`$, and put $`F_i(x)=\sum_{p,q\in A^i}J_{i+1}(B_p(x),B_q(x))`$. By [integration and the unit-frequency bound for a finite sum of sieve kernels](grh_step_sum.md), $`F_i`$ is integrable and

```math
\int_C F_i(x)\,dx=\sum_{p,q\in A^i}J_i(D_i(p,1),D_i(q,1)),\qquad
\left|\int_C \Psi(\xi x)F_i(x)\,dx\right|\le\beta(\xi)W_i^2\quad(\xi\in C^\times).
```

All $`B_p(x)`$ have the same entry at $`i`$. Thus [nonnegativity and lower semicontinuity of sieve sums with a common coordinate](grh_nonneg_and_lower_semicontinuous.md) give that $`F_i`$ is real and nonnegative, and that its real part is lower semicontinuous at each $`x`$ where all $`B_p`$ are continuous. That result expresses lower semicontinuity after embedding the nonnegative real part into the extended nonnegative reals. For a nonnegative real-valued function this gives the real lower semicontinuity by testing strict lower bounds. Write $`Q_i=|\int_C F_i|=\mathrm{Re}\int_C F_i`$.

Let $`I_T\subseteq\mathbb A_{E,f}`$ be the open subring of finite adeles integral outside $`T`$, and let $`a\mapsto a_T`$ be restriction to $`T`$. On $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ set

```math
\Omega=\mathbb C^{V_E^\infty}\times I_T,\qquad
m_i(z)=\bigl((\ell_{v,i}z_v)_v,(z_f)_T\bigr),\qquad
H_i(z)=\mathbf1_\Omega(z)\mathrm{Re}F_i(m_i(z)).
```

The pushforward under $`m_i`$ of adelic volume restricted to $`\Omega`$ is $`c_i`$ times volume on $`C`$. Indeed, multiplication by $`\ell_{v,i}`$ on a complex plane has real determinant $`\ell_{v,i}^2`$, and the product determinant gives the inverse factor $`\prod_v\ell_{v,i}^{-2}`$ in the pushforward. At the finite places, splitting the coordinates identifies $`I_T`$ topologically with $`E_T\times K_T`$, where $`K_T=\prod_{w\notin T}\mathcal O_w`$ is compact, and restriction to $`T`$ is the first projection. Since $`I_T`$ is open, the restricted finite adelic measure is Haar on its additive group. By [uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), it is a scalar multiple of the product of the specified Haar measure on $`E_T`$ and Haar probability on $`K_T`$. Put $`\mathcal O_T=\prod_{w\in T}\mathcal O_w`$. Its preimage in $`I_T`$ is $`\mathcal O_T\times K_T=\widehat{\mathcal O}_E`$, which has mass one under the product measure and mass $`\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ under finite adelic volume. Thus the scalar is $`\mathrm{vol}_{\widehat{\mathcal O}}(E)`$, and projection onto $`E_T`$ retains this factor because $`K_T`$ has mass one. This makes $`H_i`$ integrable and nonnegative.

Write $`\Delta:E\to\mathbb A_E`$ for the diagonal embedding. For $`t\in V`$, $`\Delta(t)\in\Omega`$ by the integrality of $`t`$, and $`m_i(\Delta(t))=R_T((\ell_{v,i})_v,t)`$. All its complex coordinates are nonzero and its finite component is a unit. By continuity of the unit lift at a unit, each $`B_p`$ is continuous at this point. Since $`m_i`$ is continuous and $`\Omega`$ is open, $`H_i`$ is lower semicontinuous at $`\Delta(t)`$. Replacing the entry at $`i`$ of $`D_i(p,1)`$ gives $`D_i(p,t)`$ at this point. Consequently the sum of $`H_i(\Delta(t))`$ over $`t\in V`$ is the real part of the kernel sum in the conclusion.

We bound the finite sums of Fourier coefficient norms required by the [one-sided Poisson summation bound on the adeles](grh_sum_le_of_fourier.md). Write $`\psi_S(r)=\psi_f(-r/\varpi)`$ on finite adeles, the [self-dual additive character](../definitions/grh_self_dual_char.md). Since $`\varpi\ne0`$ [↗](grh_varpi_ne_zero.md), the frequency parameter of that bound can be written uniquely as $`y/\varpi`$ with $`y\in E`$. Let $`I_i(y)`$ be the integral of $`H_i(z)`$ against $`\psi_E(\Delta(y/\varpi)(-z))`$, where $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$. At zero frequency the pushforward formula gives $`|I_i(0)|=c_iQ_i`$.

If $`I_i(y)\ne0`$, then $`y\in\mathcal O_{E,T}`$. To see this, take any $`r\in\widehat{\mathcal O}_E`$ and translate the integration variable by $`(0,r-s_T(r_T))`$. The finite translation is integral outside $`T`$ and zero on $`T`$, by restriction and extension by zero, so it preserves both $`\Omega`$ and $`m_i`$. It multiplies the Fourier character by $`\psi_S((1-\mathrm{idem}_T)ry)`$, where $`\mathrm{idem}_T`$ is the finite adele equal to one on $`T`$ and zero elsewhere. Translation invariance of Haar measure and $`I_i(y)\ne0`$ force this factor to be one for every $`r\in\widehat{\mathcal O}_E`$. The [annihilator identity for the integral finite adeles](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md) gives $`(1-\mathrm{idem}_T)y\in\widehat{\mathcal O}_E`$. By integrality after removing the components at selected places, this is precisely integrality of $`y`$ outside $`T`$.

For $`y\in\mathcal O_{E,T}`$ put $`b_v=2\pi\mathrm{i}/\Phi_v(\varpi)`$ and $`\xi_y=R_T((b_v/\ell_{v,i})_v,y)`$. On $`\Omega`$ the Fourier character in $`I_i(y)`$ is $`\Psi(\xi_y m_i(z))`$. At the infinite places, multiplying $`b_v\Phi_v(y)/\ell_{v,i}`$ by $`\ell_{v,i}z_v`$ gives $`2\pi\mathrm{i}\Phi_v(y/\varpi)z_v`$. Subtracting its complex conjugate gives $`4\pi\mathrm{i}\mathrm{Re}(\Phi_v(y/\varpi)z_v)`$, the exponent of the standard character with the argument $`-z`$. At the finite places $`yz_f`$ is integral outside $`T`$, so the evaluation of the finite adelic character on components in $`T`$ identifies $`\psi_S(yz_f)`$ with $`\psi_{S,T}((yz_f)_T)`$. The pushforward formula now gives

```math
I_i(y)=c_i\int_C\Psi(\xi_y x)F_i(x)\,dx.
```

If $`y\ne0`$, every field coordinate of $`\xi_y`$ is nonzero, so $`\xi_y`$ is a unit. Also $`|b_v|^{-1}=|\Phi_v(\varpi)|/(2\pi)=|\kappa_v|/g`$ by the [absolute value of the filling parameter](grh_abs_kappa_eq.md). For any finite set $`Y\subseteq E`$, take $`X=(Y\setminus\{0\})\cap\mathcal O_{E,T}`$. Only $`X`$ and the possible zero frequency contribute. The unit-frequency estimate and the hypothesis for $`X`$ therefore give

```math
\sum_{y\in Y}|I_i(y)|\le c_iQ_i+c_iW_i^2\sum_{y\in X}\beta(\xi_y)\le c_i(Q_i+\varepsilon W_i^2).
```

The reparametrization $`y\mapsto y/\varpi`$ is a bijection, so this bound covers every finite frequency set in the one-sided Poisson summation bound. The points $`\Delta(t)`$ for $`t\in V`$ are distinct because the diagonal embedding is injective. Applying that bound to those points and $`H_i`$ gives

```math
\mathrm{Re}\sum_{t\in V}\sum_{p,q\in A^i}J_{i+1}(D_i(p,t),D_i(q,t))\le c_i(Q_i+\varepsilon W_i^2).
```

We finish by induction on $`i`$, proving the bound for all $`V\subseteq A`$ at each $`i\le n`$. At $`i=0`$ there is one empty tuple. The integral identity and the bound at level $`0`$ of the sieve system give $`Q_0\le\mathrm{En}`$, and $`W_0^2\le\Gamma P_0=\Gamma`$. The preceding inequality then gives the claimed bound.

Let $`1\le i\le n`$. Reindex $`A^i`$ by $`A^{i-1}\times A`$, splitting off the last entry of a tuple. Appending $`t`$ to $`p`$ gives $`D_i((p,t),1)=D_{i-1}(p,t)`$ because the padded sequences agree at every index. In the integral identity for $`Q_i`$, the terms whose two appended entries coincide give the preceding stage's sum with $`V=A`$. Their real part is at most $`P_i(\mathrm{En}+(2i-1)\Gamma\varepsilon)`$ by induction.

For a pair of distinct appended entries $`t,s\in A`$, put $`y=g^{-1}(t^{-1}-s^{-1})`$. The element $`y`$ is nonzero and belongs to $`\mathcal O_{E,T}`$ by the hypotheses on $`t^{-1},s^{-1},g^{-1}`$ and the subring property. For $`P=D_{i-1}(p,t)`$ and $`Q=D_{i-1}(q,s)`$, the frequency in the off-diagonal estimate is

```math
\theta(P(i-1))-\theta(Q(i-1))=R_T((g/\ell_{v,i-1})_v,y).
```

Indeed the infinite components are the differences of the inverses of $`\ell_{v,i-1}\Phi_v(t)`$ and $`\ell_{v,i-1}\Phi_v(s)`$, and the finite component is $`\iota_T(g^{-1})\iota_T(t^{-1}-s^{-1})`$. This is a unit since $`y\ne0`$ and all the infinite scaling factors are nonzero. Admissibility gives $`g^{-1}\le |\kappa_v|/g`$ at every $`v`$, so the frequency hypothesis with $`a=i-1`$, $`b_v=g`$, and $`X=\{y\}`$ bounds $`\beta`$ of this frequency by $`\varepsilon`$. Since $`i-1< n`$ and both weights are nonnegative, the off-diagonal condition of the sieve system bounds the real part of the summand by $`\varepsilon\Lambda_i(P)\Lambda_i(Q)`$. These upper bounds are nonnegative. Extending their sum to all ordered pairs of tuples in $`A^i`$ gives the bound $`\varepsilon W_i^2`$ for the off-diagonal contribution. Hence

```math
Q_i\le P_i(\mathrm{En}+(2i-1)\Gamma\varepsilon)+\varepsilon W_i^2.
```

Substitute this into the Poisson bound and use $`W_i^2\le\Gamma P_i`$, $`\varepsilon\ge0`$, and $`c_i\ge0`$. The right-hand side is at most $`c_iP_i(\mathrm{En}+(2i+1)\Gamma\varepsilon)`$. Since $`c_iP_i=P_{i+1}`$, this proves the induction step for every $`V\subseteq A`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalSieve.lean#L92-L164)

```lean
/-- Iterated Poisson summation for a system on ℂ^f × ∏_T E_w, entries in finite sets V ⊂ A of
T-units, c_a = vol(Ô)∏_v l(v,a)⁻², l = `Filling.frameScaleSq`: if ε bounds sums of β over
nonzero T-integral frequencies and (∑_p Λ_i(p))² ≤ Γ∏_{a<i}c_a, then
Re ∑_{t∈V,p,q} J_{i+1} ≤ ∏_{a≤i}c_a·(En + (2i+1)Γε).

Positive kernels and a sieve losing almost nothing. -/
lemma one_sided_poisson {n J En Λ β} (K :
  SieveSystem (.map (unitOrOne ∘ ·) unitOrOne) (.map ((·⁻¹.1) ∘ ·) (ratToPlaces T
  S.g⁻¹ * ·⁻¹.1)) n J (fun x ↦ (∏ v, wave (x.1 v)) * S.charOnPlaces T x.2) En Λ β) {Γ ε} (hP : ∀ a
  (c : _ → ℂ), (∀ v, ‖c v‖⁻¹ ≤ |S.kappa v| / S.g) → ∀ X, (∀ y ∈ X, y ≠ 0 ∧ y ∈ ratIntegralOff T) →
  ∑ y ∈ X, β (ratPoint T (fun v ↦ c v / S.frameScaleSq v a) y) ≤ ε) (hε : 0 ≤ ε) (hΛ : ∀ i p, 0 ≤
  Λ i p) : let hd i (p : Fin i → A) t a := .map (unitOrOne ∘ ·) unitOrOne (ratPoint T
    (S.frameScaleSq · a) (padTuple (p · |>.1) t a).1)
  let c a := volÔ E / ∏ v, S.frameScaleSq v a ^ 2
  (∀ i ≤ n, (∑ p, Λ i (hd i p 1)) ^ 2 ≤ Γ * ∏ a ∈ range i, c a) → ∀ i ≤ n, ∀ V ⊆ A,
  (∑ t ∈ V, ∑ p, ∑ q, J (i + 1) (hd i p t) (hd i q t)).re ≤
    (∏ a ∈ range (i + 1), c a) * (En + (2 * i + 1) * Γ * ε) := by
  intro hd c hΓ
  refine Nat.strongRec fun i ih hi V hV ↦ ?_
  have := K.step_sum hi (hd i · 1)
  extract_lets F at *
  obtain ⟨⟨N, L⟩, o, ⟨hF, e, hM⟩, c0, d⟩ := show 0 ≤ F ∧ _ from K.nonneg_and_lowerSemicontinuous hi
    _ fun _ _ ↦ dite_eq_left rfl, (isOpen_univ.prod (isOpen_integralOff T) : @IsOpen (𝔸 E) _
        _), this,
    (by positivity : 0 ≤ c i), LinearMap.det_pi (S.frameScaleSq · i • (1 : ℂ →ₗ[ℝ] ℂ))
  set U := _ ×ˢ _; let m (z : 𝔸 E) := (fun v ↦ S.frameScaleSq v i * z.1 v, evalPlaces T z.2)
  have P : MeasurePreserving m (volume.restrict U) (ENNReal.ofReal (c i) •
    volume) := by simpa [d, U, volume_eq_prod, ← prod_restrict, prod_smul_left, prod_smul_right,
    abs_prod, div_eq_mul_inv, c, mul_smul, -frameScaleSq] using!
    MeasurePreserving.prod ⟨by fun_prop, map_linearMap_addHaar_eq_smul_addHaar _
    (d.trans_ne (by simp))⟩ ⟨by fun_prop, map_evalPlaces_restrict_volume T⟩
  have I := U.indicator_nonneg fun x _ ↦ (N (m x)).1
  refine (le_of_eq_of_le ?_ (IsDualFamily.sum_le_of_fourier ((integrable_indicator_iff
    o.measurableSet).2 (P.integrable_comp_of_integrable hF.re.smul_measure_nnreal)) I
    (V.map ⟨(⟨_, ·.1, rfl⟩), fun _ ↦ by simp⟩) (forall_mem_map.2 fun t h ↦ .of_frequently fun y k ↦
    (ite_eq_left ⟨trivial, (hA t (hV h)).1⟩).trans_le ((ofReal_le_ofReal_iff
    (k.exists.elim (I · |>.trans))).1 (((L _ fun _ ↦ continuousAt_const.update _
    (.prodMap (.piMap fun v ↦ continuousAt_unitOrOne (.mk0 _ (by simp [m])))
    (continuousAt_unitOrOne (t.map (ratToPlaces T).1)))).comp (g := m) (by fun_prop)).frequently _
    (k.mp (.mono (o.eventually_mem ⟨trivial, (hA t (hV h)).1⟩) (by simp +contextual [F,
    ofReal_le_ofReal])))))) ((reindex_equiv (Equiv.divRight₀ _ S.varpi_ne_zero).finsetCongr).1.2
    fun Y ↦ ?_))).trans (?_ : c i * (‖∫ x, F x‖ + ε * (∑ p, Λ i (hd i p 1)) ^ 2) ≤ _)
  simp +contextual [m, U, F, ← Subring.mem_comap, hA _ (hV _)]
  congr! <;> simp +contextual [hd, ↓Function.eq_update_iff]
  · erw [sum_map]
    grw [Y.insert_erase_subset 0, sum_insert (by simp),
      ← sum_filter_of_ne (p := (· ∈ ratIntegralOff T)), ← hP i (2 * π * .I / Φ · S.ϖ)
      (by simp [abs_kappa_eq, field, abs_of_pos]), mul_add, sum_mul, mul_sum]
    · gcongr with y h; any_goals simp at h; grw [← hM _ (by simp [h])]
      all_goals grw [← norm_smul_of_nonneg c0, ← toReal_ofReal c0, ← integral_smul_measure,
        ← P.hasLaw.integral_comp (by cases hF; simp [charOnPlaces, c]; fun_prop),
        ← integral_indicator o.measurableSet]; simp [m, U, ← eq_re_of_ofReal_le (N _),
        Set.indicator, apply_ite, ↓sub_conj, ← Complex.exp_sum, sum_mul, fourierChar_apply,
        div_eq_mul_inv, -neg_sub, -frameScaleSq]
      congr! 8; field; erw [S.charOnPlaces_evalPlaces T (mul_mem h.2 ‹_›)]; simp; ac_rfl
    simp +contextual
    refine fun y _ n ↦ (sub_adeleOfLocal_mem_iff T).1 ((S.forall_selfDualChar_mul_eq_one_iff _).1
      fun ⟨r, hr⟩ ↦ (mul_eq_right₀ (norm_ne_zero_iff.1 n)).1
      (.trans ?_ (integral_add_left_eq_self _ (0, r - adeleOfLocal T (evalPlaces T r)))))
    rw [← integral_const_mul]; congr with; simp [Set.indicator, U, m, add_mem_cancel_left, sub_mem,
      (mem_Ô_iff T).1 hr, mul_add, AddChar.map_add_eq_mul, div_eq_mul_inv, -frameScaleSq]
    simp_rw [adeleOfLocal_evalPlaces]; ring_nf!
  grw [← re_eq_norm.2 (integral_nonneg N), e, hΓ, prod_range_succ_comm, mul_assoc]
  gcongr; cases i <;> simp
  grw [re_le_norm, K.norm_bot_le, mul_comm]
  linear_combination (norm := ring_nf) ih _ .refl (by omega) A le_rfl + ε * hΓ _ hi
  simp [↓sum_mul, reindex_equiv (Fin.snocEquiv _), sum_prod_type, Fin.snocEquiv, sq, ←
    sum_add_distrib, ← A.sum_attach, show ∀ i p t, hd _ (Fin.snoc p t) 1 = hd i p t by
    grind [padTuple, Fin.snoc, Fin.castLT]]
  gcongr with t
  grw [sum_eq_add_sum_sdiff_singleton_of_mem ‹_›, ← A.attach.sdiff_subset]; gcongr with v
  let y := (S.g : E)⁻¹ * (t.1⁻¹ - v.1⁻¹)
  have : y ≠ 0 := by simp [y]; grind
  grw [re_le_norm, add_comm, K.off_diagonal, ← hP ‹_› S.g (by grw [← one_le_abs_kappa]; simp)
    {y} (by grind [mul_mem, sub_mem])]
  any_goals rw [show _ - _ = ratPoint T (S.g / S.frameScaleSq · ‹_›) y by
    simp [hd, y, field, ↓map_sub, ↓map_mul, ↓map_units_inv]]
  any_goals simp [*]
  all_goals grind [Finset.sum_nonneg, mul_nonneg]
```
