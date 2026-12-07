---
type: lemma
title: "Galois-fixed elements of the crystalline period ring come from the bicommutant"
status: draft
source:
  kind: note
depends_on: [grh_exists_witt_coeff_of_is_chart_of]
uses_definitions: [lib_amax_bmax, grh_the_prime, grh_over_gp, grh_lift_chart, grh_is_chart_of, grh_bicommutant, grh_chart_s]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.IsChartOf.exists_mem_bicommutant_of_fixed"
  module: "Lib.PadicHodge.WachKisin.CrystallinePeriodMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/CrystallinePeriodMatrix.lean"
  lines: "24-29"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$ with structure homomorphism $`j\colon\Gamma\to G_p`$, where $`G_p`$ is the absolute Galois group of $`\mathbb Q_p`$, and let $`c`$ be a [chart](../definitions/grh_lift_chart.md) that is a [chart](../definitions/grh_is_chart_of.md) for $`j`$. Let $`b\in B_{\mathrm{cris}}`$ (the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md)) satisfy $`j(g)\cdot b=b`$ for every $`g\in\Gamma`$. Then there is $`s`$ in the [bicommutant](../definitions/grh_bicommutant.md) $`S_B\subseteq B^+`$ of $`c`$ whose image in $`B_{\mathrm{cris}}`$ is $`b`$, where $`B^+`$ is the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) obtained by inverting $`p`$ in $`A_{\max}`$.

## Proof

Write $`\pi\colon B^+\to B_{\mathrm{cris}}`$ for the canonical ring homomorphism. Let $`f`$ be the positive integer of $`c`$, let $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$ be its algebra homomorphism, and let $`\iota_f\colon W(\mathbb F_{p^f})\to A_{\inf}`$ be the coefficient map. Let $`S\subseteq A_{\inf}`$ be the [ring of the chart](../definitions/grh_chart_s.md), the image of $`\alpha`$. For $`a\in A_{\inf}`$, write $`\bar a`$ for its image in $`B^+`$. The canonical map $`A_{\inf}\to B_{\mathrm{cris}}`$ is $`a\mapsto\pi(\bar a)`$.

**Degenerate case.** If $`B_{\mathrm{cris}}`$ is the zero ring, then $`b=0=\pi(0)`$, and $`s=0`$ lies in the subalgebra $`S_B`$. So we may assume $`1\neq0`$ in $`B_{\mathrm{cris}}`$.

**Step 1 (Witt coefficient).** Each $`j(g)`$ acts on $`B_{\mathrm{cris}}`$ by a ring automorphism, so $`j(g)\cdot1=1`$. With the hypothesis $`j(g)\cdot b=b`$, this gives

```math
1\cdot\bigl(j(g)\cdot b\bigr)=b=\bigl(j(g)\cdot 1\bigr)\cdot b\qquad(g\in\Gamma).
```

Since $`1\neq0`$, [the Witt-coefficient lemma](grh_exists_witt_coeff_of_is_chart_of.md) applies with $`b'=1`$. It gives $`m\in\mathbb N`$ and $`w\in W(\mathbb F_{p^f})`$ with

```math
p^m b=\pi\bigl(\overline{\iota_f(w)}\bigr)\quad\text{in }B_{\mathrm{cris}}.
```

**Claim A.** $`\overline{\iota_f(w)}\in S_B`$. *Proof.* The map $`\alpha`$ is a $`W(\mathbb F_{p^f})`$-algebra homomorphism, so $`\iota_f(w)=w\cdot1_{A_{\inf}}=\alpha(w\cdot1)`$, which lies in $`S`$. The $`S`$-algebra structure of $`B^+`$ is $`a\mapsto\bar a`$ for $`a\in S`$. So $`\overline{\iota_f(w)}`$ is the image of $`\iota_f(w)`$ under the structure map, and the $`S`$-subalgebra $`S_B`$ contains that image. $`\square`$

**Claim B.** $`p`$ is a unit of $`B^+`$, and $`u:=p^{-1}`$ lies in $`S_B`$. *Proof.* We have $`B^+=A_{\max}[1/p]`$, so $`p`$ is invertible. Let $`G`$ be an $`S`$-linear endomorphism of $`B^+`$ (we do not even need $`G(I)\subseteq I`$). The element $`p=p\cdot1_{A_{\inf}}`$ lies in $`S`$, since $`S`$ is a subring, and its action on $`B^+`$ is multiplication by $`p`$. So $`S`$-linearity gives $`G(px)=pG(x)`$ for all $`x\in B^+`$. Taking $`x=p^{-1}y`$ gives $`G(y)=pG(p^{-1}y)`$, that is, $`G(uy)=uG(y)`$ for all $`y\in B^+`$. By the definition of the [bicommutant](../definitions/grh_bicommutant.md), $`u\in S_B`$. $`\square`$

**Step 2 (conclusion).** Put $`s=u^m\,\overline{\iota_f(w)}\in B^+`$. By Claims A and B, and because $`S_B`$ is closed under multiplication, $`s\in S_B`$. Since $`\pi`$ is a ring homomorphism and $`up=1`$ in $`B^+`$, we have $`\pi(u)\,p=1`$ in $`B_{\mathrm{cris}}`$. Hence

```math
\pi(s)=\pi(u)^m\,\pi\bigl(\overline{\iota_f(w)}\bigr)=\pi(u)^m\,p^m\,b=\bigl(\pi(u)p\bigr)^m b=b .
```

So $`s\in S_B`$ has image $`b`$ in $`B_{\mathrm{cris}}`$. $`\blacksquare`$

## Formalization

```lean
lemma Lift.Chart.IsChartOf.exists_mem_bicommutant_of_fixed {b : Bcris} (hb : ∀ g, 𝒥.toGp g • b =
  b) : ∃ s ∈ c.bicommutant, s = b :=
```
