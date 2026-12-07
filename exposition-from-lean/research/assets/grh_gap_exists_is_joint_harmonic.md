---
type: lemma
title: "Matched parameters admit a joint harmonic"
status: draft
source:
  kind: note
depends_on: [grh_sign_mul_lowest_k_type_sub_nonneg, grh_gap_is_k_dominant_lowest_k_type, grh_two_mul_lowest_k_type]
uses_definitions: [grh_fock_dual_pair, grh_hc_param_2, grh_is_match_2, grh_is_joint_harmonic, grh_fock_dual_pair_swap, grh_hc_param_has_gap, grh_centred_param, grh_is_matched_pair, grh_var_sign, grh_vacuum_weight, grh_lowest_k_type, grh_osc_rows, grh_raise_op, grh_lower_op, grh_gl_op, grh_is_harmonic, grh_is_joint_highest, grh_is_layering]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsMatch.exists_isJointHarmonic"
  module: "Lib.DiscreteSeries.Theta.JointHarmonicExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/JointHarmonicExists.lean"
  lines: "91-93"
---

## Statement

Let $`R`$, $`C`$, $`\iota`$ be finite index sets with sign functions $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$, and let $`T`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for these data. Let $`l\colon R\to\mathbb Z`$ and $`l'\colon C\to\mathbb Z`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`\varepsilon'`$, and assume that $`(l,l')`$ are [matched](../definitions/grh_is_match_2.md) for $`T`$. Then there is a polynomial $`\Phi`$ in the variables indexed by $`\iota`$ that is [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(T,l,l')`$: it is a joint highest weight vector of the lowest $`K`$-types $`\Lambda`$ (for the row action) and $`\Lambda'`$ (for the column action) attached to $`l`$ and $`l'`$.

## Proof

**Notation.** Write $`X_{rc}`$ for the variable $`X_{v_T(r,c)}`$; the variables $`X_{rc}`$, $`(r,c)\in R\times C`$, are pairwise distinct because $`v_T`$ is a bijection. Put $`\eta_{rc}=\sigma\varepsilon_r\varepsilon'_c\in\{\pm1\}`$, the [sign of the variable](../definitions/grh_var_sign.md) $`X_{rc}`$. Let $`\xi_r=l_r-2\gamma+|C|`$ and $`\xi'_c=l'_c-2\gamma'+|R|`$ be the [centred parameters](../definitions/grh_centred_param.md), and let $`\mathcal M\subseteq R\times C`$ be the set of [matched pairs](../definitions/grh_is_matched_pair.md). Let $`\Lambda=\Lambda(l)`$ and $`\Lambda'=\Lambda(l')`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-types, and let $`\nu^0_T`$ be the [vacuum weight](../definitions/grh_vacuum_weight.md). Put

```math
\delta_r=\Lambda_r-\nu^0_T(\varepsilon_r)\quad(r\in R),\qquad \delta'_c=\Lambda'_c-\nu^0_{T^{\mathrm{swap}}}(\varepsilon'_c)\quad(c\in C).
```

Here $`T^{\mathrm{swap}}=(-\sigma,\gamma',\gamma,(c,r)\mapsto v_T(r,c))`$ is the [swapped pair](../definitions/grh_fock_dual_pair_swap.md). Its variable $`X^{\mathrm{swap}}_{cr}`$ is $`X_{rc}`$, its variable sign is $`-\sigma\varepsilon'_c\varepsilon_r=-\eta_{rc}`$, its centred parameters are the $`\xi'_c`$, and $`(T^{\mathrm{swap}})^{\mathrm{swap}}=T`$. Steps 1 to 4 and 6 are stated for arbitrary data $`(T,l,l')`$ matched for $`T`$, so they may be applied to swapped data as well.

**Step 1 (symmetry and unique partners).**

*Claim 1.1.* $`(l',l)`$ are matched for $`T^{\mathrm{swap}}`$, and $`(c,r)`$ is a matched pair for $`(T^{\mathrm{swap}},l',l)`$ if and only if $`(r,c)\in\mathcal M`$.

*Proof.* The matched-pair condition for $`(T^{\mathrm{swap}},l',l)`$ at $`(c,r)`$ reads $`\xi'_c=-\xi_r`$ and $`\bigl||C|-|R|\bigr|<(-\eta_{rc})\xi'_c=\eta_{rc}\xi_r`$. This is the condition for $`(r,c)\in\mathcal M`$. The row gap and column gap conditions of [matching](../definitions/grh_is_match_2.md) are exchanged under swapping, with the same threshold $`500(|R|+|C|)^3`$. The rows condition for $`T^{\mathrm{swap}}`$ is the columns condition for $`T`$, and conversely. $`\square`$

*Claim 1.2.* If $`(r,c),(r,c')\in\mathcal M`$ then $`c=c'`$, and if $`(r,c),(r',c)\in\mathcal M`$ then $`r=r'`$.

*Proof.* In the first case $`\xi'_c=-\xi_r=\xi'_{c'}`$, so $`l'_c=l'_{c'}`$, and $`l'`$ is injective by the column gap condition. The second case is the same, using injectivity of $`l`$. $`\square`$

For $`(r,c)\in\mathcal M`$ we have $`\eta_{rc}\xi_r>\bigl||R|-|C|\bigr|\ge0`$. Hence

```math
\xi_r\ne0,\qquad \mathrm{sgn}\xi_r=\eta_{rc},\qquad |\xi_r|=|\xi'_c|>\bigl||R|-|C|\bigr|. \qquad\text{(1.3)}
```

**Step 2 (partners from nonzero relative weight).**

*Claim 2.1.* If $`(r,c)\in\mathcal M`$, then $`\eta_{rc}\delta_r\ge0`$. If $`\delta_r\ne0`$, then there is a unique $`c\in C`$ with $`(r,c)\in\mathcal M`$, and for it $`\eta_{rc}=\mathrm{sgn}\delta_r`$.

*Proof.* If $`(r,c)\in\mathcal M`$, then $`|C|-|R|\le\bigl||R|-|C|\bigr|<\eta_{rc}\xi_r`$. So [the sign lemma](grh_sign_mul_lowest_k_type_sub_nonneg.md) with $`s=\eta_{rc}`$ gives $`0\le\eta_{rc}\delta_r`$. Now let $`\delta_r\ne0`$. By the rows condition of matching, either $`r`$ has a matched partner, or $`|\xi_r|<|R|-|C|`$. In the second case $`|C|-|R|<\xi_r`$ and $`|C|-|R|<-\xi_r`$, so the sign lemma with $`s=1`$ and $`s=-1`$ gives $`\delta_r\ge0`$ and $`\delta_r\le0`$. That contradicts $`\delta_r\ne0`$. Hence a partner $`c`$ exists; it is unique by Claim 1.2. We have $`\eta_{rc}\delta_r\ge0`$ and $`\delta_r\ne0`$, so $`\eta_{rc}=\mathrm{sgn}\delta_r`$. $`\square`$

**Step 3 (opposite relative weights).**

*Claim 3.1 (counting along the matching).* Let $`F\colon R\to\mathbb Z`$ and $`G\colon C\to\mathbb Z`$ satisfy three conditions: (i) $`G(c)\le F(r)`$ for all $`(r,c)\in\mathcal M`$; (ii) $`0\le F(r)`$ whenever $`|\xi_r|<|R|-|C|`$; (iii) $`G(c)\le0`$ whenever $`|\xi'_c|<|C|-|R|`$. Then $`\sum_{c\in C}G(c)\le\sum_{r\in R}F(r)`$.

*Proof.* Let $`[\cdot]`$ denote the indicator of a condition. For each $`c`$ we claim $`G(c)\le\sum_r[(r,c)\in\mathcal M]F(r)`$. If $`c`$ has a matched row $`r`$, it is unique (Claim 1.2), and the right side is $`F(r)\ge G(c)`$ by (i). Otherwise, by the columns condition of matching, $`|\xi'_c|<|C|-|R|`$, and the right side is $`0\ge G(c)`$ by (iii). Summing over $`c`$ and exchanging the sums gives $`\sum_cG(c)\le\sum_r\sum_c[(r,c)\in\mathcal M]F(r)`$. For each $`r`$, the inner sum is at most $`F(r)`$. If $`r`$ has a matched column, it is unique and the inner sum equals $`F(r)`$. Otherwise $`|\xi_r|<|R|-|C|`$ by the rows condition, the inner sum is $`0`$, and $`0\le F(r)`$ by (ii). $`\square`$

*Claim 3.2.* For every $`(r,c)\in\mathcal M`$, $`\delta_r=-\delta'_c`$.

*Proof.* Fix $`(r,c)\in\mathcal M`$ and put $`p=\eta_{rc}`$. Then $`\sigma\varepsilon'_c=p\varepsilon_r`$ and $`\sigma\varepsilon_r=p\varepsilon'_c`$. Define

```math
F(j)=-\sigma\varepsilon'_c\varepsilon_j-\varepsilon_r\varepsilon_j\mathrm{sgn}(l_j-l_r)\quad(j\in R),\qquad G(d)=\varepsilon'_c\varepsilon'_d\mathrm{sgn}(l'_d-l'_c)-\eta_{rd}\quad(d\in C).
```

We show three equalities: $`F(j)=G(d)`$ for $`(j,d)\in\mathcal M`$, $`F(j)=0`$ when $`|\xi_j|<|R|-|C|`$, and $`G(d)=0`$ when $`|\xi'_d|<|C|-|R|`$. Then Claim 3.1 applies to $`(F,G)`$ and to $`(-F,-G)`$, so $`\sum_dG(d)=\sum_jF(j)`$. Note that $`l_j-l_r=\xi_j-\xi_r`$, that $`l'_d-l'_c=\xi'_d-\xi'_c`$, and that $`\mathrm{sgn}\xi_r=p`$ and $`|\xi_r|>\bigl||R|-|C|\bigr|`$ by (1.3).

- Let $`(j,d)\in\mathcal M`$ with $`j=r`$. Then $`d=c`$ by Claim 1.2, and $`F(r)=-\sigma\varepsilon'_c\varepsilon_r=-p=G(c)`$.
- Let $`(j,d)\in\mathcal M`$ with $`j\ne r`$. Put $`q=\eta_{jd}=\mathrm{sgn}\xi_j`$, so $`\sigma\varepsilon'_d=q\varepsilon_j`$, and put $`a=\mathrm{sgn}(\xi_j-\xi_r)`$. Then $`a\ne0`$ by injectivity of $`l`$. Since $`\xi'_d-\xi'_c=-(\xi_j-\xi_r)`$, we have $`\mathrm{sgn}(l'_d-l'_c)=-a`$. Moreover $`\varepsilon'_c\varepsilon'_d=(p\sigma\varepsilon_r)(q\sigma\varepsilon_j)=pq\,\varepsilon_r\varepsilon_j`$. So

  $`\displaystyle F(j)=-\varepsilon_r\varepsilon_j(p+a),\qquad G(d)=-pq\,\varepsilon_r\varepsilon_j\,a-q\,\varepsilon_r\varepsilon_j,`$

  and $`F(j)-G(d)=-\varepsilon_r\varepsilon_j\bigl((p-q)+a(1-pq)\bigr)`$. If $`q=p`$ this is $`0`$. If $`q=-p`$, then $`\xi_r`$ has sign $`p`$ and $`\xi_j`$ has sign $`-p`$, so $`a=\mathrm{sgn}(\xi_j-\xi_r)=-p`$, and $`(p-q)+a(1-pq)=2p+2a=0`$.
- Let $`|\xi_j|<|R|-|C|`$. Then $`|\xi_j|<|\xi_r|`$, so $`j\ne r`$ and $`\mathrm{sgn}(\xi_j-\xi_r)=-\mathrm{sgn}\xi_r=-p`$. Hence $`F(j)=-p\varepsilon_r\varepsilon_j+p\varepsilon_r\varepsilon_j=0`$.
- Let $`|\xi'_d|<|C|-|R|`$. Then $`|\xi'_d|<|\xi'_c|`$ and $`\xi'_c=-\xi_r`$, so $`\mathrm{sgn}(\xi'_d-\xi'_c)=-\mathrm{sgn}\xi'_c=p`$. Hence $`G(d)=p\varepsilon'_c\varepsilon'_d-\sigma\varepsilon_r\varepsilon'_d=p\varepsilon'_c\varepsilon'_d-p\varepsilon'_c\varepsilon'_d=0`$.

Next we compute $`2\delta_r`$. By the row gap condition, $`l`$ is injective and $`l_j+|R|-1`$ is even for all $`j`$. So [twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type gives $`2\Lambda_r=l_r+2\rho_{\ne}(r)-2\rho_{=}(r)`$. For $`Q`$ either relation, $`2\rho_Q(r)=-\sum_{j:Q(r,j)}\mathrm{sgn}(l_j-l_r)`$. Hence $`2\rho_{\ne}(r)-2\rho_{=}(r)=\sum_j\varepsilon_r\varepsilon_j\mathrm{sgn}(l_j-l_r)=:S_r`$. Also $`\#\{d:\eta_{rd}=-1\}=\tfrac12\bigl(|C|-\sum_d\eta_{rd}\bigr)`$, so $`2\nu^0_T(\varepsilon_r)=2\gamma-|C|+\sum_d\eta_{rd}`$. Therefore

```math
2\delta_r=\xi_r+S_r-\sum_{d\in C}\eta_{rd}.
```

The same computation for $`T^{\mathrm{swap}}`$, $`l'`$ and $`c`$ uses the column gap condition, the sign $`-\sigma`$, the shift $`\gamma'`$, the variable signs $`-\sigma\varepsilon'_c\varepsilon_j`$ and $`|R|`$ columns. It gives $`2\delta'_c=\xi'_c+S'_c-\sum_{j\in R}(-\sigma\varepsilon'_c\varepsilon_j)`$ with $`S'_c=\sum_d\varepsilon'_c\varepsilon'_d\mathrm{sgn}(l'_d-l'_c)`$. Adding the two formulas, and using $`\xi_r+\xi'_c=0`$,

```math
2(\delta_r+\delta'_c)=\Bigl(S'_c-\sum_d\eta_{rd}\Bigr)-\Bigl(\sum_j(-\sigma\varepsilon'_c\varepsilon_j)-S_r\Bigr)=\sum_dG(d)-\sum_jF(j)=0.\qquad\square
```

**Step 4 (layers).** For $`(r,c)\in\mathcal M`$ put $`w(r,c)=|\delta_r|`$; by Claim 3.2 also $`w(r,c)=|\delta'_c|`$. Let $`W`$ be the maximum of $`w`$ on $`\mathcal M`$ ($`W=0`$ if $`\mathcal M=\varnothing`$). Let $`L=\{0,\dots,W-1\}\times\{\pm1\}\times\{\pm1\}`$. For $`t=(m,e,e')\in L`$ put

```math
I_t=\{(r,c)\in\mathcal M:\ m< w(r,c),\ \varepsilon_r=e,\ \varepsilon'_c=e'\},\qquad \rho_t(r,c)=r,\quad\kappa_t(r,c)=c.
```

These are finite sets.

*Claim 4.1.* $`(\rho,\kappa)`$ is a [layering](../definitions/grh_is_layering.md) for $`(T,l,\Lambda)`$.

*Proof.* *Row injectivity* is Claim 1.2.

*Column-sign agreement.* Let $`\rho_t(i)=\rho_u(j)=r`$ with $`i=(r,c)\in I_t`$ and $`j=(r,c')\in I_u`$. Then $`c=c'`$ by Claim 1.2. Write $`t=(m,e,e'_1)`$ and $`u=(m',f,e'_2)`$. Then $`e'_1=\varepsilon'_c=e'_2`$. For every $`k\in I_t`$ and $`n\in I_u`$, $`\varepsilon'(\kappa_t(k))=e'_1=e'_2=\varepsilon'(\kappa_u(n))`$.

*Row closure.* Let $`t=(m,e,e')`$, $`i=(r_0,c_0)\in I_t`$, and $`r\in R`$ with $`\varepsilon_r=\varepsilon_{r_0}=e`$ and $`\eta_{r_0c_0}(l_r-l_{r_0})>0`$. Put $`p=\eta_{r_0c_0}=\sigma ee'`$. Since $`|\delta_{r_0}|>m\ge0`$, Claim 2.1 gives $`p=\mathrm{sgn}\delta_{r_0}`$, so $`p\delta_{r_0}=|\delta_{r_0}|>m`$. The rows $`r`$ and $`r_0`$ have the same sign, so $`\nu^0_T(\varepsilon_r)=\nu^0_T(\varepsilon_{r_0})`$. [K-dominance of the lowest](grh_gap_is_k_dominant_lowest_k_type.md) $`K`$-type applies, since $`l`$ has gap by the row gap condition. If $`p=1`$, then $`l_{r_0}< l_r`$, so $`\Lambda_{r_0}\le\Lambda_r`$ and $`\delta_{r_0}\le\delta_r`$. If $`p=-1`$, then $`l_r< l_{r_0}`$, so $`\Lambda_r\le\Lambda_{r_0}`$ and $`\delta_r\le\delta_{r_0}`$. In both cases $`p\delta_r\ge p\delta_{r_0}>m\ge0`$. So $`\delta_r\ne0`$ and $`\mathrm{sgn}\delta_r=p`$. By Claim 2.1 there is $`c`$ with $`(r,c)\in\mathcal M`$ and $`\eta_{rc}=p`$, that is, $`\sigma e\varepsilon'_c=\sigma ee'`$, so $`\varepsilon'_c=e'`$. Also $`w(r,c)=|\delta_r|>m`$. Hence $`(r,c)\in I_t`$ and $`\rho_t(r,c)=r`$.

*Row weight.* Fix $`r`$. If $`\delta_r=0`$, no $`(r,c)`$ lies in any $`I_t`$, since that would need $`m<0`$. The sum in the weight condition is then $`0=\delta_r`$. If $`\delta_r\ne0`$, let $`c`$ be the unique partner from Claim 2.1, with $`\eta_{rc}=\mathrm{sgn}\delta_r`$. The pairs $`(t,i)`$ with $`i\in I_t`$ and $`\rho_t(i)=r`$ are exactly those with $`i=(r,c)`$ and $`t=(m,\varepsilon_r,\varepsilon'_c)`$, $`0\le m<|\delta_r|`$. All such $`m`$ are $`< W`$. There are $`|\delta_r|`$ of them, each contributing $`\eta_{rc}`$. So the sum is $`|\delta_r|\mathrm{sgn}\delta_r=\delta_r`$. In both cases $`\Lambda_r=\nu^0_T(\varepsilon_r)+\sum_t\sum_{i\in I_t,\rho_t(i)=r}\eta_{r\kappa_t(i)}`$. $`\square`$

*Claim 4.2.* With the same $`L`$ and $`I_t`$, $`(\kappa,\rho)`$ is a layering for $`(T^{\mathrm{swap}},l',\Lambda')`$: row maps $`\kappa_t\colon I_t\to C`$, column maps $`\rho_t\colon I_t\to R`$.

*Proof.* Apply Claim 4.1 to the matched data $`(T^{\mathrm{swap}},l',l)`$ (Claim 1.1). Its matched pairs are the $`(c,r)`$ with $`(r,c)\in\mathcal M`$, and its relative weights are the $`\delta'_c`$. So its weight function is $`(c,r)\mapsto|\delta'_c|=w(r,c)`$, by Claim 3.2. Its maximum is the same $`W`$. Its layer $`(m,e',e)`$ is $`\{(c,r):(r,c)\in I_{(m,e,e')}\}`$, with row map $`(c,r)\mapsto c`$ and column map $`(c,r)\mapsto r`$. Transport along the bijections $`(m,e',e)\mapsto(m,e,e')`$ of layer labels and $`(c,r)\mapsto(r,c)`$ of index sets. The layering conditions are invariant under such relabelling, and this gives the claim. $`\square`$

In particular all $`\rho_t`$ and all $`\kappa_t`$ are injective.

**Step 5 (derivations of products of determinants).**

*Claim 5.1.* Let $`\mathcal A`$ be a commutative $`\mathbb C`$-algebra and $`D\colon\mathcal A\to\mathcal A`$ a $`\mathbb C`$-derivation. Let $`L`$ be finite, let $`I_t`$ be finite for $`t\in L`$, and let $`M_t,N_t\in\mathrm{Mat}_{I_t}(\mathcal A)`$ satisfy

```math
D\bigl((M_t)_{ki}\bigr)=\sum_{j\in I_t}(N_t)_{ij}(M_t)_{kj}\qquad(t\in L,\ k,i\in I_t).
```

Then $`D\bigl(\prod_t\det M_t\bigr)=\bigl(\sum_t\mathrm{tr}N_t\bigr)\prod_t\det M_t`$.

*Proof.* Fix $`t`$ and write $`M=M_t`$, $`N=N_t`$. By the Leibniz rule applied to $`\det M=\sum_\pi\mathrm{sgn}\pi\prod_iM_{\pi(i)i}`$, we get $`D(\det M)=\sum_i\det M^{(i)}`$, where $`M^{(i)}`$ is $`M`$ with its $`i`$-th column replaced by the column $`(D(M_{ki}))_k=\sum_jN_{ij}\cdot(\text{column }j\text{ of }M)`$. The determinant is multilinear in the columns. It vanishes when two columns are equal, over any commutative ring. So $`\det M^{(i)}=\sum_jN_{ij}\det(M\text{ with column }i\text{ replaced by column }j)=N_{ii}\det M`$. Hence $`D(\det M_t)=\mathrm{tr}(N_t)\det M_t`$. By the Leibniz rule for the product, $`D(\prod_tf_t)=\sum_tD(f_t)\prod_{u\ne t}f_u`$, and the claim follows. $`\square`$

**Step 6 (row operators on layered products).** In this step $`(T,l,\nu)`$ is arbitrary and $`(\rho,\kappa)`$ is any layering for $`(T,l,\nu)`$ with finite $`L`$ and finite $`I_t`$. Put

```math
P=\prod_{t\in L}\det\bigl(X_{\rho_t(i)\kappa_t(j)}\bigr)_{i,j\in I_t}.
```

For $`a,b\in R`$ and $`s\in\{\pm1\}`$, let $`D_{a,b,s}=\sum_{c:\,\eta_{bc}=s}X_{ac}\,\partial_{X_{bc}}`$. It is a $`\mathbb C`$-derivation of $`\mathbb C[X_i]_{i\in\iota}`$.

*Claim 6.1.* If $`\varepsilon_a=\varepsilon_b`$, then $`E^R_{ab}=D_{a,b,1}-D_{b,a,-1}+\delta_{ab}\,\nu^0_T(\varepsilon_a)`$ as operators. Here $`E^R_{ab}=\rho_T(E_{ab})`$ is the [row oscillator action](../definitions/grh_osc_rows.md).

*Proof.* Since $`\varepsilon_a=\varepsilon_b`$, we have $`s_{ab}=1`$ and $`\eta_{ac}=\eta_{bc}`$ for every $`c`$. Recall the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators and their [composite](../definitions/grh_gl_op.md). For $`\eta_{bc}=1`$, $`A_{ac}\circ B_{bc}=X_{ac}\partial_{X_{bc}}`$. For $`\eta_{bc}=-1`$, $`A_{ac}\circ B_{bc}=-\partial_{X_{ac}}\circ X_{bc}=-X_{bc}\partial_{X_{ac}}-\delta_{ab}`$. Summing over $`c`$ and adding $`\gamma\delta_{ab}`$ gives $`E^R_{ab}=D_{a,b,1}-D_{b,a,-1}+\delta_{ab}\bigl(\gamma-\#\{c:\eta_{ac}=-1\}\bigr)`$. The last bracket is $`\nu^0_T(\varepsilon_a)`$. $`\square`$

*Claim 6.2.* Assume either $`a=b`$, or $`\varepsilon_a=\varepsilon_b`$ and $`s\,l_b< s\,l_a`$. Then

```math
D_{a,b,s}P=\delta_{ab}\,\#\{(t,i):t\in L,\ i\in I_t,\ \rho_t(i)=a,\ \eta_{a\kappa_t(i)}=s\}\cdot P.
```

*Proof.* Let $`M_t`$ have entries $`(M_t)_{ki}=X_{\rho_t(i)\kappa_t(k)}`$. This is the transpose of the matrix in $`P`$, so $`P=\prod_t\det M_t`$. Let $`(N_t)_{ij}=[\rho_t(i)=b]\,[\rho_t(j)=a]\,[\eta_{b\kappa_t(i)}=s]`$. We check the hypothesis of Claim 5.1. Since the variables are distinct, $`D_{a,b,s}(X_{xy})=[x=b][\eta_{by}=s]X_{ay}`$. So

```math
D_{a,b,s}\bigl((M_t)_{ki}\bigr)=[\rho_t(i)=b][\eta_{b\kappa_t(k)}=s]X_{a\kappa_t(k)},
```

```math
\sum_j(N_t)_{ij}(M_t)_{kj}=[\rho_t(i)=b][\eta_{b\kappa_t(i)}=s]\,\#\{j\in I_t:\rho_t(j)=a\}\,X_{a\kappa_t(k)}.
```

The count $`\#\{j:\rho_t(j)=a\}`$ is $`0`$ or $`1`$, because $`\rho_t`$ is injective. If $`\rho_t(i)\ne b`$, both sides vanish. If $`\rho_t(i)=b`$, column-sign agreement (with $`u=t`$ and $`j=i`$) gives $`\varepsilon'(\kappa_t(k))=\varepsilon'(\kappa_t(i))`$, hence $`\eta_{b\kappa_t(k)}=\eta_{b\kappa_t(i)}`$. If this sign is not $`s`$, both sides vanish. If it is $`s`$, it remains to find $`j`$ with $`\rho_t(j)=a`$. For $`a=b`$, take $`j=i`$. Otherwise $`\varepsilon_a=\varepsilon_b=\varepsilon(\rho_t(i))`$ and $`\eta_{\rho_t(i)\kappa_t(i)}(l_a-l_{\rho_t(i)})=s(l_a-l_b)>0`$, so row closure gives such a $`j`$. Claim 5.1 now gives $`D_{a,b,s}P=(\sum_t\mathrm{tr}N_t)P`$. Moreover $`\mathrm{tr}N_t=\sum_i[\rho_t(i)=b][\rho_t(i)=a][\eta_{b\kappa_t(i)}=s]`$, which is $`0`$ for $`a\ne b`$ and $`\#\{i\in I_t:\rho_t(i)=a,\ \eta_{a\kappa_t(i)}=s\}`$ for $`a=b`$. $`\square`$

*Claim 6.3.* $`P`$ is $`K`$-highest of weight $`\nu`$ for $`l`$ in $`\rho_T`$, and $`P`$ is [harmonic](../definitions/grh_is_harmonic.md) for $`T^{\mathrm{swap}}`$.

*Proof.* (a) Weights. By Claims 6.1 and 6.2 with $`a=b`$,

```math
E^R_{aa}P=\Bigl(\nu^0_T(\varepsilon_a)+\#\{(t,i):\rho_t(i)=a,\eta_{a\kappa_t(i)}=1\}-\#\{(t,i):\rho_t(i)=a,\eta_{a\kappa_t(i)}=-1\}\Bigr)P,
```

which equals $`\bigl(\nu^0_T(\varepsilon_a)+\sum_t\sum_{i\in I_t,\rho_t(i)=a}\eta_{a\kappa_t(i)}\bigr)P=\nu_aP`$ by the row weight condition.

(b) Compact primitivity. Let $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$, so $`a\ne b`$. Claim 6.2 applies to $`(a,b,1)`$, because $`l_b< l_a`$. It also applies to $`(b,a,-1)`$, because $`-l_a<-l_b`$. Both derivations kill $`P`$, so $`E^R_{ab}P=0`$ by Claim 6.1.

(c) Harmonicity for $`T^{\mathrm{swap}}`$. First, if $`(r,y)\ne(\rho_t(i),\kappa_t(j))`$ for all $`t,i,j`$, then $`X_{ry}`$ occurs in no entry of any $`M_t`$. Hence $`\partial_{X_{ry}}P=0`$. Now let $`r\in R`$ and $`a,b\in C`$ with $`\varepsilon'_a\ne\varepsilon'_b`$. Suppose both $`(r,a)=(\rho_t(i),\kappa_t(j))`$ and $`(r,b)=(\rho_u(i'),\kappa_u(j'))`$ occur. Then column-sign agreement, applied to $`\rho_t(i)=\rho_u(i')`$, gives $`\varepsilon'_a=\varepsilon'(\kappa_t(j))=\varepsilon'(\kappa_u(j'))=\varepsilon'_b`$, a contradiction. So $`\partial_{X_{ra}}P=0`$ or $`\partial_{X_{rb}}P=0`$. Partial derivatives commute, so $`\partial_{X_{ra}}\partial_{X_{rb}}P=0`$ in either case. $`\square`$

**Step 7 (nonvanishing and conclusion).** Let $`L`$, $`I_t`$, $`\rho`$, $`\kappa`$ be as in Step 4, and put

```math
\Phi=\prod_{t\in L}\det\bigl(X_{\rho_t(i)\kappa_t(j)}\bigr)_{i,j\in I_t}.
```

*$`\Phi\ne0`$.* The maps $`\rho_t`$ and $`\kappa_t`$ are injective (Claims 4.1 and 4.2), and $`v_T`$ is bijective. So the entries $`X_{\rho_t(i)\kappa_t(j)}`$, $`i,j\in I_t`$, are $`|I_t|^2`$ distinct indeterminates. Hence the $`t`$-th factor is the image of the generic determinant $`\det(Y_{ij})`$ under an injective renaming of variables. The generic determinant is nonzero, since distinct permutations give distinct monomials $`\prod_iY_{\pi(i)i}`$, each with coefficient $`\pm1`$. An injective renaming of variables is an injective ring map, and $`\mathbb C[X_i]_{i\in\iota}`$ is an integral domain. So $`\Phi\ne0`$. For $`I_t=\varnothing`$ the factor is $`1`$.

*Row action.* By Claim 4.1 and Claim 6.3 applied to $`(T,l,\Lambda)`$, $`\Phi`$ is $`K`$-highest of weight $`\Lambda`$ for $`l`$ in $`\rho_T`$, and $`\Phi`$ is harmonic for $`T^{\mathrm{swap}}`$.

*Column action.* By Claim 4.2, apply Claim 6.3 to $`(T^{\mathrm{swap}},l',\Lambda')`$ with layering $`(\kappa,\rho)`$. The polynomial it produces is

```math
\prod_t\det\bigl(X^{\mathrm{swap}}_{\kappa_t(i)\rho_t(j)}\bigr)_{i,j}=\prod_t\det\bigl(X_{\rho_t(j)\kappa_t(i)}\bigr)_{i,j}=\Phi,
```

since these matrices are the transposes of those in $`\Phi`$. Hence $`\Phi`$ is $`K`$-highest of weight $`\Lambda'`$ for $`l'`$ in $`\rho_{T^{\mathrm{swap}}}`$, and harmonic for $`(T^{\mathrm{swap}})^{\mathrm{swap}}=T`$.

Together these are the five conjuncts of a [joint highest weight vector](../definitions/grh_is_joint_highest.md) of weights $`(\Lambda,\Lambda')`$: $`\Phi\ne0`$; column $`K`$-highest of weight $`\Lambda'`$; harmonic for $`T`$; row $`K`$-highest of weight $`\Lambda`$; harmonic for $`T^{\mathrm{swap}}`$. The parameters $`(l,l')`$ are matched for $`T`$ by hypothesis. So $`\Phi`$ is [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(T,l,l')`$. $`\blacksquare`$

## Formalization

```lean
lemma IsMatch.exists_isJointHarmonic : ∃ Φ, IsJointHarmonic T l l' Φ :=
```
