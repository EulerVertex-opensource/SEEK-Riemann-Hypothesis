---
type: lemma
title: "Index bound for the power of a product of mark operators"
status: draft
source:
  kind: note
depends_on: [grh_is_marked_has_type_mark_operator, grh_le_loss, grh_card_infinite_place_e, grh_round_up_mem_icc]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_integral_columns, grh_is_marked, grh_data_loss, grh_index_dvd, grh_data_f, grh_data_a, grh_column, grh_hecke_split, grh_ceil_log_m, grh_tops, grh_data_phi, grh_data_x_2, grh_data_b, grh_data_x1, grh_is_small_nonsplit, grh_parameters_c, grh_parameters_n1, grh_tower_deg, grh_round_up, grh_has_log_lower]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsMarked.hasType_prod_markOperator_pow"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "233-240"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts and CM field $`E`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`\vartheta\in\mathrm{Twist}`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$. Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$. For $`\mathfrak l\in\Lambda`$ write $`T_{\mathfrak l}`$ for the mark operator of $`\mathfrak l`$: the $`\mathcal O_{\iota_p}`$-linear endomorphism $`p^{A_{\mathfrak l}}\,T_{\mathfrak l,r_p}`$ of the [column space](../definitions/grh_column.md) $`\mathcal C_D`$, where $`T_{\mathfrak l,r_p}`$ is the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`\mathfrak l`$ restricted to $`\mathcal C_D`$, $`r_p`$ is the [ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$, and $`A_{\mathfrak l}`$ is the [mark exponent](grh_is_marked_has_type_mark_operator.md) of $`\mathfrak l`$. Let $`Y=\prod_{\mathfrak l\in\Lambda}T_{\mathfrak l}`$, the product taken in a fixed order. Write $`M=\mathcal C_{\mathrm{int},\iota}`$ for the module of [integral columns](../definitions/grh_integral_columns.md) and

```math
j_p=\Bigl\lceil m\cdot\frac{2fa}{p}\Bigr\rceil\in\mathbb N,
```

where $`f`$ is the [number of infinite places](../definitions/grh_data_f.md) of $`E`$ and $`a`$ is the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D`$. Then $`Y^m(M)\subseteq M`$, and there is $`l\in\mathbb N`$ with $`l\le 3\mathrm{loss}_D(p)\dim_{\mathbb C}\mathcal C_D`$ such that the [index](../definitions/grh_index_dvd.md) of $`Y^m(M)+p^{j_p}M`$ in $`M`$ divides $`p^l`$:

```math
[M:Y^m(M)+p^{j_p}M]\mid p^l,
```

over the ring $`\mathcal O_{\iota_p}`$; here $`\mathrm{loss}_D(p)`$ is the [loss](../definitions/grh_data_loss.md).

## Proof

Throughout, $`O=\mathcal O_{\iota_p}`$, all modules and endomorphisms are over $`O`$, $`\delta=\dim_{\mathbb C}\mathcal C_D\ge0`$, and $`A_{\mathfrak l}=a\cdot\#\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$ is the mark exponent, where $`\mathrm{Tops}`$ is the set of [tops](../definitions/grh_tops.md) and $`\mathfrak P_\tau`$ is the prime of $`E`$ above $`p`$ induced by $`\iota_p\circ\Phi_\tau`$. The twist $`\vartheta`$, the coprimality of $`p`$ with the support of $`\vartheta`$ and the good datum $`\Psi`$ play no role.

**Step 1 (the product rule).** Let $`R`$ be a commutative ring, $`V`$ an $`R`$-module, $`M\subseteq V`$ a submodule, $`z\in R`$ and $`s\in\mathbb N`$. For an $`R`$-linear endomorphism $`y`$ of $`V`$ and $`c\in\mathbb R`$, say that $`y`$ *has type $`c`$&#8203;* if $`y(M)\subseteq M`$ and there is $`l\in\mathbb N`$ with $`l\le c`$ and $`[M:y(M)+z^sM]\mid z^l`$ in the sense of [index divisibility](../definitions/grh_index_dvd.md).

