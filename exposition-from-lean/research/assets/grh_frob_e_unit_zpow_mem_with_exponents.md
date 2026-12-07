---
type: lemma
title: "Shift of filtration exponents under an integer power of a Frobenius translate of E"
status: draft
source:
  kind: note
depends_on: [grh_frob_e_smul_mem_kisin_loc_ainf_iff, grh_mem_letter_part_iff_letter_proj, grh_value_at_frob_e_unit_zpow_smul, grh_frob_e_zpow_mem_hodge_fil, grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd, grh_not_frob_e_dvd_frob_e_of_ne]
uses_definitions: [grh_with_exponents, grh_step_back, grh_frob_e_unit, grh_frob_e, grh_kisin_loc_ainf, grh_letter_part, grh_forms_of_type, grh_letter_proj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frobEUnit_zpow_mem_withExponents"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "155-161"
  statement_hash: "0f1aafd0cedb"
  proof_hash: "6847db1e61fb"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be coefficient data for $`k`$ and let $`L`$ be a jump lattice over $`O`$. Write $`T`$ for the underlying module of $`L`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$ for its ambient module. Write $`\varphi^a(E)\in A_{\inf}`$ for the [Frobenius iterate](../definitions/grh_frob_e.md) of the chart element at index $`a`$, and write $`\varphi^a(E)`$ also for its image as a [unit](../definitions/grh_frob_e_unit.md) in $`W(C^\flat)`$. Fix a letter $`i\in\mathbb F_{p^f}^{\times}`$ of the chart, and write $`i^{p^{-a}}`$ for the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$ under $`j\mapsto j^p`$. Let $`c,c'\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ and $`x\in V`$.

For an exponent function $`d`$, write $`X^d_i(L)`$ for the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md). Its elements are the $`z\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)\cap V^{\zeta=[i]}`$, where $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ is the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) and $`V^{\zeta=[i]}`$ the [letter eigensubmodule](../definitions/grh_letter_part.md), such that, for every $`a\in\mathbb N`$, every $`u\in U_L(i^{p^{-a}})`$, and every form $`\mu\in \mathcal F_L(i^{p^{-a}},u)`$,

```math
\mu(\varphi^{-a}z)\in\mathrm{Fil}^{d(a,u)}B_{\mathrm{dR}},
\qquad \mathrm{Fil}^{n}B_{\mathrm{dR}}=t^nB_{\mathrm{dR}}^+ \quad(n\in\mathbb Z).
```

Here $`U_L(j)`$ is the finite set of integers attached to the letter $`j`$. A [form of type](../definitions/grh_forms_of_type.md) $`(j,u)`$ is an $`A_{\inf}`$-linear map $`V\to B_{\mathrm{dR}}`$ that is $`\Gamma'`$-equivariant on $`1\otimes T`$ and sends the letter projection of every $`1\otimes v`$, $`v\in T`$, into $`\mathrm{Fil}^{-u}B_{\mathrm{dR}}`$.

Let $`b\in\mathbb N`$ and $`m\in\mathbb Z`$. Assume $`x\in X^c_i(L)`$ and assume that for every $`a\in\mathbb N`$ and every $`u\in U_L(i^{p^{-a}})`$,

```math
c'(a,u)\le c(a,u)+\begin{cases}m & b=a,\\0 & b\ne a.\end{cases}
```

Then $`\varphi^b(E)^m\cdot x\in X^{c'}_i(L)`$, where the power is taken in the unit group of $`W(C^\flat)`$ and acts by scalar multiplication on $`V`$.

## Proof

