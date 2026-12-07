---
type: lemma
title: "The pole bound drops by one at an excluded Hodge–Tate jump"
status: draft
source:
  kind: note
depends_on: [grh_exists_span_forms_of_type_mod_pred]
uses_definitions: [grh_forms_of_type, grh_jump_multiplicity, grh_in_class, grh_jump_lattice, grh_letter_proj, grh_hodge_fil, grh_letter_teich]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.formsOfType_subset_pred_of_notMem"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "185-187"
  statement_hash: "5c8c638c7367"
  proof_hash: "bfa58dff8797"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$, with distinguished subgroup $`\Gamma'`$ and positive integer parameter $`f`$. Let $`\mathcal O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`\mathcal O`$, with underlying module $`T`$, representation $`\rho`$, and finite set $`U_L(i)\subseteq\mathbb Z`$ of allowed jumps at each letter $`i`$.

For a letter $`i\in\mathbb F_{p^{f}}^\times`$ of the chart and an integer $`u`$, write $`\mathcal F_L(i,u)`$ [↗](../definitions/grh_forms_of_type.md) for the set of $`A_{\inf}`$-linear maps $`\mu\colon W(C^\flat)\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}`$ satisfying both conditions below. Here $`\mathrm{pr}_i`$ is the [letter projection](../definitions/grh_letter_proj.md) and $`t`$ is Fontaine's period, which defines the [de Rham filtration](../definitions/grh_hodge_fil.md) $`\mathrm{Fil}^{-u}B_{\mathrm{dR}}=t^{-u}B_{\mathrm{dR}}^+`$.

- For every $`x\in T`$ and $`g\in\Gamma'`$, $`\mu(1\otimes\rho(g)x)=j(g)\cdot\mu(1\otimes x)`$.
- For every $`x\in T`$, $`\mu(\mathrm{pr}_i(1\otimes x))\in t^{-u}B_{\mathrm{dR}}^+`$.

For every letter $`i`$ and every $`n\in\mathbb Z`$, if $`n\notin U_L(i)`$, then

```math
\mathcal F_L(i,n)\subseteq\mathcal F_L(i,n-1).
```

## Proof

Fix $`i`$ and $`n`$ with $`n\notin U_L(i)`$. Write $`R`$ for the ring underlying the coefficient object $`\mathcal O`$, $`\zeta\in R`$ for its distinguished root of unity, and $`[i]`$ [↗](../definitions/grh_letter_teich.md) for the Teichmüller lift of $`i`$, viewed in $`A_{\inf}`$. By definition, the [jump multiplicity](../definitions/grh_jump_multiplicity.md) at $`(i,n)`$ is the finite sum

```math
m_L(i,n)=\sum_{\substack{\gamma\colon R\to\mathbb C_p\;\text{a }\mathbb Z_p\text{-algebra map}\\ \gamma(\zeta)=\theta([i])}} \dim_{\overline{\mathbb Q}_p}\mathrm{HT}_n(\rho,\gamma),
```

where the value of Fontaine’s map $`\theta`$ is viewed in $`\mathbb C_p`$. For each $`\gamma`$ in the sum, the jump lattice requires its jump set $`J(\gamma)`$ at $`\gamma`$ to satisfy $`J(\gamma)\subseteq U_L(i)`$. The jump condition of the [class](../definitions/grh_in_class.md) in which $`L`$ lies says that $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_n(\rho,\gamma)\ne 0`$ would imply $`n\in J(\gamma)`$ and hence $`n\in U_L(i)`$. Thus every summand is zero, so $`m_L(i,n)=0`$, including when the indexing set is empty.

Apply [the bound on generators modulo the preceding type](grh_exists_span_forms_of_type_mod_pred.md) at $`(i,n)`$. It gives a natural number $`r\le m_L(i,n)`$ and a family $`(\nu_m)_{0\le m< r}`$ in $`\mathcal F_L(i,n)`$ such that for every $`\mu\in\mathcal F_L(i,n)`$ there are coefficients $`c_m\in\overline{\mathbb Q}_p`$ with

```math
\mu-\sum_{m=0}^{r-1}c_m\nu_m\in\mathcal F_L(i,n-1).
```

Since $`r\le m_L(i,n)=0`$, we have $`r=0`$. The sum is over the empty set and equals the zero functional. The displayed membership therefore gives $`\mu\in\mathcal F_L(i,n-1)`$ for every $`\mu\in\mathcal F_L(i,n)`$, which proves the inclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L185-L187)

```lean
/-- If n is not in the set U_i of allowed jumps, every invariant form with pole order at most n
on the part of L at the letter i has pole order at most n − 1 there. -/
lemma formsOfType_subset_pred_of_notMem (h : n ∉ L.U i) :
  L.formsOfType i n ⊆ L.formsOfType i (n - 1) := (L.exists_span_formsOfType_mod_pred i n).elim
  (by rw [jumpMultiplicity, sum_eq_zero (by grind [InClass, JumpLattice])]; aesop)
```
