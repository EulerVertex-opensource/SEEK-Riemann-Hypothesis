---
type: lemma
title: "Staircase products of minors are joint harmonic highest-weight vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fock_dual_pair_std, grh_staircase_weight, grh_is_layering, grh_vacuum_weight, grh_fock_dual_pair_swap, grh_fock_dual_pair, grh_var_sign, grh_osc_rows, grh_raise_op, grh_lower_op, grh_gl_op, grh_is_harmonic, grh_is_joint_highest]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "staircase_harmonic_highest"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "191-216"
  statement_hash: "2de0171eb6c8"
  proof_hash: "e71c7fdfa1ec"
---

## Statement

Let $`C`$ and $`R`$ be finite sets of columns and rows, respectively, and put $`N=|R|`$. Let $`s:C\to\mathbb Z^\times`$, let $`\gamma,\gamma'\in\mathbb Z`$, and let $`\nu:R\to\mathbb Z`$, $`l:C\to\mathbb Z`$, and $`l':R\to\mathbb Z`$. Identify $`\mathbb Z^\times`$ with $`\{1,-1\}`$, using the corresponding integers in arithmetic. Assume that $`-l`$ and $`l'`$ are injective. Write $`C_\eta=\{c\in C:s(c)=\eta\}`$ and let $`o:C\to\mathbb N`$ satisfy

```math
o(c)=\bigl|\{d\in C_{s(c)}:s(c)l(c)< s(c)l(d)\}\bigr|\qquad(c\in C).
```

Let $`k:\mathbb Z^\times\times\mathbb N\to\mathbb N`$ satisfy both conditions

```math
\begin{aligned}
&\forall\eta\in\mathbb Z^\times\ \forall i\in\mathbb N,\qquad |C_\eta|< i< N\ \Longrightarrow\ k(\eta,i)=0,\\
&\forall i,j\in\mathbb N,\qquad N< i+j\ \Longrightarrow\ k(1,i)=0\ \text{or}\ k(-1,j)=0.
\end{aligned}
```

For $`a\in R`$ and $`\eta\in\mathbb Z^\times`$, set $`d_\eta(a)=|\{b\in R:\eta l'(a)<\eta l'(b)\}|`$. Assume that for every $`a\in R`$,

```math
\nu(a)=\gamma-|C_{-1}|+\sum_{\eta\in\mathbb Z^\times}\eta\sum_{d_\eta(a)< j< N}k(\eta,j).
```

All size indices in the sums and products are natural numbers, and natural counts and sums in the weight formulas are viewed as integers. Write $`[p]=\{i\in\mathbb N:i< p\}`$. In the complex polynomial ring with variables $`X_{a,c}`$ indexed by $`R\times C`$, form the matrices and polynomial

```math
(M_{\eta,p})_{ij}=\sum_{\substack{a\in R,\ c\in C\\d_\eta(a)=i,\ s(c)=\eta,\ o(c)=j}}X_{a,c}\quad(i,j\in[p]),\qquad
P=\prod_{\eta\in\mathbb Z^\times}\prod_{0\le p< N}\det(M_{\eta,p})^{k(\eta,p)}.
```

Empty sums are zero, empty determinants and products are one, and a zeroth power is one.

Let $`T=T^{\mathrm{std}}_{\gamma,\gamma'}`$ be the [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) with constant row sign $`1`$, column signs $`s`$, overall sign $`1`$, integer parameters $`\gamma`$ and $`\gamma'+N`$, and the identity variable indexing on $`R\times C`$. Then $`P`$ is nonzero and harmonic for both $`T`$ and its [swapped pair](../definitions/grh_fock_dual_pair_swap.md) $`T^{\mathrm{swap}}`$. On the row side, harmonicity means that $`\partial_{X_{a,c}}\partial_{X_{b,c}}P=0`$ for rows of different signs and any column, a condition that is vacuous here. On the column side it means $`\partial_{X_{a,c}}\partial_{X_{a,d}}P=0`$ whenever $`s(c)\ne s(d)`$, for every row $`a`$.

