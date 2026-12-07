---
type: lemma
title: "Integrality of polynomial jets of scaled theta series"
status: draft
source:
  kind: note
depends_on: [grh_norm_jet_series_le, grh_gap_theta_products, grh_gap_norm_period_factor_mul_conj_le_one, grh_gap_jet_theta_prod_integral]
uses_definitions: [lib_fischer_pairing, grh_space_2, grh_space_is_std, grh_standard_data, grh_jet_series, grh_parameters_2, grh_fin_heis_op, grh_int_vacuum, grh_jet_scale, grh_period_factor, grh_parameters_cm_curve]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_jet_jetSeries_le_one"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "89-96"
  statement_hash: "adb7dce2e2e9"
  proof_hash: "453f4eef9f9c"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Take $`s\in\mathbb N`$, put $`K=\mathbb Q(i\sqrt d)`$, and let $`E`$ be the cyclotomic extension of $`K`$ of level $`N_1(s)`$ with its prescribed CM type and Weil data. Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with an adelic point](../definitions/grh_space_2.md) for $`(E,n,\varepsilon)`$ that is [standard](../definitions/grh_space_is_std.md), meaning that all its signs are $`1`$ and its adelic point is the identity. Set $`X=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$.

Let $`p`$ be any prime, fix a $`p`$-adic place $`\iota_p:\mathbb C\to\mathbb C_p`$, and let $`R=\mathcal O_{\iota_p}=\{z\in\mathbb C:|\iota_p(z)|_p\le 1\}`$ be its valuation subring. For any nonzero $`\delta\in\mathcal O_K`$, take $`f\in\mathcal S(V)`$ in the [standard data](../definitions/grh_standard_data.md) $`\mathcal S^{\mathrm{std}}_\delta(V)`$. This is the $`R`$-span of $`\varrho_f(x)\theta^{\mathrm{vac}}_V`$, where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) and $`\theta^{\mathrm{vac}}_V`$ the [scaled vacuum](../definitions/grh_int_vacuum.md), over finite adelic vectors $`x`$ for which each coordinate of $`\delta x`$ is integral at every finite place of $`E`$ above $`p`$.

For every $`Q\in R[z_x:x\in X]`$ and $`Q'\in\mathbb C[z_x:x\in X]`$, if $`Q'`$ is the image of $`Q`$ under coefficient inclusion, then

```math
\left|\iota_p\!\left(Q'(\partial)\,T_{V,\overline\delta\,d\,\mathrm{per}_P(s)}f\,\big\rvert_0\right)\right|_p\le 1.
```

Here $`\delta`$ is viewed in $`\mathbb C`$ via $`K\subseteq\mathbb C`$, and the [Taylor expansion scale](../definitions/grh_jet_scale.md) is $`\mathrm{per}_P(s)=\varpi_s\sqrt{2\pi/\sqrt d}/\Omega_0`$, with $`\varpi_s`$ the [normalized period factor](../definitions/grh_period_factor.md). The [scaled theta jet series](../definitions/grh_jet_series.md) $`T_{V,a}f`$ has coefficient $`a^{|\nu|}\theta_V(I_V(v_\nu)f)/\nu!`$ at $`z^\nu`$, where $`I_V`$ is the integrated Heisenberg representation, $`v_\nu`$ is the Fock vector of $`z^\nu`$ and $`\nu!=\prod_{x\in X}\nu_x!`$. The [jet](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) is the finite coefficient pairing $`Q'(\partial)F\rvert_0=\sum_{\nu\in\mathrm{supp}(Q')}\nu!\,[z^\nu]Q'\,[z^\nu]F`$.

## Proof

Use the coefficient inclusion to identify $`Q'`$ with the image of $`Q`$. Put $`a=\overline\delta\,d`$, $`u=\varpi_s`$, and let $`C=C_P`$ be the [chosen CM datum](../definitions/grh_parameters_cm_curve.md). Apply the $`p`$-adic [bound for linear functionals on scaled jets of standard data](grh_norm_jet_series_le.md) with scalar $`a`$, linear functional $`F\mapsto Q'(\partial)F\rvert_0`$, and bound $`1`$. By $`f\in\mathcal S^{\mathrm{std}}_\delta(V)`$, it suffices to prove the bound for every complex formal series $`F`$ whose coefficientwise image $`\iota_{p,*}F`$ belongs to the set $`\mathcal T^\theta_{\delta,r}`$ of [theta product series](grh_gap_theta_products.md) with $`r=|\iota_p(au)|_p`$ and $`n`$ variables per place.

