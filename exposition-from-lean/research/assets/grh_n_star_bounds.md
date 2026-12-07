---
type: lemma
title: "Bounds for the grid parameter $N_*$"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_nat_le_of_has_log_bound, grh_card_infinite_place_e, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_data_b, grh_n_star, grh_data_t, grh_data_h2, grh_data_2, grh_data_f, grh_has_log_lower, grh_has_log_upper, grh_parameters_2, grh_parameters_c, grh_formalization_conventions, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.nStar_bounds"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "35-36"
  statement_hash: "4e74bb7cb52b"
  proof_hash: "a92f2edd784f"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ for $`P`$, let $`r=r_D`$, let $`f`$ be the number of infinite places of the number field $`E_D`$, and put $`b=\exp(\log b_D)`$, $`t=5r`$, $`h_2=r^8`$, and $`N_*=f(2t^3)`$. Then

```math
2r\le b,\qquad 300N_*+t\le h_2,\qquad 0<N_*.
```

The first inequality is in $`\mathbb R`$, with $`r`$ viewed as a real number. The other two are in $`\mathbb N`$.

## Proof

Let $`P=(N_0,d)`$ be a parameter record and let $`D`$ be admissible for $`P`$. Write $`X=\log x^{(D)}=L_X`$, $`Y=\log x_1^{(D)}=L_{X_1}`$, $`B=\log b_D=L_B`$, $`L=\log B`$, and $`C=c(P)`$. Put $`s=s_D`$ and $`m=m_D`$. By [Definition A.373](../definitions/grh_data_2.md), we have $`m=2^{k+1}`$ and $`s=22(k+1)`$ for some $`k\in\mathbb N`$. Since $`22\le s\le32X`$, the same definition gives $`X\ge11/16`$, $`Y\ge10^6X\ge687500`$, and $`B\ge10^6Y>0`$.

The exponential series gives $`5/2\le\exp(1)<3`$. The lower bound uses the terms of degrees $`0,1,2`$. For the upper bound, $`1/j!\le2^{-(j-1)}`$ for $`j\ge2`$, with strict inequality for $`j\ge3`$, so the tail starting at $`j=2`$ is less than $`1`$. Thus $`Y>\exp(1)`$ and $`\log Y>1`$. The remaining scale inequalities give $`L\ge6\log Y>6`$ and hence

```math
X\ge100L>600,\qquad B\ge10^{12}X,\qquad C\le\frac{L}{10^{12}}\le\frac{X}{10^{14}}.
```

An upper logarithmic exponent $`a`$ for $`F`$ means $`|F|\le\exp(a)`$, and a lower exponent $`a'`$ for $`G`$ means $`\exp(a')\le G`$. If $`a<a'`$, then $`F\le|F|\le\exp(a)<\exp(a')\le G`$, as in [Lemma A.343](grh_le_of_has_log_bound.md). The natural-number comparison in [Lemma A.345](grh_nat_le_of_has_log_bound.md) uses the fact that the inclusion $`\mathbb N\hookrightarrow\mathbb R`$ reflects order. This inclusion also preserves sums, products, and powers.

The rank interval gives $`0<\exp(5X)\le r\le3\exp(5X)<\exp(5X+3)`$, since $`3<\exp(3)`$. Thus $`r`$ has lower exponent $`5X`$ and upper exponent $`5X+3`$. From $`1\le5<\exp(5)`$ and $`t=5r`$, we get $`\exp(5X)\le t\le\exp(5X+8)`$. Raising the lower bound on $`r`$ to the eighth power gives $`\exp(40X)\le r^8=h_2`$.

By [Definition A.351](../definitions/grh_data_e.md), $`E_D=E(P,s)`$ at $`s=s_D`$. The place-count formula of [Lemma A.368](grh_card_infinite_place_e.md) gives $`f=T\varphi(N_0)`$, where $`T=3^{\lfloor\log_3(s)\rfloor+5}2^s`$. Taking logarithms of the lift-size bounds $`\exp(X/2)\le m\le2\exp(X/2)`$ and using $`m=2^{k+1}`$ and $`s=22(k+1)`$ yields

