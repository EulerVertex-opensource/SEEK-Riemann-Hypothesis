---
type: lemma
title: "Deepening a point over a class by paying the costs of the steps"
status: draft
source:
  kind: note
depends_on: [grh_exists_reaches_deep, grh_smul_sub_mem_with_exponents, grh_mem_with_exponents_of_deep]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_pairing_side, grh_ext_lattice, grh_proj_triv, grh_constant_at, grh_kisin_loc, grh_with_exponents, grh_gal_monoid, grh_semilinear_act, grh_step_back, grh_different_exp]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.pointsOver_nonempty_of_costs"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "193-206"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$ and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$, and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with class set $`C_S`$ and jump sets $`U_j`$ at the letters $`j`$. Write $`L^{\mathrm{ext}}_S`$ for its [extension jump lattice](../definitions/grh_ext_lattice.md), $`X=W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S`$ for its ambient module with the [semilinear action](../definitions/grh_semilinear_act.md) of the Frobenius group, and $`\pi_W`$ for the scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$.

For a [letter](../definitions/grh_kummer_chart_letter.md) $`i`$, $`e\in\mathbb N`$, $`c\in C_S`$ and families $`o_1,o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, a *point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$&#8203;* is an $`x\in X`$ with $`x\in\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ ([localized Kisin module](../definitions/grh_kisin_loc.md)), $`\pi_W(x)=p^e\mathrm{pr}_i(1\otimes c)`$ ([constant](../definitions/grh_constant_at.md) at $`i`$), $`x\in X^{o_1}_i(L^{\mathrm{ext}}_S)`$ ([letter submodule with exponents](../definitions/grh_with_exponents.md)), and $`g\cdot x-x\in X^{o}_i(L^{\mathrm{ext}}_S)`$ for every $`g`$ in the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$.

For $`m\in\mathbb N`$ and $`y\in\mathbb Z`$ put $`\mathrm{cost}(m,y)=v_p(y)+\delta_k+3m`$, where $`v_p`$ is the $`p`$-adic valuation with the convention $`v_p(0)=0`$. For families $`\ell,h\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ define the improved family

```math
I(\ell,h)(m,u)=\min\bigl(h(m,u),\ \iota(m,u)\bigr),\qquad \iota(m,u)=\begin{cases}h(m,u)&\text{if }\ell(m,u)>0,\\ 0&\text{otherwise.}\end{cases}
```

Let $`i`$ be a letter, $`c\in C_S`$, $`e,e'\in\mathbb N`$, $`o_1,o,o'\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, and let $`\mathcal I\subset\mathbb N\times\mathbb Z`$ be a finite set. Let $`x`$ be a point of $`S`$ over $`p^ec`$ at $`i`$ with exponents $`o_1`$ and depth $`o`$. Assume:

- for every $`m\in\mathbb N`$, every $`u\in U_{i^{p^{-m}}}`$ (with $`i^{p^{-m}}`$ the letter $`i`$ [stepped back](../definitions/grh_step_back.md) $`m`$ times) and every $`y\in\mathbb Z`$ with $`o(m,u)\le y< o'(m,u)`$, one has $`(m,y)\in\mathcal I`$;
- $`e+\sum_{(m,y)\in\mathcal I}\mathrm{cost}(m,y)\le e'`$.

Then there is a point of $`S`$ over $`p^{e'}c`$ at $`i`$ with exponents $`I(o_1,o')`$ and depth $`o'`$.

## Proof

Throughout, $`\mathfrak M^{\mathrm{loc}}=\mathfrak M^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ and $`X^{d}_i=X^{d}_i(L^{\mathrm{ext}}_S)`$ for a family $`d`$. As in [the operator lemma](grh_exists_reaches_deep.md), for a family $`d\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ put

```math
D_i(d)=\bigl\{z\in\mathfrak M^{\mathrm{loc}}:\ \pi_W(z)=\mathrm{pr}_i(1\otimes c')\text{ for some }c'\in C_S,\ \text{and } g\cdot z-z\in X^{d}_i\text{ for all }g\in\Gamma'\bigr\},
```

