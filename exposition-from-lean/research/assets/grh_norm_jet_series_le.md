---
type: lemma
title: "A p-adic bound for linear functionals on scaled jets of standard data"
status: draft
source:
  kind: note
depends_on: [grh_exists_finite_part_of_is_tight_frame, grh_omega0_mem_cm_curve_lattice, grh_lattice_module_cm_curve, grh_norm_int_vacuum_le_one, grh_exists_finite_image_approx, grh_herm_mem_quad_int, grh_of_integral, grh_gap_theta_products, grh_gap_exists_is_tight_frame, grh_norm_map_psi0, grh_phi_algebra_map]
uses_definitions: [grh_space_2, grh_space_is_std, grh_standard_data, grh_jet_series, grh_int_vacuum, grh_monomial_section, grh_space_theta, grh_fin_heis_op, grh_semichar, grh_linear_series, grh_jet_scale, grh_parameters_2, grh_period_factor, grh_parameters_cm_curve, grh_fin_vec_2, grh_vacuum_scale, grh_space_finite_part, grh_area_scale]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_jetSeries_le"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "55-84"
  statement_hash: "c571119f2664"
  proof_hash: "6d84ac974ab5"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, $`K=\mathbb Q(i\sqrt d)`$, and let $`E`$ be the cyclotomic extension of $`K`$ of order $`N_1(s)`$. Write $`\Sigma`$ for the infinite places of $`E`$ and $`\Phi_\tau:E\to\mathbb C`$ for the chosen embedding over $`K`$ at $`\tau\in\Sigma`$.

Let $`I`$ be a finite index set, $`\varepsilon:I\to\mathbb Z^\times`$, and $`V`$ a [Hermitian space with an adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`I`$ and signs $`\varepsilon`$. Let $`p\in\mathbb N`$ be prime, fix a unital ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$, and take $`\delta\in\mathcal O_K`$ and $`f\in\mathcal S(V)`$. Assume that $`V`$ is [standard](../definitions/grh_space_is_std.md), meaning that its signs are all $`1`$ and its adelic point is the identity. Assume that $`f`$ lies in the [standard data](../definitions/grh_standard_data.md) $`\mathcal S^{\mathrm{std}}_\delta(V)`$, the span over $`\{a\in\mathbb C:\lVert\iota_p(a)\rVert\le1\}`$ of $`\varrho_f(x)\theta^{\mathrm{vac}}_V`$, with $`\varrho_f`$ the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) and $`\theta^{\mathrm{vac}}_V`$ the [scaled vacuum](../definitions/grh_int_vacuum.md), for $`x\in\mathbb A_{E,f}^I`$ such that every $`\delta x_t`$ is integral at every finite place over $`p`$.

Write $`T_a=T_{V,a}`$ for the [scaled jet map](../definitions/grh_jet_series.md). Its coefficient at the monomial $`z^\nu`$ is $`a^{|\nu|}/\nu!`$ times the theta functional applied to the integrated action of the Fock vector of $`z^\nu`$ on the input. Put $`s_1=\varpi_s`$, the [normalized period factor](../definitions/grh_period_factor.md), and $`\mathrm{per}=\mathrm{per}_P(s)=s_1\sqrt{2\pi/\sqrt d}/\Omega_0`$, the [Taylor expansion scale](../definitions/grh_jet_scale.md), where $`\Omega_0`$ is the chosen period. For $`R\in\mathbb R`$, let $`\mathcal T_R=\mathcal T^\theta_{\delta,R}`$ be the set of [theta product series](grh_gap_theta_products.md) with $`|I|`$ variables per place. This is the set of formal series over $`\mathbb C_p`$ that can be written as

```math
\prod_{(j,t)\in J\times I}
\bigl(\iota_{p,*}\mathrm{Tay}_0(U_{y_{j,t}}\theta_C)\bigr)
\left(\sum_{\tau\in\Sigma}\iota_p\bigl(b\,\overline{\Phi_\tau(w_j)}\bigr)z_{\tau,t}\right).
```