For the row oscillator action of $`T`$, $`P`$ is $`K`$-highest with parameter $`l'`$ and weight $`\nu`$. For the row oscillator action of $`T^{\mathrm{swap}}`$, it is $`K`$-highest with parameter $`-l`$ and column weight

```math
w(c)=\gamma'+N\mathbf 1_{\{s(c)=-1\}}-s(c)\sum_{o(c)< j< N}k(s(c),j)\qquad(c\in C).
```

For each of these actions, $`K`$-highest with parameter $`h`$ and weight $`\lambda`$ means that $`E_{uu}P=\lambda(u)P`$ for every index $`u`$, and $`E_{uv}P=0`$ whenever $`u,v`$ have the same sign and $`h(v)< h(u)`$.

## Proof

**Notation.** Write $`\mathbf 1_E`$ for the indicator of a condition $`E`$ and $`[p]=\{0,\dots,p-1\}`$. The row sign map of $`T`$ is constantly $`1`$. Its column sign map is $`s`$, its sign is $`\sigma=1`$, and its integers are $`\gamma`$ and $`\gamma'+N`$. So the [sign of the variable](../definitions/grh_var_sign.md) $`X_{a,c}`$ is $`\eta_{ac}=s(c)`$. The [vacuum weight](../definitions/grh_vacuum_weight.md) of row sign $`1`$ is

```math
\nu^0_T(1)=\gamma-\#\{c\in C:s(c)\ne1\}=\gamma-|C_{-1}|.
```

The [swapped pair](../definitions/grh_fock_dual_pair_swap.md) is $`T^{\mathrm{swap}}=(-1,\gamma'+N,\gamma,(c,a)\mapsto(a,c))`$, with rows $`C`$ (signs $`s`$) and columns $`R`$ (signs $`1`$). Its variable $`X^{\mathrm{swap}}_{c,a}`$ is $`X_{a,c}`$, with variable sign $`-s(c)`$. Its vacuum weight is

```math
\nu^0_{T^{\mathrm{swap}}}(e)=\gamma'+N-\#\{a\in R:-e\ne1\}=\gamma'+N\,\mathbf 1_{\{e=-1\}}\qquad(e\in\mathbb Z^\times).
```

**Step 1 (decreasing positions).**

*Claim 1.1.* Let $`S`$ be a finite set with $`|S|=m`$, let $`f\colon S\to\mathbb Z`$ be injective, and put $`\mathrm{pos}_f(x)=\#\{y\in S:f(x)< f(y)\}`$. Then: (a) $`f(x)>f(x')`$ implies $`\mathrm{pos}_f(x)<\mathrm{pos}_f(x')`$; (b) $`\mathrm{pos}_f`$ is a bijection $`S\to[m]`$; (c) $`\mathrm{pos}_f(x)+\mathrm{pos}_{-f}(x)=m-1`$ for every $`x`$.

*Proof.* (a) If $`f(x)>f(x')`$, then $`\{y:f(x)< f(y)\}\subseteq\{y:f(x')< f(y)\}`$, and $`x`$ lies in the second set but not in the first. (b) The element $`x`$ itself is never counted, so $`\mathrm{pos}_f(x)\le m-1`$. Two distinct elements have distinct values of $`f`$, so by (a) they have distinct positions. An injective map from an $`m`$-element set to $`[m]`$ is bijective. (c) By injectivity, every $`y\ne x`$ satisfies exactly one of $`f(x)< f(y)`$ and $`-f(x)<-f(y)`$, and $`y=x`$ satisfies neither. $`\square`$

