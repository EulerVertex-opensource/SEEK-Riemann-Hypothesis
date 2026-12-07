---
type: lemma
title: "Frobenius’ dimension formula and spanning by twisted translations"
status: draft
source:
  kind: note
depends_on: [lib_theta_group_irreducible]
uses_definitions: [grh_theta_shift_end, grh_is_appell_humbert, grh_quot_mean, grh_riemann_form, grh_real_complex_form_dual_lattice, grh_theta_space]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsAppellHumbert.finrank_sq_eq_relIndex"
  module: "Lib.Shimura.ComplexTheta.ThetaDimension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/ComplexTheta/ThetaDimension.lean"
  lines: "148-197"
  statement_hash: "a58351e051fa"
  proof_hash: "e3444f23e208"
---

## Statement

Let $`V`$ be a finite-dimensional complex normed vector space and let $`L`$ be a discrete $`\mathbb Z`$-submodule of $`V`$ whose real span is $`V`$. Let $`B`$ be a continuous real-linear map from $`V`$ to the space of continuous complex-linear maps $`V\to\mathbb C`$, written as a form $`B(u,v)`$. Let $`E_B`$ be its [Riemann form](../definitions/grh_riemann_form.md):

```math
E_B(u,v)=\frac{\mathrm{Im}(B(u,v)-B(v,u))}{2\pi}.
```

Let $`\chi\colon V\to\mathbb C`$. Assume that $`\mathrm{Re}B(u,v)=\mathrm{Re}B(v,u)`$ for all $`u,v\in V`$, that $`|\chi(l)|=1`$ for every $`l\in L`$, and that

```math
\chi(l+m)=\chi(l)\chi(m)\exp(\pi i E_B(m,l))\qquad(l,m\in L).
```

Assume also that $`E_B(u,iu)>0`$ for every nonzero $`u\in V`$. Let $`L^\perp=\{a\in V:E_B(a,l)\in\mathbb Z\text{ for every }l\in L\}`$ be the [dual lattice](../definitions/grh_real_complex_form_dual_lattice.md). Let $`\Theta_L(B,\chi)`$ be the [theta space](../definitions/grh_theta_space.md), the complex vector space of entire functions $`f\colon V\to\mathbb C`$ such that

```math
f(z+l)=\chi(l)\exp\!\bigl(B(l,z)+B(l,l)/2\bigr)f(z)\qquad(l\in L,\ z\in V).
```

For $`a\in L^\perp`$ let $`\mathrm{sh}^B_a`$ be the [twisted translation](../definitions/grh_theta_shift_end.md), the complex-linear endomorphism of $`\Theta_L(B,\chi)`$ given by

```math
(\mathrm{sh}^B_af)(z)=\exp\!\bigl(-B(a,z)-B(a,a)/2\bigr)f(z+a).
```

Then the complex span of $`\{\mathrm{sh}^B_a:a\in L^\perp\}`$ is $`\mathrm{End}_{\mathbb C}(\Theta_L(B,\chi))`$, and

```math
\bigl(\dim_{\mathbb C}\Theta_L(B,\chi)\bigr)^2=[L^\perp:L],\qquad \dim_{\mathbb C}\Theta_L(B,\chi)>0.
```

Here $`[L^\perp:L]`$ is the additive subgroup index, and both the dimension and the index are finite under the hypotheses.

## Proof

We derive the statement from [irreducibility of the theta group representation](../library/birkenhake_complex_abelian_varieties/assets/lib_theta_group_irreducible.md). The cited result uses the canonical factor of automorphy $`\chi(l)\exp(\pi H(z,l)+\frac\pi2H(l,l))`$ of a positive definite Hermitian form $`H`$, linear in its first variable, and a semicharacter for $`E=\mathrm{Im}H`$. Here the factor is built from a form $`B`$ that is only real-linear in its first variable. The two normalizations differ by a symmetric complex bilinear form; this multiplies theta functions by a Gaussian and intertwines the twisted translations, so it changes nothing. The spanning statement is then Burnside's theorem for the irreducible representation of the theta group. If $`V=0`$, then $`L=L^\perp=0`$, $`\chi(0)=1`$ (the cocycle identity at $`l=m=0`$ and $`|\chi(0)|=1`$), $`\Theta_L(B,\chi)=\mathbb C`$ and $`\mathrm{sh}^B_0=\mathrm{id}`$, so everything holds; assume $`V\ne0`$.