Here $`\iota_{p,*}`$ acts coefficientwise, $`\theta_C`$ is the normalized theta function of the [chosen CM datum](../definitions/grh_parameters_cm_curve.md) $`C=C_P`$, and $`U_yF(z)=\exp(-\pi(z\bar y+|y|^2/2)/A)F(z+y)`$ for the area $`A`$ of its period lattice $`\Lambda`$. The witnesses are a finite index set $`J`$, vectors $`w_j\in E`$ forming a tight frame with multiplicities all $`1`$ and length $`M\in\mathbb N`$, an integer $`N\in\mathbb N`$, a scalar $`b\in\mathbb C`$, and shifts $`y_{j,t}\in\mathbb C`$. They satisfy $`\gcd(p,M)=\gcd(p,N)=1`$, $`\lVert\iota_p(b)\rVert=R`$, and $`N\delta y_{j,t}\in\Lambda`$ for every $`(j,t)`$. The tight-frame condition means that $`\alpha^{-1}w_j`$ is an integral finite adele for each $`j`$, with $`\alpha`$ the finite idele of the Weil data, and that $`\sum_{j\in J}\Phi_\sigma(w_j)\overline{\Phi_\tau(w_j)}=M\mathbf 1_{\sigma=\tau}`$ for all $`\sigma,\tau\in\Sigma`$.

For every $`c\in\mathbb C`$, every $`\mathbb C`$-linear map $`L:\mathbb C[[z_{\tau,t}:(\tau,t)\in\Sigma\times I]]\to\mathbb C`$, and every $`r\in\mathbb R_{\ge0}`$, suppose that each complex formal series $`\Theta`$ satisfies

```math
\iota_{p,*}\Theta\in\mathcal T_{\lVert\iota_p(cs_1)\rVert}
\quad\Longrightarrow\quad
\lVert\iota_p(L(\Theta))\rVert\le r.
```

Then

```math
\bigl\lVert\iota_p\bigl(L(T_{c\,\mathrm{per}}f)\bigr)\bigr\rVert\le r.
```

## Proof

Write $`R_p=\{a\in\mathbb C:\lVert\iota_p(a)\rVert\le1\}`$, $`\rho_x=\varrho_V(\lambda_f(x))`$, where $`\lambda_f`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), and $`v^\circ=\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|I|}\varphi^\circ_V`$, where $`c_{\mathrm{vac}}`$ is the [vacuum scaling factor](../definitions/grh_vacuum_scale.md) and $`\varphi^\circ_V`$ the vacuum vector. The set of $`u\in\mathcal S(V)`$ with $`\lVert\iota_p(L(T_{c\,\mathrm{per}}u))\rVert\le r`$ is an $`R_p`$-submodule. Indeed, linearity and the ultrametric inequality give closure under addition, and multiplication by an element of $`R_p`$ can only decrease the norm. Thus it suffices to treat a generator $`\varrho_f(x)v^\circ`$, where every $`\delta x_t`$ is integral above $`p`$.

Put $`D=(dN_1(s))^6`$ and $`B=pD+1`$. Then $`B`$ is positive and prime to $`p`$, and $`D\le B^2`$. Apply the [existence of tight frames](grh_gap_exists_is_tight_frame.md) with length $`B^2`$ and lower multiplicity bound $`0`$. Repeat the vectors according to their multiplicities to obtain a frame $`(w_j)_{j\in J}`$ of length $`B^2`$ with all multiplicities $`1`$.

Apply the construction of [an integral finite theta vector from a tight frame](grh_exists_finite_part_of_is_tight_frame.md) with this frame, auxiliary integer $`B\in\mathcal O_K`$ of norm $`B\overline{B}=B^2\ne0`$, [monomial section](../definitions/grh_monomial_section.md) $`M_{1,0,0}`$ at every $`(j,t)`$, the CM datum $`C`$, and lattice vector $`\Omega_0\in\Lambda`$ (using [the membership](grh_omega0_mem_cm_curve_lattice.md) of $`\Omega_0`$ in the period lattice). The section has weighted degree $`1`$ and equals $`\theta_C`$. To verify the area condition, note that $`16\mid 18480\mid N_0`$ and $`N_0\mid 2(d+1)`$, so $`8\mid d+1`$ and hence $`d\equiv 7\pmod 8`$ (in particular $`-d\equiv 1\pmod 4`$). Since $`d`$ is prime, hence squarefree, the ring of integers $`\mathcal O_K`$ of $`K=\mathbb Q(i\sqrt d)`$ has $`\mathbb Z`$-basis $`(1,(1+i\sqrt d)/2)`$. By the [description of the period lattice of the chosen CM datum](grh_lattice_module_cm_curve.md), $`\Lambda=\Omega_0\mathcal O_K`$ with $`\Omega_0\in\mathbb C^\times`$, so $`(\Omega_0,\Omega_0(1+i\sqrt d)/2)`$ is a $`\mathbb Z`$-basis of $`\Lambda`$. Because any two $`\mathbb Z`$-bases of $`\Lambda`$ differ by a matrix in $`\mathrm{GL}_2(\mathbb Z)`$ of determinant $`\pm1`$, the area of the period pair of $`C`$ is