```math
11X\le s\log 2=22(k+1)\log 2=22\log m\le11X+22\log 2.
```

Since $`s\ge22`$, the definition of $`\lfloor\log_3(s)\rfloor`$ gives $`1\le3^{\lfloor\log_3(s)\rfloor+5}\le3^5s`$. Taking logarithms and adding the preceding estimate gives

```math
11X\le\log T\le11X+\log s+22\log 2+5\log 3.
```

We have $`0<s\le32X<Y`$, so $`\log s<\log Y\le L/6`$. Since $`N_0\mid2(d+1)`$ and $`2(d+1)>0`$, we have $`N_0>0`$. Then $`18480\mid N_0`$ gives $`N_0\ge18480`$. In the formula for $`C`$, the other terms are nonnegative, so $`C\ge N_0`$ (Definition 2.2 of the paper). Therefore $`L\ge10^{12}C\ge18480\cdot10^{12}`$. Since $`\log 2<1`$ and $`\log 3<2`$, we have

```math
22\log 2+5\log 3<32<\frac{18480\cdot10^{12}}{30}\le\frac{L}{30}.
```

Combining the estimates gives $`11X\le\log T<11X+L/6+L/30=11X+L/5`$, so $`\exp(11X)\le T\le\exp(11X+L/5)`$. Since the unit classes modulo $`N_0`$ include the identity and form a subset of the $`N_0`$ residue classes, $`1\le\varphi(N_0)\le N_0\le C\le1+C\le\exp(C)`$. Multiplying the positive bounds for $`T`$ and $`\varphi(N_0)`$ gives

```math
\exp(11X)\le f\le\exp(11X+L/5+C).
```

For each natural number $`n\ge1`$, $`1=\exp(0)\le n\le1+n\le\exp(n)`$. Thus $`2`$ and $`300`$ have lower exponent $`0`$ and upper exponents $`2`$ and $`300`$, respectively. Also, $`1`$ has upper exponent $`0`$.

For the first inequality, multiplication gives $`0<2r\le\exp(5X+5)`$. Since $`X>600`$, we have $`5X+5<6X<10^{12}X\le B`$. With $`b=\exp(B)`$, the real comparison gives $`2r\le b`$.

For the second inequality, view the natural numbers as real numbers. The upper bound for $`t`$ gives $`0<t^3\le\exp(3(5X+8))`$. Multiplying the upper bounds for the factors in $`300N_*=300f(2t^3)`$ gives $`0<300N_*\le\exp(M)`$, where

```math
M=300+(11X+L/5+C)+2+3(5X+8)=26X+L/5+C+326.
```

Since $`2<\exp(1)`$ and $`t>0`$, we obtain

```math
\begin{aligned}
0<300N_*+t&\le\exp(M)+\exp(5X+8)\\
&\le2\exp\bigl(\max(M,5X+8)\bigr)\\
&\le\exp\bigl(\max(M,5X+8)+1\bigr).
\end{aligned}
```

The scale bounds $`L\le X/100`$ and $`C\le X/10^{14}`$ give

```math
M+1\le\left(26+\frac1{500}+\frac1{10^{14}}\right)X+327<27X+327<40X,
```

where $`13X>327`$ since $`X>600`$. Also $`5X+9<40X`$. Therefore the upper exponent $`\max(M,5X+8)+1`$ for $`300N_*+t`$ is below the lower exponent $`40X`$ for $`h_2`$. The natural-number comparison gives $`300N_*+t\le h_2`$.

Finally, $`\exp(5X)\le t`$ gives $`\exp(15X)\le t^3`$. Multiplying the lower bounds for $`f`$, $`2`$, and $`t^3`$ gives $`\exp(26X)\le f(2t^3)=N_*`$. Since $`0<26X`$, the natural-number comparison with the upper exponent $`0`$ for $`1`$ gives $`1\le N_*`$, equivalently $`0<N_*`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L35-L36)

```lean
lemma nStar_bounds : 2 * D.r ≤ D.b ∧ 300 * nStar D + D.t ≤ D.h₂ ∧ 0 < nStar D :=
  ⟨D.le_of_hasLogBound, D.nat_le_of_hasLogBound, D.nat_le_of_hasLogBound⟩
```
