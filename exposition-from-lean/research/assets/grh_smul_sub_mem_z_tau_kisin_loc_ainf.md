---
type: lemma
title: "Divisibility by $`z\\tau`$ of Galois differences on the localized Kisin module"
status: draft
source:
  kind: note
depends_on: [grh_frame_theorem, grh_smul_mem_kisin_ainf, grh_form_gal_smul, grh_kisin_ainf_le_frac_span, grh_pow_smul_gal_sub_mem_span_of_dvd, grh_z_tau_mul_e_dvd_smul_sub, grh_z_tau_unit_smul, grh_frob_e_smul_mem_kisin_loc_ainf_iff, grh_gal_smul_mem_kisin_loc_ainf, grh_gap_tau_mul_z_pow_dvd, grh_gap_tau_mul_z_dvd_smul_sub]
uses_definitions: [grh_gal_monoid, grh_kisin_loc, grh_z_tau_unit, grh_kisin_loc_ainf, grh_z_tau, grh_kisin_ainf, grh_value_field, grh_jump_bound, grh_kisin_module, grh_crys_forms, grh_frac_span, grh_bicommutant, grh_fixes_theta_z]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.smul_sub_mem_zTau_kisinLocAinf"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "176-188"
  statement_hash: "421815ef5c52"
  proof_hash: "aea01491216e"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$ with subgroup $`\Gamma'`$ and chart ring $`S`$. Let $`O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`O`$, with underlying module $`T`$ and representation $`\rho`$. Put $`A_{\inf}=W(\mathcal O_C^\flat)`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$. Take $`x\in V`$, and let $`g`$ lie in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'=\{(\varphi^0,\gamma):\gamma\in\Gamma'\}`$ of $`k`$. For $`g=(\varphi^0,\gamma)`$ the action on $`V`$ is given by $`g\cdot(w\otimes t)=j(\gamma)(w)\otimes\rho(\gamma)t`$.

Write $`z`$ for the chart coordinate, $`\tau=[\varepsilon^{1/p}]-1`$ using the chosen Teichmüller lift, and $`\delta=z\tau\in A_{\inf}`$, the [chart element](../definitions/grh_z_tau.md) $`\tau z`$. Let $`\delta_W`$ be its image as a [unit](../definitions/grh_z_tau_unit.md) in $`W(C^\flat)`$. Let $`M=\mathfrak M_{\inf}(L)`$ be the [Kisin module](../definitions/grh_kisin_ainf.md) and $`M_{\mathrm{loc}}=\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ its [saturation](../definitions/grh_kisin_loc_ainf.md). Thus $`M_{\mathrm{loc}}`$ consists of the vectors carried into $`M`$ by some finite product of the chart scalars $`\varphi^a(E)`$, $`a\in\mathbb N`$, with the empty product allowed. The hypothesis that $`x`$ lies in the [localized Kisin module](../definitions/grh_kisin_loc.md) $`\mathfrak M^{\mathrm{loc}}(L)`$ means that $`x\in M_{\mathrm{loc}}`$ and that $`\mu(x)`$ lies in the [value field](../definitions/grh_value_field.md) $`\mathcal K_0`$ for every $`\mu\in\mathcal F_L`$. Here $`\mathcal F_L`$ consists of the $`A_{\inf}`$-linear maps $`\mu:V\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho(\gamma)t)=j(\gamma)\cdot\mu(1\otimes t)`$ for all $`t\in T`$ and $`\gamma\in\Gamma'`$.

If $`x\in\mathfrak M^{\mathrm{loc}}(L)`$, then
```math
\delta_W^{-1}\cdot(g\cdot x-x)\in M_{\mathrm{loc}}.
```

## Proof