*Claim 1.* If $`y_1,\dots,y_k`$ have types $`c_1,\dots,c_k`$, then the composite $`y_1y_2\cdots y_k`$ has type $`c_1+\dots+c_k`$.

We first record three rules, where $`M,N,P,M',N'`$ are submodules and $`w,w'\in R`$.

(1a) If $`M\subseteq N`$, then $`[M:N]\mid w`$. Indeed, for $`\Phi_1,\dots,\Phi_n\in M`$ take the identity matrix: its determinant $`1`$ divides $`w`$, and its row combinations are the $`\Phi_i\in N`$.

(1b) If $`[M:N]\mid w`$ and $`[N:P]\mid w'`$, then $`[M:P]\mid ww'`$. Indeed, let $`\Phi_1,\dots,\Phi_n\in M`$. The first hypothesis gives an $`n\times n`$ matrix $`u`$ with $`\det u\mid w`$ and $`\Psi_i=\sum_ku_{ik}\Phi_k\in N`$ for all $`i`$. The second, applied to $`\Psi_1,\dots,\Psi_n`$, gives $`u'`$ with $`\det u'\mid w'`$ and $`\sum_iu'_{ji}\Psi_i\in P`$ for all $`j`$. Then $`\sum_iu'_{ji}\Psi_i=\sum_k(u'u)_{jk}\Phi_k`$, and $`\det(u'u)=\det u'\det u`$ divides $`w'w`$.

(1c) Let $`g\colon V\to V`$ be linear, $`[M:N]\mid w`$, $`M'\subseteq g(M)+N'`$ and $`g(N)\subseteq N'`$. Then $`[M':N']\mid w`$. Indeed, let $`\Phi_1,\dots,\Phi_n\in M'`$ and write $`\Phi_k=g(\xi_k)+\eta_k`$ with $`\xi_k\in M`$, $`\eta_k\in N'`$. The hypothesis on $`(\xi_k)`$ gives $`u`$ with $`\det u\mid w`$ and $`\sum_ku_{ik}\xi_k\in N`$. Then $`\sum_ku_{ik}\Phi_k=g\bigl(\sum_ku_{ik}\xi_k\bigr)+\sum_ku_{ik}\eta_k\in g(N)+N'\subseteq N'`$.

*Proof of Claim 1*, by induction on $`k`$. For $`k=0`$ the composite is the identity: $`M\subseteq M`$, and $`[M:M+z^sM]\mid z^0`$ by (1a), with $`l=0\le0`$. For $`k\ge1`$ put $`Y'=y_2\cdots y_k`$, of type $`c'=c_2+\dots+c_k`$ by induction, with exponent $`l'\le c'`$. Let $`l_1\le c_1`$ be the exponent for $`y_1`$. Then $`y_1Y'(M)\subseteq y_1(M)\subseteq M`$. Put $`N_1=y_1(M)+z^sM`$ and $`N'=y_1Y'(M)+z^sM`$. Apply (1c) to $`[M:Y'(M)+z^sM]\mid z^{l'}`$ with $`g=y_1`$, $`M'=N_1`$. The inclusion $`N_1\subseteq y_1(M)+N'`$ holds because $`z^sM\subseteq N'`$. The inclusion $`y_1(Y'(M)+z^sM)=y_1Y'(M)+z^sy_1(M)\subseteq N'`$ holds because $`y_1(M)\subseteq M`$. Hence $`[N_1:N']\mid z^{l'}`$. With $`[M:N_1]\mid z^{l_1}`$, rule (1b) gives $`[M:y_1Y'(M)+z^sM]\mid z^{l_1+l'}`$, and $`l_1+l'\le c_1+c'`$. $`\square`$

**Step 2 (application to $`Y^m`$).** Take $`R=O`$, $`V=\mathcal C_D`$, $`M=\mathcal C_{\mathrm{int},\iota}`$, $`z=p`$ and $`s=j_p`$. Let $`\mathfrak l_1,\dots,\mathfrak l_k`$ be $`\Lambda`$ in the fixed order, so $`Y=T_{\mathfrak l_1}\cdots T_{\mathfrak l_k}`$. By associativity, $`Y^m`$ is the composite of the list obtained by writing $`T_{\mathfrak l_1},\dots,T_{\mathfrak l_k}`$ consecutively $`m`$ times. By [the index bound for a single mark operator](grh_is_marked_has_type_mark_operator.md) with $`s=j_p`$, each $`T_{\mathfrak l}`$ has type