For $`\eta\in\mathbb Z^\times`$, the function $`\eta l'`$ is injective on $`R`$ and $`d_\eta=\mathrm{pos}_{\eta l'}`$. So $`d_\eta`$ is a bijection $`R\to[N]`$, and $`d_{-1}(a)=N-1-d_1(a)`$. The function $`-l`$ is injective, hence so are $`l`$ and the restriction of $`\eta l`$ to $`C_\eta`$. For $`c\in C_\eta`$ we have $`s(c)=\eta`$, so the hypothesis on $`o`$ reads $`o(c)=\#\{d\in C_\eta:\eta l(c)<\eta l(d)\}`$. This is $`\mathrm{pos}_{\eta l|_{C_\eta}}(c)`$. So $`o`$ restricts to a bijection $`C_\eta\to[\,|C_\eta|\,]`$, and $`o(c)< o(c')`$ whenever $`c,c'\in C_\eta`$ and $`\eta l(c)>\eta l(c')`$. Likewise $`d_\eta(a)< d_\eta(a')`$ whenever $`\eta l'(a)>\eta l'(a')`$.

**Step 2 (layers).** Let

```math
L=\{(\eta,p,m):\eta\in\mathbb Z^\times,\ p\in[N],\ m\in[k(\eta,p)]\},\qquad I_t=[p]\quad\text{for }t=(\eta,p,m)\in L .
```

For $`t=(\eta,p,m)\in L`$ we have $`k(\eta,p)>0`$ and $`p< N`$. So the first condition on $`k`$ gives $`p\le|C_\eta|`$. Hence for $`i\in[p]`$ we may define $`\rho_t(i)\in R`$ as the unique row with $`d_\eta(\rho_t(i))=i`$, and $`\kappa_t(i)\in C_\eta`$ as the unique column of sign $`\eta`$ with $`o(\kappa_t(i))=i`$. Both $`\rho_t`$ and $`\kappa_t`$ are injective. Write $`\eta(t)=\eta`$ and $`p(t)=p`$.

*Claim 2.1.* $`P=\prod_{t\in L}\det\bigl(X_{\rho_t(i),\kappa_t(j)}\bigr)_{i,j\in[p(t)]}`$.

*Proof.* Fix $`\eta`$ and $`p\in[N]`$. If $`k(\eta,p)=0`$, the factor $`\det(M_{\eta,p})^{k(\eta,p)}`$ is $`1`$, and no $`t\in L`$ has $`(\eta(t),p(t))=(\eta,p)`$. If $`k(\eta,p)>0`$, then $`p\le|C_\eta|`$. For $`i,j\in[p]`$ there is exactly one pair $`(a,c)`$ with $`d_\eta(a)=i`$, $`s(c)=\eta`$ and $`o(c)=j`$, namely $`(\rho_t(i),\kappa_t(j))`$ for any $`t=(\eta,p,m)\in L`$. So $`M_{\eta,p}=(X_{\rho_t(i),\kappa_t(j)})_{i,j}`$. Its $`k(\eta,p)`$-th power is the product of the $`k(\eta,p)`$ factors indexed by $`m\in[k(\eta,p)]`$. $`\square`$

**Step 3 (the row layering).**

*Claim 3.1.* $`(\rho,\kappa)`$ is a [layering](../definitions/grh_is_layering.md) for $`(T,l',\nu)`$.

*Proof.* *Row injectivity* holds by construction.

*Column-sign agreement.* Let $`t,u\in L`$, $`i\in I_t`$, $`j\in I_u`$ with $`\rho_t(i)=\rho_u(j)=a`$. Every $`\kappa_t(k)`$ has sign $`\eta(t)`$ and every $`\kappa_u(m)`$ has sign $`\eta(u)`$, so it suffices to show $`\eta(t)=\eta(u)`$. Suppose not. By symmetry we may take $`\eta(t)=1`$ and $`\eta(u)=-1`$, with $`p=p(t)`$ and $`q=p(u)`$. Then $`d_1(a)=i< p`$ and $`d_{-1}(a)=j< q`$. By Step 1, $`N-1-i=j\le q-1`$, so $`N\le i+q< p+q`$. But $`k(1,p)>0`$ and $`k(-1,q)>0`$, which contradicts the fitting condition.