```math
A=\left|\mathrm{Im}\!\left(\overline{\Omega_0}\,\Omega_0\frac{1+i\sqrt d}{2}\right)\right|=\left|\mathrm{Im}\!\left(|\Omega_0|^2\frac{1+i\sqrt d}{2}\right)\right|=|\Omega_0|^2\frac{\sqrt d}{2}.
```

Since the frame length and the norm of the auxiliary integer $`B`$ both equal $`B^2`$, their ratio is $`B^2/B^2=1`$, so $`A=(|\Omega_0|^2/B^2)\,B^2\,\sqrt d/2`$ as required. The theorem therefore supplies $`F\in\mathcal W_f(V)`$, the [finite part](../definitions/grh_space_finite_part.md), the product formulas for its rational translates, and a vacuum expansion at $`(B,B^2)`$.

Write $`Q`$ for the cardinality of the expansion's index set, $`\mu\in\mathbb N`$ for its multiplier, and $`u_a\in\mathbb A_{E,f}^I`$ for its shifts. The expansion gives $`Bu_{a,t}\in\widehat{\mathcal O}_E`$ for every $`a,t`$, and $`Q=(B^2)^{2|\Sigma\times I|}`$. In particular, $`Q`$ is positive and prime to $`p`$, including when $`I`$ is empty. Write $`\theta_V`$ for the [theta functional](../definitions/grh_space_theta.md) on $`\mathcal S(V)`$. The frame theorem's value formula at the rational vector $`0`$ gives $`\theta_V(F)=1`$, since the Heisenberg operator at zero is the identity and every factor is $`\theta_C(0)=1`$. Apply the vacuum expansion identity with the linear form $`c_{\mathrm{vac}}^{|I|}\theta_V/Q`$. It yields

```math
v^\circ=\sum_a \lambda_a\,\rho_{-u_a}F,
\qquad
\lambda_a=\frac{\mu}{Q}\,\theta_V(\rho_{u_a}v^\circ).
```

By the definition of evaluation on $`\mathcal S(V)`$ and of $`\theta_V`$ using $`\varrho_V(0)`$, the value $`\theta_V(\rho_{u_a}v^\circ)`$ is $`v^\circ(\lambda_f(u_a))`$. Its image under $`\iota_p`$ has norm at most $`1`$, since [the scaled vacuum has](grh_norm_int_vacuum_le_one.md) $`p`$-adic norm at most one on finite adelic vectors. Also $`\lVert\iota_p(\mu)\rVert\le1`$ and $`\lVert\iota_p(Q)\rVert=1`$, the latter because natural numbers coprime to $`p`$ have norm one. Thus $`\lambda_a\in R_p`$.

Apply $`\varrho_f(x)=\mathrm{sc}(x)\rho_x`$, with $`\mathrm{sc}`$ the [semicharacter](../definitions/grh_semichar.md), to the expansion. By the composition law for finite Heisenberg operators, the term $`\rho_x\rho_{-u_a}F`$ is $`\rho_{x-u_a}F`$ times the character value $`\psi_0(\tfrac12\sum_t\overline{-u_{a,t}}x_t)`$. This value and $`\mathrm{sc}(x)`$ have norm $`1`$ after applying $`\iota_p`$ by the [unit norm of multiplicative images](grh_norm_map_psi0.md) of $`\psi_0`$, since the semicharacter is also a value of $`\psi_0`$. Consequently every coefficient after applying $`\varrho_f(x)`$ remains in $`R_p`$. It suffices to bound the image under $`\iota_p\circ L\circ T_{c\,\mathrm{per}}`$ of each $`\rho_{x-u_a}F`$.