```math
K_i(d)=\bigl\{w\in\mathfrak M^{\mathrm{loc}}:\ w\in X^{d}_i,\ \pi_W(w)=0\bigr\}.
```

Put $`C=\sum_{(m,y)\in\mathcal I}\mathrm{cost}(m,y)\in\mathbb N`$. Every summand is a natural number: $`v_p(y)\ge0`$, $`\delta_k\in\mathbb N`$ and $`3m\ge0`$. By hypothesis $`e+C\le e'`$, so $`e'=e+C+s`$ for some $`s\in\mathbb N`$.

**Claim 1 (integer multiples).** Let $`n\in\mathbb Z`$ and $`z\in X`$. Then:

- (a) $`z\in\mathfrak M^{\mathrm{loc}}`$ implies $`nz\in\mathfrak M^{\mathrm{loc}}`$;
- (b) $`z\in X^{d}_i`$ implies $`nz\in X^{d}_i`$;
- (c) $`\pi_W(nz)=n\,\pi_W(z)`$;
- (d) $`g\cdot(nz)-nz=n\,(g\cdot z-z)`$ for $`g\in\Gamma'`$;
- (e) $`\mathrm{pr}_i(1\otimes nc')=n\mathrm{pr}_i(1\otimes c')`$ for $`c'\in C_S`$.

