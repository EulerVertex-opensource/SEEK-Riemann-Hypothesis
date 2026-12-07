---
type: lemma
title: "Frobenius shifts the Hodge exponent bounds of a letter component"
status: draft
source:
  kind: note
depends_on: [grh_span_kisin_loc, grh_phi_pow_mem_kisin_loc, grh_phi_pow_smul_mem_letter_part_iff, grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd, grh_not_frob_e_dvd_frob_e_of_ne, grh_value_at_zero, grh_frob_e_eq, grh_frob_group_smul_smul]
uses_definitions: [grh_with_exponents, grh_step_back, grh_frob_exponent, grh_semilinear_act, grh_jump_lattice_value_at, grh_kisin_ainf, grh_forms_of_type, grh_kisin_loc_ainf, grh_letter_part, grh_letter_proj, grh_kisin_loc, grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.phi_pow_mem_withExponents"
  module: "New.Lift.HodgeExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/HodgeExpansion.lean"
  lines: "134-143"
  statement_hash: "a96ad5d46caa"
  proof_hash: "bb83a710b260"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for this data. Let $`O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`O`$ for $`k`$. Write $`T`$ for the underlying module of $`L`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$. Let $`\varphi`$ act on $`V`$ by Witt-vector Frobenius on the first factor and the identity on $`T`$. Write $`\sigma(j)=j^p`$ for the Frobenius permutation of the chart's letters $`\mathbb F_{p^{f}}^\times`$, where $`f`$ is the degree parameter of $`k`$.

For a letter $`j`$ and a family $`d:\mathbb N\times\mathbb Z\to\mathbb Z`$, write $`X^{d}_{j}(L)`$ for the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`d`$. Thus $`y\in X^{d}_{j}(L)`$ means that $`y\in\mathfrak M_{\inf}^{\mathrm{loc}}(L)\cap V^{\zeta=[j]}`$ and that, for every $`a\in\mathbb N`$, every $`u\in U_{\sigma^{-a}j}`$ (the jumps that $`L`$ attaches to $`\sigma^{-a}j`$), and every $`\mu\in\mathcal F_L(\sigma^{-a}j,u)`$,

```math
\mu(\varphi^{-a}y)\in t^{d(a,u)}B_{\mathrm{dR}}^+.
```

Here $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ is the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) and $`V^{\zeta=[j]}`$ is the [letter eigensubmodule](../definitions/grh_letter_part.md), on which the coefficient root $`\zeta`$ acts by the Teichmüller lift of $`j`$. A form of type $`(j,u)`$, that is, an element of $`\mathcal F_L(j,u)`$ (the [forms of type](../definitions/grh_forms_of_type.md) $`(j,u)`$), is an $`A_{\inf}`$-linear map $`V\to B_{\mathrm{dR}}`$ that is $`\Gamma'`$-equivariant on $`1\otimes T`$ and sends $`\mathrm{pr}_j(1\otimes T)`$ into $`t^{-u}B_{\mathrm{dR}}^+`$, where $`\Gamma'`$ is the subgroup of the chart and $`\mathrm{pr}_j`$ is the chart's [letter projection](../definitions/grh_letter_proj.md).

For every $`x\in V`$, every letter $`i`$, every $`l\in\mathbb N`$, and every $`c:\mathbb N\times\mathbb Z\to\mathbb Z`$, define

```math
c_l(a,u)=\begin{cases}
0,&a< l,\\
c(a-l,u),&a\ge l.
\end{cases}
```

If $`x\in X^{c}_{\sigma^{-l}i}(L)`$, then $`\varphi^l x\in X^{c_l}_{i}(L)`$.

## Proof

Suppose $`x\in X^{c}_{\sigma^{-l}i}(L)`$. Since [the localized Kisin module spans the saturation](grh_span_kisin_loc.md), $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ is the $`A_{\inf}`$-span of the [localized Kisin module](../definitions/grh_kisin_loc.md) $`\mathfrak M^{\mathrm{loc}}(L)`$. The map $`\varphi^l`$ is additive and semilinear for the ring automorphism $`\varphi^l`$ of $`A_{\inf}`$, by the definition of the [Frobenius–Galois semilinear action](../definitions/grh_semilinear_act.md) and its [semilinearity](grh_frob_group_smul_smul.md). By [Frobenius stability of the localized Kisin module](grh_phi_pow_mem_kisin_loc.md), it sends each generator in $`\mathfrak M^{\mathrm{loc}}(L)`$ back into $`\mathfrak M^{\mathrm{loc}}(L)`$. Applying it to a finite linear combination therefore gives another element of the span. In particular, $`\varphi^l x\in\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$. The [Frobenius transport of letter components](grh_phi_pow_smul_mem_letter_part_iff.md) also gives $`\varphi^l x\in V^{\zeta=[i]}`$ from $`x\in V^{\zeta=[\sigma^{-l}i]}`$.

Fix $`a\in\mathbb N`$, $`u\in U_{\sigma^{-a}i}`$, and $`\mu\in\mathcal F_L(\sigma^{-a}i,u)`$. If $`a\ge l`$, put $`m=a-l`$. The identities

```math
\varphi^{-a}(\varphi^l x)=\varphi^{-m}x,\qquad
\sigma^{-a}i=\sigma^{-m}(\sigma^{-l}i)
```

show that the conditions on $`u`$ and $`\mu`$ are exactly those for the exponent bound at level $`m`$ in the hypothesis. That bound gives $`\mu(\varphi^{-m}x)\in t^{c(m,u)}B_{\mathrm{dR}}^+`$, as required.

If $`a< l`$, put $`d=l-a>0`$. We must show $`\mu(\varphi^d x)\in B_{\mathrm{dR}}^+`$. For each $`b\in\mathbb N`$, let $`E_b\in A_{\inf}`$ be the image of the [Frobenius iterate](../definitions/grh_frob_e.md) $`\varphi^b(E)\in S`$, and let $`\iota:A_{\inf}\to B_{\mathrm{dR}}`$ be the structure map. The submodule $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ is the saturation of the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$ by the multiplicative submonoid generated by the $`E_b`$. Apply induction on saturation to the property $`P(y)`$ that $`\mu(\varphi^d y)\in B_{\mathrm{dR}}^+`$. For $`y\in\mathfrak M_{\inf}(L)`$, this property is part of its defining condition at the positive Frobenius power $`d`$, since $`\mu\in\mathcal F_L`$ by the definition of forms of a given type.

For the cancellation step, suppose $`P(E_b y)`$. By [the compatibility of iterated chart Frobenius with the ambient action](grh_frob_e_eq.md), $`E_b=\varphi^b(E_0)`$. Semilinearity of Frobenius and $`A_{\inf}`$-linearity of $`\mu`$ then yield

```math
\mu\bigl(\varphi^d(E_b y)\bigr)=\iota(E_{b+d})\,\mu(\varphi^d y).
```

Because $`b+d>0`$, the [nondivisibility of distinct Frobenius iterates](grh_not_frob_e_dvd_frob_e_of_ne.md) gives $`E_0\nmid E_{b+d}`$. At index $`0`$, the inverse Frobenius into $`B_{\mathrm{dR}}`$ $`\varphi^{-0}`$ is $`\iota`$. Thus [preservation of the filtration under powers of an inverse Frobenius image](grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd.md), at index $`0`$, filtration step $`0`$, and multiplier exponent $`1`$, gives

```math
\iota(E_{b+d})\,\mu(\varphi^d y)\in B_{\mathrm{dR}}^+
\quad\Longleftrightarrow\quad
\mu(\varphi^d y)\in B_{\mathrm{dR}}^+.
```

Hence $`P(E_b y)`$ implies $`P(y)`$ for every generator. Saturation induction gives $`P(x)`$, which is the exponent bound $`c_l(a,u)=0`$ in this case. All the defining conditions of $`X^{c_l}_{i}(L)`$ now hold.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/HodgeExpansion.lean#L134-L143)

```lean
lemma phi_pow_mem_withExponents (hx : x ∈ withExponents (i.stepBack l) c) :
  φ ^ l • x ∈ withExponents i (frobExponent l 0 c) :=
  ⟨hx.1.imp (span_kisinLoc ▸ (mapsTo_span (f := semilinearAct _) (fun _ ↦ phi_pow_mem_kisinLoc) ·))
  phi_pow_smul_mem_letterPart_iff.2, fun a u v μ e ↦ by
  obtain ⟨m, rfl⟩ | ⟨m, rfl⟩ := (lt_or_ge a l).imp (·.dest) (·.dest) <;>
    simp [valueAt, Nat.succ_add, pow_add, mul_smul] at *
  exacts [saturateBy_induction hx.1.1 (by simp_all [kisinAinf, formsOfType, pow_succ, mul_smul])
    fun b y ↦ (mul_mem_hodgeFil_iff_of_not_frobE_dvd (not_frobE_dvd_frobE_of_ne
    (m + b).succ_pos.ne) 1).1 ∘ by simp [↓← valueAt_zero, frobE_eq, frobGroup_smul_smul, smul_smul,
    ← pow_succ', pow_add, mul_assoc], hx.2 m u v μ e]⟩
```
