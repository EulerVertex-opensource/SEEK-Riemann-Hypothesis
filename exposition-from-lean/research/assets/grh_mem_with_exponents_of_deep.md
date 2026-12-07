---
type: lemma
title: "An element deep for given exponents has the improved exponents"
status: draft
source:
  kind: note
depends_on: [grh_value_at_smul_sub, lib_bdr_galois_invariants]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice, grh_ambient, grh_kummer_chart_letter, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_hodge_fil, grh_forms_of_type, grh_jump_lattice_forms, grh_jump_lattice_value_at, grh_kisin_loc_ainf, grh_letter_part, grh_step_back]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_withExponents_of_deep"
  module: "New.Lift.HodgeExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/HodgeExpansion.lean"
  lines: "41-46"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$, and let $`L`$ be a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$ with [ambient module](../definitions/grh_ambient.md) $`X=W(C^\flat)\otimes_{\mathbb Z_p}L`$. The [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$ of $`k`$ acts on $`X`$ by the [semilinear action](../definitions/grh_semilinear_act.md). For a [letter](../definitions/grh_kummer_chart_letter.md) $`i`$ and a family $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, write $`X^{c}_i(L)`$ for the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`c`$.

For families $`\ell,h\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ define the improved family

```math
I(\ell,h)(m,u)=\min\bigl(h(m,u),\ \iota(m,u)\bigr),\qquad \iota(m,u)=\begin{cases}h(m,u)&\text{if }\ell(m,u)>0,\\ 0&\text{otherwise.}\end{cases}
```

Let $`i`$ be a letter, let $`\ell,h\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, and let $`x\in X`$. Assume $`x\in X^{\ell}_i(L)`$ and $`g\cdot x-x\in X^{h}_i(L)`$ for every $`g\in\Gamma'`$. Then $`x\in X^{I(\ell,h)}_i(L)`$.

## Proof

Let $`j\colon\Gamma\to G_p`$ be the structure homomorphism and let $`\Gamma'\le\Gamma`$ be the subgroup supplied by the chart $`k`$. An element $`(\varphi^0,g)`$ of the Galois monoid, with $`g\in\Gamma'`$, acts on $`B_{\mathrm{dR}}`$ through $`j(g)`$. We write $`\mathrm{Fil}^n=t^nB_{\mathrm{dR}}^+`$ for the [de Rham filtration](../definitions/grh_hodge_fil.md), $`n\in\mathbb Z`$. For $`n\le n'`$ we have $`t^{n'}=t^{n'-n}t^n`$ with $`t^{n'-n}\in B_{\mathrm{dR}}^+`$, so

```math
\mathrm{Fil}^{n'}\subseteq\mathrm{Fil}^{n}\qquad(n\le n').
```

Each $`\mathrm{Fil}^n`$ is an additive subgroup of $`B_{\mathrm{dR}}`$.

**Step 1 (the local field of $`\Gamma'`$).** By the definition of a [Kummer chart](../definitions/grh_kummer_chart.md), there is a neighborhood $`V`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V)\subseteq\Gamma'`$. Hence $`j(\Gamma')\supseteq j(\Gamma)\cap V`$. Since $`j(\Gamma)`$ is open, $`j(\Gamma)\cap V`$ is a neighborhood of $`1`$, so the subgroup $`j(\Gamma')`$ contains a neighborhood of $`1`$ and is therefore open in $`G_p`$. An open subgroup of the profinite group $`G_p`$ is closed and of finite index. Put $`K'=\overline{\mathbb Q}_p^{\,j(\Gamma')}`$. By Krull's fundamental theorem of infinite Galois theory, $`j(\Gamma')=\mathrm{Gal}(\overline{\mathbb Q}_p/K')=G_{K'}`$, and $`[K':\mathbb Q_p]=[G_p:j(\Gamma')]<\infty`$. So $`K'`$ is a finite extension of $`\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$. By [Galois invariants](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_galois_invariants.md) of $`B_{\mathrm{dR}}`$ and of its graded pieces applied to $`K=K'`$, the following hold. Here the library's filtration $`\log[\varepsilon]^nB_{\mathrm{dR}}^+`$ equals $`\mathrm{Fil}^n`$ for every $`n`$, by the comparison recorded in the definition of the [de Rham filtration](../definitions/grh_hodge_fil.md). The inclusion $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}^+`$ is $`G_p`$-equivariant.

- (a) For every $`n\ge1`$, the $`G_{K'}`$-invariants of $`B_{\mathrm{dR}}/\mathrm{Fil}^n`$ are the image of $`K'`$, and for $`n\le0`$ they are $`0`$.
- (b) For every $`n\ge1`$, $`(\mathrm{Fil}^n)^{G_{K'}}=0`$.

**Step 2 (reduction to one value).** By the definition of the [letter submodule with exponents](../definitions/grh_with_exponents.md), the hypothesis $`x\in X^\ell_i(L)`$ gives $`x\in\mathfrak M^{\mathrm{loc}}_{\inf}(L)`$, the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md), and $`x\in X_i`$, the [letter eigensubmodule](../definitions/grh_letter_part.md). These are the first two conditions for $`x\in X^{I(\ell,h)}_i(L)`$. For the third, fix $`a\in\mathbb N`$, $`u\in U_{i^{p^{-a}}}`$ (with $`i^{p^{-a}}`$ the letter [stepped back](../definitions/grh_step_back.md) $`a`$ times), and a [form of type](../definitions/grh_forms_of_type.md) $`\mu\in\mathcal F_L(i^{p^{-a}},u)`$. We must show

```math
v:=\mu(\varphi^{-a}x)\in\mathrm{Fil}^{d},\qquad d:=I(\ell,h)(a,u)=\min\bigl(\eta,\iota(a,u)\bigr),
```

where $`\lambda:=\ell(a,u)`$ and $`\eta:=h(a,u)`$. Since $`x\in X^\ell_i(L)`$ we have

```math
v\in\mathrm{Fil}^{\lambda}.
```

**Step 3 (invariance modulo $`\mathrm{Fil}^\eta`$ and a constant).** Let $`g\in\Gamma'`$, viewed in the Galois monoid. By hypothesis $`g\cdot x-x\in X^h_i(L)`$, so for the same $`a,u,\mu`$ we get $`\mu(\varphi^{-a}(g\cdot x-x))\in\mathrm{Fil}^\eta`$. Forms of type $`(i^{p^{-a}},u)`$ belong to the set $`\mathcal F_L`$ of [de Rham forms](../definitions/grh_jump_lattice_forms.md), and $`x\in\mathfrak M^{\mathrm{loc}}_{\inf}(L)`$ by Step 2. Therefore [the inverse Frobenius evaluation of a Galois difference](grh_value_at_smul_sub.md) gives

```math
j(g)\cdot v-v=\mu(\varphi^{-a}(g\cdot x-x))\in\mathrm{Fil}^\eta .
```

Since $`j(\Gamma')=G_{K'}`$ by Step 1, the class of $`v`$ in $`B_{\mathrm{dR}}/\mathrm{Fil}^\eta`$ is $`G_{K'}`$-invariant. By Step 1(a), there is $`c\in K'`$ with

```math
v-c\in\mathrm{Fil}^\eta .
```

If $`\eta\ge1`$, $`c`$ is a preimage of the class of $`v`$. If $`\eta\le0`$, the class is $`0`$ and we take $`c=0`$.

**Step 4 ($`c\in\mathrm{Fil}^{\min(\lambda,\eta)}`$).** Put $`m=\min(\lambda,\eta)`$. Then $`v\in\mathrm{Fil}^\lambda\subseteq\mathrm{Fil}^m`$ and $`v-c\in\mathrm{Fil}^\eta\subseteq\mathrm{Fil}^m`$, because the filtration decreases. Hence

```math
c=v-(v-c)\in\mathrm{Fil}^m .
```

**Step 5 ($`c\in\mathrm{Fil}^d`$).** There are two cases.

- If $`d\le0`$: $`c\in K'\subset\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}^+=\mathrm{Fil}^0\subseteq\mathrm{Fil}^d`$.
- If $`d>0`$: since $`d=\min(\eta,\iota(a,u))`$, both $`\eta>0`$ and $`\iota(a,u)>0`$. If $`\lambda\le0`$, then $`\iota(a,u)=0`$ by definition, a contradiction, so $`\lambda>0`$. Thus $`m=\min(\lambda,\eta)\ge1`$ and $`c\in\mathrm{Fil}^m\subseteq\mathrm{Fil}^1`$ by Step 4. The element $`c\in K'`$ is fixed by $`G_{K'}`$, and the inclusion $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}`$ is equivariant. So $`c\in(\mathrm{Fil}^1)^{G_{K'}}=0`$ by Step 1(b). Hence $`c=0\in\mathrm{Fil}^d`$.

**Step 6 (conclusion).** Since $`d\le\eta`$, Step 3 gives $`v-c\in\mathrm{Fil}^\eta\subseteq\mathrm{Fil}^d`$. With Step 5,

```math
v=(v-c)+c\in\mathrm{Fil}^d .
```

As $`a`$, $`u`$ and $`\mu`$ were arbitrary, this together with Step 2 shows $`x\in X^{I(\ell,h)}_i(L)`$.

## Formalization

```lean
lemma mem_withExponents_of_deep {lo hi} (hx : x ∈ withExponents i lo) (H :
  x ∈ invariantsMod (withExponents i hi)) : x ∈ withExponents i (improvedExponent lo hi)
```
