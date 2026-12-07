---
type: lemma
title: "Level-one lift-ideal membership from a Galois difference"
status: draft
source:
  kind: note
depends_on: [grh_exists_lift_of_mem_lift_ideal, grh_frob_e_unit_zpow_mem_with_exponents, grh_smul_sub_mem_z_tau_unit_smul_of_deep, grh_mem_with_exponents_of_mem_hodge_fil, grh_smul_sub_mem_with_exponents, grh_value_at_smul_sub, grh_smul_sub_mem_hodge_fil_of_value_field, grh_value_at_mem_value_field, grh_frob_group_smul_smul, grh_z_tau_unit_smul, grh_gal_smul_letter_proj, grh_z_tau_mul_e_dvd_smul_sub, grh_mem_lift_ideal_iff, grh_constant_at_mem_loc_letter_part]
uses_definitions: [lib_ainf_cyclotomic_elements, grh_gal_monoid, grh_lift_ideal, grh_z_tau, grh_frob_exponent, grh_std_exponent, grh_z_tau_unit, grh_frob_e_unit, grh_constant_at, grh_ext_lattice, grh_with_exponents, grh_kisin_loc_ainf, grh_step_back, grh_jump_lattice_value_at, grh_kisin_loc, grh_triv_lattice, grh_value_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.mem_liftIdeal_of_derivation"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "132-144"
  statement_hash: "2391ad17e973"
  proof_hash: "3f5d46445514"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$ with subgroup $`\Gamma'`$. Take coefficient data $`O`$ for $`k`$ and a pairing side $`S`$ over $`O`$. Write $`S_k\subseteq A_{\inf}`$ for the chart ring, $`z`$ for the chart coordinate, $`E`$ for the chart's distinguished element, and $`\tau=[\varepsilon^{1/p}]-1`$ for the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) defined by the chosen Teichmüller lift. Put $`D=z\tau E`$, the product of the [chart element](../definitions/grh_z_tau.md) $`\tau z`$ and $`E`$.

Fix $`r\in\mathbb N`$, a letter $`i`$ of $`k`$, $`f\in S_k`$, and $`s\in A_{\inf}`$. Write $`I=I_{r,1}(i)`$ for the [lifting ideal](../definitions/grh_lift_ideal.md). Explicitly, if $`P`$ is the scalar extension to $`W(C^\flat)`$ of the projection from the cocycle extension onto the lattice $`C`$ of $`S`$ with trivial action, $`M`$ is the extension's letter-$`i`$ submodule with standard exponents of level one, and $`N`$ is the image under the letter-$`i`$ projection of the $`A_{\inf}`$-span of $`1\otimes C`$, then $`I=(r)+\{b\in A_{\inf}:bN\subseteq P(M)\}`$. The [standard exponent](../definitions/grh_std_exponent.md) at index $`a\in\mathbb N`$ and jump $`u\in\mathbb Z`$ is $`0`$ for $`a=0`$ and $`-u`$ for $`a\ge 1`$.

For every $`\alpha,\beta\in A_{\inf}`$ and every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'=\{(\varphi^0,\gamma):\gamma\in\Gamma'\}`$ of $`k`$, suppose that $`f\in I`$ and that the following equality holds in $`A_{\inf}`$, with $`f`$ viewed in $`A_{\inf}`$ and $`g`$ acting through $`j`$ on that ring:

```math
D(s+\beta f)=\alpha(g\cdot f-f).
```

Then $`s\in I`$.

## Proof

Write $`W=W(C^\flat)`$ and $`L=L^{\mathrm{ext}}_S`$ for the [extension jump lattice](../definitions/grh_ext_lattice.md), with jump sets $`U_h`$ at the letters $`h`$. For an exponent function $`d\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, write $`X^d_i(L)`$ for the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md). This is the submodule of the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ on the letter-$`i`$ part with the following test: for every $`a\in\mathbb N`$, every $`u\in U_{i^{p^{-a}}}`$, where $`i^{p^{-a}}`$ is the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$, and every form $`\mu\in\mathcal F_L(i^{p^{-a}},u)`$ of type $`u`$ at that letter, the [evaluation](../definitions/grh_jump_lattice_value_at.md) $`(\mu\circ\varphi^{-a})(x)=\mu(\varphi^{-a}x)`$ lies in $`\mathrm{Fil}^{d(a,u)}B_{\mathrm{dR}}=t^{d(a,u)}B_{\mathrm{dR}}^+`$. Let $`d_1`$ be the standard exponent function of level one, so $`M=X^{d_1}_i(L)`$. For $`c\in C`$, let $`y_c=\mathrm{pr}_i(1\otimes c)`$, the letter-$`i`$ [projection](../definitions/grh_constant_at.md) of $`1\otimes c`$ in $`W\otimes_{\mathbb Z_p}C`$.