*Row closure.* Let $`t\in L`$, $`i\in I_t`$, and $`r\in R`$. All rows have sign $`1`$, so the sign condition holds automatically. Put $`\eta=\eta(t)`$ and $`a=\rho_t(i)`$, and assume $`\eta_{a\kappa_t(i)}\bigl(l'(r)-l'(a)\bigr)>0`$, that is, $`\eta l'(r)>\eta l'(a)`$. By Step 1, $`d_\eta(r)< d_\eta(a)=i< p(t)`$. So $`j=d_\eta(r)\in I_t`$ and $`\rho_t(j)=r`$.

*Row weight.* Fix $`r\in R`$. For $`t=(\eta,p,m)`$, the indices $`i\in I_t`$ with $`\rho_t(i)=r`$ are: only $`i=d_\eta(r)`$ when $`d_\eta(r)< p`$, and none otherwise. Each contributes $`\eta_{r\kappa_t(i)}=s(\kappa_t(i))=\eta`$. Hence

```math
\sum_{t\in L}\sum_{\substack{i\in I_t\\\rho_t(i)=r}}\eta_{r\kappa_t(i)}=\sum_{\eta}\eta\,\#\{(p,m):d_\eta(r)< p< N,\ m< k(\eta,p)\}=\sum_\eta\eta\sum_{d_\eta(r)< p< N}k(\eta,p).
```

Adding $`\nu^0_T(1)=\gamma-|C_{-1}|`$ gives $`\nu(r)`$ by the weight hypothesis. $`\square`$

**Step 4 (the column layering).**

*Claim 4.1.* $`(\kappa,\rho)`$ is a layering for $`(T^{\mathrm{swap}},-l,w)`$: the row maps are $`\kappa_t\colon I_t\to C`$ and the column maps are $`\rho_t\colon I_t\to R`$.

*Proof.* *Row injectivity*: each $`\kappa_t`$ is injective.

*Column-sign agreement*: the column signs of $`T^{\mathrm{swap}}`$ are all $`1`$.

*Row closure.* Let $`t\in L`$, $`i\in I_t`$, and $`c\in C`$ with $`s(c)=s(\kappa_t(i))=\eta(t)=\eta`$. Put $`c_0=\kappa_t(i)`$, and assume

```math
-s(c_0)\bigl((-l)(c)-(-l)(c_0)\bigr)>0,\quad\text{that is,}\quad \eta l(c)>\eta l(c_0).
```

Both $`c`$ and $`c_0`$ lie in $`C_\eta`$. By Step 1, $`o(c)< o(c_0)=i< p(t)`$. So $`j=o(c)\in I_t`$ and $`\kappa_t(j)=c`$.

*Row weight.* Fix $`c\in C`$ and put $`e=s(c)`$. For $`t\in L`$ there is an $`i\in I_t`$ with $`\kappa_t(i)=c`$ exactly when $`\eta(t)=e`$ and $`o(c)< p(t)`$, and then $`i=o(c)`$ is unique. Its contribution is the variable sign $`-s(c)=-e`$ of $`X^{\mathrm{swap}}_{c,\rho_t(i)}`$. So

```math
\nu^0_{T^{\mathrm{swap}}}(e)+\sum_{t\in L}\sum_{\substack{i\in I_t\\\kappa_t(i)=c}}(-e)=\gamma'+N\,\mathbf 1_{\{e=-1\}}-e\sum_{o(c)< p< N}k(e,p)=w(c).\qquad\square
```

**Step 5 (derivations of products of determinants).**

*Claim 5.1.* Let $`\mathcal A`$ be a commutative $`\mathbb C`$-algebra and $`D`$ a $`\mathbb C`$-derivation of $`\mathcal A`$. Let $`L`$ be finite, let $`I_t`$ be finite for $`t\in L`$, and let $`M_t,N_t\in\mathrm{Mat}_{I_t}(\mathcal A)`$ satisfy

