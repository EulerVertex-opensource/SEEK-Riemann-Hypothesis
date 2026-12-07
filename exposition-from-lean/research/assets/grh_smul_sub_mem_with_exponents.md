---
type: lemma
title: "Galois differences preserve the exponent lattice"
status: draft
source:
  kind: note
depends_on: [grh_gal_smul_mem_letter_part, grh_value_at_smul_sub, grh_gal_monoid_smul_mem_hodge_fil, grh_gal_smul_mem_kisin_loc_ainf]
uses_definitions: [grh_with_exponents, grh_gal_monoid, grh_forms_of_type, grh_kisin_loc_ainf, grh_kisin_ainf, grh_letter_part, grh_step_back, grh_letter_proj, grh_jump_lattice_value_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.smul_sub_mem_withExponents"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "170-172"
  statement_hash: "0d3e5c77ff4e"
  proof_hash: "68000a27b30b"
---

## Statement

Let $`p`$ be prime, let $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ be a group homomorphism with open image, and fix a Kummer chart $`k`$ for this data, with subgroup $`\Gamma'`$. Let $`O`$ be a coefficient object for $`k`$, with distinguished root of unity $`\zeta`$, and let $`L`$ be a jump lattice over $`O`$. Write $`V=W(C^\flat)\otimes_{\mathbb Z_p}L`$ for the ambient $`A_{\inf}`$-module, using $`L`$ in the tensor product for its underlying module. Here $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ and $`A_{\inf}=W(\mathcal O^\flat)`$.

For a letter $`i\in\mathbb F_{p^f}^{\times}`$ of $`k`$ and an arbitrary function $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, let $`X^c_i(L)`$ be the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md), the $`A_{\inf}`$-submodule of vectors $`y\in V`$ satisfying all three conditions:

- $`y`$ belongs to $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$, the [saturation](../definitions/grh_kisin_loc_ainf.md) in $`V`$ of the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$ by the finite products of the chart elements $`\varphi^b(E)`$ for $`b\in\mathbb N`$, including the empty product.
- $`y`$ belongs to the [letter part](../definitions/grh_letter_part.md) $`V^{\zeta=[i]}`$ at $`i`$, where multiplication by $`\zeta`$ on the lattice factor agrees with multiplication by the Teichmüller lift $`[i]`$ on the Witt-vector factor.
- For every $`a\in\mathbb N`$, then every $`u\in U(i^{p^{-a}})`$, and then every form $`\mu`$ of type $`u`$ at $`i^{p^{-a}}`$, one has $`\mu(\varphi^{-a}y)\in t^{c(a,u)}B_{\mathrm{dR}}^+`$. Here $`i^{p^{-a}}`$ is the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$ under the letter permutation $`i\mapsto i^p`$, and $`U(i^{p^{-a}})`$ is the finite set of integers assigned by $`L`$ to $`i^{p^{-a}}`$. A form of type $`u`$ at a letter $`h`$ is an $`A_{\inf}`$-linear map $`\mu\colon V\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho(\gamma)v)=j(\gamma)\cdot\mu(1\otimes v)`$ for every $`v\in L`$ and $`\gamma\in\Gamma'`$, and $`\mu(\mathrm{pr}_h(1\otimes v))\in t^{-u}B_{\mathrm{dR}}^+`$ for every $`v\in L`$. With $`q=p^f-1`$, the [letter projection](../definitions/grh_letter_proj.md) $`\mathrm{pr}_h`$ is $`q^{-1}\sum_{m=0}^{q-1}([h]^{-1}\zeta)^m`$ as an endomorphism of $`V`$, where $`q^{-1}`$ is taken in $`\mathbb Z_p`$ and $`\zeta`$ acts on the lattice factor. The period $`t`$ is a unit in $`B_{\mathrm{dR}}`$, and the filtration powers are taken there for all integer exponents. Frobenius and its inverse act on the Witt-vector factor of $`V`$.

If $`x\in X^c_i(L)`$, then for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'=\{(\varphi^0,\gamma):\gamma\in\Gamma'\}`$ of $`k`$ one has

```math
g\cdot x-x\in X^c_i(L).
```

For $`g=(\varphi^0,\gamma)`$, the action on $`V`$ is diagonal, through $`j(\gamma)`$ on the Witt-vector factor and $`\rho(\gamma)`$ on the lattice factor. Its action on $`B_{\mathrm{dR}}`$ is through $`j(\gamma)`$.

## Proof

Fix $`x\in X^c_i(L)`$ and $`g`$ in the Galois monoid. Since $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)`$, [Galois stability of the saturated Kisin lattice](grh_gal_smul_mem_kisin_loc_ainf.md) gives $`g\cdot x\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)`$. Since $`x`$ belongs to the letter part at $`i`$, [Galois stability of the letter parts](grh_gal_smul_mem_letter_part.md) gives the same membership for $`g\cdot x`$. Both spaces are $`A_{\inf}`$-submodules of $`V`$, so each contains $`g\cdot x-x`$.

Fix $`a\in\mathbb N`$, $`u\in U(i^{p^{-a}})`$, and a form $`\mu`$ of type $`u`$ at $`i^{p^{-a}}`$. Set $`z=\mu(\varphi^{-a}x)`$ and $`H=t^{c(a,u)}B_{\mathrm{dR}}^+`$. The exponent condition for $`x`$ gives $`z\in H`$. Since [the Galois monoid preserves each step of the de Rham filtration](grh_gal_monoid_smul_mem_hodge_fil.md), the action of $`g`$ preserves this integer filtration step, so $`g\cdot z\in H`$. By the definition of the [forms of type](../definitions/grh_forms_of_type.md) $`(i^{p^{-a}},u)`$, $`\mu`$ lies in the set $`\mathcal F_L`$ of forms of $`L`$. This and $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ allow us to apply [the inverse Frobenius evaluation of a Galois difference](grh_value_at_smul_sub.md). Since the [evaluation](../definitions/grh_jump_lattice_value_at.md) $`\mu\circ\varphi^{-a}`$ evaluates $`\mu`$ after applying $`\varphi^{-a}`$, that identity gives

```math
\mu\bigl(\varphi^{-a}(g\cdot x-x)\bigr)=g\cdot z-z.
```

The right-hand side belongs to $`H`$ because $`H`$ is a $`B_{\mathrm{dR}}^+`$-submodule of $`B_{\mathrm{dR}}`$ and contains both terms. This proves the exponent condition for every $`a,u,\mu`$ in its stated domain. Together with the two submodule memberships, it gives $`g\cdot x-x\in X^c_i(L)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L170-L172)

```lean
lemma smul_sub_mem_withExponents (hx : x ∈ withExponents i c) (g : k.galMonoid) : g • x - x ∈
  withExponents i c := show _ ∧ _ by simp_all [withExponents, formsOfType, gal_smul_mem_letterPart,
  ↓valueAt_smul_sub, sub_mem_iff_left, galMonoid_smul_mem_hodgeFil, gal_smul_mem_kisinLocAinf]
```