```math
t(\mathfrak l)=\Bigl(128\,A_{\mathfrak l}\,\frac{L}{mp}+\frac{j_p}{x^{14}}+x^{40}\Bigr)\delta,
```

where $`L=\log b`$ is the stored logarithm of the [scale](../definitions/grh_data_b.md) $`b`$ and $`x`$ is the [scale](../definitions/grh_data_x_2.md) $`x`$. By Claim 1, $`Y^m(M)\subseteq M`$, and there is $`l\in\mathbb N`$ with $`l\le E\delta`$ and $`[M:Y^m(M)+p^{j_p}M]\mid p^l`$, where

```math
E=m\sum_{\mathfrak l\in\Lambda}\Bigl(128\,A_{\mathfrak l}\,\frac{L}{mp}+\frac{j_p}{x^{14}}+x^{40}\Bigr)=\frac{128L}{p}\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+m\,\#\Lambda\Bigl(\frac{j_p}{x^{14}}+x^{40}\Bigr).
```

Here $`m\ge1`$ (it is a power of $`2`$ by the power condition of $`D`$), so $`m\cdot\frac{1}{mp}=\frac1p`$. It remains to show $`E\le3\mathrm{loss}_D(p)`$, since then $`l\le E\delta\le3\mathrm{loss}_D(p)\delta`$ because $`\delta\ge0`$.

**Step 3 (counting).** *Claim 2.* $`\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}\le af`$ and $`\#\Lambda\le f`$.

The sets $`\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$ for $`\mathfrak l\in\Lambda`$ are pairwise disjoint with union $`S=\{\tau\in\mathrm{Tops}:\mathfrak P_\tau\in\Lambda\}`$. So $`\sum_{\mathfrak l}A_{\mathfrak l}=a\,\#S`$. By condition 3 of [markedness](../definitions/grh_is_marked.md) each of these sets is nonempty, so $`\#\Lambda\le\#S`$. Finally $`S\subseteq\mathrm{Tops}\subseteq\Phi`$, the [set of infinite places](../definitions/grh_data_phi.md) of the CM field attached to the datum, whose cardinality is the [number of infinite places](../definitions/grh_data_f.md) $`f`$. So $`\#S\le f`$. $`\square`$

**Step 4 (magnitudes).** Write $`X=\log x`$, $`T=\log x_1`$ for the stored logarithm of the [scale](../definitions/grh_data_x1.md) $`x_1`$, and $`Z=\log L`$.

*Claim 3.* (i) $`X>10^{18}`$, $`T\ge10^6X`$, $`L\ge10^6T`$; (ii) $`m\le2x^{1/2}`$; (iii) $`1\le f\le x^{23/2}`$; (iv) $`a\ge xb>0`$; (v) $`2\le p< x_1\le b`$.

(i) Since $`N_0\mid2(d+1)`$ and $`2(d+1)>0`$, $`N_0\neq0`$, and $`18480\mid N_0`$ gives $`N_0\ge18480`$. The [parameter constant](../definitions/grh_parameters_c.md) is $`c=C_P+(2d+6)+N_0+(\text{absolute values})`$ with $`C_P\in\mathbb N`$, so $`c\ge N_0\ge18480`$. The scale inequalities of [admissible data](../definitions/grh_data_2.md) give $`Z\ge10^{12}c>10^{16}`$, $`X\ge100Z>10^{18}`$, $`T\ge10^6X`$ and $`L\ge10^6T`$. In particular $`L>1`$, so $`Z`$ is the ordinary logarithm.

(ii) This is the size condition $`m\in[e^{X/2},2e^{X/2}]`$.

