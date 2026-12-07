---
type: lemma
title: "Frobenius preserves the chart bicommutant"
status: draft
source:
  kind: note
depends_on: [grh_period_ring_actions]
uses_definitions: [lib_amax_bmax, grh_the_prime, grh_lift_chart, grh_bicommutant, grh_amax_image, grh_chart_s, grh_chart_phi, grh_extend_to_b_plus, grh_coord0]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.frobEnd_mem_bicommutant"
  module: "Lib.PadicHodge.WachKisin.ChartScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/ChartScalars.lean"
  lines: "193-194"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`c`$ be a [chart](../definitions/grh_lift_chart.md), and let $`y\in B^+`$, the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) obtained by inverting $`p`$ in $`A_{\max}`$. If $`y`$ lies in the [bicommutant](../definitions/grh_bicommutant.md) $`S_B`$ of $`c`$, then $`\varphi(y)\in S_B`$, where $`\varphi`$ is the Frobenius endomorphism of $`B^+`$.

## Proof

Write $`A=A_{\max}`$, $`I\subseteq B^+`$ for the [image](../definitions/grh_amax_image.md) of $`A`$, $`\iota\colon A_{\inf}\to B^+`$ for the structure map, and $`S\subseteq A_{\inf}`$ for the [image subalgebra](../definitions/grh_chart_s.md), acting on $`B^+`$ through $`\iota`$. By parts 1 and 3–5 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), the monoid $`\mathbb N\times G_p`$ acts by unital ring endomorphisms on $`A`$ and $`B^+`$ compatibly with $`A`$-scalars and $`A_{\inf}`$-scalars on $`B^+`$, where $`(1,1)`$ acts as the Frobenius $`\varphi`$ on $`A_{\inf}`$, $`A`$, and $`B^+`$. Applying $`A_{\inf}`$-scalar compatibility (part 5) to $`1\in B^+`$ (with $`\varphi(1)=1`$) gives $`\varphi\circ\iota=\iota\circ\varphi`$. Writing $`j\colon A\to B^+`$ for the canonical localization map, so that $`I=j(A)`$, applying $`A`$-scalar compatibility (part 4) to $`j(a)=a\cdot 1`$ for $`a\in A`$ gives $`\varphi(j(a))=j(\varphi(a))\in I`$ (since $`\varphi(a)\in A`$ by part 1), hence $`\varphi(I)\subseteq I`$. By [the Frobenius of the chart](../definitions/grh_chart_phi.md), $`\varphi(S)\subseteq S`$.

**Claim 1.** Let $`H\colon B^+\to B^+`$ be additive with $`H(I)\subseteq I`$ and $`H(\iota(a))=0`$ for every $`a\in A_{\inf}`$. Then $`H=0`$.

*Proof.* Every $`y\in B^+`$ has $`p^ky\in I`$ for some $`k`$, and $`B^+`$ is a $`\mathbb Q`$-vector space, so it suffices to show $`H(x)=0`$ for $`x\in I`$. Fix $`m`$. By the description of $`A`$ in [the definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\max}`$, $`x=\sum_na_n(\xi/p)^n`$ with $`a_n\in A_{\inf}`$ and $`a_n\to0`$ $`p`$-adically. Choose $`N`$ with $`a_n\in p^mA_{\inf}`$ for $`n\ge N`$. Then $`x=p^{-N}\iota(a)+p^mw`$ with $`a=\sum_{n< N}a_np^{N-n}\xi^n\in A_{\inf}`$ and $`w\in I`$. Since $`p^NH(p^{-N}\iota(a))=H(\iota(a))=0`$, we get $`H(p^{-N}\iota(a))=0`$, hence $`H(x)=p^mH(w)\in p^mI`$. As $`A`$ is $`p`$-adically separated, $`H(x)=0`$.

**Claim 2.** Let $`f\colon A_{\inf}\to A_{\inf}`$ be $`S`$-linear with $`\varphi(f(a))\in S`$ for every $`a\in A_{\inf}`$, and let $`\widehat f`$ be its [chosen extension](../definitions/grh_extend_to_b_plus.md) to $`B^+`$. Then $`\varphi(\widehat f(x))\in S_B`$ for every $`x\in B^+`$.

*Proof.* Let $`G`$ be an $`S`$-linear endomorphism of $`B^+`$ with $`G(I)\subseteq I`$, and fix $`w\in I`$. Put $`u(x)=\varphi(\widehat f(x))`$ and $`H(x)=G(u(x)w)-u(x)G(w)`$. This map is additive. It maps $`I`$ into $`I`$, because $`\widehat f`$, $`\varphi`$ and $`G`$ preserve $`I`$ and $`I`$ is a subring. For $`a\in A_{\inf}`$, $`u(\iota(a))=\varphi(\iota(f(a)))=\iota(s)`$ with $`s=\varphi(f(a))\in S`$, so $`H(\iota(a))=G(sw)-sG(w)=0`$ by $`S`$-linearity of $`G`$. By Claim 1, $`G(u(x)w)=u(x)G(w)`$ for all $`w\in I`$. A general $`w\in B^+`$ is $`p^{-k}w'`$ with $`w'\in I`$, and $`G(p^{-k}w')=p^{-k}G(w')`$ because $`G`$ is linear over $`p\in S`$. So $`G(u(x)w)=u(x)G(w)`$ for every $`w\in B^+`$, that is, $`u(x)`$ lies in the [bicommutant](../definitions/grh_bicommutant.md) $`S_B`$.

**Proof of the statement.** Let $`\lambda_0\colon A_{\inf}\to S`$ be the [distinguished coordinate](../definitions/grh_coord0.md), which is $`S`$-linear with $`\lambda_0(s)=s`$ for $`s\in S`$. Let $`f`$ be $`\lambda_0`$ followed by the inclusion $`S\subseteq A_{\inf}`$. Since $`\varphi(S)\subseteq S`$, $`f`$ satisfies the hypothesis of Claim 2. Its extension $`\widehat f`$ is $`S`$-linear and maps $`I`$ into $`I`$, so the definition of $`S_B`$ gives $`\widehat f(yx)=y\widehat f(x)`$ for every $`x\in B^+`$. With $`x=1`$,

```math
\widehat f(y)=y\,\widehat f(\iota(1))=y\,\iota(\lambda_0(1))=y.
```

By Claim 2, $`\varphi(y)=\varphi(\widehat f(y))\in S_B`$.

## Formalization

```lean
lemma frobEnd_mem_bicommutant : y ∈ c.bicommutant → frobEnd y ∈ c.bicommutant :=
```