```math
D\bigl((M_t)_{ki}\bigr)=\sum_{j\in I_t}(N_t)_{ij}(M_t)_{kj}\qquad(t\in L,\ k,i\in I_t).
```

Then $`D\bigl(\prod_t\det M_t\bigr)=\bigl(\sum_t\mathrm{tr}N_t\bigr)\prod_t\det M_t`$.

*Proof.* Fix $`t`$ and write $`M=M_t`$, $`N=N_t`$. Apply the Leibniz rule to $`\det M=\sum_\pi\mathrm{sgn}\pi\prod_iM_{\pi(i)i}`$. This gives $`D(\det M)=\sum_i\det M^{(i)}`$, where $`M^{(i)}`$ is $`M`$ with its $`i`$-th column replaced by $`(D(M_{ki}))_k`$. By hypothesis this column is $`\sum_jN_{ij}\cdot(\text{column }j\text{ of }M)`$. The determinant is multilinear in the columns and vanishes when two columns are equal, over any commutative ring. So $`\det M^{(i)}=N_{ii}\det M`$, and $`D(\det M_t)=\mathrm{tr}(N_t)\det M_t`$. The Leibniz rule for products, $`D(\prod_tf_t)=\sum_tD(f_t)\prod_{u\ne t}f_u`$, gives the claim. $`\square`$

**Step 6 (row operators on layered products).** In this step only, let $`T_0=(\sigma,\gamma_1,\gamma_2,v)`$ be an arbitrary Fock dual pair with finite row set $`A`$ (signs $`\varepsilon`$) and finite column set $`B`$ (signs $`\varepsilon'`$). Let $`h,\mu\colon A\to\mathbb Z`$, and let $`(\alpha,\beta)`$, with $`\alpha_t\colon I_t\to A`$ and $`\beta_t\colon I_t\to B`$ for $`t`$ in a finite set $`L_0`$, be a layering for $`(T_0,h,\mu)`$. Write $`Y_{ab}`$ for the variable $`X_{v(a,b)}`$; these variables are pairwise distinct. Write $`\theta_{ab}=\sigma\varepsilon_a\varepsilon'_b`$ for its sign. Put

```math
Q=\prod_{t\in L_0}\det\bigl(Y_{\alpha_t(i)\beta_t(j)}\bigr)_{i,j\in I_t}.
```

For $`a,b\in A`$ and $`\epsilon\in\{\pm1\}`$, the operator $`D_{a,b,\epsilon}=\sum_{y:\theta_{by}=\epsilon}Y_{ay}\,\partial_{Y_{by}}`$ is a $`\mathbb C`$-derivation of the polynomial ring.

*Claim 6.1.* If $`\varepsilon_a=\varepsilon_b`$, then $`\rho_{T_0}(E_{ab})=D_{a,b,1}-D_{b,a,-1}+\delta_{ab}\,\nu^0_{T_0}(\varepsilon_a)`$. Here $`\rho_{T_0}`$ is the [row oscillator action](../definitions/grh_osc_rows.md).

*Proof.* Since $`\varepsilon_a=\varepsilon_b`$, the prefactor is $`1`$ and $`\theta_{ay}=\theta_{by}`$ for every $`y`$. Recall the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators and their [composite](../definitions/grh_gl_op.md). If $`\theta_{by}=1`$, then $`A_{ay}\circ B_{by}=Y_{ay}\partial_{Y_{by}}`$. If $`\theta_{by}=-1`$, then $`A_{ay}\circ B_{by}=-\partial_{Y_{ay}}\circ Y_{by}=-Y_{by}\partial_{Y_{ay}}-\delta_{ab}`$. Summing over $`y`$ and adding $`\gamma_1\delta_{ab}`$ gives