(iii) By [the count of infinite places](grh_card_infinite_place_e.md), $`f=t_s\varphi(N_0)`$ with $`t_s=3^{\lfloor\log_3s\rfloor+5}2^s`$ the [tower degree](../definitions/grh_tower_deg.md). Both factors are at least $`1`$, so $`f\ge1`$. By the power condition, there is an $`h\in\mathbb N`$ with $`m=2^{h+1}`$ and $`s=22(h+1)`$, so $`s\ge22`$ and $`2^s=m^{22}\le2^{22}x^{11}`$ by (ii). Also $`3^{\lfloor\log_3s\rfloor}\le s\le32X`$ by the exponent condition, and $`\varphi(N_0)\le N_0\le c\le Z/10^{12}\le X`$. Hence

```math
f\le243\cdot32X\cdot2^{22}x^{11}\cdot X<2^{35}X^2x^{11}\le x^{23/2},
```

where the last step is $`2^{35}X^2\le e^{X/2}`$. This holds for $`X\ge100`$: the function $`X/2-2\log X-35\log2`$ is increasing for $`X>4`$ and is positive at $`X=100`$ (it is about $`16.5`$ there).

(iv) The real number $`F=xb=e^{X+L}`$ satisfies $`e^{X+L}\le F`$, that is, it has the [logarithmic lower bound](../definitions/grh_has_log_lower.md) $`X+L`$. By the definition of $`a`$ [↗](../definitions/grh_data_a.md) as the [rounding up](../definitions/grh_round_up.md) of $`xb`$ to a multiple of $`N_1`$ and [the interval bound for rounding up](grh_round_up_mem_icc.md), $`a\in[xb,xb+N_1]`$, so $`a\ge xb>0`$.

(v) $`p\ge2`$ since $`p`$ is prime. Condition 4 of markedness says $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), in particular $`p< x_1=e^T`$, and $`e^T\le e^L=b`$ by (i). $`\square`$

**Step 5 (the final estimate).** The real number $`y=m\cdot\frac{2fa}{p}`$ is nonnegative, so its natural ceiling satisfies $`j_p=\lceil y\rceil< y+1`$. Using Claim 2 together with $`L\ge0`$, $`j_p\ge0`$ and $`x^{40}\ge0`$,

```math
E\le\frac{128Laf}{p}+mf\Bigl(\frac{2mfa/p+1}{x^{14}}+x^{40}\Bigr)=\frac{fa}{p}\Bigl(128L+\frac{2m^2f}{x^{14}}+\frac{mp}{a\,x^{14}}+\frac{mp\,x^{40}}{a}\Bigr),
```

where $`a,p>0`$. We bound the last three terms by Claim 3:

```math
\frac{2m^2f}{x^{14}}\le\frac{2\cdot4x\cdot x^{23/2}}{x^{14}}=8x^{-3/2}\le1,\qquad
\frac{mp}{a\,x^{14}}\le\frac{2x^{1/2}\,b}{xb\,x^{14}}=2x^{-29/2}\le1,
```

```math
\frac{mp\,x^{40}}{a}\le\frac{2x^{1/2}\,x_1\,x^{40}}{xb}\le2e^{40X+T-L}\le1.
```

The last inequality holds because $`L-T-40X\ge(10^6-1)T-40X\ge(10^{12}-10^6-40)X>\log2`$ by (i). Since $`L\ge10^{12}X>128`$, we have $`128L\le L^2`$ and $`3\le2L^2`$, so $`128L+3\le3L^2`$. Hence

```math
E\le\frac{fa}{p}(128L+3)\le3fL^2\frac{a}{p}\le3\mathrm{loss}_D(p),
```

where the last step is [the lower bound for the allowed loss](grh_le_loss.md), $`fL^2\frac ap\le\mathrm{loss}_D(p)`$. By the end of Step 2 this gives $`Y^m(M)\subseteq M`$ and $`[M:Y^m(M)+p^{j_p}M]\mid p^l`$ with $`l\in\mathbb N`$, $`l\le3\mathrm{loss}_D(p)\dim_{\mathbb C}\mathcal C_D`$. $`\blacksquare`$

## Formalization

```lean
lemma Data.IsMarked.hasType_prod_markOperator_pow : HasType ↑p integralColumns (D.jetCeil p)
  ((Λ.attach.toList.map hΛ.markOperator).prod ^ D.m) (3 * D.loss p * finrank ℂ D.Column) :=
```
