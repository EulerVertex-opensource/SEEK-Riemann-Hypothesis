---
type: lemma
title: "Standard exponent conditions characterize Frobenius translates of the Kisin lattice"
status: draft
source:
  kind: note
depends_on: [grh_phi_pow_mem_with_exponents, grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd, grh_not_frob_e_dvd_z_tau, grh_value_at_mem_hodge_fil_of_mem_ainf_lattice, grh_frob_e_dvd_phi_pow_tau, grh_ainf_lattice_eq_span_basis, grh_exists_functional_extend, grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff, grh_mem_hodge_fil_of_hodge_basis, grh_smul_mem_frac_span, grh_kisin_loc_ainf_le_frac_span, grh_value_at_mem_of_hodge_fil_le, grh_frob_group_smul_smul, grh_smul_mem_ainf_lattice, grh_mem_value_field_of_fixed, grh_phi_pow_smul_mem_letter_part_iff]
uses_definitions: [grh_with_exponents, grh_std_exponent, grh_frob_kisin_ainf, grh_letter_part, lib_ainf_cyclotomic_elements, grh_jump_lattice_value_at, grh_letter_frob, grh_hodge_fil, grh_letter_proj, grh_jump_lattice_forms, grh_forms_of_type, grh_ainf_lattice, grh_kisin_ainf, grh_kisin_loc_ainf, grh_frac_span]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_withExponents_stdExponent_iff"
  module: "New.Lift.HodgeExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/HodgeExpansion.lean"
  lines: "148-174"
  statement_hash: "ea718c9b1cac"
  proof_hash: "c90d37948479"
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism $`\jmath`$ to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`O`$ be a coefficient object for $`k`$ and let $`L`$ be a jump lattice over $`O`$. Write $`T`$ for its underlying module, $`\rho`$ for its representation, and $`U_L(j)\subseteq\mathbb Z`$ for the specified finite set of jumps at a letter $`j`$. Put $`A=A_{\inf}=W(\mathcal O_C^\flat)`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$. Frobenius $`\varphi`$ acts on the Witt-vector factor of $`V`$. Write $`\mathrm{Fil}^{m}B_{\mathrm{dR}}=t^mB_{\mathrm{dR}}^+`$ for $`m\in\mathbb Z`$ (the [de Rham filtration](../definitions/grh_hodge_fil.md)).

The letters of $`k`$ form $`\mathbb F_{p^f}^{\times}`$ in the tilt, where $`f`$ is the degree parameter of $`k`$. Let $`\sigma(j)=j^p`$, and let $`V_j=V^{\zeta=[j]}`$ be the [letter eigensubmodule](../definitions/grh_letter_part.md), on which the distinguished coefficient root $`\zeta`$ acts as the Teichmüller lift of $`j`$. Let $`\mathrm{pr}_j`$ be the [letter projection](../definitions/grh_letter_proj.md). Write $`\mathcal F_L`$ for the set of [de Rham forms](../definitions/grh_jump_lattice_forms.md), the $`A`$-linear functionals $`\mu\colon V\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho(g)v)=\jmath(g)\cdot\mu(1\otimes v)`$ for every $`v\in T`$ and $`g\in\Gamma'`$, the subgroup specified by $`k`$. Let $`\mathcal F_L(j,u)`$, the [forms of type](../definitions/grh_forms_of_type.md) $`(j,u)`$, consist of the $`\mu\in\mathcal F_L`$ with $`\mu(\mathrm{pr}_j(1\otimes v))\in \mathrm{Fil}^{-u}B_{\mathrm{dR}}`$ for every $`v\in T`$.

Let $`A_{\inf}\otimes_{\mathbb Z_p}T`$ be the $`A`$-span of $`1\otimes T`$ [↗](../definitions/grh_ainf_lattice.md) in $`V`$, and put $`\tau=[\varepsilon^{1/p}]-1`$. The [Kisin lattice](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}`$ consists of the $`y\in V`$ such that $`\tau^d y\in A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`d\in\mathbb N`$ and $`\mu(\varphi^{n+1}y)\in \mathrm{Fil}^{0}B_{\mathrm{dR}}`$ for every $`n\in\mathbb N`$ and every $`\mu\in\mathcal F_L`$. Write $`E_a=\varphi^a(E)\in A`$ for the Frobenius iterates of the chart element $`E`$. Let the [saturation](../definitions/grh_kisin_loc_ainf.md) $`\mathfrak M_{\inf}^{\mathrm{loc}}`$ consist of the elements of $`V`$ that some finite product of the $`E_a`$ multiplies into $`\mathfrak M_{\inf}`$, with the empty product allowed.