*Proof.* (a) $`\mathfrak M^{\mathrm{loc}}`$ is a submodule of $`X`$ (over the [image of the chart's power-series map](../definitions/grh_chart_s.md) in $`A_{\inf}`$), so in particular it is an additive subgroup, and additive subgroups are closed under integer multiples. (b) The same argument works, because $`X^{d}_i`$ is an $`A_{\inf}`$-submodule of $`X`$ ([letter submodule with exponents](../definitions/grh_with_exponents.md)). (c) $`\pi_W`$ is the $`W(C^\flat)`$-linear scalar extension of the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$, hence additive, and additive maps commute with integer multiples. (d) The [semilinear action](../definitions/grh_semilinear_act.md) of $`g`$ is additive, so $`g\cdot(nz)=n(g\cdot z)`$, and the identity follows. (e) The map $`c'\mapsto\mathrm{pr}_i(1\otimes c')`$ is $`\mathbb Z_p`$-linear by the definition of the [constant](../definitions/grh_constant_at.md) at $`i`$. Here $`nc'\in C_S`$ because $`C_S`$ is an $`O`$-module. $`\square`$

**Claim 2 ($`y=p^sx`$ is deep for $`o`$ and for $`o_1`$).** Put $`y=p^sx`$. Then $`y\in D_i(o)\cap D_i(o_1)`$ and $`y\in X^{o_1}_i`$, and $`\pi_W(y)=p^{e+s}\mathrm{pr}_i(1\otimes c)`$.

*Proof.* Since $`x`$ is a point over $`p^ec`$, we have $`x\in\mathfrak M^{\mathrm{loc}}`$, so $`y\in\mathfrak M^{\mathrm{loc}}`$ by Claim 1(a). By Claim 1(c) and (e),

```math
\pi_W(y)=p^s\pi_W(x)=p^{s}p^e\mathrm{pr}_i(1\otimes c)=\mathrm{pr}_i\bigl(1\otimes p^{e+s}c\bigr),
```

so the constant condition in $`D_i(\cdot)`$ holds with $`c'=p^{e+s}c\in C_S`$. Let $`g\in\Gamma'`$. By Claim 1(d), $`g\cdot y-y=p^s(g\cdot x-x)`$. Since $`x`$ has depth $`o`$, we have $`g\cdot x-x\in X^{o}_i`$, so $`g\cdot y-y\in X^{o}_i`$ by Claim 1(b), and therefore $`y\in D_i(o)`$. Since $`x`$ has exponents $`o_1`$, we have $`x\in X^{o_1}_i`$. [Galois differences preserve the exponent lattice](grh_smul_sub_mem_with_exponents.md), so $`g\cdot x-x\in X^{o_1}_i`$, and hence $`g\cdot y-y\in X^{o_1}_i`$ by Claim 1(b). Therefore $`y\in D_i(o_1)`$. Finally $`y\in X^{o_1}_i`$ by Claim 1(b). $`\square`$

Now apply [the operator lemma](grh_exists_reaches_deep.md) to the finite set $`\mathcal I`$. It gives an additive map $`A\colon\mathfrak M^{\mathrm{loc}}\to\mathfrak M^{\mathrm{loc}}`$ with properties 1 and 2 of that lemma, where $`C(\mathcal I)=C`$. Put $`w=A(y)\in\mathfrak M^{\mathrm{loc}}`$.

**Claim 3 (the two outputs of the operator).** (i) $`w-p^Cy\in K_i(o_1)`$. (ii) $`w\in D_i(o')`$.

*Proof.* (i) Apply property 1 with the letter $`i`$, the family $`o_1`$, and $`y\in D_i(o_1)`$ (Claim 2). (ii) Apply property 2 with the letter $`i`$, the families $`o`$ and $`o'`$, and $`y\in D_i(o)`$ (Claim 2). Its hypothesis is exactly the first assumption of the statement: $`(m,y')\in\mathcal I`$ for every $`m\in\mathbb N`$, every $`u\in U_{i^{p^{-m}}}`$ and every $`y'\in\mathbb Z`$ with $`o(m,u)\le y'< o'(m,u)`$. $`\square`$

**Conclusion.** We check that $`w`$ is a point of $`S`$ over $`p^{e'}c`$ at $`i`$ with exponents $`I(o_1,o')`$ and depth $`o'`$.

- *Localized Kisin module.* $`w=A(y)\in\mathfrak M^{\mathrm{loc}}`$, because $`A`$ takes values in $`\mathfrak M^{\mathrm{loc}}`$.
- *Constant.* By Claim 3(i), $`\pi_W(w-p^Cy)=0`$. Since $`\pi_W`$ is additive, Claims 1(c) and 2 give

  $`\displaystyle \pi_W(w)=p^C\pi_W(y)=p^{C}p^{e+s}\mathrm{pr}_i(1\otimes c)=p^{e'}\mathrm{pr}_i(1\otimes c).`$

- *Depth $`o'`$.* By Claim 3(ii), $`g\cdot w-w\in X^{o'}_i`$ for every $`g\in\Gamma'`$.
- *Exponents.* By Claim 3(i), $`w-p^Cy\in X^{o_1}_i`$. By Claims 2 and 1(b), $`p^Cy\in X^{o_1}_i`$. Since $`X^{o_1}_i`$ is closed under addition, $`w=(w-p^Cy)+p^Cy\in X^{o_1}_i`$. Together with the depth condition, [the improvement lemma](grh_mem_with_exponents_of_deep.md) applies with $`L=L^{\mathrm{ext}}_S`$, $`\ell=o_1`$ and $`h=o'`$. It gives $`w\in X^{I(o_1,o')}_i`$, where $`I(o_1,o')`$ is the improved family of the statement (the same formula as in that lemma).

So $`w`$ lies in the required set of points, and in particular that set is nonempty. $`\blacksquare`$

## Formalization

Here `include hx` supplies the hypothesis `hx : x ∈ S.pointsOver c i e o₁ o`, with `I : Finset ((_ : ℕ) × ℤ)`, and `Lift.KummerChart.cost a n := padicValInt p n + (differentExp + 3 * a)`.

```lean
include hx in
lemma pointsOver_nonempty_of_costs (H : ∀ a, ∀ u ∈ S.U (i.stepBack a), ∀ n, o a u ≤ n → n < o' a u →
  ⟨a, n⟩ ∈ I) (he : e + ∑ n ∈ I, cost n.1 n.2 ≤ e') :
  (S.pointsOver c i e' (improvedExponent o₁ o') o').Nonempty
```