For a jump lattice $`L'`$, write $`M_{1,i}(L')=\mathfrak M^{\mathrm{loc}}(L')\cap X^{d_1}_i(L')`$ for the localized letter part, where $`\mathfrak M^{\mathrm{loc}}(L')`$ is the [localized Kisin module](../definitions/grh_kisin_loc.md). By [uniform lifting from membership in the lift ideal](grh_exists_lift_of_mem_lift_ideal.md), choose a single $`b\in S_k`$ such that every element of $`M_{1,i}(L^{\mathrm{triv}}_S)`$ has a lift under $`P`$ after multiplication by $`f-rb`$, with the lift in $`M_{1,i}(L)`$; here $`L^{\mathrm{triv}}_S`$ is the [trivial-action jump lattice](../definitions/grh_triv_lattice.md). By [divisibility](grh_z_tau_mul_e_dvd_smul_sub.md) by $`z\tau E`$ of Galois differences applied to $`b`$, choose $`v\in A_{\inf}`$ with $`g\cdot b-b=Dv`$. Set $`w=\alpha v-\beta b\in A_{\inf}`$. By [the criterion for membership in the lift ideal](grh_mem_lift_ideal_iff.md), it suffices to show that for every $`c\in C`$ there is an element of $`M`$ with image $`(s-rw)y_c`$ under $`P`$.

Fix $`c\in C`$. Since $`S`$ is a pairing side over the coefficient data $`O`$ of $`k`$, $`i`$ is a letter of $`k`$, and $`c\in C`$, applying [letter projections of constants lie in the localized letter part of the trivial lattice](grh_constant_at_mem_loc_letter_part.md) at level $`l=1`$ gives $`y_c=\mathrm{pr}_i(1\otimes c)\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{triv}}_S)\cap X^{d_1}_i(L^{\mathrm{triv}}_S)=M_{1,i}(L^{\mathrm{triv}}_S)`$. The choice of $`b`$ therefore provides $`x\in M_{1,i}(L)`$ with $`P(x)=(f-rb)y_c`$. By the definition of the localized letter part, $`x\in\mathfrak M^{\mathrm{loc}}(L)`$ and $`x\in M`$. Put $`h=g\cdot x-x`$. Since [Galois differences preserve the exponent lattice](grh_smul_sub_mem_with_exponents.md), $`h\in M`$.

Define $`d_+(0,u)=1`$ and $`d_+(a,u)=-u`$ for $`a\ge 1`$. To show $`h\in X^{d_+}_i(L)`$ by [changing the exponents at a fixed letter](grh_mem_with_exponents_of_mem_hodge_fil.md), only the tests at $`a=0`$ need to be strengthened. For any $`u\in U_i`$ and any form $`\mu\in\mathcal F_L(i,u)`$, set $`q=(\mu\circ\varphi^{0})(x)`$. Since $`\mu`$ is in $`\mathcal F_L`$ and $`x\in\mathfrak M^{\mathrm{loc}}(L)`$, [inverse Frobenius evaluations on the localized Kisin module lie in the value field](grh_value_at_mem_value_field.md), which places $`q`$ in the [value field](../definitions/grh_value_field.md) $`\mathcal K_0`$. The level-one condition on $`x`$ puts $`q`$ in $`\mathrm{Fil}^0 B_{\mathrm{dR}}`$. For every $`b'\in S_k`$, [divisibility](grh_z_tau_mul_e_dvd_smul_sub.md) by $`z\tau E`$ gives $`D\mid g\cdot b'-b'`$, hence $`E\mid g\cdot b'-b'`$. As $`\varphi^0(E)=E`$, [the first de Rham filtration bound from chart divisibility](grh_smul_sub_mem_hodge_fil_of_value_field.md), with the singleton family consisting of the identity, gives $`g\cdot q-q\in\mathrm{Fil}^1 B_{\mathrm{dR}}`$. Membership of $`x`$ in $`\mathfrak M^{\mathrm{loc}}(L)`$ implies membership in $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ by definition, so [the inverse Frobenius evaluation of a Galois difference](grh_value_at_smul_sub.md) identifies $`g\cdot q-q`$ with $`(\mu\circ\varphi^0)(h)`$. This proves all the strengthened tests.

