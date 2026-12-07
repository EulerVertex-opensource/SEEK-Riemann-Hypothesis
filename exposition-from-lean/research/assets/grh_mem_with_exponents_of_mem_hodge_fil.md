---
type: lemma
title: "Changing the exponents of a Kisin lattice at a fixed letter"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_with_exponents, grh_step_back, grh_forms_of_type, grh_jump_lattice_value_at, grh_hodge_fil, grh_kisin_loc_ainf, grh_letter_part]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_withExponents_of_mem_hodgeFil"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "122-125"
  statement_hash: "71c3a79a87c0"
  proof_hash: "3754ce40506f"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be a coefficient ring for $`k`$ and $`L`$ a jump lattice over $`O`$. Fix a letter $`i\in\mathbb F_{p^f}^{\times}`$ of the chart, two functions $`c,c'\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, and an element $`x\in V=W(C^\flat)\otimes_{\mathbb Z_p}L`$, where the tensor product uses the underlying $`\mathbb Z_p`$-module of $`L`$.

Write $`i^{p^{-a}}`$ for the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$ under the Frobenius permutation $`j\mapsto j^p`$ of the letters. For each letter $`j`$, let $`U_L(j)`$ be the finite set of integers attached to $`j`$ by $`L`$. Let $`\mathcal F_L(j,u)`$ be the set of [forms of type](../definitions/grh_forms_of_type.md) $`(j,u)`$: the $`A_{\inf}`$-linear functionals from the ambient tensor product to $`B_{\mathrm{dR}}`$ that are $`\Gamma'`$-equivariant on $`1\otimes L`$ and send its projection to the letter $`j`$ into $`t^{-u}B_{\mathrm{dR}}^+`$. Here $`t`$ is Fontaine’s period, viewed as a unit in $`B_{\mathrm{dR}}`$, and $`\varphi`$ acts by Witt-vector Frobenius on the left tensor factor.

For an exponent function $`d\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, write $`X^d_i(L)`$ for the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md). Its members are the elements $`y`$ belonging to both the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ and the [letter eigensubmodule](../definitions/grh_letter_part.md) $`V^{\zeta=[i]}`$ such that, for every $`a\in\mathbb N`$, every $`u\in U_L(i^{p^{-a}})`$, and every $`\mu\in\mathcal F_L(i^{p^{-a}},u)`$, one has

```math
\mu(\varphi^{-a}y)\in t^{d(a,u)}B_{\mathrm{dR}}^+.
```

Suppose $`x\in X^c_i(L)`$. Suppose also that for every $`a\in\mathbb N`$ and every $`u\in U_L(i^{p^{-a}})`$, if $`c(a,u)< c'(a,u)`$, then every $`\mu\in\mathcal F_L(i^{p^{-a}},u)`$ satisfies

```math
\mu(\varphi^{-a}x)\in t^{c'(a,u)}B_{\mathrm{dR}}^+.
```

Then $`x\in X^{c'}_i(L)`$.

## Proof

By definition of $`X^c_i(L)`$, the assumption $`x\in X^c_i(L)`$ gives membership in $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ and $`V^{\zeta=[i]}`$. These are also the first two membership conditions for $`X^{c'}_i(L)`$.

Fix $`a\in\mathbb N`$, $`u\in U_L(i^{p^{-a}})`$, and $`\mu\in\mathcal F_L(i^{p^{-a}},u)`$. If $`c(a,u)< c'(a,u)`$, the second hypothesis gives the required bound on $`\mu(\varphi^{-a}x)`$. Otherwise $`c'(a,u)\le c(a,u)`$ by the linear order on $`\mathbb Z`$. Membership in $`X^c_i(L)`$ then gives $`\mu(\varphi^{-a}x)\in t^{c(a,u)}B_{\mathrm{dR}}^+`$. Since the de Rham filtration is decreasing,

```math
t^{c(a,u)}B_{\mathrm{dR}}^+\subseteq t^{c'(a,u)}B_{\mathrm{dR}}^+,
```

so the same bound follows in this case, including when the exponents are equal. The choices of $`a`$, $`u`$, and $`\mu`$ were arbitrary, which gives the remaining membership condition for $`X^{c'}_i(L)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L122-L125)

```lean
lemma mem_withExponents_of_mem_hodgeFil (h : x ∈ withExponents i c) (H : ∀ a,
  ∀ u ∈ L.U (i.stepBack a), c a u < c' a u → ∀ μ ∈ L.formsOfType (i.stepBack a) u,
  valueAt a μ x ∈ hodgeFil (c' a u)) : x ∈ withExponents i c' := h.imp_right fun h a u v ↦
  (lt_or_ge ..).elim (H a u v) (hodgeFil_anti · <| h a u v · ·)
```
