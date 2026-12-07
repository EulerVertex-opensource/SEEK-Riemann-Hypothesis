---
type: lemma
title: "Letter projections of constants lie in the localized letter part of the trivial lattice"
status: draft
source:
  kind: note
depends_on: [grh_letter_proj_mem_with_exponents, grh_comp_letter_proj_mem_forms, grh_mem_value_field_of_fixed, grh_mk_one_mem_ainf_lattice]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_coeffs, grh_pairing_side, grh_kummer_chart_letter, grh_constant_at, grh_triv_lattice, grh_kisin_loc, grh_with_exponents, grh_std_exponent, grh_ambient, grh_letter_proj, grh_value_field_points, grh_jump_lattice_forms, grh_semilinear_act, grh_kisin_ainf, grh_frob_kisin_ainf, grh_ainf_lattice, grh_value_field, grh_hodge_fil, grh_kisin_loc_ainf]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.constantAt_mem_locLetterPart"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "101-104"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over $`O`$ with lattice $`C`$. Let $`L^{\mathrm{triv}}_S`$ be the [trivial-action jump lattice](../definitions/grh_triv_lattice.md) on $`C`$. Let $`l\in\mathbb N`$ and let $`i`$ be a [letter](../definitions/grh_kummer_chart_letter.md) of $`k`$. Then for every $`c\in C`$ the letter-$`i`$ [projection](../definitions/grh_constant_at.md) of $`1\otimes c`$, $`\mathrm{pr}_i(1\otimes c)`$, belongs to

```math
\mathfrak M^{\mathrm{loc}}(L^{\mathrm{triv}}_S)\cap X^{c_l}_i(L^{\mathrm{triv}}_S),
```

the intersection of the [localized Kisin module](../definitions/grh_kisin_loc.md) with the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) for the [standard exponent](../definitions/grh_std_exponent.md) $`c_l(a,u)=-u\,\mathbf 1_{a\ge l}`$.

## Proof

Write $`L=L^{\mathrm{triv}}_S`$, let $`T`$ be its carrier (the carrier of $`C`$), and let $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$ be its [ambient module](../definitions/grh_ambient.md). By the [definition](../definitions/grh_triv_lattice.md) of $`L^{\mathrm{triv}}_S`$, its representation is trivial: $`\rho(\gamma)t=t`$ for all $`\gamma\in\Gamma`$ and $`t\in T`$. Fix $`c\in C`$ and put $`x=1\otimes c\in V`$. By the [definition of the projection of a constant tensor](../definitions/grh_constant_at.md), $`\mathrm{pr}_i(1\otimes c)`$ is the [letter projection](../definitions/grh_letter_proj.md) $`\mathrm{pr}_i(x)`$ of $`L`$ applied to $`x`$.

**Claim A.** If $`y\in V`$ lies in $`\varphi^l(\mathfrak M_{\inf}(L))_{\mathcal K_0}`$, that is, $`y\in\varphi^l(\mathfrak M_{\inf}(L))`$ and $`\mu(y)\in\mathcal K_0`$ for every $`\mu\in\mathcal F_L`$, then $`\mathrm{pr}_i(y)\in\mathfrak M^{\mathrm{loc}}(L)\cap X^{c_l}_i(L)`$.

*Proof of Claim A.* Since $`y\in\varphi^l(\mathfrak M_{\inf}(L))`$, [the letter projection of a Frobenius-translated Kisin element has the standard exponents](grh_letter_proj_mem_with_exponents.md) gives $`\mathrm{pr}_i(y)\in X^{c_l}_i(L)`$. By the [definition](../definitions/grh_with_exponents.md) of $`X^{c_l}_i(L)`$, every element of it lies in the [saturation](../definitions/grh_kisin_loc_ainf.md) $`\mathfrak M^{\mathrm{loc}}_{\inf}(L)`$ of the Kisin module by the Frobenius iterates $`\varphi^a(E)`$; so some finite product of the $`\varphi^{a}(E)`$ multiplies $`\mathrm{pr}_i(y)`$ into $`\mathfrak M_{\inf}(L)`$, which is the first condition in the [definition](../definitions/grh_kisin_loc.md) of $`\mathfrak M^{\mathrm{loc}}(L)`$. For the second condition, let $`\mu\in\mathcal F_L`$. By [precomposition by a letter projector preserves the space of forms](grh_comp_letter_proj_mem_forms.md), $`\mu\circ\mathrm{pr}_i\in\mathcal F_L`$, hence $`\mu(\mathrm{pr}_i(y))=(\mu\circ\mathrm{pr}_i)(y)\in\mathcal K_0`$ by the hypothesis on $`y`$. Thus $`\mathrm{pr}_i(y)\in\mathfrak M^{\mathrm{loc}}(L)`$, and together with $`\mathrm{pr}_i(y)\in X^{c_l}_i(L)`$ this proves the claim. $`\square`$