Fix $`g=(\varphi^0,\gamma)`$. Write $`D(y)=\delta_W^{-1}\cdot(g\cdot y-y)`$, and let $`b=w_{\max}(L)`$ be the [jump bound](../definitions/grh_jump_bound.md). We apply induction on saturation to the predicate $`y\in\mathfrak M^{\mathrm{loc}}(L)\Rightarrow D(y)\in M_{\mathrm{loc}}`$, with starting submodule $`M`$ and generators $`\varphi^a(E)`$ for $`a\in\mathbb N`$. This predicate keeps the value-field condition available in the base case. The initial membership in the saturation follows from $`x\in\mathfrak M^{\mathrm{loc}}(L)`$.

For the base case, suppose $`y\in M`$ and $`y\in\mathfrak M^{\mathrm{loc}}(L)`$. Then $`y`$ lies in the [Kisin module](../definitions/grh_kisin_module.md) over $`S`$ $`\mathfrak M(L)`$, because it belongs to $`M`$ and satisfies the value-field condition. Since $`\gamma\in\Gamma'`$, conjugation by $`\gamma`$ preserves $`\Gamma'`$. Hence [Galois stability of the Kisin lattice](grh_smul_mem_kisin_ainf.md) gives $`g\cdot y\in M`$, so $`w=g\cdot y-y\in M`$.

Use the divisibility criterion, item 5 of the [frame theorem](grh_frame_theorem.md), with divisor $`\delta`$ and vector $`w`$. Its scalar hypothesis is that for every $`m\in\mathbb N`$ and $`r\in A_{\inf}`$, divisibility of the image of $`E^m r`$ by the image of $`\delta`$ in $`B^+`$ implies $`\delta\mid r`$ in $`A_{\inf}`$. This is [the divisibility property](grh_gap_tau_mul_z_pow_dvd.md) of $`\tau z^n`$ for the chart, with the exponent $`n`$ of $`z`$ equal to one. The remaining hypothesis is that $`E^{2b}\mu(w)`$ belongs to the $`B^+`$-span of the image of $`\delta`$ in $`B_{\mathrm{dR}}`$, for every [crystalline form](../definitions/grh_crys_forms.md) $`\mu\in\mathcal F_L^{\mathrm{cris}}`$.

Fix such a $`\mu`$. It lies in $`\mathcal F_L`$, and $`y\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$, the [saturation](../definitions/grh_frac_span.md) of the $`A_{\inf}`$-span, because [the Kisin module lies in that saturation](grh_kisin_ainf_le_frac_span.md). Thus [Galois equivariance of lattice forms on the saturated span](grh_form_gal_smul.md) and linearity give $`\mu(w)=j(\gamma)\cdot\mu(y)-\mu(y)`$. The preceding clause (item 4) of the same frame theorem gives $`s`$ in the [bicommutant](../definitions/grh_bicommutant.md) $`S_B\subseteq B^+`$ whose image in $`B_{\mathrm{dR}}`$ equals $`E^b\mu(y)`$, because $`y\in\mathfrak M(L)`$. The chart axiom on $`\Gamma'`$ shows that $`j(\gamma)`$ [fixes](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$. Therefore [the image](grh_gap_tau_mul_z_dvd_smul_sub.md) of $`\delta`$ divides $`j(\gamma)\cdot u-u`$ in $`B^+`$ for every $`u\in S_B`$. Applying [the divisibility of a Galois difference after multiplication by the square of a chart power](grh_pow_smul_gal_sub_mem_span_of_dvd.md) with this divisibility, the exponent $`b`$, and the witness $`s`$ gives the required membership of $`E^{2b}\mu(w)`$ in the span. The frame theorem now gives $`w\in\delta M`$. The action of $`\delta`$ on $`V`$ agrees with that of $`\delta_W`$, since [the unit representing the chart scalar has the same action](grh_z_tau_unit_smul.md). Applying the inverse unit to a witness for $`w\in\delta M`$ shows that $`D(y)\in M\subseteq M_{\mathrm{loc}}`$.

