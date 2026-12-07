---
type: lemma
title: "Sign of the lowest K-type relative to the vacuum for matched parameters"
status: draft
source:
  kind: note
depends_on: [grh_two_mul_lowest_k_type]
uses_definitions: [grh_fock_dual_pair, grh_hc_param_2, grh_is_match_2, grh_centred_param, grh_lowest_k_type, grh_vacuum_weight, grh_hc_param_has_gap, grh_is_matched_pair, grh_var_sign]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsMatch.sign_mul_lowestKType_sub_nonneg"
  module: "Lib.DiscreteSeries.Theta.JointHarmonicUnique"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/JointHarmonicUnique.lean"
  lines: "88-97"
---

## Statement

Let $`R`$, $`C`$ and $`\iota`$ be finite index sets, let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions, let $`T=(\sigma,\gamma,\gamma',v_T)`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon',\iota)`$, and let $`l\colon R\to\mathbb Z`$, $`l'\colon C\to\mathbb Z`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`\varepsilon'`$ that are [matched](../definitions/grh_is_match_2.md) for $`T`$. For $`r\in R`$ write $`\xi_r=l(r)-2\gamma+|C|`$ for the [centred parameter](../definitions/grh_centred_param.md), $`\Lambda=\Lambda(l)`$ for the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$ for the signs $`\varepsilon`$, and $`\nu^0_T(\varepsilon(r))`$ for the [vacuum weight](../definitions/grh_vacuum_weight.md) of a row of sign $`\varepsilon(r)`$. Let $`r\in R`$ and $`s\in\{1,-1\}`$, and assume that

```math
|C|-|R|< s\,\xi_r
```

in $`\mathbb Z`$. Then

```math
0\le s\,\bigl(\Lambda_r-\nu^0_T(\varepsilon(r))\bigr).
```

## Proof

**Notation.** Write $`n=|R|`$ and $`m=|C|`$, both viewed as integers. For $`j\in R`$ and $`c\in C`$, let $`\eta(j,c)=\sigma\varepsilon(j)\varepsilon'(c)\in\{\pm1\}`$ be the [sign of the variable](../definitions/grh_var_sign.md) $`X_{jc}`$. Write $`\xi'_c=l'(c)-2\gamma'+n`$ for the centred parameter of the swapped pair, and $`h=500(n+m)^3`$. Since $`\varepsilon(j)^2=1`$,

```math
\eta(r,c)=\varepsilon(r)\varepsilon(j)\,\eta(j,c)\qquad(j\in R,\ c\in C).
```