Fix $`a`$. By [rational approximation preserving a finite Heisenberg translate](grh_exists_finite_image_approx.md) there is $`\gamma\in E^I`$ such that $`e=c_f(\gamma)-(x-u_a)`$ has integral coordinates at every finite place and $`\rho_{c_f(\gamma)}F=\rho_{x-u_a}F`$, where $`c_f(\gamma)=\alpha^{-1}\gamma`$ is the finite adelic image, the diagonal finite-adelic embedding multiplied by $`\alpha^{-1}`$. At each place over $`p`$ the identity

```math
\delta B\,c_f(\gamma)_t=B\delta x_t-\delta(Bu_{a,t})+B\delta e_t
```

shows that the left side is integral. Apply the existence of a common denominator for a finite family of finite adeles to the finite family $`\delta B\,c_f(\gamma)_t`$ to obtain a positive integer clearing its denominators at every finite place. Factor that integer as $`p^h m`$ with $`p\nmid m`$. At places over $`p`$, multiplying the already integral family by $`m`$ preserves integrality. At the other places, $`p^h`$ is a local unit by the valuation of an algebraic integer outside the prime of a place, so the integrality after multiplication by $`p^h m`$ implies integrality after multiplication by $`m`$. Hence $`c_f(mB\delta\gamma)_t`$ is integral everywhere for each $`t`$, by the $`E`$-linearity of $`c_f`$.

Use the jet product formula of the frame construction at $`\gamma`$. It expresses $`\Theta=T_{c\,\mathrm{per}}(\rho_{c_f(\gamma)}F)`$ as the product of the complex Taylor series of $`U_{y_{j,t}}\theta_C`$ substituted into the [linear forms](../definitions/grh_linear_series.md) $`\sum_\tau b\,\overline{\Phi_\tau(w_j)}z_{\tau,t}`$, where

```math
y_{j,t}=-\frac{\Omega_0}{B}\sum_{\tau\in\Sigma}\Phi_\tau(\gamma_t)\,\overline{\Phi_\tau(w_j)},
\qquad
b=\frac{\Omega_0}{B\sqrt{2\pi/\sqrt d}}\,(c\,\mathrm{per})=\frac{cs_1}{B}.
```

The denominators in the scale calculation are nonzero since $`B>0`$, $`\Omega_0`$ is a unit, and the [area scale](../definitions/grh_area_scale.md) $`\sqrt{2\pi/\sqrt d}`$ is a unit. Since $`p`$ is prime to $`B`$, the norm of $`\iota_p(b)`$ is $`\lVert\iota_p(cs_1)\rVert`$.

To check the shift condition in $`\mathcal T_{\lVert\iota_p(cs_1)\rVert}`$, take $`N=mB^2`$. Both $`N`$ and the frame length $`B^2`$ are prime to $`p`$. Since [the chosen embeddings restrict to the given embedding](grh_phi_algebra_map.md) of $`K`$,

```math
N\delta y_{j,t}=-\Omega_0\sum_{\tau\in\Sigma}\Phi_\tau(mB\delta\gamma_t)\,\overline{\Phi_\tau(w_j)}.
```

The sum belongs to the image of $`\mathcal O_K`$ in $`\mathbb C`$ by the [integrality of the Hermitian pairing on the lattice defined by the finite idele](grh_herm_mem_quad_int.md). The two required integrality conditions are the denominator calculation for $`mB\delta\gamma_t`$ and the tight-frame condition for $`w_j`$. Since $`\Omega_0`$ [is in the period lattice](grh_omega0_mem_cm_curve_lattice.md) and the lattice $`\Omega_0\mathcal O_K`$ is stable under multiplication by $`\mathcal O_K`$, the displayed value belongs to $`\Lambda`$.