**Change of normalization.** Put $`T(u,v)=\frac i2\bigl(B(iu,v)+iB(u,v)\bigr)`$ and $`B'=B+T`$, so $`B'(u,v)=\frac12\bigl(B(u,v)+iB(iu,v)\bigr)`$. Using that $`B`$ is complex-linear in $`v`$ and that $`\mathrm{Re}B`$ is symmetric, one checks that $`T`$ is complex bilinear and symmetric, that $`B'(iu,v)=-iB'(u,v)`$, that $`\mathrm{Re}B'`$ is symmetric and that $`\mathrm{Im}B'(u,v)=\pi E_B(u,v)`$. Hence $`H(v,u)=B'(u,v)/\pi`$ is a Hermitian form, linear in its first variable, with $`\mathrm{Im}H(v,u)=E_B(u,v)`$, and $`E_{B'}=E_B`$ because $`T`$ is symmetric. Since $`B'(u,iu)=iB'(u,u)`$ with $`B'(u,u)`$ real, $`H(u,u)=\mathrm{Im}B'(u,iu)/\pi=E_B(u,iu)>0`$ for $`u\ne0`$: $`H`$ is positive definite. Exchanging $`l`$ and $`m`$ in the cocycle identity and using $`|\chi|=1`$ gives $`\exp(2\pi iE_B(m,l))=1`$, so $`E=\mathrm{Im}H`$ is integral on $`L`$ and $`\chi`$ is a semicharacter for $`H`$ in the cited sense. Write $`\mathscr L`$ for the line bundle on $`X=V/L`$ associated to $`(H,\chi)`$ in the cited result. Its dual lattice $`\Lambda(\mathscr L)`$ is $`L^\perp`$.

For a function $`g`$ on $`V`$ put $`(\mathcal Mg)(z)=\exp(T(z,z)/2)\,g(z)`$. Since $`T(z+a,z+a)/2=T(z,z)/2+T(a,z)+T(a,a)/2`$, the operator $`\mathcal M`$ maps $`\Theta_L(B,\chi)`$ isomorphically onto $`\Theta_L(B',\chi)`$, and $`\mathcal M\circ\mathrm{sh}^B_a=\mathrm{sh}^{B'}_a\circ\mathcal M`$ for every $`a\in V`$. So it suffices to prove the statement for $`B'`$. Now $`\Theta_L(B',\chi)`$ is the space of entire $`f`$ with $`f(z+l)=\chi(l)\exp(\pi H(z,l)+\frac\pi2H(l,l))f(z)`$, the classical theta functions, which represent $`H^0(X,\mathscr L)`$; and $`\mathrm{sh}^{B'}_af(z)=\exp(-\pi H(z,a)-\frac\pi2H(a,a))f(z+a)`$.

**Dimension and index.** By the cited result, $`K(\mathscr L)=L^\perp/L`$ is finite and $`|K(\mathscr L)|=(\dim H^0(X,\mathscr L))^2`$. Hence $`[L^\perp:L]=(\dim_{\mathbb C}\Theta_L(B,\chi))^2`$, which is at least $`1`$, so the dimension is finite and positive.

