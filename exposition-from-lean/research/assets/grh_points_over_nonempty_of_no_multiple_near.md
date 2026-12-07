---
type: lemma
title: "Deepening a point over a class at the cost of the different exponent"
status: draft
source:
  kind: note
depends_on: [grh_exists_reaches_deep, grh_smul_sub_mem_with_exponents, grh_mem_with_exponents_of_deep]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_no_multiple_near, grh_different_exp]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.pointsOver_nonempty_of_noMultipleNear"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "317-323"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$ and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with class set $`C_S`$ and jump sets $`U_j`$ at the letters $`j`$. Write $`L^{\mathrm{ext}}_S`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for its ambient module with the [semilinear action](../definitions/grh_semilinear_act.md) of the Frobenius group, and $`\pi_W`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$.

For a [letter](../definitions/grh_kummer_chart_letter.md) $`i`$, $`e\in\mathbb N`$, $`c\in C_S`$ and families $`o_1,o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, a *point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$&#8203;* is an $`x\in X`$ with $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ ([localized Kisin module](../definitions/grh_kisin_loc.md)), $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$ ([constant](../definitions/grh_constant_at.md) at $`i`$), $`x\in X^{o_1}_i(L^{\mathrm{ext}}_S)`$ ([letter submodule with exponents](../definitions/grh_with_exponents.md)), and $`g\cdot x-x\in X^{o}_i(L^{\mathrm{ext}}_S)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