Coefficientwise application of $`\iota_p`$ preserves the finite product and commutes with substitution into its zero-constant-term linear forms. We have therefore exhibited all the witnesses that $`\iota_{p,*}\Theta\in\mathcal T_{\lVert\iota_p(cs_1)\rVert}`$. The hypothesis on $`L`$ bounds $`\lVert\iota_p(L(\Theta))\rVert`$ by $`r`$. This holds for every term of the translated vacuum expansion. Closure of the bounding submodule under finite sums and scalar multiplication by $`R_p`$ gives the bound on the generator and hence on $`f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L55-L84)

```lean
/-- Let V be standard, f standard data for ι and δ, and L a ℂ-linear form on power series. If |ι
L(Θ)| ≤ r whenever ιΘ is a theta product in `Parameters.thetaProducts` with scale c·s₁, then |ι L| ≤
r at the Taylor series of f scaled by c·per. -/
lemma norm_jetSeries_le {ε} {V : Space (E P s) n ε} {p : ℕ} [q : Fact p.Prime] [PadicPlace p] {δ f}
    [V.IsStd] (hf : f ∈ standardData V δ) c (L : _ →ₗ[ℂ] ℂ) {r : NNReal} (H : ∀ Θ,
  .map ιₚ Θ ∈ P.thetaProducts s δ ‖ιₚ (c * P.periodFactor s)‖ n → ‖ιₚ (L Θ)‖ ≤
  r) : ‖ιₚ (L (V.jetSeries (c * P.jetScale s) f))‖ ≤ r := by
  let M := p * (P.d * P.N₁ s) ^ 6 + 1
  obtain ⟨hM, _, _, w, k, hw, -⟩ := (by simp [M] : p.Coprime M), P.exists_isTightFrame s (by
    unfold M; grw [← q.1.one_le]; lia : _ * 1 ≤ M * M)
  obtain ⟨F, hW, hF, -, K, y, _, hy, _, hs⟩ := exists_finitePart_of_isTightFrame V M (by simp :
    M * M ≠ 0) (by simp) hw.repeat_vectors (fun _ ↦ (1, 0)) (by simp) omega₀_mem_cmCurve_lattice
    (by simp [QuadField.area_eq_of_eq_scaledIdeal latticeModule_cmCurve])
  apply span_le (p :=
    (Valuation.leSubmodule _ r).comap (.restrictScalars _ (L ∘ₗ V.jetSeries _))).2 _ hf
  rintro _ ⟨x, h, rfl⟩
  simp_rw [intVacuum, ← by simpa [by simpa [monomialSection] using hF 0, mul_div_cancel₀, *] using
         hs <| (P.vacuumScale s ^ card n / card K) • V.θ, map_sum, map_smul]
  refine sum_mem fun j _ ↦ smul_mem _ (⟨_, mul_mem (by simp) (by simpa [hM.norm_natCast_eq_one,
    intVacuum] using norm_intVacuum_le_one : ‖_‖ ≤ 1)⟩ : embValRing) (?_ : ‖_‖ ≤ r)
  have ⟨γ, hγ, e⟩ := exists_finiteImage_approx hW (x + -y j)
  simp [finHeisOp, semichar, ↓rho_finVec, ← e]
  have ⟨_, h', hN⟩ := exists_forall_mul_mem_Ô (finiteImage (algebraMap P.K _ δ * M • γ ·))
  obtain ⟨_, m, _, ⟨⟩⟩ := WfDvdMonoid.max_power_factor h' q.1
  use H _ ⟨_, _, _, _, m * M * M, _ / M / _ * (_ * _), _, hw.repeat_vectors, by
    simp [hF, PowerSeries.map_subst, linearSeries, smul_eq_C_mul, apply_ite, monomialSection]
    rfl, by grind [q.1.dvd_mul, q.1.coprime_iff_not_dvd], by simp [hM.norm_natCast_eq_one, jetScale,
    field], fun (i, t) ↦ by convert neg_mem (mul_mem_of_quadInt _ (herm_mem_quadInt (_ * m • M • _)
    (mem_Ô.2 fun w ↦ by_cases (by simpa [finiteImage, add_sub, -smul_eq_mul] using nsmul_mem
                                    (sub_mem (nsmul_mem (add_mem h (integralAfter.of_integral hγ))
    M) (integralAfter.of_integral (hy j))) m t w ·) (by simpa [by simpa using v_algebraMap_eq_one ·,
    finiteImage, (mul_left_comm _ m.cast)] using (mem_Ô.1 (hN t) w))) (hw.1 i.1))
    omega₀_mem_cmCurve_lattice); simp [← Finset.mul_sum, mul_assoc, field]⟩
```