By [division](grh_smul_sub_mem_z_tau_unit_smul_of_deep.md) by $`z\tau`$ preserving the exponent bounds of a Galois difference, applied to $`x`$ and $`h\in X^{d_+}_i(L)`$, multiplying $`h`$ by the inverse of the [unit](../definitions/grh_z_tau_unit.md) $`\tau z`$ in $`W`$ keeps it in $`X^{d_+}_i(L)`$. Next apply [the shift of filtration exponents under an integer power of a Frobenius translate](grh_frob_e_unit_zpow_mem_with_exponents.md) of $`E`$ with index $`0`$ and power $`-1`$. Multiplication by $`E^{-1}`$ in $`W`$ lowers the required exponent by one at $`a=0`$ and leaves the other exponents unchanged. The resulting exponent function is exactly $`d_1`$. Thus $`D^{-1}h\in M`$, with the inverses taken in $`W`$ using the units $`\tau z`$ and $`\varphi^0(E)`$ [↗](../definitions/grh_frob_e_unit.md). Since $`M`$ is an $`A_{\inf}`$-submodule, the element $`x_1=\alpha D^{-1}h-\beta x`$ belongs to $`M`$.

The map $`P`$ is $`W`$-linear and commutes with the Galois action. The element $`y_c`$ is fixed by $`g`$ because $`1\otimes c`$ is fixed in the trivial representation and [the letter projection commutes](grh_gal_smul_letter_proj.md) with $`g`$. The action on the tensor module is semilinear and fixes the natural-number scalar $`r`$. Consequently

```math
P(h)=\bigl(g\cdot f-f-r(g\cdot b-b)\bigr)y_c.
```

Using the defining identities for $`v`$ and for $`s`$, we obtain

```math
\begin{aligned}
D P(x_1)
&=\bigl(\alpha(g\cdot f-f)-r\alpha Dv-\beta D(f-rb)\bigr)y_c\\
&=D\bigl(s-r(\alpha v-\beta b)\bigr)y_c\\
&=D(s-rw)y_c.
\end{aligned}
```

The image of $`D`$ in $`W`$ is the product of the units $`\tau z`$ and $`\varphi^0(E)`$, so its scalar action cancels. This gives $`P(x_1)=(s-rw)y_c`$. Since $`w`$ was chosen independently of $`c`$, [the criterion for membership in the lift ideal](grh_mem_lift_ideal_iff.md) yields $`s\in I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L132-L144)

```lean
/-- If f in S lies in the level-one ideal `Lift.KummerChart.PairingSide.liftIdeal` at the letter i
and zτE(s + βf) = α(gf − f) with g in Γ' and s, α, β in A_inf, then s lies in the same ideal
(τ = [ε^{1/p}] − 1; Γ' is the subgroup of the chart). -/
lemma mem_liftIdeal_of_derivation α β (g : k.galMonoid) (H : ↑f ∈ S.liftIdeal r 1 i) (e : k.zTau *
  k.E * (s + β * f) = α * (g • f - f)) : s ∈ S.liftIdeal r 1 i := (exists_lift_of_mem_liftIdeal
  H).rec fun t K ↦ (zTau_mul_E_dvd_smul_sub g t).rec fun v hv ↦ mem_liftIdeal_iff.2 ⟨α * v - β * t,
  fun c ↦ (K _ (constantAt_mem_locLetterPart c)).rec fun x ⟨⟨m, o⟩, q⟩ ↦ ⟨_,
  sub_mem (smul_mem _ α (frobEUnit_zpow_mem_withExponents 0 (-1) (smul_sub_mem_zTauUnit_smul_of_deep
  (c := frobExponent 1 1 (stdExponent 0)) m (mem_withExponents_of_mem_hodgeFil
  (smul_sub_mem_withExponents o g) (·.rec (fun u v _ _ e ↦ by simpa [valueAt_smul_sub m.1 e.1] using
  (smul_sub_mem_hodgeFil_of_valueField g ![1] (valueAt_mem_valueField e.1 m) (o.2 0 u v _ e)
  (by simp [dvd_of_mul_left_dvd (zTau_mul_E_dvd_smul_sub ..)])))
  (by simp)))))) (smul_mem _ β o), smul_left_cancel (k.zTauUnit * k.frobEUnit 0) (by
  linear_combination (norm := (simp [k.galMonoid.smul_def, q, frobGroup_smul_smul, mul_smul,
    zTauUnit_smul, smul_comm _ α, smul_sub, constantAt, gal_smul_letterProj]; module)) congr(-($e +
    r * α * $hv) • S.constantAt i c))⟩⟩
```