```math
\rho_{T_0}(E_{ab})=D_{a,b,1}-D_{b,a,-1}+\delta_{ab}\bigl(\gamma_1-\#\{y:\theta_{ay}=-1\}\bigr),
```

and the bracket is $`\nu^0_{T_0}(\varepsilon_a)`$. $`\square`$

*Claim 6.2.* Suppose that either $`a=b`$, or $`\varepsilon_a=\varepsilon_b`$ and $`\epsilon h_b<\epsilon h_a`$. Then

```math
D_{a,b,\epsilon}Q=\delta_{ab}\,\#\{(t,i):i\in I_t,\ \alpha_t(i)=a,\ \theta_{a\beta_t(i)}=\epsilon\}\cdot Q.
```

*Proof.* Let $`(M_t)_{ki}=Y_{\alpha_t(i)\beta_t(k)}`$. This is the transpose of the $`t`$-th matrix of $`Q`$, so $`Q=\prod_t\det M_t`$. Let $`(N_t)_{ij}=\mathbf 1_{\{\alpha_t(i)=b\}}\mathbf 1_{\{\alpha_t(j)=a\}}\mathbf 1_{\{\theta_{b\beta_t(i)}=\epsilon\}}`$. Since the variables are distinct, $`D_{a,b,\epsilon}(Y_{xy})=\mathbf 1_{\{x=b\}}\mathbf 1_{\{\theta_{by}=\epsilon\}}Y_{ay}`$. Hence

```math
D_{a,b,\epsilon}\bigl((M_t)_{ki}\bigr)=\mathbf 1_{\{\alpha_t(i)=b\}}\mathbf 1_{\{\theta_{b\beta_t(k)}=\epsilon\}}Y_{a\beta_t(k)},\qquad \sum_j(N_t)_{ij}(M_t)_{kj}=\mathbf 1_{\{\alpha_t(i)=b\}}\mathbf 1_{\{\theta_{b\beta_t(i)}=\epsilon\}}\,\#\{j:\alpha_t(j)=a\}\,Y_{a\beta_t(k)}.
```

The count $`\#\{j:\alpha_t(j)=a\}`$ is $`0`$ or $`1`$ by row injectivity. If $`\alpha_t(i)\ne b`$, both sides vanish. If $`\alpha_t(i)=b`$, column-sign agreement (with $`u=t`$, $`j=i`$) gives $`\varepsilon'(\beta_t(k))=\varepsilon'(\beta_t(i))`$, so $`\theta_{b\beta_t(k)}=\theta_{b\beta_t(i)}`$. If this sign is not $`\epsilon`$, both sides vanish. Otherwise we need some $`j`$ with $`\alpha_t(j)=a`$. For $`a=b`$, take $`j=i`$. Otherwise $`\varepsilon_a=\varepsilon_b=\varepsilon(\alpha_t(i))`$ and $`\theta_{\alpha_t(i)\beta_t(i)}(h_a-h_{\alpha_t(i)})=\epsilon(h_a-h_b)>0`$, so row closure provides such a $`j`$. Claim 5.1 now gives $`D_{a,b,\epsilon}Q=(\sum_t\mathrm{tr}N_t)Q`$. Finally, $`\mathrm{tr}N_t=\sum_i\mathbf 1_{\{\alpha_t(i)=b=a\}}\mathbf 1_{\{\theta_{a\beta_t(i)}=\epsilon\}}`$. $`\square`$

*Claim 6.3.* $`Q`$ is $`K`$-highest for $`\rho_{T_0}`$ with parameter $`h`$ and weight $`\mu`$, and $`Q`$ is [harmonic](../definitions/grh_is_harmonic.md) for $`T_0^{\mathrm{swap}}`$.

*Proof.* (a) Weights. Claims 6.1 and 6.2 with $`a=b`$ give