Set $`y=\varphi^b(E)^m\cdot x`$ and $`K=\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$. Since [multiplication by a Frobenius iterate of the chart element preserves and reflects membership in the saturated Kisin lattice](grh_frob_e_smul_mem_kisin_loc_ainf_iff.md), for every $`z\in V`$ one has $`\varphi^b(E)\cdot z\in K`$ if and only if $`z\in K`$. Indeed, the action of the unit $`\varphi^b(E)`$ agrees with scalar multiplication by $`\varphi^b(E)\in A_{\inf}`$ via $`A_{\inf}\to W(C^\flat)`$. Substituting $`\varphi^b(E)^{-1}\cdot z`$ into this equivalence gives $`\varphi^b(E)^{-1}\cdot z\in K`$ if and only if $`z\in K`$. Iterating the forward or inverse action, with the identity action for $`m=0`$, proves $`y\in K`$ from $`x\in K`$.

By [the description of the letter part as the fixed submodule of the letter projection](grh_mem_letter_part_iff_letter_proj.md), the [letter projection](../definitions/grh_letter_proj.md) $`\mathrm{pr}_i`$ fixes $`x`$. Since $`\mathrm{pr}_i`$ is $`W(C^\flat)`$-linear, $`\mathrm{pr}_i(y)=\varphi^b(E)^m\cdot \mathrm{pr}_i(x)=y`$. The same equivalence gives $`y\in V^{\zeta=[i]}`$.

Fix $`a\in\mathbb N`$, $`u\in U_L(i^{p^{-a}})`$, and $`\mu\in \mathcal F_L(i^{p^{-a}},u)`$. Let $`\psi_a\colon A_{\inf}\to B_{\mathrm{dR}}`$ be inverse Frobenius followed by the structure map. Set $`v=\mu(\varphi^{-a}x)`$. By the hypothesis on $`x`$, $`v\in\mathrm{Fil}^{c(a,u)}B_{\mathrm{dR}}`$. [The semilinear evaluation on integer powers of a Frobenius unit](grh_value_at_frob_e_unit_zpow_smul.md) gives

```math
\mu(\varphi^{-a}y)=\psi_a\bigl(\varphi^b(E)\bigr)^m v.
```

If $`b=a`$, then [integer powers of the inverse Frobenius image of the chart element lie in the de Rham filtration](grh_frob_e_zpow_mem_hodge_fil.md), so $`\psi_a(\varphi^a(E))^m\in\mathrm{Fil}^{m}B_{\mathrm{dR}}`$ for the given integer $`m`$. By multiplicativity of the de Rham filtration, the product lies in $`\mathrm{Fil}^{c(a,u)+m}B_{\mathrm{dR}}`$. If $`b\ne a`$, then $`a\ne b`$, so [the nondivisibility of distinct Frobenius iterates](grh_not_frob_e_dvd_frob_e_of_ne.md) gives $`\varphi^a(E)\nmid \varphi^b(E)`$ in $`A_{\inf}`$. By [the preservation of the filtration under powers of an inverse Frobenius image](grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd.md), multiplication by $`\psi_a(\varphi^b(E))^m`$ preserves membership in $`\mathrm{Fil}^{c(a,u)}B_{\mathrm{dR}}`$.

In each case the resulting filtration index is at least $`c'(a,u)`$ by hypothesis. The de Rham filtration is decreasing, so $`\mu(\varphi^{-a}y)\in\mathrm{Fil}^{c'(a,u)}B_{\mathrm{dR}}`$. This holds for every $`a`$, every indicated $`u`$, and every form of the indicated type. Together with the two submodule memberships, it gives $`y\in X^{c'}_i(L)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L155-L161)

```lean
/-- If x has exponents c at the letter i (`Lift.KummerChart.JumpLattice.withExponents`), then (φ^b
E)^m·x, m an integer, has any exponents c' with c'(a,u) ≤ c(a,u) + m for a = b and c'(a,u) ≤ c(a,u)
otherwise, u in the jump sets. -/
lemma frobEUnit_zpow_mem_withExponents b m (hx : x ∈ withExponents i c) (H : ∀ a,
  ∀ u ∈ L.U (i.stepBack a), c' a u ≤ c a u + if b = a then m else 0 := by clear * -; grind) :
  k.frobEUnit b ^ m • x ∈ withExponents i c' := hx.imp (.imp (mem_stabilizer_set.1 (zpow_mem
  (mem_stabilizer_set.2 fun _ ↦ frobE_smul_mem_kisinLocAinf_iff) m) x).2 (by simp_all
  [mem_letterPart_iff_letterProj])) fun _ a u v _ _ ↦ hodgeFil_anti (H a u v) (by split <;> simp_all
  [valueAt_frobEUnit_zpow_smul, add_comm, mul_mem_hodgeFil, frobE_zpow_mem_hodgeFil,
  mul_mem_hodgeFil_iff_of_not_frobE_dvd, not_frobE_dvd_frobE_of_ne, eq_comm])
```