For the induction step, fix $`a\in\mathbb N`$ and suppose the predicate holds for $`\varphi^a(E)\cdot y`$. Assume $`y\in\mathfrak M^{\mathrm{loc}}(L)`$. Since $`\varphi^a(E)\in S`$ and $`\mathfrak M^{\mathrm{loc}}(L)`$ is an $`S`$-submodule, $`\varphi^a(E)\cdot y\in\mathfrak M^{\mathrm{loc}}(L)`$, and the induction hypothesis gives $`D(\varphi^a(E)\cdot y)\in M_{\mathrm{loc}}`$. Applying [divisibility](grh_z_tau_mul_e_dvd_smul_sub.md) by $`z\tau E`$ of Galois differences to $`\varphi^a(E)\in S`$ gives $`c\in A_{\inf}`$ with $`g\cdot \varphi^a(E)-\varphi^a(E)=\delta E c`$. By semilinearity and commutativity of the scalars,
```math
\begin{aligned}
 g\cdot(\varphi^a(E)\cdot y)-\varphi^a(E)\cdot y
 &=\varphi^a(E)\cdot(g\cdot y-y)+(g\cdot \varphi^a(E)-\varphi^a(E))\cdot(g\cdot y),\\
 D(\varphi^a(E)\cdot y)&=\varphi^a(E)\cdot D(y)+(Ec)\cdot(g\cdot y).
\end{aligned}
```
The second equality uses the agreement of the actions of $`\delta`$ and $`\delta_W`$ and cancellation by the inverse unit. Since $`y\in M_{\mathrm{loc}}`$, [Galois stability of the saturated Kisin lattice](grh_gal_smul_mem_kisin_loc_ainf.md) gives $`g\cdot y\in M_{\mathrm{loc}}`$. The correction term $`(Ec)\cdot(g\cdot y)`$ belongs to $`M_{\mathrm{loc}}`$ by scalar closure. Subtracting it gives $`\varphi^a(E)\cdot D(y)\in M_{\mathrm{loc}}`$, and [the cancellation of a Frobenius iterate of the chart element in the saturated Kisin lattice](grh_frob_e_smul_mem_kisin_loc_ainf_iff.md) gives $`D(y)\in M_{\mathrm{loc}}`$. This proves the induction step. Applying the resulting predicate to $`x`$ and its given membership in $`\mathfrak M^{\mathrm{loc}}(L)`$ proves the assertion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L176-L188)

```lean
/-- For x in 𝒩 and g in Γ', gx − x is divisible by zτ in A_inf·𝒩, i.e. (gx − x)/(zτ) lies in
A_inf·𝒩: the factor zτ can be split off. -/
lemma smul_sub_mem_zTau_kisinLocAinf (g : k.galMonoid) (hx : x ∈ L.kisinLoc) : k.zTauUnit⁻¹ •
  (g • x - x) ∈ kisinLocAinf := saturateBy_induction hx.1 (fun x m b ↦ have ⟨_, γ, rfl⟩ := g
  frame_theorem.1.2.2.2.rec fun u v ↦ le_saturateBy (mem_smul_set_iff_inv_smul_mem.1 (v _ (pow_one
    k.z.1 ▸ k.chart.tau_mul_z_pow_dvd) _ (sub_mem (smul_mem_kisinAinf (by bound) m) m) fun μ e ↦
    map_sub μ .. ▸ form_gal_smul ⟨_, γ, rfl⟩ e.1 (kisinAinf_le_fracSpan
    m) ▸ pow_smul_gal_sub_mem_span_of_dvd (k.tau_mul_z_dvd_smul_sub (fixes _)) (u μ e x ⟨m, b.2⟩))))
  (fun a y H e ↦ (zTau_mul_E_dvd_smul_sub g (k.frobE a)).rec
  fun c f ↦ by simpa [smul_distrib_smul, eq_add_of_sub_eq' f, add_smul, mul_assoc, mul_smul k.zTau,
  ← zTauUnit_smul, add_sub_right_comm, ← smul_sub, smul_comm _ (k.frobE a).1,
  frobE_smul_mem_kisinLocAinf_iff, add_mem_cancel_right,
  smul_mem, gal_smul_mem_kisinLocAinf e.1] using H (smul_mem _ _ e)) hx
```