For every $`x\in V`$, every letter $`i`$, and every $`l\in\mathbb N`$, define

```math
c_l(a,u)=\begin{cases}0& a< l,\\-u& a\ge l,\end{cases}\qquad a\in\mathbb N,\quad u\in\mathbb Z.
```

Then $`x`$ belongs to $`\varphi^l\mathfrak M_{\inf}`$ and to $`V_i`$ if and only if $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}\cap V_i`$ and, for every $`a\in\mathbb N`$, every $`u\in U_L(\sigma^{-a}i)`$, and every $`\mu\in\mathcal F_L(\sigma^{-a}i,u)`$, one has

```math
\mu(\varphi^{-a}x)\in \mathrm{Fil}^{c_l(a,u)}B_{\mathrm{dR}}.
```

## Proof

For an exponent family $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, denote by $`X^{c}_{j}(L)`$ the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`c`$ at letter $`j`$. Write $`(\mu\circ\varphi^{-a})(z)=\mu(\varphi^{-a}z)`$ for the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md), and write $`\varphi^{-a}\colon A\to B_{\mathrm{dR}}`$ also for $`\varphi^{-a}`$ followed by the structure map (inverse Frobenius into $`B_{\mathrm{dR}}`$). Thus $`(\mu\circ\varphi^{-a})(rz)=\varphi^{-a}(r)(\mu\circ\varphi^{-a})(z)`$. The [Frobenius transport of letter components](grh_phi_pow_smul_mem_letter_part_iff.md) gives $`\varphi^b z\in V_j`$ exactly when $`z\in V_{\sigma^{-b}j}`$. Also, the [Frobenius shift of the exponent bounds](grh_phi_pow_mem_with_exponents.md) sends $`z\in X^{c}_{j}(L)`$ to $`\varphi^b z\in X^{c'}_{\sigma^b j}(L)`$, where $`c'(a,u)=0`$ for $`a< b`$, and $`c'(a,u)=c(a-b,u)`$ for $`a\ge b`$.

We use two filtration facts. By [containment of inverse-Frobenius evaluations from the allowed jumps](grh_value_at_mem_of_hodge_fil_le.md), if $`z\in X^{c}_{j}(L)`$ and $`\nu\in\mathcal F_L(\sigma^{-a}j,\kappa)`$, then $`(\nu\circ\varphi^{-a})(z)\in W`$ for any $`B_{\mathrm{dR}}^+`$-submodule $`W`$ containing $`\mathrm{Fil}^{c(a,u)}B_{\mathrm{dR}}`$ for every $`u\in U_L(\sigma^{-a}j)`$ with $`u\le\kappa`$. In particular, when $`c(a,u)=-u`$ this gives $`(\nu\circ\varphi^{-a})(z)\in \mathrm{Fil}^{-\kappa}B_{\mathrm{dR}}`$ because the filtration is decreasing.

For the second fact, let $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ be the [saturation](../definitions/grh_frac_span.md) of $`A_{\inf}\otimes_{\mathbb Z_p}T`$ by the nonzero elements of $`A`$. The [inclusion of the saturated Kisin module in the saturated span](grh_kisin_loc_ainf_le_frac_span.md) and the [Frobenius–Galois stability of the saturated span](grh_smul_mem_frac_span.md) give $`\mathfrak M_{\inf}^{\mathrm{loc}}\subseteq (A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ and stability of $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ under integral powers of $`\varphi`$. For $`z\in (A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$, [testing filtration membership with a Hodge basis](grh_mem_hodge_fil_of_hodge_basis.md) gives the following test for $`\lambda(z)\in \mathrm{Fil}^{m}B_{\mathrm{dR}}`$, using any chosen letter $`h`$. For every $`\kappa\in\mathbb Z`$, every $`\nu\in\mathcal F_L(h,\kappa)`$, and every $`B_{\mathrm{dR}}`$-linear functional $`D`$ on the space of $`A`$-linear functionals with the two properties below, it suffices to show $`D(\lambda)\nu(z)\in \mathrm{Fil}^{m}B_{\mathrm{dR}}`$.

- For every functional $`\lambda_0`$ and integer $`r`$, if $`\lambda_0(1\otimes v)\in \mathrm{Fil}^{r}B_{\mathrm{dR}}`$ for all $`v\in T`$, then $`D(\lambda_0)\in \mathrm{Fil}^{r+\kappa}B_{\mathrm{dR}}`$.
- For every pair of functionals $`\lambda_0,\lambda_1`$ and $`g\in\Gamma'`$, if $`\lambda_1(1\otimes\rho(g)v)=\jmath(g)\cdot\lambda_0(1\otimes v)`$ for all $`v\in T`$, then $`D(\lambda_1)=\jmath(g)\cdot D(\lambda_0)`$.

Suppose first that $`x\in\varphi^l\mathfrak M_{\inf}\cap V_i`$. Write $`y=\varphi^{-l}x`$ and $`j=\sigma^{-l}i`$. Then $`y\in \mathfrak M_{\inf}\subseteq \mathfrak M_{\inf}^{\mathrm{loc}}`$, $`y\in V_j`$, and $`\tau^d y\in A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`d\in\mathbb N`$. For each $`a\in\mathbb N`$, each $`u\in U_L(\sigma^{-a}j)`$, and each $`\mu\in\mathcal F_L(\sigma^{-a}j,u)`$, the [filtration bound for inverse Frobenius evaluation on a letter component](grh_value_at_mem_hodge_fil_of_mem_ainf_lattice.md) gives

```math
\varphi^{-a}(\tau)^d (\mu\circ\varphi^{-a})(y)=(\mu\circ\varphi^{-a})(\tau^d y)\in \mathrm{Fil}^{-u}B_{\mathrm{dR}},
```

since $`V_j`$ is closed under multiplication by $`\tau^d`$. Since [no Frobenius iterate](grh_not_frob_e_dvd_z_tau.md) of $`E`$ divides $`z\tau`$, $`E_a`$ does not divide $`\tau z_k`$, where $`z_k`$ is the chart coordinate. Hence $`E_a`$ does not divide $`\tau`$. [Preservation of the filtration under powers of an inverse Frobenius image](grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd.md) removes the factor $`\varphi^{-a}(\tau)^d`$ from the filtration condition. This proves $`y\in X^{c_0}_{j}(L)`$ with $`c_0(a,u)=-u`$. Applying the Frobenius shift of the exponent bounds with $`b=l`$ gives $`x\in X^{c_l}_{i}(L)`$.

Conversely, suppose $`x\in X^{c_l}_{i}(L)`$. We first prove that $`(\varphi^l\tau)^d x\in A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`d\in\mathbb N`$. Put $`q=\varphi^l\tau`$. Apply induction on saturation to $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}`$, using the predicate on $`z\in V`$ that $`z\in X^{c_l}_{i}(L)`$ implies $`q^d z\in A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`d\in\mathbb N`$.

For the base case, $`z\in \mathfrak M_{\inf}`$ gives $`\tau^d z\in A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`d`$. If $`w=[\varepsilon^{1/p}]`$, then $`q=w^{p^l}-1`$, since Frobenius raises Teichmüller lifts to their $`p`$-th power. As $`w-1=\tau`$ divides $`w^{p^l}-1`$, it follows that $`q^d z\in A_{\inf}\otimes_{\mathbb Z_p}T`$.

For the induction step, suppose the predicate holds for $`E_a z`$ and that $`z\in X^{c_l}_{i}(L)`$. The submodule property gives $`E_a z\in X^{c_l}_{i}(L)`$, so there exists $`r=q^d`$ such that $`rE_a z\in A_{\inf}\otimes_{\mathbb Z_p}T`$. If $`a< l`$, then $`E_a\mid q`$ by the [divisibility of Frobenius iterates](grh_frob_e_dvd_phi_pow_tau.md) of $`\tau`$ by chart Frobenius iterates. Multiplying $`rE_a z`$ by the corresponding quotient gives $`rqz\in A_{\inf}\otimes_{\mathbb Z_p}T`$.

If $`a\ge l`$, take a finite $`\mathbb Z_p`$-basis $`(e_s)_s`$ of $`T`$. Since the $`A_{\inf}`$-lattice [is spanned by the basis tensors](grh_ainf_lattice_eq_span_basis.md), we can write

```math
rE_a z=\sum_s b_s(1\otimes e_s),\qquad b_s\in A.
```

By [the extension of a lattice functional](grh_exists_functional_extend.md), for each $`s`$ choose an $`A`$-linear functional $`\lambda_s`$ extending the $`s`$-th coordinate map on $`1\otimes T`$, with its values mapped from $`\mathbb Z_p`$ into $`B_{\mathrm{dR}}`$. In particular, $`\lambda_s(1\otimes v)\in \mathrm{Fil}^{0}B_{\mathrm{dR}}`$ for every $`v\in T`$. We claim that $`(\lambda_s\circ\varphi^{-a})(z)\in \mathrm{Fil}^{0}B_{\mathrm{dR}}`$. The vector $`\varphi^{-a}z`$ lies in $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ because $`z\in \mathfrak M_{\inf}^{\mathrm{loc}}`$. Apply the Hodge-basis test to this vector at letter $`h=\sigma^{-a}i`$. For any $`\kappa,\nu,D`$ in the test, its first property gives $`D(\lambda_s)\in \mathrm{Fil}^{\kappa}B_{\mathrm{dR}}`$. The filtration comparison gives $`\nu(\varphi^{-a}z)\in \mathrm{Fil}^{-\kappa}B_{\mathrm{dR}}`$ because $`a\ge l`$. The product lies in $`\mathrm{Fil}^{0}B_{\mathrm{dR}}`$ by multiplicativity of the de Rham filtration, proving the claim.

Frobenius fixes each $`1\otimes e_s`$, so evaluating the basis expression gives

```math
\varphi^{-a}(b_s)=(\lambda_s\circ\varphi^{-a})(rE_a z)=\varphi^{-a}(rE_a)(\lambda_s\circ\varphi^{-a})(z).
```

By the [divisibility criterion for the first filtration step after inverse Frobenius](grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff.md), $`\varphi^{-a}(rE_a)\in \mathrm{Fil}^{1}B_{\mathrm{dR}}`$ because $`E_a\mid rE_a`$. The claim and multiplicativity of the filtration now give $`\varphi^{-a}(b_s)\in \mathrm{Fil}^{1}B_{\mathrm{dR}}`$. The same divisibility criterion gives $`b_s=E_a w_s`$ for some $`w_s\in A`$. Since $`E_a\ne0`$ and $`V`$ is torsion-free over $`A`$, cancellation yields

```math
rz=\sum_s w_s(1\otimes e_s)\in A_{\inf}\otimes_{\mathbb Z_p}T.
```

This completes the induction step for every $`a`$. Applying the resulting predicate to $`x`$ gives $`q^d x\in A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`d`$. Set $`y=\varphi^{-l}x`$. The Frobenius action preserves $`A_{\inf}\otimes_{\mathbb Z_p}T`$ by [stability](grh_smul_mem_ainf_lattice.md) of the $`A_{\inf}`$-lattice under Frobenius and is semilinear over $`A`$. Applying $`\varphi^{-l}`$ gives $`\tau^d y\in A_{\inf}\otimes_{\mathbb Z_p}T`$.

It remains to check the filtration condition for $`y`$ in the definition of $`\mathfrak M_{\inf}`$. Fix $`n\in\mathbb N`$ and $`\mu\in\mathcal F_L`$. Put $`b=n+1`$, $`z=\varphi^b x`$, and $`j=\sigma^b i`$. The Frobenius shift gives $`z\in X^{c'}_{j}(L)`$, where $`c'(a,u)`$ equals $`0`$ for $`a< b`$ and $`c_l(a-b,u)`$ for $`a\ge b`$. At $`a=l`$ every exponent is zero. Indeed, if $`l< b`$ this follows from the first branch, and if $`l\ge b`$ then $`l-b< l`$ because $`b\ge1`$. The filtration comparison therefore gives

```math
\nu(\varphi^{-l}z)\in \mathrm{Fil}^{0}B_{\mathrm{dR}}\qquad\text{for every }\kappa\in\mathbb Z\text{ and }\nu\in\mathcal F_L(\sigma^{-l}j,\kappa).
```

The vector $`\varphi^{-l}z`$ belongs to $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ by the stability stated above. Apply the Hodge-basis test to $`\mu`$ on this vector at letter $`\sigma^{-l}j`$. For each $`D`$ in the test, its second property and the equivariance of $`\mu`$ on $`1\otimes T`$ give $`D(\mu)=\jmath(g)\cdot D(\mu)`$ for all $`g\in\Gamma'`$. Thus $`D(\mu)\in \mathrm{Fil}^{0}B_{\mathrm{dR}}`$ because [fixed de Rham periods lie in the zeroth filtration step](grh_mem_value_field_of_fixed.md). Its product with every $`\nu(\varphi^{-l}z)`$ in the test belongs to $`\mathrm{Fil}^{0}B_{\mathrm{dR}}`$, so the test gives $`\mu(\varphi^{-l}z)\in \mathrm{Fil}^{0}B_{\mathrm{dR}}`$. Since $`\varphi^{-l}z=\varphi^{n+1}y`$, this is the required condition for every $`n`$ and $`\mu`$.

We have proved $`y\in \mathfrak M_{\inf}`$ and hence $`x=\varphi^l y\in\varphi^l\mathfrak M_{\inf}`$. The assumption $`x\in X^{c_l}_{i}(L)`$ already gives $`x\in V_i`$. This proves the equivalence for all $`l\in\mathbb N`$, including $`l=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/HodgeExpansion.lean#L148-L174)

```lean
/-- An element x of W(C^♭) ⊗ L lies in `kisinLocAinf` at the letter i with the standard exponents
(0 at φ^a E for a < l, −u for a ≥ l) if and only if x lies in `frobKisinAinf` l and in the part
at i. -/
lemma mem_withExponents_stdExponent_iff : x ∈ withExponents i (stdExponent l) ↔
  x ∈ frobKisinAinf l ∧ x ∈ letterPart i := by
  obtain ⟨x, rfl⟩ := MulAction.surjective («φ» ^ l) x
  simp [frobKisinAinf, phi_pow_smul_mem_letterPart_iff]
  use fun H ↦ ⟨?_, phi_pow_smul_mem_letterPart_iff.1 H.1.2⟩, fun ⟨m@⟨⟨_, ⟨n, rfl⟩, e⟩, _⟩, hi⟩ ↦
    (phi_pow_mem_withExponents ⟨⟨le_saturateBy m, hi⟩, fun a u _ μ v ↦
    (mul_mem_hodgeFil_iff_of_not_frobE_dvd (not_frobE_dvd_zTau a <| ·.mul_right _) n).1
    (by simpa using valueAt_mem_hodgeFil_of_mem_ainfLattice v e (smul_mem _ _ hi))⟩ :)
  let ⟨_, ⟨n, rfl⟩, e⟩ := saturateBy_induction (C := (_ → · ∈ saturateBy (.powers («φ» ^ l • tau))
    _)) H.1.1 (fun x ⟨⟨_, ⟨n, rfl⟩, e⟩, _⟩ _ ↦ mem_saturateBy_of_smul (by simp [pow_dvd_pow_of_dvd,
    phi_pow_smul, tau, sub_one_dvd_pow_sub_one]) ⟨n, rfl⟩ (le_saturateBy e)) (fun a y e H ↦
    e (smul_mem _ _ H) |> if c : a < l
    then mem_saturateBy_of_smul (frobE_dvd_phi_pow_tau c) (by simp) else .imp fun r ↦ .imp_right (by
    simp [smul_comm r, ainfLattice_eq_span_basis, mem_span_range_iff_exists_fun]; intro b e
    choose μ hμ using (L.exists_functional_extend <| Algebra.linearMap .. ∘ₗ (finBasis ..).coord ·)
    choose w hw using fun s ↦ phiInvToBdR_mem_hodgeFil_one_iff.1 (mem_of_eq_of_mem
      (by simpa [valueAt, hμ, smul_smul, Finsupp.single_apply] using (congr(valueAt a (μ s) $e)))
      (mul_mem_hodgeFil (phiInvToBdR_mem_hodgeFil_one_iff.2 ⟨r, rfl⟩) (mem_hodgeFil_of_hodge_basis
     (smul_mem_fracSpan («φ» ^ a)⁻¹ (kisinLocAinf_le_fracSpan H.1.1)) fun κ _ e _ f _ ↦
      add_neg_cancel (_ + κ) ▸ mul_mem_hodgeFil (f _ _ (hμ
     _ · ▸ algebraMap_mem_hodgeFil_zero)) (valueAt_mem_of_hodgeFil_le _ H e)) :))
    use w, by simp_all [mul_smul, ← Finset.smul_sum])) H
  use ⟨_, ⟨n, rfl⟩, by simpa [frobGroup_smul_smul] using smul_mem_ainfLattice («φ» ^ l)⁻¹ e⟩, fun n
    μ f ↦ by simpa [smul_smul, pow_mul_comm] using (mem_hodgeFil_of_hodge_basis (smul_mem_fracSpan
    («φ» ^ l)⁻¹ (smul_mem_fracSpan _ (kisinLocAinf_le_fracSpan H.1.1))) fun _ _ e _ _ d ↦
    mul_mem_hodgeFil (mem_valueField_of_fixed (d _ _ · (f · _))).1 (valueAt_mem_of_hodgeFil_le _
    (phi_pow_mem_withExponents (i := (k.letterFrob ^ n.succ) i) (by simpa)) e))
```