```math
\rho_{T_0}(E_{aa})Q=\Bigl(\nu^0_{T_0}(\varepsilon_a)+\sum_{t}\sum_{\substack{i\in I_t\\\alpha_t(i)=a}}\theta_{a\beta_t(i)}\Bigr)Q=\mu_aQ,
```

by the row weight condition.

(b) Highest condition. Let $`\varepsilon_a=\varepsilon_b`$ and $`h_b< h_a`$, so $`a\ne b`$. Claim 6.2 applies to $`(a,b,1)`$, since $`h_b< h_a`$. It also applies to $`(b,a,-1)`$, since $`-h_a<-h_b`$. So both derivations kill $`Q`$, and $`\rho_{T_0}(E_{ab})Q=0`$ by Claim 6.1.

(c) Harmonicity for $`T_0^{\mathrm{swap}}`$. If $`(r,y)`$ is not of the form $`(\alpha_t(i),\beta_t(j))`$, then $`Y_{ry}`$ occurs in no factor and $`\partial_{Y_{ry}}Q=0`$. Let $`r\in A`$ and $`y,y'\in B`$ with $`\varepsilon'_y\ne\varepsilon'_{y'}`$. If both $`(r,y)=(\alpha_t(i),\beta_t(j))`$ and $`(r,y')=(\alpha_u(i'),\beta_u(j'))`$ occurred, column-sign agreement would give $`\varepsilon'_y=\varepsilon'_{y'}`$. So one of $`\partial_{Y_{ry}}Q`$ and $`\partial_{Y_{ry'}}Q`$ vanishes. Since partial derivatives commute, $`\partial_{Y_{ry}}\partial_{Y_{ry'}}Q=0`$. $`\square`$

**Step 7 (conclusion).** By Claim 2.1, $`P=\prod_{t\in L}\det(X_{\rho_t(i),\kappa_t(j)})_{i,j\in[p(t)]}`$.

*$`P\ne0`$.* For each $`t`$, the maps $`\rho_t`$ and $`\kappa_t`$ are injective. So the entries $`X_{\rho_t(i),\kappa_t(j)}`$, $`i,j\in[p(t)]`$, are $`p(t)^2`$ distinct variables. The $`t`$-th factor is therefore the image of the generic determinant $`\det(Y_{ij})_{i,j\in[p(t)]}`$ under an injective renaming of variables, which is an injective ring homomorphism. The generic determinant is nonzero: distinct permutations $`\pi`$ give distinct monomials $`\prod_iY_{\pi(i)i}`$, each with coefficient $`\pm1`$. An empty determinant is $`1`$. The polynomial ring is an integral domain, so $`P\ne0`$.

*Row side.* Apply Claim 6.3 to $`T_0=T`$, $`h=l'`$, $`\mu=\nu`$, and the layering $`(\rho,\kappa)`$ of Claim 3.1. Then $`Q=P`$, so $`P`$ is $`K`$-highest for the row oscillator action of $`T`$ with parameter $`l'`$ and weight $`\nu`$, and $`P`$ is harmonic for $`T^{\mathrm{swap}}`$.

*Column side.* Apply Claim 6.3 to $`T_0=T^{\mathrm{swap}}`$, $`h=-l`$, $`\mu=w`$, and the layering $`(\kappa,\rho)`$ of Claim 4.1. The polynomial is

```math
\prod_t\det\bigl(X^{\mathrm{swap}}_{\kappa_t(i),\rho_t(j)}\bigr)_{i,j}=\prod_t\det\bigl(X_{\rho_t(j),\kappa_t(i)}\bigr)_{i,j}=P,
```

since these matrices are the transposes of those in $`P`$. So $`P`$ is $`K`$-highest for the row oscillator action of $`T^{\mathrm{swap}}`$ with parameter $`-l`$ and weight $`w`$. It is also harmonic for $`(T^{\mathrm{swap}})^{\mathrm{swap}}=T`$. (The last fact can also be seen directly, since all rows of $`T`$ have sign $`1`$.)