**Spanning.** In the model of canonical theta functions, an element of the theta group $`\mathcal G(\mathscr L)`$ lying over the class of $`a\in L^\perp`$ acts as a nonzero scalar multiple of $`\mathrm{sh}^{B'}_a`$, and every $`\mathrm{sh}^{B'}_a`$ with $`a\in L^\perp`$ arises in this way. The cited result says that this representation is irreducible. It is finite-dimensional, so by Burnside's theorem the operators by which $`\mathcal G(\mathscr L)`$ acts span $`\mathrm{End}_{\mathbb C}(H^0(X,\mathscr L))`$. Hence the $`\mathrm{sh}^{B'}_a`$, $`a\in L^\perp`$, span $`\mathrm{End}_{\mathbb C}(\Theta_L(B',\chi))`$, and transporting by $`\mathcal M`$, the [twisted translations](../definitions/grh_theta_shift_end.md) $`\mathrm{sh}^B_a`$ span $`\mathrm{End}_{\mathbb C}(\Theta_L(B,\chi))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/ComplexTheta/ThetaDimension.lean#L148-L197)

```lean
/-- For Appell–Humbert data with positive Riemann form, the twisted translations by the dual
lattice span the endomorphisms of the space of theta functions, whose dimension is positive
and has square the index of L in the dual lattice.

Known result: Frobenius' dimension formula and irreducibility of the theta group. -/
lemma IsAppellHumbert.finrank_sq_eq_relIndex : span ℂ (Set.range hB.thetaShiftEnd) = ⊤ ∧
  finrank ℂ (B.thetaSpace χ) ^ 2 = L.toAddSubgroup.relIndex B.dualLattice.toAddSubgroup ∧ 0 <
  finrank ℂ (B.thetaSpace χ) := let T := (I / 2) • (B ∘L .lsmul ℝ ℂ I + I • B)
  have {u v} : T u v = T v u := by
    simpa [T, Complex.ext_iff, hB.1, add_comm] using hB.1 (I • u) (I • v)
  have A : IsAppellHumbert (B + T) χ := by simp_all [riemannForm]
  have ⟨_, _, h, _, w, k⟩ :=
    A.poincareSeries_spec (by clear this A; simp_all [T, riemannForm]; grind)
  let N := (L.submoduleOf _).toAddSubgroup
  have up {n s} (hs : LinearIndependent ℂ s) : ∃ ψ : _ →ₗ[ℂ] _ ⧸ N → ℂ, (⇑ψ).Injective :=
    let P s t b x := (T b b / 2).exp * ∑ i, conj (B.thetaShift x (s i) 0) * B.thetaShift x (t i) b
    have (f : B.thetaSpace χ) : Continuous ↿(B.thetaShift · f) :=
      .mul (by fun_prop) (f.2.1.continuous.comp (by fun_prop))
    have p {s t b} : IsContPeriodic _ (P s t b) := ⟨by fun_prop, (by
      simp_all [add_comm ·, P, hB.thetaShift_add_mem, mul_mul_mul_comm _ (conj _)])⟩
    let m s t b := quotMean L.toAddSubgroup (P s t b)
    have d s t : Differentiable ℂ (m s t) := fun b ↦
      ((isAnalyticFamily_of_differentiable (.of_forall fun _ _ ↦
      ⟨((isQuotientMap_mk _).continuous_lift_prod_right (by simp [p.apply_out_mk]; fun_prop)
      ).continuousAt, by have := (t · |>.2.1); fun_prop⟩)).analyticAt_integral _).differentiableAt
    have k s t b : m t s (-b) = conj (m s t b) := (quotMean_translate p b).symm.trans (by
   simp [m, P, T, quotMean, mul_sum, thetaShift, ← exp_conj, ← mul_assoc, mul_right_comm _ (conj _),
    add_comm b]; congr! 6; simp [Complex.ext_iff, hB.1]; bound)
    have Z {s t} (h : m s t 0 = 0) b := by simpa [*] using congrArg (‖·‖) ((((d s t).comp
      differentiable_id.neg).neg.mul (d t s)).cexp.apply_eq_apply_of_bounded
      (isBounded_iff_forall_norm_le.2 ⟨1, by simp [k, mul_nonneg]⟩) b 0)
    ⟨.pi fun q ↦ ⟨⟨(m (thetaShiftEnd q.out ∘ s) · 0), by intros; erw [← integral_add] <;> simp [m,
      quotMean, P, ↓p.integrable_out]⟩, by simp [m, P, mul_left_comm]⟩, .of_ker _
    fun t ht ↦ by ext i y; simpa using linearIndependent_iff.1 hs (conj <| t · |>.1 y) (by
      ext x; simpa [P, thetaShift, mul_mul_mul_comm] using
        hp.isDualFamily.eq_zero_of_coeff (@p t s (x - y)) (fun a _ ↦ by
      have ⟨⟨l, (h : ↑l ∈ L)⟩, e⟩ := mk_out_eq_add N a
      simpa [P, hB.thetaShift_add_mem, *, hB.thetaShift_comm _ a, A.ne_zero, thetaShift_apply B a,
        mul_left_comm
        (conj _), mul_left_comm (exp (_ * _)) (exp _)] using Z congr($ht a) (_ - a)) y) i⟩
  have := @ofFinite (_ ⧸ N) ((finiteQuotient_iff _).2 (by
    simp [ZLattice.rank ℝ, (submoduleOfEquivOfLe hB.le_dualLattice).finrank_eq]))
  have x := of_riemannForm_eq hB (by simp [riemannForm, *]) (by simp) (h w)
  have := Finite.pi_iff.1 ((@up _ ![⟨_, x⟩] (by simp; tauto)).elim .of_injective) 0
  have li := ((iSupIndep.iInf _ fun y ↦ End.eigenspaces_iSupIndep
    (.mulLeftRight _ (hB.thetaShiftEnd (-y), thetaShiftEnd y))).comp (f := fun (q : _ ⧸ N) y ↦
    B.riemannPhase q.out y.1) fun _ _ h ↦ out_equiv_out.1 (leftRel_apply.2 (hp.isDualFamily.5 _
    (by simp_all [exp_add, exp_neg])))).linearIndependent _ (v := (thetaShiftEnd ·.out)) (by
    simp [DFunLike.ext_iff, Subtype.ext_iff, thetaShift, ← mul_assoc, add_assoc]
    grind [sub_eq_riemannForm]) fun q
    h ↦ by simpa [thetaShift, k] using congr(($h ⟨_, x⟩).1 (w - q.out))
  have e := li.fintype_card_le_finrank.antisymm (by
    simpa using finrank_le_iff_exists_linearMap.2 (up (finBasis ..).linearIndependent))
  ⟨eq_top_mono (by gcongr; simp) (li.span_eq_top_of_card_eq_finrank e),
    .trans (by simp) (e ▸ card_eq_nat_card), pos_of_ne_zero (by simp [·] at e)⟩
```