For $`n\in\mathbb N`$ and $`b\in\mathbb Z`$ put $`W_n(b)=([-n,n]\cup[b-n,b+n])\cap\mathbb Z`$. For families $`\ell,h\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ define the improved family

```math
I(\ell,h)(m,u)=\min\bigl(h(m,u),\ \iota(m,u)\bigr),\qquad \iota(m,u)=\begin{cases}h(m,u)&\text{if }\ell(m,u)>0,\\ 0&\text{otherwise.}\end{cases}
```

Let $`i`$ be a letter, $`c\in C_S`$, $`\kappa,n\in\mathbb N`$, $`b\in\mathbb Z`$ and $`\ell,o,h\colon\mathbb N\times\mathbb Z\to\mathbb Z`$. Assume:

- there is a point of $`S`$ over $`p^\kappa c`$ at $`i`$ with exponents $`\ell`$ and depth $`o`$;
- [no nonzero multiple](../definitions/grh_no_multiple_near.md) of $`p`$ lies within $`n`$ of $`0`$, $`b`$ or $`-b`$;
- for every $`m\in\mathbb N`$, every $`u\in U_{i^{p^{-m}}}`$ (with $`i^{p^{-m}}`$ the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times) and every $`y\in\mathbb Z`$ with $`o(m,u)\le y< h(m,u)`$, one has $`m=0`$ and $`y\in W_n(b)\cup W_n(-b)`$.

Then there is a point of $`S`$ over $`p^{\kappa+(8n+4)\delta_k}c`$ at $`i`$ with exponents $`I(\ell,h)`$ and depth $`h`$.

## Proof

Write $`\mathcal W=W_n(b)\cup W_n(-b)\subset\mathbb Z`$, a finite set, and let $`\mathcal I=\{(0,y):y\in\mathcal W\}\subset\mathbb N\times\mathbb Z`$, the image of $`\mathcal W`$ under the injective map $`y\mapsto(0,y)`$. For $`m\in\mathbb N`$ and $`y\in\mathbb Z`$ put $`\mathrm{cost}(m,y)=v_p(y)+\delta_k+3m`$, with the convention $`v_p(0)=0`$. By the first hypothesis, choose a point $`x`$ of $`S`$ over $`p^\kappa c`$ at $`i`$ with exponents $`\ell`$ and depth $`o`$.

**Claim A (paying the costs of the steps).** Let $`\mathcal J\subset\mathbb N\times\mathbb Z`$ be a finite set and $`e'\in\mathbb N`$. Assume (i) for every $`m\in\mathbb N`$, every $`u\in U_{i^{p^{-m}}}`$ and every $`y\in\mathbb Z`$ with $`o(m,u)\le y< h(m,u)`$, one has $`(m,y)\in\mathcal J`$; and (ii) $`\kappa+\sum_{(m,y)\in\mathcal J}\mathrm{cost}(m,y)\le e'`$. Then there is a point of $`S`$ over $`p^{e'}c`$ at $`i`$ with exponents $`I(\ell,h)`$ and depth $`h`$.

*Proof of Claim A.* Write $`\mathfrak M^{\mathrm{loc}}=\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$, $`X^{o''}_i=X^{o''}_i(L^{\mathrm{ext}}_S)`$ for a family $`o''`$, and let $`D_i(o'')`$ and $`K_i(o'')`$ be the sets of [the operator lemma](grh_exists_reaches_deep.md): $`D_i(o'')`$ consists of the $`z\in\mathfrak M^{\mathrm{loc}}`$ with $`\pi_W(z)=\mathrm{pr}_i(1\otimes c')`$ for some $`c'\in C_S`$ and $`g\cdot z-z\in X^{o''}_i`$ for all $`g\in\Gamma'`$, and $`K_i(o'')`$ consists of the $`w\in\mathfrak M^{\mathrm{loc}}`$ with $`w\in X^{o''}_i`$ and $`\pi_W(w)=0`$. Put $`C=\sum_{(m,y)\in\mathcal J}\mathrm{cost}(m,y)`$. By (ii), $`e'=\kappa+C+s`$ for some $`s\in\mathbb N`$. By [the operator lemma](grh_exists_reaches_deep.md) applied to the finite set $`\mathcal J`$, there is an additive map $`A\colon\mathfrak M^{\mathrm{loc}}\to\mathfrak M^{\mathrm{loc}}`$ such that (1) $`A(z)-p^{C}z\in K_i(o'')`$ for every family $`o''`$ and every $`z\in D_i(o'')`$, and (2) $`A(z)\in D_i(o''')`$ whenever $`z\in D_i(o'')`$ and every $`(m,y)`$ with $`m\in\mathbb N`$, $`u\in U_{i^{p^{-m}}}`$, $`o''(m,u)\le y< o'''(m,u)`$ lies in $`\mathcal J`$.

Put $`z=p^sx`$. Since $`\mathfrak M^{\mathrm{loc}}`$ is a $`\mathbb Z_p`$-module, $`z\in\mathfrak M^{\mathrm{loc}}`$. The map $`\pi_W`$ and the map $`c'\mapsto\mathrm{pr}_i(1\otimes c')`$ are $`\mathbb Z_p`$-linear, so $`\pi_W(z)=p^s\cdot p^\kappa\mathrm{pr}_i(1\otimes c)=\mathrm{pr}_i(1\otimes p^{s+\kappa}c)`$ with $`p^{s+\kappa}c\in C_S`$. Each $`g\in\Gamma'`$ acts additively on $`X`$, so $`g\cdot z-z=p^s(g\cdot x-x)`$. Since each $`X^{o''}_i`$ is an $`A_{\inf}`$-submodule of $`X`$, we get: if $`g\cdot x-x\in X^{o''}_i`$ for all $`g\in\Gamma'`$, then $`z\in D_i(o'')`$. We use this twice.

- Since $`x\in X^\ell_i`$, [Galois differences preserve the exponent lattice](grh_smul_sub_mem_with_exponents.md) gives $`g\cdot x-x\in X^\ell_i`$ for all $`g\in\Gamma'`$. Hence $`z\in D_i(\ell)`$.
- Since $`x`$ has depth $`o`$, $`g\cdot x-x\in X^{o}_i`$ for all $`g\in\Gamma'`$. Hence $`z\in D_i(o)`$.

By (2) applied with $`o''=o`$, $`o'''=h`$ and hypothesis (i), we get $`A(z)\in D_i(h)`$, so $`g\cdot A(z)-A(z)\in X^h_i`$ for all $`g\in\Gamma'`$. By (1) applied with $`o''=\ell`$, the element $`w=A(z)-p^Cz`$ lies in $`K_i(\ell)`$. Therefore $`\pi_W(A(z))=\pi_W(w)+p^C\pi_W(z)=0+p^{C+s+\kappa}\mathrm{pr}_i(1\otimes c)=p^{e'}\mathrm{pr}_i(1\otimes c)`$. Moreover $`A(z)=w+p^Cp^sx`$ with $`w\in X^\ell_i`$ and $`x\in X^\ell_i`$, so $`A(z)\in X^\ell_i`$, as $`X^\ell_i`$ is an $`A_{\inf}`$-submodule. Together with $`g\cdot A(z)-A(z)\in X^h_i`$ for all $`g\in\Gamma'`$, [an element deep for given exponents has the improved exponents](grh_mem_with_exponents_of_deep.md) gives $`A(z)\in X^{I(\ell,h)}_i`$. Finally $`A(z)\in\mathfrak M^{\mathrm{loc}}`$, since $`A`$ takes values there. So $`A(z)`$ is a point of $`S`$ over $`p^{e'}c`$ at $`i`$ with exponents $`I(\ell,h)`$ and depth $`h`$. This proves Claim A.

We apply Claim A with $`\mathcal J=\mathcal I`$ and $`e'=\kappa+(8n+4)\delta_k`$. Its conclusion is a point of $`S`$ over $`p^{\kappa+(8n+4)\delta_k}c`$ at $`i`$ with exponents $`I(\ell,h)`$ and depth $`h`$, which is the statement to be proved. It remains to check its two hypotheses.

**Step 1 (the steps lie in $`\mathcal I`$).** Let $`m\in\mathbb N`$, $`u\in U_{i^{p^{-m}}}`$ and $`y\in\mathbb Z`$ with $`o(m,u)\le y< h(m,u)`$. By the third hypothesis, $`m=0`$ and $`y\in\mathcal W`$. Hence $`(m,y)=(0,y)\in\mathcal I`$.

**Step 2 (each step costs $`\delta_k`$).** Let $`(m,y)\in\mathcal I`$, so $`m=0`$ and $`y\in\mathcal W`$. If $`p\mid y`$, then $`y=0`$ by the second hypothesis ([no nonzero multiple](../definitions/grh_no_multiple_near.md) of $`p`$ near $`0,\pm b`$, which quantifies exactly over $`y\in W_n(b)\cup W_n(-b)`$), so $`v_p(y)=v_p(0)=0`$ by convention. If $`p\nmid y`$, then $`y\neq0`$ and $`v_p(y)=0`$. In both cases $`\mathrm{cost}(0,y)=0+\delta_k+3\cdot0=\delta_k`$.

**Step 3 (counting).** Each of the four integer intervals $`[-n,n]`$, $`[b-n,b+n]`$, $`[-n,n]`$, $`[-b-n,-b+n]`$ has exactly $`2n+1`$ integer points, since $`n\ge0`$. As $`\mathcal W`$ is their union, $`|\mathcal W|\le4(2n+1)=8n+4`$. The map $`y\mapsto(0,y)`$ is injective, so $`|\mathcal I|=|\mathcal W|\le 8n+4`$. By Step 2,

```math
\kappa+\sum_{(m,y)\in\mathcal I}\mathrm{cost}(m,y)=\kappa+|\mathcal I|\,\delta_k\le\kappa+(8n+4)\delta_k=e'.
```

This is hypothesis (ii) of Claim A, and Step 1 is hypothesis (i). Claim A therefore applies and gives the statement. $`\square`$

## Formalization

```lean
lemma pointsOver_nonempty_of_noMultipleNear {lo o n b} (hx : (S.pointsOver c i κ lo o).Nonempty)
  (hs : NoMultipleNear p n b) hi (H : ∀ a, ∀ u ∈ S.U (i.stepBack a), ∀ y, o a u ≤ y → y < hi a u →
  a = 0 ∧ y ∈ twoWindows n b ∪ twoWindows n (-b)) : (S.pointsOver c i (κ + (8 * n + 4) *
  differentExp) (improvedExponent lo hi) hi).Nonempty
```