By the definition of [matched parameters](../definitions/grh_is_match_2.md), we have four facts. (G) $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$: $`l`$ is injective, $`l(j)+n-1`$ is even for every $`j`$, and $`|l(j)-l(k)|\ge 2h`$ whenever $`\varepsilon(j)\ne\varepsilon(k)`$. (G') $`l'`$ is injective. (Rows) Every $`j\in R`$ is [matched](../definitions/grh_is_matched_pair.md) with some $`c`$, or $`|\xi_j|< n-m`$. (Cols) Every $`c\in C`$ is matched with some $`j`$, or $`|\xi'_c|< m-n`$. Here $`j`$ and $`c`$ are matched when $`\xi_j=-\xi'_c`$ and $`|n-m|<\eta(j,c)\,\xi_j`$. Since $`\xi_j-\xi_k=l(j)-l(k)`$, the map $`j\mapsto\xi_j`$ is injective and $`\mathrm{sgn}(l_j-l_r)=\mathrm{sgn}(\xi_j-\xi_r)`$. Put

```math
A_r=\sum_{j\in R}\varepsilon(r)\varepsilon(j)\mathrm{sgn}(l_j-l_r),\qquad B_r=\sum_{c\in C}\eta(r,c).
```

**Claim 1.** $`2\bigl(\Lambda_r-\nu^0_T(\varepsilon(r))\bigr)=\xi_r+A_r-B_r`$.

*Proof.* By (G), $`l`$ satisfies the hypotheses of [the coordinate formula for twice the lowest K-type](grh_two_mul_lowest_k_type.md) (with gap $`h`$). Hence $`2\Lambda_r=l_r+2\rho_{\ne}(r)-2\rho_{=}(r)`$, where $`2\rho_{\ne}(r)`$ and $`2\rho_{=}(r)`$ are the signed counts $`\#\{j:l_j< l_r\}-\#\{j:l_r< l_j\}`$ restricted to the $`j`$ with $`\varepsilon(j)\ne\varepsilon(r)`$ and with $`\varepsilon(j)=\varepsilon(r)`$ respectively. Look at the contribution of a single $`j`$ to $`2\rho_{\ne}(r)-2\rho_{=}(r)`$.

- If $`\varepsilon(j)\ne\varepsilon(r)`$, the contribution is $`[l_j< l_r]-[l_r< l_j]=-\mathrm{sgn}(l_j-l_r)=\varepsilon(r)\varepsilon(j)\mathrm{sgn}(l_j-l_r)`$.
- If $`\varepsilon(j)=\varepsilon(r)`$, it is $`-([l_j< l_r]-[l_r< l_j])=\mathrm{sgn}(l_j-l_r)=\varepsilon(r)\varepsilon(j)\mathrm{sgn}(l_j-l_r)`$.

So $`2\Lambda_r=l_r+A_r`$. By the definition of the [vacuum weight](../definitions/grh_vacuum_weight.md), $`\nu^0_T(\varepsilon(r))=\gamma-\#\{c:\eta(r,c)=-1\}`$. Also $`B_r=\#\{c:\eta(r,c)=1\}-\#\{c:\eta(r,c)=-1\}=m-2\#\{c:\eta(r,c)=-1\}`$. Hence $`2\nu^0_T(\varepsilon(r))=2\gamma-m+B_r`$, and

```math
2\bigl(\Lambda_r-\nu^0_T(\varepsilon(r))\bigr)=l_r-2\gamma+m+A_r-B_r=\xi_r+A_r-B_r. \qquad\square
```

**Claim 2.** Let $`J=\{j\in R: m-n< s\xi_j\le s\xi_r\}`$. Then $`r\in J`$ and $`2|J|\le s\xi_r+n-m+1`$.

*Proof.* We have $`r\in J`$ by the hypothesis $`m-n< s\xi_r`$. Put $`x_j=s\xi_j+n-m`$. Since $`s=\pm1`$, $`x_j\equiv\xi_j+n-m=l_j-2\gamma+n\equiv l_j+n-1+1\pmod 2`$, and $`l_j+n-1`$ is even by (G). So every $`x_j`$ is odd. The map $`j\mapsto x_j`$ is injective, because $`j\mapsto\xi_j`$ is injective and $`s\ne0`$. For $`j\in J`$ we have $`0< x_j\le x_r`$. So $`j\mapsto x_j`$ maps $`J`$ injectively into the set of odd integers in $`[1,x_r]`$. The integer $`x_r`$ is odd and positive, so this set has exactly $`(x_r+1)/2`$ elements. Hence $`|J|\le(x_r+1)/2`$, that is, $`2|J|\le s\xi_r+n-m+1`$. $`\square`$

(In the Lean proof $`J`$ appears as $`\{j:v_j\in[0,v_r]\}`$ with $`v_j=\lfloor x_j/2\rfloor`$. Since $`x_j`$ is odd, $`v_j\ge0\iff x_j>0`$ and $`v_j\le v_r\iff x_j\le x_r`$, so this is the same set.)

**Claim 3 (double count).** Let $`F\colon R\to\mathbb Z`$ and $`G\colon C\to\mathbb Z`$ satisfy three conditions:

- (a) $`G(c)\le F(j)`$ whenever $`j`$ and $`c`$ are matched;
- (b) $`0\le F(j)`$ whenever $`|\xi_j|< n-m`$;
- (c) $`G(c)\le0`$ whenever $`|\xi'_c|< m-n`$.

Then $`\sum_{c\in C}G(c)\le\sum_{j\in R}F(j)`$.

*Proof.* Let $`M\subseteq R\times C`$ be the set of matched pairs. Each $`c`$ lies in at most one pair of $`M`$: if $`(j,c),(k,c)\in M`$, then $`\xi_j=-\xi'_c=\xi_k`$, so $`j=k`$ by injectivity of $`\xi`$. Likewise each $`j`$ lies in at most one pair of $`M`$: if $`(j,c),(j,d)\in M`$, then $`l'(c)-2\gamma'+n=-\xi_j=l'(d)-2\gamma'+n`$, so $`c=d`$ by (G'). We claim that

```math
\sum_{c}G(c)\le\sum_{(j,c)\in M}F(j)\le\sum_jF(j).
```

For the first inequality, compare column by column. If $`c`$ lies in a pair $`(j,c)\in M`$, that pair is unique, and its contribution on the right is $`F(j)\ge G(c)`$ by (a). If $`c`$ lies in no pair, its contribution on the right is $`0`$. By (Cols) we then have $`|\xi'_c|< m-n`$, so $`G(c)\le0`$ by (c). For the second inequality, compare row by row. A row $`j`$ in a (unique) pair contributes $`F(j)`$ on both sides. A row $`j`$ in no pair contributes $`0`$ on the left. By (Rows) it satisfies $`|\xi_j|< n-m`$, so $`F(j)\ge0`$ by (b). $`\square`$

**Claim 4.** The functions

```math
F(j)=s\,\varepsilon(r)\varepsilon(j)\mathrm{sgn}(l_j-l_r)+2\,[j\in J]-1,\qquad G(c)=s\,\eta(r,c)-1
```

satisfy (a), (b) and (c) of Claim 3.

*Proof.* (c) holds because $`s\,\eta(r,c)\le1`$, so $`G(c)\le0`$ for every $`c`$.

(a) Let $`(j,c)`$ be matched. We must show $`s\eta(r,c)\le s\varepsilon(r)\varepsilon(j)\mathrm{sgn}(\xi_j-\xi_r)+2[j\in J]`$.
- If $`j=r`$, the right side is $`0+2=2`$ (as $`r\in J`$), and the left side is at most $`1`$.
- Let $`j\ne r`$, so $`\mathrm{sgn}(\xi_j-\xi_r)=\pm1`$ and the right side is at least $`-1`$. If $`s\eta(r,c)=-1`$, we are done. So assume $`s\eta(r,c)=1`$. Then $`\eta(j,c)=\varepsilon(r)\varepsilon(j)\eta(r,c)=s\,\varepsilon(r)\varepsilon(j)`$. If $`j\in J`$, the right side is at least $`-1+2=1`$. So assume $`j\notin J`$.
  - If $`\varepsilon(j)=\varepsilon(r)`$, then $`\eta(j,c)=s`$. The matching gives $`s\xi_j>|n-m|\ge m-n`$. As $`j\notin J`$, this forces $`s\xi_j>s\xi_r`$. Then $`s\mathrm{sgn}(\xi_j-\xi_r)=1`$, and the right side is $`s\cdot\mathrm{sgn}(\xi_j-\xi_r)=1`$.
  - If $`\varepsilon(j)\ne\varepsilon(r)`$, then $`\eta(j,c)=-s`$. The matching gives $`-s\xi_j>|n-m|\ge n-m`$, so $`s\xi_j< m-n< s\xi_r`$. Hence $`\mathrm{sgn}(\xi_j-\xi_r)=-s`$, and the right side is $`s\cdot(-1)\cdot(-s)=1`$.

  In all cases the inequality holds.

(b) Let $`|\xi_j|< n-m`$, so $`m-n< s\xi_j< n-m`$. We must show $`s\varepsilon(r)\varepsilon(j)\mathrm{sgn}(\xi_j-\xi_r)+2[j\in J]\ge1`$.
- If $`j\in J`$ and $`j=r`$, the left side is $`2`$. If $`j\in J`$ and $`j\ne r`$, it is at least $`-1+2=1`$.
- Let $`j\notin J`$. Since $`s\xi_j>m-n`$, this means $`s\xi_j>s\xi_r`$, so $`j\ne r`$ and $`s\mathrm{sgn}(\xi_j-\xi_r)=1`$. If $`\varepsilon(j)=\varepsilon(r)`$, the left side is $`s\mathrm{sgn}(\xi_j-\xi_r)=1`$. Suppose $`\varepsilon(j)\ne\varepsilon(r)`$. Then $`|l_j-l_r|=s\xi_j-s\xi_r<(n-m)-(m-n)=2(n-m)\le2n`$. But (G) gives $`|l_j-l_r|\ge2h=1000(n+m)^3\ge2n`$, because $`n\le n^3\le(n+m)^3`$ for integers $`n,m\ge0`$. This is a contradiction, so this case does not occur. $`\square`$

**Conclusion.** By Claims 3 and 4, $`\sum_cG(c)\le\sum_jF(j)`$. Here $`\sum_cG(c)=sB_r-m`$ and $`\sum_jF(j)=sA_r+2|J|-n`$. Hence

```math
s(A_r-B_r)\ge n-m-2|J|\ge n-m-(s\xi_r+n-m+1)=-s\xi_r-1,
```

where the second inequality is Claim 2. So $`s(\xi_r+A_r-B_r)\ge-1`$. By Claim 1, $`s(\xi_r+A_r-B_r)=2s\bigl(\Lambda_r-\nu^0_T(\varepsilon(r))\bigr)`$ is an even integer. An even integer that is at least $`-1`$ is at least $`0`$. Hence $`0\le s\bigl(\Lambda_r-\nu^0_T(\varepsilon(r))\bigr)`$. $`\blacksquare`$

## Formalization

```lean
lemma IsMatch.sign_mul_lowestKType_sub_nonneg r (s : ℤˣ) (e :
  card C - card R < ↑s * T.centredParam l r) : 0 ≤ s * T.relWeight l r := by
```
