---
type: lemma
title: "The doubled row parameter has the weight gap for the signs of every space W_j"
status: draft
source:
  kind: note
depends_on: [grh_has_gap_signs_y_param_w]
uses_definitions: [grh_parameters_2, grh_data_2, grh_signs_w, grh_row_index, grh_param_w, grh_to_hc_param, grh_hc_param_has_gap, grh_data_h, grh_basis_number, grh_data_k, grh_data_h2, grh_row_parameter, grh_data_w, grh_data_a, grh_data_b1, grh_data_b2, grh_round_up, grh_pos_rank, grh_data_b, grh_data_x_2, grh_data_n1]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.hasGap_paramW"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "148-149"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with [row index set](../definitions/grh_row_index.md) $`R`$ and [gap](../definitions/grh_data_h.md) $`h`$, and let $`j\in\mathbb N`$. Let $`\varepsilon_j:R\to\mathbb Z^\times`$ be the [signs](../definitions/grh_signs_w.md) of $`W_j`$ and $`l_W`$ the [doubled row parameter](../definitions/grh_param_w.md). Then for every infinite place $`v`$ of the field of $`D`$, the [Harish-Chandra parameter](../definitions/grh_to_hc_param.md) $`l_W(v,\cdot):R\to\mathbb Z`$ for the signs $`\varepsilon_j`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$.

## Proof

Fix $`j\in\mathbb N`$ and an infinite place $`v`$. The proved [gap theorem for the signs](grh_has_gap_signs_y_param_w.md) of $`Y_0`$ supplies injectivity of $`l_W(v,\cdot)`$ and the parity condition $`l_W(v,x)+|R|-1\in2\mathbb Z`$. These two conditions do not involve the signs. We prove the opposite-sign inequality directly from the definitions.

Write $`\beta:R\simeq\mathrm{Fin}(r)`$ for the [chosen basis numbering](../definitions/grh_basis_number.md), $`k=\max(r+1-m,0)`$ for the [rank](../definitions/grh_data_k.md), and $`h_2=r^8`$ for the [half-gap](../definitions/grh_data_h2.md), so $`h=2h_2`$. At the fixed place $`v`$, let $`B=b_1`$ if $`v`$ is thick and $`B=b_2`$ otherwise. The [weight formula](../definitions/grh_data_w.md) is

```math
w_n(v)=B+nh+h_2\qquad(n\in\mathbb N).
```

We first establish the elementary size bound $`B\ge r`$. Denote the stored logarithms by $`L=\log x`$, $`U=\log x_1`$ and $`V=\log b`$. Admissibility gives $`s=22(e+1)`$ for some $`e\in\mathbb N`$ and $`s\le32L`$, hence $`L\ge11/16>0`$. It also gives $`U\ge10^6L`$, $`V\ge10^6U`$, and $`r\le3\exp(5L)`$. In particular $`U\ge L>0`$ and

```math
V-U\ge999999U\ge999999000000L\ge8L.
```

Since $`3L\ge33/16>2>\log3`$, it follows that

```math
\exp(V-U)\ge\exp(8L)>3\exp(5L)\ge r.
```

Here $`\log3<2`$ follows, for example, from $`\exp(2)>1+2=3`$.

The [cyclotomic order](../definitions/grh_data_n1.md) $`N_1`$ is positive: $`N_0=0`$ would contradict $`N_0\mid2(d+1)`$, and its other factors are powers of positive integers. Thus the [natural-ceiling definition of rounding up](../definitions/grh_round_up.md) gives $`a\ge xb`$, $`b_1\ge a/x`$, and $`b_2\ge a/x_1`$, using the [definitions](../definitions/grh_data_a.md) of $`a`$, of $`b_1`$ [↗](../definitions/grh_data_b1.md), and of $`b_2`$ [↗](../definitions/grh_data_b2.md). Because $`x=\exp L\ge1`$, $`x_1=\exp U\ge1`$, and $`b=\exp V`$, these inequalities imply

```math
b_1\ge b\ge b/x_1=\exp(V-U),\qquad
b_2\ge xb/x_1\ge\exp(V-U).
```

Consequently $`B\ge r`$, as claimed. Also $`m=2^{e+1}\ge2`$, so $`0\le k\le r`$.

Put $`q=\max(k+j-1,0)`$, the [positive rank](../definitions/grh_pos_rank.md) that occurs in the signs of $`W_j`$. In the following row-parameter computations all arithmetic is in $`\mathbb Z`$, with natural weights and indices mapped to integers when used in values. We prove, for every natural-number label $`p`$, the inequalities

```math
\begin{cases}
l^{\mathrm{row}}_v(p)+w_j(v)\ge h_2,&p< q,\\
l^{\mathrm{row}}_v(p)+w_j(v)\le-h_2,&p\ge q.
\end{cases}
```

If $`p+1< k`$, the [row-parameter definition](../definitions/grh_row_parameter.md) gives $`l^{\mathrm{row}}_v(p)=\lfloor k/2\rfloor-1-p\ge-r`$, since $`p+1\le k-1\le r`$. Moreover $`p< q`$, since $`p\le k-2< k+j-1`$. The bounds $`B\ge r`$ and $`jh\ge0`$ therefore give

```math
l^{\mathrm{row}}_v(p)+w_j(v)
\ge-r+B+jh+h_2\ge h_2.
```

Otherwise $`p+1\ge k`$. The integer $`n=p+2-k`$ is then at least $`1`$, so it agrees with the truncated subtraction in the weight index of the row-parameter formula. That formula gives

```math
l^{\mathrm{row}}_v(p)+w_j(v)
=h_2-w_n(v)+w_j(v)=h_2+(j-n)h.
```

For nonnegative integers, $`p<\max(k+j-1,0)`$ is equivalent to $`p+1< k+j`$. In that case $`p+2\le k+j`$, hence $`n\le j`$, and the last expression is at least $`h_2`$. In the complementary case $`p\ge q`$, one has $`p+1\ge k+j`$, hence $`n\ge j+1`$ and the expression is at most $`h_2-h=-h_2`$. This includes $`k+j=0`$ and $`q=0`$; in those cases the first alternative has no labels. This proves both threshold inequalities with all subtractions accounted for.

Finally let $`x,y\in R`$ have different $`\varepsilon_j`$-signs. By the [definition of the signs](../definitions/grh_signs_w.md) of $`W_j`$, after interchanging $`x`$ and $`y`$ if necessary their labels satisfy $`\beta(x)< q\le\beta(y)`$. Applying the two threshold inequalities and subtracting cancels $`w_j(v)`$ and yields

```math
l^{\mathrm{row}}_v(\beta(x))-l^{\mathrm{row}}_v(\beta(y))
\ge2h_2=h.
```

The [doubled row parameter](../definitions/grh_param_w.md) is $`l_W(v,x)=2l^{\mathrm{row}}_v(\beta(x))`$. Therefore

```math
|l_W(v,x)-l_W(v,y)|\ge2h.
```

Together with injectivity and parity from the first paragraph, this is precisely [having gap](../definitions/grh_hc_param_has_gap.md) $`h`$ for the signs $`\varepsilon_j`$. All estimates hold for every $`j`$ and every $`v`$, proving the statement.

## Formalization

```lean
instance hasGap_paramW : (toHCParam (D.signsW j) (D.paramW v)).HasGap D.h := {D.hasGap_signsY_paramW
  v with gap := mod_cast by have := D.varsigma_add_w_gap j v; grind [paramW, signsW]}
```