These are the five conditions of a [joint highest weight vector](../definitions/grh_is_joint_highest.md) with parameters $`(l',-l)`$ and weights $`(\nu,w)`$, which is the claim. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L191-L216)

```lean
/-- Staircases: the product of k(η, p) copies of the p × p minor on the first p columns of sign
η and the first (η = 1) or last p rows is, if the sizes fit, nonzero, harmonic and highest
on both sides, of explicit weights. -/
lemma staircase_harmonic_highest {r n} [Fintype r] [Fintype n] {s γ γ' ν l l'} (hl : @Injective r ℤ
  (-l)) (hl' : @Injective n ℤ l') {o} (ho : ∀ c, o c = #{d | s d = s c ∧ s c * l c < s c * l d})
  (k : ℤˣ → ℕ → ℕ) (hk : ∀ η i, Fintype.card {c // s c = η} < i → i < Fintype.card n → k η i = 0)
  (fit : ∀ i j, Fintype.card n < i + j → k 1 i = 0 ∨ k (-1) j = 0) (hw : ∀ a, ν a =
  (std (R := n) 1 s γ γ').vacuumWeight 1 + ∑ η, η.1 * ∑ j ∈ Ioo (decrPosition (η.1 • l') a)
  (Fintype.card n), k η j) : let P := ∏ η, ∏ p : Fin (Fintype.card n), (Matrix.of fun i j : Fin p ↦
    ∑ a, ∑ c, ite (decrPosition (η.1 • l') a = i ∧ s c = η ∧ o c = ↑j) (.X (a, c)) 0).det ^ k η p
  (std 1 s γ γ').IsJointHighest l' (-l) P ν (staircaseWeight n s o k γ') := by
  choose u hu q using fun η : ℤˣ ↦ exists_equiv_decrPosition (l := η.1 • l') (by simpa)
  simp_rw [← neg_smul, ← Units.val_neg] at q
  simp at hl
  choose f h _ using fun η ↦ @exists_equiv_decrPosition {c // s c = η} _ (η * l ·) (by simp; grind)
  have {η c} : f η c = o c := by rw [← h, ho]; apply card_nbij (↑) <;> simp_intro _ <;> grind
  choose ρ κ hρ hκ using fun (t : Σ η p, Fin (k η (@Fin.val (Fintype.card n) p))) (i : Fin t.2.1) ↦
    (⟨(u t.1).symm ⟨i, by lia⟩, (f t.1).symm ⟨i, by grind [t.2.2.2]⟩, by
    simp [Subtype.coe_eq_iff]; grind⟩ : ∃ a c, (∀ b, a = b ↔ decrPosition (t.1.1 • l') b = i) ∧
    ∀ d, c = d ↔ s d = t.1 ∧ o d = i)
  obtain ⟨h1, h2⟩ := (hρ · · _ |>.1 rfl), (hκ · · _ |>.1 rfl)
  refine (⟨?_, by rintro ⟨η, _, ⟨⟩⟩ ⟨μ, _, ⟨⟩⟩; fin_cases η, μ <;> grind, by
    introv; simp [*, decrPosition] at h1 ⊢; grw [card_le_card, h1 t i] <;> grind, ?_⟩ :
    IsLayering _ _ _ ρ κ).joint_highest_prod_det ⟨?_, ?_, by introv; simp [*]; grw [card_le_card,
    ← ho (κ t i)] <;> grind, ?_⟩ (by
    simp_rw [← Fin.prod_const, ← Fintype.prod_sigma', ← hρ, ← hκ]; simp) <;>
    simp [*, -ho, card_filter, ↓Fintype.sum_sigma, -UnitsInt.univ, mul_sum,
    staircaseWeight, @sum_fin_eq_sum_range ℕ, apply_dite, show ∀ m N, Ioo m N =
    Finset.map (@Fin.valEmbedding N) {j | m < j} by simp [Finset.ext_iff]] <;> grind [vacuumWeight]
```