Take such an $`F`$. Unpack its theta product witnesses, writing $`J`$ for the finite frame index set, $`w_j\in E`$ for the frame vectors, $`m\in\mathbb N`$ for the natural multiplier of $`\delta`$, $`b\in\mathbb C`$ for the common scale, and $`y_i\in\mathbb C`$ for the shifts indexed by $`i=(j,k)\in I=J\times n`$. In particular $`p`$ is coprime to $`m`$, $`|\iota_p(b)|_p=|\iota_p(au)|_p`$, and $`m\delta y_i\in \Lambda_C`$ for each $`i`$. The image $`\iota_{p,*}F`$ is the product over $`i`$ of the coefficientwise $`\iota_p`$-images of the Taylor series at zero of the level-one twisted translates of the theta function of $`C`$ by $`y_i`$, each substituted at the linear form with coefficients

```math
c_{(j,k),(\tau,\ell)}=
\begin{cases}
\iota_p\!\left(b\,\overline{\Phi_\tau(w_j)}\right),&\ell=k,\\
0,&\ell\ne k.
\end{cases}
```

Here $`\Phi_\tau`$ is the chosen complex embedding at the infinite place $`\tau`$. The tight frame condition includes $`\alpha^{-1}w_j\in\widehat{\mathcal O}_E`$ in the finite adeles, where $`\alpha`$ is the finite idele of the Weil data. Thus the [integrality bound for the period factor times a conjugate frame coordinate](grh_gap_norm_period_factor_mul_conj_le_one.md) gives $`|\iota_p(u\,\overline{\Phi_\tau(w_j)})|_p\le 1`$ for each $`j,\tau`$.

Set $`D=m\delta`$. It lies in the complex image of $`\mathcal O_K`$. Since natural numbers coprime to $`p`$ have norm one, $`|m|_p=1`$ in $`\mathbb C_p`$, so $`m\ne0`$ and $`D\ne0`$. For $`\ell=k`$, multiplicativity, the scale equality for $`b`$, and $`\overline D=m\overline\delta`$ give

```math
\left|\frac{\iota_p(\overline D)^{-1}c_{(j,k),(\tau,k)}}{d}\right|_p
=\frac{|\iota_p(b)|_p\,|\iota_p(\overline{\Phi_\tau(w_j)})|_p}{|m|_p\,|\iota_p(\overline\delta)|_p\,|d|_p}
=\left|\iota_p\!\left(u\,\overline{\Phi_\tau(w_j)}\right)\right|_p\le 1.
```

The denominators are nonzero because a field embedding is injective and $`d`$ is a positive prime. For $`\ell\ne k`$ the coefficient is zero, so the same bound holds. Also $`D y_i\in \Lambda_C`$ by the product witnesses.

The parameter conditions give $`d\equiv7\pmod 8`$, so the [integrality theorem for jets of products of theta translates on a CM lattice](grh_gap_jet_theta_prod_integral.md) applies to $`C`$, the coefficient array $`c`$, the multiplier $`D`$, the shifts $`y_i`$, and $`Q`$. Indeed, $`R`$ is the preimage under $`\iota_p`$ of the valuation ring of $`\mathbb C_p`$. This theorem puts $`(\iota_{p,*}Q')(\partial)(\iota_{p,*}F)\rvert_0`$ in that valuation ring. Since the jet pairing commutes with change of coefficients, this is $`\iota_p(Q'(\partial)F\rvert_0)`$, whose norm is therefore at most $`1`$. This verifies the hypothesis of the $`p`$-adic bound for linear functionals on scaled jets and gives the stated bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L89-L96)

```lean
/-- Integrality of jets: for V standard, 0 ≠ δ ∈ 𝓞_K, f in the module `Parameters.standardData` of δ
and Q' a complex polynomial with coefficients in ι⁻¹𝔬, the jet along Q' of the Taylor series of f
scaled by δ̄·d·per has |ι(·)|_p ≤ 1. -/
lemma norm_jet_jetSeries_le_one {P s n} [Fintype n] {ε} {V : Space (E P s) n ε} [V.IsStd] {p}
  [Fact p.Prime] [PadicPlace p] {δ} (h0 : δ ≠ 0) {f} (hf : f ∈ standardData V δ) {Q Q'} : .map
  embValRing.subtype Q = Q' → ‖ιₚ (jet ℂ Q' (V.jetSeries (star ↑δ * P.d * P.jetScale s) f))‖ ≤ 1
  | rfl => norm_jetSeries_le hf _ _ (r := 1) fun _ ⟨_, _, _, _, m, _, _, hw, _, hk, _, hy⟩ ↦ by
    have := hk.2.norm_natCast_eq_one ℂ_[p]
    simpa [map_jet, *] using! P.cmCurve.jet_theta_prod_integral (by simpa [apply_ite, ite_apply,
      field, *, ne] using (fun _ _ ↦ norm_periodFactor_mul_conj_le_one (hw.1 _))) ⟨m * δ,
      rfl⟩ (by clear * - h0 this; aesop) hy Q
```
