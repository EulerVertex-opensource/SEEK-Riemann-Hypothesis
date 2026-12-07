---
type: lemma
title: "Admissible Heisenberg expansion of a mixed-model name"
status: draft
source:
  kind: note
depends_on: [grh_div_mem_integral_away, grh_prim_add_char_reduction, grh_name_char_eq_translate_proj_on, grh_generator_spec, grh_is_primitive_prim_add_char, grh_reduction_surjective]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_modulus_2, grh_integral_away, grh_proj_on, grh_is_admissible_comb, grh_fin_heis_op, grh_translations, grh_name, grh_modulus_lift_fn, grh_prim_add_char, grh_std_lattice_psi0, grh_modulus_generator, grh_fin_vec_2, grh_semichar, grh_is_admissible_coeffs, grh_modulus_places, grh_modulus_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isAdmissibleComb_name"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "19-39"
  statement_hash: "985efabf249f"
  proof_hash: "2824bf56a532"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic change of basis $`X`$ for which $`X^*JX`$ is $`\mathrm{diag}(s)`$ at the infinite places and the identity at the finite places. Write $`\mathbb A_{E,f}`$ for the finite adeles, $`\widehat{\mathcal O}_E`$ for their everywhere integral subring, and $`\mathcal S(V)`$ for the adelic Heisenberg model of $`V`$.

Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md), a nonzero ideal of $`\mathcal O_E`$ coprime to its complex conjugate. Set $`R=\mathcal O_E/\mathfrak m`$ and let $`S`$ be the set of finite places dividing $`\mathfrak m`$. Write $`\mathrm{red}_{\mathfrak m}\colon\widehat{\mathcal O}_E\to R`$ for adelic reduction, $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), and $`\varrho_f(x)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`x\in\mathbb A_{E,f}^n`$. For a function $`\Psi\colon R^n\to\mathbb C`$, its [inflation](../definitions/grh_modulus_lift_fn.md) $`\widetilde\Psi=\mathrm{infl}_{\mathfrak m}(\Psi)`$ evaluates $`\Psi`$ on the coordinatewise reductions of the components at $`S`$ when those components are integral, and is zero otherwise. Write $`\mathcal N_S(\widetilde\Psi)`$ for the mixed-model operator given by the [naming map](../definitions/grh_name.md) applied to this lift.

Fix $`\Psi`$, a proposition $`p`$, a real number $`B`$, vectors $`u,v\in\mathcal S(V)`$, an algebraic integer $`g\in\mathcal O_E`$, and a natural number $`q`$. Assume $`gq\in\mathfrak m`$, every $`\Psi(a)`$ is integral away from $`q`$, and, if $`p`$ holds, $`\sum_{a\in R^n}|\sigma(\Psi(a))|\le B`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. Assume also that $`P^S_Vu=v`$. Here a complex number $`c`$ is integral away from $`q`$, that is, lies in the [subring](../definitions/grh_integral_away.md) $`\mathbb C^{\mathrm{int},q}`$, if $`|\iota(c)|_\ell\le1`$ for every prime $`\ell`$ coprime to $`q`$ and every ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$.

For every $`d\in\widehat{\mathcal O}_E`$ with $`\mathrm{red}_{\mathfrak m}(dq)=0`$, there is a finitely supported function $`r\colon\mathbb A_{E,f}^n\to\mathbb C`$ such that

```math
\mathcal N_S(\widetilde\Psi)u=\sum_{x\in\mathrm{supp}(r)}r(x)\varrho_f(x)v.
```

For each $`x`$ in the support and each coordinate $`i\in n`$, $`\overline d\,x_i`$ is integral at every finite place whose prime ideal does not contain $`q`$. For every $`x\in\mathbb A_{E,f}^n`$, $`D\,r(x)`$ is integral away from $`q`$, where $`D=\mathrm N((g))^{|n|}`$. If $`p`$ holds, then for every field automorphism $`\sigma`$ of $`\mathbb C`$ one has $`\sum_{x\in\mathrm{supp}(r)}|\sigma(r(x))|\le B`$. The default choice of $`d`$ is the diagonal image of $`g`$. The absolute ideal norm $`\mathrm N`$ is the natural cardinality of the quotient, which is zero for the zero ideal. The statement allows $`g=0`$, $`q=0`$, and $`n=\varnothing`$, with the natural-power convention $`0^0=1`$.

## Proof

Put $`A=R^n`$, $`M=|A|`$, and $`k=|n|`$. The zero vector belongs to $`A`$, so $`M>0`$, and $`M=\mathrm N(\mathfrak m)^k`$. Let $`\chi=\psi_{\mathfrak m}`$ be the [primitive additive character](../definitions/grh_prim_add_char.md) of $`R`$ and define $`\chi_b(x)=\chi(x\cdot b)`$ for $`b,x\in A`$, using the coordinate dot product over $`R`$. By [the primitivity](grh_is_primitive_prim_add_char.md) of $`\psi_{\mathfrak m}`$ and the orthogonality of a primitive additive character on a finite power,

```math
\sum_{b\in A}\chi((x-a)\cdot b)=M\,\mathbf 1_{x=a}.
```

The character law gives $`\chi(-a\cdot b)\chi_b(x)=\chi((x-a)\cdot b)`$. Evaluating at each $`x\in A`$ and applying the preceding identity gives

```math
\Psi=\sum_{a\in A}\Psi(a)\sum_{b\in A}\frac{\chi(-a\cdot b)}{M}\chi_b.
```

Both $`\mathrm{infl}_{\mathfrak m}`$ and $`\mathcal N_S`$ are complex-linear, and evaluation of the resulting operator at $`u`$ is complex-linear as well. Thus the same coefficients express the target vector in terms of $`\mathcal N_S(\widetilde{\chi_b})u`$.

Let $`t=t_{\mathfrak m}`$ be the [chosen finite idele](../definitions/grh_modulus_generator.md) of $`\mathfrak m`$, and let $`e_S`$ be the finite adele with component $`1`$ on $`S`$ and $`0`$ elsewhere. By the [surjectivity of reduction modulo a modulus](./grh_reduction_surjective.md), for each $`b\in A`$ choose a coordinatewise lift $`z_b\in\widehat{\mathcal O}_E^n`$. Define $`y_b=\overline{e_S t^{-1}z_b}`$, with scalar multiplication and conjugation taken coordinatewise. By [the identification of the name of a residue character with a Heisenberg translate of the lattice projection](grh_name_char_eq_translate_proj_on.md) and $`P^S_Vu=v`$,

```math
\mathcal N_S(\widetilde{\chi_b})u=\varrho_V(\lambda_f(y_b))v.
```

Here $`\lambda_f(y_b)`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) of $`y_b`$: it has zero infinite part and finite part $`\alpha y_b`$, where $`\alpha`$ is the idele in the Weil data. By the definition of $`\varrho_f`$, the operator $`\varrho_f(y_b)`$ is $`\varrho_V(\lambda_f(y_b))`$ multiplied by $`\eta_b=\mathrm{sc}(y_b)`$, the value of the [semicharacter](../definitions/grh_semichar.md). The definitions of $`\mathrm{sc}`$ and of the [additive character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$ express $`\eta_b`$ as a value of $`\psi_f`$ at a finite adele. Hence $`\eta_b`$ is a root of unity by the finite order of the values of $`\psi_f`$. Likewise, lifting $`-a\cdot b`$ to $`\widehat{\mathcal O}_E`$ and using [the evaluation of the primitive residue character on integral finite adeles](grh_prim_add_char_reduction.md) expresses $`\chi(-a\cdot b)`$ as a value of $`\psi_f`$. Consequently $`\zeta_{a,b}=\chi(-a\cdot b)\eta_b^{-1}`$ is a root of unity, and the target vector is

```math
\sum_{a,b\in A}\frac{\Psi(a)\zeta_{a,b}}{M}\varrho_f(y_b)v.
```

The condition $`\mathrm{red}_{\mathfrak m}(dq)=0`$ gives $`t^{-1}dq\in\widehat{\mathcal O}_E`$ by [the description of the kernel of reduction by the chosen idele](grh_generator_spec.md). Multiplying by $`e_S(z_b)_i`$ preserves integrality, as does conjugation, since complex conjugation preserves everywhere-integral finite adeles. The resulting integral adele is $`q\overline d\,(y_b)_i`$. At any finite place whose prime ideal does not contain $`q`$, the local image of $`q`$ is a unit by the valuation of an algebraic integer outside the prime of a finite place. Thus $`\overline d\,(y_b)_i`$ is integral there. This verifies the translation condition for every $`y_b`$. The default diagonal choice of $`d`$ satisfies the reduction condition because reduction agrees with the quotient map on $`\mathcal O_E`$ and $`gq\in\mathfrak m`$.

Write $`f=[E:\mathbb Q]`$. Since the absolute norm of an ideal divides the norm of each of its elements, $`gq\in\mathfrak m`$ gives

```math
\mathrm N(\mathfrak m)\mid \mathrm N((g))\,q^f.
```

Indeed, for $`gq\ne0`$ the inclusion $`(gq)\subseteq\mathfrak m`$ makes the index of $`\mathfrak m`$ divide the index of $`(gq)`$, and the latter index is $`|N_{E/\mathbb Q}(gq)|=\mathrm N((g))q^f`$. For $`gq=0`$ the right-hand side is zero, since $`f>0`$. Raising the divisibility to the $`k`$th power gives $`M\mid Dq^{fk}`$, also when $`k=0`$. By [the integrality of a quotient away](grh_div_mem_integral_away.md) from $`q`$, the complex number $`D/M`$ is therefore integral away from $`q`$.

For each $`x\in\mathbb A_{E,f}^n`$ define

```math
r(x)=\sum_{\substack{a,b\in A\\y_b=x}}\frac{\Psi(a)\zeta_{a,b}}{M}.
```

Its support is contained in the finite set of the $`y_b`$, and grouping the preceding expansion by $`y_b`$ gives the required vector identity. Under any ring homomorphism into $`\mathbb C_\ell`$, a root of unity still has a positive power equal to $`1`$, so its norm is $`1`$. Since $`D/M`$, each $`\Psi(a)`$, and each $`\zeta_{a,b}`$ are integral away from $`q`$, the subring property gives the same for every $`D r(x)`$, including the zero coefficients outside the support.

Finally, suppose $`p`$ holds and fix a field automorphism $`\sigma`$ of $`\mathbb C`$. It fixes the rational number $`1/M`$ and sends each $`\zeta_{a,b}`$ to a root of unity of complex modulus $`1`$. The triangle inequality, followed by the fact that there are exactly $`M`$ choices of $`b`$ for each $`a`$, gives

```math
\sum_{x\in\mathrm{supp}(r)}|\sigma(r(x))|
\le \frac1M\sum_{a,b\in A}|\sigma(\Psi(a))|
=\sum_{a\in A}|\sigma(\Psi(a))|\le B.
```

These are the support, integrality, and conditional size requirements of an [admissible coefficient vector](../definitions/grh_is_admissible_coeffs.md), and the vector identity shows that $`\mathcal N_S(\widetilde\Psi)u`$ is an [admissible combination](../definitions/grh_is_admissible_comb.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L19-L39)

```lean
/-- Let gq ∈ 𝔪, dq ≡ 0 mod 𝔪, let Ψ mod 𝔪 have values integral away from q and, if the
proposition p holds, all ∑|σΨ| ≤ B, and let v = P^𝔪 u (`Space.projOn`). Then Ψ ⊗ u is an
admissible combination
of the ϱ_f(x)v, d̄x integral away from q, of denominator N(g)^n and size B. -/
lemma isAdmissibleComb_name {E n : Type} [Field E] [CMType E] [WeilData E] [Fintype n] {s} (V :
  Space E n s) (𝔪 : Modulus E) {Ψ p B u v} {g : 𝓞 E} {q : ℕ} (hg : g * q ∈ 𝔪.ideal) (hΨ : ∀ x,
  Ψ x ∈ integralAway q) (hB : p → ∀ σ : ℂ ≃+* ℂ, ∑ x, ‖σ (Ψ x)‖ ≤ B) (hv : V.projOn 𝔪.places u =
  v) (d : {d // 𝔪.reduction (d * q) = 0} := ⟨algebraMap _ _ g, by
  simpa using Quotient.eq_zero_iff_mem.2 hg⟩) : IsAdmissibleComb (V.finHeisOp · v) (translations n q
  (star d.1.1)) q (absNorm (span {g}) ^ card n) p B (V.name 𝔪.places (𝔪.liftFn Ψ) u) := by
  rw [← (_ : ∑ a, Ψ a • ∑ b,
    (card (n → 𝔪.ResRing) : ℂ)⁻¹ • 𝔪.primAddChar (-a ⬝ᵥ b) • (𝔪.primAddChar <| · ⬝ᵥ b) = Ψ)]
  simp [-card_pi]
  refine .bind (.of_sum (d := 1) (by simpa) hB) _ 1 fun _ _ ↦
    .of_eq_isOfFinOrder_smul (.of_sum (fun _ _ ↦
    div_mem_integralAway (by simpa [natAbs_mul, Algebra.norm_natCast, mul_pow, ← pow_mul, absNorm,
    Submodule.cardQuot_apply] using (pow_dvd_pow_of_dvd (natCast_dvd.1 (absNorm_dvd_norm_of_mem hg))
    _))) (by simp)) (𝔪.reduction_surjective.comp_left.forall.2 fun z _ ↦ ⟨_, isOfFinOrder_ψf _, _,
    fun i w h ↦ ?_, by erw [← (𝔪.reduction_surjective (-_)).choose_spec, primAddChar_reduction,
    smul_smul, ← (stdLattice.psi₀ E).3, sub_add_cancel, name_char_eq_translate_projOn, hv]; rfl⟩)
  obtain := v_algebraMap_eq_one h,
    mem_Ô.1 (star_mem_Ô (mul_mem (by simpa [↓generator_spec] using d.2) (z i).2)) w
  simp [idem_apply]; ac_nf at *; aesop
  ext; simp [← Finset.mul_sum, ← AddChar.map_add_eq_mul, neg_add_eq_sub, ← sub_dotProduct,
    sum_addChar_dotProduct, isPrimitive_primAddChar]
```