By Claim A, applied to $`y=x`$, it suffices to show

```math
x\in\varphi^l(\mathfrak M_{\inf}(L))_{\mathcal K_0},
```

that is (by the [definition of value-field points](../definitions/grh_value_field_points.md)): (a) $`x\in\varphi^l(\mathfrak M_{\inf}(L))`$, and (b) $`\mu(x)\in\mathcal K_0`$ for every [de Rham form](../definitions/grh_jump_lattice_forms.md) $`\mu\in\mathcal F_L`$.

**Step 1: values of forms on $`x`$.** Let $`\mu\in\mathcal F_L`$ and put $`y=\mu(1\otimes c)\in B_{\mathrm{dR}}`$. Let $`\Gamma'`$ be the subgroup of $`\Gamma`$ supplied by $`k`$ and $`j\colon\Gamma\to G_p`$ the structure map. For every $`g\in\Gamma'`$ the defining property of de Rham forms, applied to $`t=c`$, together with $`\rho(g)c=c`$, gives

```math
y=\mu(1\otimes\rho(g)c)=j(g)\cdot\mu(1\otimes c)=j(g)\cdot y.
```

Thus $`y`$ is fixed by $`j(g)`$ for every $`g\in\Gamma'`$, and [fixed de Rham periods lie in the zeroth filtration step and value field](grh_mem_value_field_of_fixed.md) gives $`y\in\mathrm{Fil}^0B_{\mathrm{dR}}=B_{\mathrm{dR}}^+`$ and $`y\in\mathcal K_0`$. In particular (b) holds.

**Step 2: Frobenius fixes $`x`$.** For $`n\in\mathbb Z`$, the element $`(\varphi^n,1_\Gamma)`$ of the Frobenius group acts on $`V`$ by the [Frobenius–Galois semilinear action](../definitions/grh_semilinear_act.md), on pure tensors by $`w\otimes t\mapsto\varphi^n(w)\otimes t`$ (here $`j(1_\Gamma)`$ acts trivially and $`\rho(1_\Gamma)=\mathrm{id}`$). The Witt vector Frobenius $`\varphi`$ is a ring automorphism of $`W(C^\flat)`$ ($`C^\flat`$ is perfect), so $`\varphi^n(1)=1`$ for every $`n\in\mathbb Z`$. Hence $`\varphi^n\cdot x=1\otimes c=x`$ for every $`n\in\mathbb Z`$.

**Step 3: $`x\in\mathfrak M_{\inf}(L)`$.** By the description of the [Kisin submodule](../definitions/grh_kisin_ainf.md) recalled in the [definition of its Frobenius translate](../definitions/grh_frob_kisin_ainf.md), we must check two conditions. First, $`\tau^a x\in N=A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`a\in\mathbb N`$: take $`a=0`$, since $`x=1\otimes c\in N`$ by [unit pure tensors lie](grh_mk_one_mem_ainf_lattice.md) in the $`A_{\inf}`$-lattice. Second, $`\mu(\varphi^{n+1}x)\in B_{\mathrm{dR}}^+`$ for every $`n\in\mathbb N`$ and $`\mu\in\mathcal F_L`$: by Step 2, $`\varphi^{n+1}x=x`$, and $`\mu(x)\in B_{\mathrm{dR}}^+`$ by Step 1.

**Step 4: (a) holds.** By [definition](../definitions/grh_frob_kisin_ainf.md), $`x\in\varphi^l(\mathfrak M_{\inf}(L))`$ means $`\varphi^{-l}x\in\mathfrak M_{\inf}(L)`$. By Step 2 (with $`n=-l`$), $`\varphi^{-l}x=x`$, which lies in $`\mathfrak M_{\inf}(L)`$ by Step 3.

**Conclusion.** By Steps 1 and 4, $`x\in\varphi^l(\mathfrak M_{\inf}(L))_{\mathcal K_0}`$, and Claim A gives $`\mathrm{pr}_i(1\otimes c)=\mathrm{pr}_i(x)\in\mathfrak M^{\mathrm{loc}}(L)\cap X^{c_l}_i(L)`$. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L101-L104)

```lean
lemma constantAt_mem_locLetterPart c : S.constantAt i c ∈ S.trivLattice.locLetterPart l i :=
```
