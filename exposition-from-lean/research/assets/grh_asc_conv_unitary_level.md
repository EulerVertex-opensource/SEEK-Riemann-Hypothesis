---
type: lemma
title: "The ascending Heisenberg convolution of a congruence subgroup is a product of floor moduli"
status: draft
source:
  kind: note
depends_on: [grh_asc_conv_heisenberg_measure_invariant, grh_ae_asc_conv_mem_unipotent_below, grh_mem_vecs_of_size_of_heisenberg_elem, grh_is_std_level_gauge, grh_map_skew_measure_mul_unit, grh_card_succ_le_floor_of]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_asc_conv, grh_heisenberg_measure, grh_floor_modulus, grh_place_2, grh_is_adelic, grh_is_lattice_level, grh_heisenberg_elem, grh_floor_of, grh_size_2, grh_gauge, grh_shape_k, grh_e_star, grh_fi_level, grh_u_of]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.ascConv_unitaryLevel"
  module: "New.Filling.StandardLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StandardLevel.lean"
  lines: "218-221"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md). For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ such that the entries of $`x`$ and $`x^{-1}`$ lie in $`R`$ and every entry of $`a^{-1}(x-1)`$ lies in $`R`$.

Let $`a\in A^\times`$ with $`a\in R`$ and $`\bar a=a`$, and let $`j\in\mathbb N`$ with $`j\le\varrho`$. Let $`\alpha_j=\eta_0*\cdots*\eta_{j-1}`$ be the [ascending convolution](../definitions/grh_asc_conv.md) of the [Heisenberg measures](../definitions/grh_heisenberg_measure.md) $`\eta_l`$ on $`G`$. Then, in $`[0,\infty]`$,

```math
\alpha_j\bigl(\Gamma_{J_T}(a)\bigr)=\prod_{l< j}\mathrm{mod}^{(l)}(a),
```

where $`\mathrm{mod}^{(l)}(a)`$ is the [floor modulus](../definitions/grh_floor_modulus.md) of $`F`$ at $`a`$.

## Proof

Write $`J=J_T`$, $`G=U(J)`$, $`K=\Gamma_J(a)`$, $`\mathrm{mod}=\mathrm{mod}_A`$, and $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}`$. For $`y,y'\in A^I`$ put $`h(y,y')=y^{\mathrm H}Jy'`$. For $`j\in\mathbb N`$ let $`\mathcal N_{< j}\le G`$ be the subgroup unipotent below floor $`j`$ (as in [the invariance lemma](grh_asc_conv_heisenberg_measure_invariant.md)), and put

```math
E_j=\{y\in G:\ \exists\,\xi\in\mathcal N_{< j},\ \xi y\in K\}.
```

For $`l<\varrho`$ let $`I_l=\{i\in I:l+1\le\mathrm{fl}(i)\}`$ ([floor](../definitions/grh_floor_of.md)), $`\mu_l=\bigotimes_{i\in I_l}\mathrm{vol}_A`$, and $`\nu_l\colon A^{I_l}\times A^-\to G`$ the [Heisenberg element](../definitions/grh_heisenberg_elem.md) map, so that $`\eta_l=(\nu_l)_*(\mu_l\otimes\mathrm{vol}_{A^-})`$. Convolution is $`\mu*\theta=m_*(\mu\otimes\theta)`$ with $`m(x,y)=xy`$. All arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$.

**Step 0 (preliminaries).**

(0a) *Integrality.* A standard level is a [lattice level](../definitions/grh_is_lattice_level.md), so $`J`$ is Hermitian and lies in $`\mathrm{GL}_I(R)`$: the entries of $`J`$ and of $`J^{-1}`$ lie in $`R`$. By the [integral place](../definitions/grh_integral_place.md) structure, $`\tau\in R`$, $`R`$ is a compact open subring stable under the involution ($`R`$ is [adelic](../definitions/grh_is_adelic.md)), $`\mathrm{vol}_A(R)=1`$, and $`\mathrm{vol}_{A^-}(A^-\cap R)=1`$. Since $`\bar a=a`$ we also have $`\overline{a^{-1}}=\bar a^{-1}=a^{-1}`$. If $`v,w\in R^I`$, then $`h(v,w)=\sum_{p,q}\bar v_pJ_{pq}w_q\in R`$.

(0b) *Moduli of units.* The modulus is a multiplicative monoid homomorphism $`A\to[0,\infty]`$ with $`\mathrm{mod}(1)=1`$ ([place structure](../definitions/grh_place_2.md)). For $`u\in A^\times`$, $`\mathrm{mod}(u)\mathrm{mod}(u^{-1})=1`$ forces $`0<\mathrm{mod}(u)<\infty`$ and $`\mathrm{mod}(u^{-1})=\mathrm{mod}(u)^{-1}`$.

(0c) *Topology.* $`G`$ carries the topology of a subgroup of $`\mathrm{GL}_I(A)`$, for which $`x\mapsto x_{pq}`$ and $`x\mapsto(x^{-1})_{pq}`$ are continuous, and its Borel $`\sigma`$-algebra. For $`x\in G`$, $`x^{\mathrm H}Jx=J`$ gives $`x^{-1}=J^{-1}x^{\mathrm H}J`$; since the involution is continuous, a map into $`G`$ is continuous as soon as its matrix entries are. Multiplication and left translations of $`G`$ are continuous.

**Claim 1.** $`K`$ is an open subgroup of $`G`$ containing $`1`$, and each $`E_j`$ is open, hence measurable.

*Proof.* By definition $`K`$ consists of the $`x\in G`$ such that the entries of $`x`$, of $`x^{-1}`$ and of $`a^{-1}(x-1)`$ lie in $`R`$. Clearly $`1\in K`$. If $`x,y\in K`$, then $`xy`$ and $`(xy)^{-1}=y^{-1}x^{-1}`$ have entries in $`R`$, and $`a^{-1}(xy-1)=a^{-1}(x-1)\,y+a^{-1}(y-1)`$ has entries in $`R`$; also $`a^{-1}(x^{-1}-1)=-x^{-1}\cdot a^{-1}(x-1)`$ has entries in $`R`$. So $`K`$ is a subgroup. It is the intersection of finitely many sets $`\{x:f(x)\in R\}`$ with $`f`$ one of the continuous functions $`x_{pq}`$, $`(x^{-1})_{pq}`$, $`a^{-1}(x_{pq}-\delta_{pq})`$ (0c), and $`R`$ is open; so $`K`$ is open. Finally $`E_j=\bigcup_{\xi\in\mathcal N_{< j}}\xi^{-1}K`$ is a union of open sets, since left translation by $`\xi^{-1}`$ is a homeomorphism of $`G`$. $`\square`$

**Claim 2.** For $`l<\varrho`$ the map $`\nu_l`$ is continuous, hence measurable. Each $`\eta_l`$ and each $`\alpha_j`$ is s-finite.

*Proof.* By the definition of the Heisenberg element, $`\nu_l(v,\beta)`$ has matrix $`M=1-x(\tilde v^{\mathrm H}J)+(\tilde v-\sigma x)(x^{\mathrm H}J)`$ with $`x=e_{l+1}`$, $`\tilde v`$ the extension of $`v`$ by zero and $`\sigma=\tau h(\tilde v,\tilde v)-\beta`$. Its entries are polynomials in the coordinates of $`v`$, their conjugates and $`\beta`$, so they are continuous; by (0c), $`\nu_l`$ is continuous. The spaces $`A^{I_l}\times A^-`$ and $`G`$ are second countable, so the Borel $`\sigma`$-algebra of the product is the product $`\sigma`$-algebra, and $`\nu_l`$ is measurable. The Haar measures $`\mathrm{vol}_A`$ and $`\mathrm{vol}_{A^-}`$ on the locally compact Polish groups $`A`$ and $`A^-`$ (closed in $`A`$) are $`\sigma`$-finite, so $`\mu_l\otimes\mathrm{vol}_{A^-}`$ is $`\sigma`$-finite and its pushforward $`\eta_l`$ is s-finite. For $`l\ge\varrho`$, $`\eta_l=\delta_1`$ is finite. Then $`\alpha_0=\delta_1`$ and $`\alpha_{j+1}=m_*(\alpha_j\otimes\eta_j)`$ are s-finite by induction, a product and a pushforward of s-finite measures being s-finite. $`\square`$

**Claim 3 (unfolding).** For every $`j\in\mathbb N`$ and every s-finite measure $`\theta`$ on $`G`$,

```math
(\alpha_j*\theta)(K)=\alpha_j(K)\,\theta(E_j).
```

*Proof.* Multiplication is continuous and $`K`$ is open (Claim 1), so $`m^{-1}(K)`$ is measurable. Tonelli's theorem for the s-finite measures $`\alpha_j`$ (Claim 2) and $`\theta`$ gives

```math
(\alpha_j*\theta)(K)=(\alpha_j\otimes\theta)(m^{-1}K)=\int_G f(y)\,d\theta(y),\qquad f(y)=\alpha_j(\{x\in G:xy\in K\}).
```

The same formula with $`\theta=\delta_s`$ gives $`(\alpha_j*\delta_s)(K)=\alpha_j(\{x:xs\in K\})`$ for $`s\in G`$.

Let $`y\in E_j`$ and choose $`\xi\in\mathcal N_{< j}`$ with $`\xi y\in K`$. For $`x\in G`$ we have $`xy=(x\xi^{-1})(\xi y)`$, and since $`K`$ is a subgroup containing $`\xi y`$, $`xy\in K`$ if and only if $`x\xi^{-1}\in K`$. As $`\mathcal N_{< j}`$ is a subgroup, $`\xi^{-1}\in\mathcal N_{< j}`$, and [the invariance lemma](grh_asc_conv_heisenberg_measure_invariant.md) gives $`\alpha_j*\delta_{\xi^{-1}}=\alpha_j`$. Hence

```math
f(y)=\alpha_j(\{x:x\xi^{-1}\in K\})=(\alpha_j*\delta_{\xi^{-1}})(K)=\alpha_j(K).
```

Let $`y\notin E_j`$. Then no $`x\in\mathcal N_{< j}`$ satisfies $`xy\in K`$, so $`\{x:xy\in K\}\subseteq G\setminus\mathcal N_{< j}`$. By [almost-everywhere membership](grh_ae_asc_conv_mem_unipotent_below.md), $`\alpha_j(G\setminus\mathcal N_{< j})=0`$, so $`f(y)=0`$.

Thus $`f=\alpha_j(K)\,\mathbf 1_{E_j}`$ with $`E_j`$ measurable (Claim 1), and $`\int f\,d\theta=\alpha_j(K)\,\theta(E_j)`$. $`\square`$

**Claim 4 (volumes).** Let $`u\in A^\times`$. Then $`\mathrm{vol}_A\{x\in A:ux\in R\}=\mathrm{mod}(u)^{-1}`$. If moreover $`\bar u=u`$, then $`\mathrm{vol}_{A^-}\{\beta\in A^-:u\beta\in R\}=(\mathrm{mod}(u)^{1/2})^{-1}`$.

*Proof.* The place axiom on linear maps, applied to the $`1\times1`$ matrix $`(u)`$ with unit determinant $`u`$, says that $`x\mapsto ux`$ pushes $`\mathrm{vol}_A`$ forward to $`\mathrm{mod}(u)^{-1}\mathrm{vol}_A`$. Since $`R`$ is open, hence Borel, $`\mathrm{vol}_A\{x:ux\in R\}=\mathrm{mod}(u)^{-1}\mathrm{vol}_A(R)=\mathrm{mod}(u)^{-1}`$ by (0a).

Now let $`\bar u=u`$. For $`\beta\in A^-`$, $`\overline{\tau u\beta}=\bar\tau u\bar\beta=-\bar\tau u\beta`$, so the map $`f_u(\beta)=\tau u\beta-\overline{\tau u\beta}=(\tau+\bar\tau)u\beta=u\beta`$ of [the skew scaling lemma](grh_map_skew_measure_mul_unit.md) is multiplication by $`u`$; it is continuous. That lemma gives $`(f_u)_*\mathrm{vol}_{A^-}=(\mathrm{mod}(u)^{1/2})^{-1}\mathrm{vol}_{A^-}`$. Evaluating on the open set $`A^-\cap R`$ and using (0a),

```math
\mathrm{vol}_{A^-}\{\beta:u\beta\in R\}=\bigl((f_u)_*\mathrm{vol}_{A^-}\bigr)(A^-\cap R)=(\mathrm{mod}(u)^{1/2})^{-1}. \qquad\square
```

**Claim 5 (the preimage of $`E_j`$).** Let $`j<\varrho`$. For $`v\in A^{I_j}`$ and $`\beta\in A^-`$,

```math
\nu_j(v,\beta)\in E_j\iff a^{-1}v_i\in R\ \text{for all } i\in I_j\ \text{ and }\ a^{-1}\beta\in R.
```

*Proof.* Write $`\nu=\nu_j(v,\beta)`$, $`x=e_{j+1}`$ (the first-block index $`j`$), $`\tilde v\in A^I`$ the extension of $`v`$ by zero, and $`\sigma=\tau h(\tilde v,\tilde v)-\beta`$. The vector $`x`$ has entries $`0`$ and $`1`$, so $`x^{\mathrm H}=x^{\mathsf T}`$.

($`\Rightarrow`$) Let $`\xi\in\mathcal N_{< j}`$ with $`\xi\nu\in K`$. Then every entry of $`a^{-1}(\xi\nu-1)`$ lies in $`R`$, in particular every coordinate of the column $`a^{-1}(\xi\nu-1)e^*_{j+1}`$. By [the gauge of a standard level](grh_is_std_level_gauge.md) with depth $`\alpha=1`$, there is a [size](../definitions/grh_size_2.md) for $`T`$ whose set $`B_0=\{c:1^0c\in R\}`$ equals $`R`$. [The size lemma for Heisenberg elements](grh_mem_vecs_of_size_of_heisenberg_elem.md), applied with this size, $`i=0`$, floor index $`j`$, unit $`a`$ and $`\xi`$, gives $`a^{-1}\tilde v\in R^I`$ and $`a^{-1}(\beta-\tau h(\tilde v,\tilde v))\in R`$. The first gives $`a^{-1}v_i\in R`$ for $`i\in I_j`$. Put $`w=a^{-1}\tilde v\in R^I`$. Using $`\bar a=a`$,

```math
h(\tilde v,\tilde v)=\sum_{p,q}\overline{aw_p}\,J_{pq}\,aw_q=a^2h(w,w),\qquad a^{-1}\tau h(\tilde v,\tilde v)=\tau\,a\,h(w,w)\in R
```

by (0a), since $`\tau,a\in R`$. Hence $`a^{-1}\beta=a^{-1}(\beta-\tau h(\tilde v,\tilde v))+\tau a\,h(w,w)\in R`$.

($`\Leftarrow`$) Assume $`a^{-1}v_i\in R`$ for $`i\in I_j`$ and $`a^{-1}\beta\in R`$. Then $`w=a^{-1}\tilde v\in R^I`$ (its other coordinates vanish), and as above $`a^{-1}\sigma=\tau a\,h(w,w)-a^{-1}\beta\in R`$. We show $`\nu\in K`$; since $`1\in\mathcal N_{< j}`$ this gives $`\nu\in E_j`$. From the matrix $`M`$ of $`\nu`$ (Claim 2), for $`p,q\in I`$,

```math
a^{-1}(M-1)_{pq}=-x_p\,a^{-1}(\tilde v^{\mathrm H}J)_q+\bigl(a^{-1}\tilde v_p-a^{-1}\sigma\,x_p\bigr)(x^{\mathsf T}J)_q .
```

Here $`a^{-1}(\tilde v^{\mathrm H}J)_q=a^{-1}\bar a\sum_r\bar w_rJ_{rq}=(w^{\mathrm H}J)_q\in R`$, the entry $`(x^{\mathsf T}J)_q`$ lies in $`R`$ because it is the $`q`$-th entry of the row of $`J`$ indexed by $`j`$ in the first block, and $`x_p\in\{0,1\}`$, $`a^{-1}\tilde v_p=w_p\in R`$, $`a^{-1}\sigma\in R`$. So $`a^{-1}(M-1)`$ has entries in $`R`$. Then $`M=1+a\cdot a^{-1}(M-1)`$ has entries in $`R`$ because $`a\in R`$. Since $`\nu\in G`$, its inverse is $`J^{-1}M^{\mathrm H}J`$ (0c), which has entries in $`R`$ because $`J^{-1}`$, $`J`$ and $`M`$ do and $`R`$ is stable under the involution. Hence $`\nu`$ lies in $`\mathrm{GL}_I(R)`$ with $`a^{-1}(\nu-1)`$ integral, that is, $`\nu\in K`$. $`\square`$

**Claim 6 (one floor).** For $`j<\varrho`$, $`\eta_j(E_j)=\mathrm{mod}^{(j)}(a)`$.

*Proof.* Since $`j<\varrho`$, $`\eta_j=(\nu_j)_*(\mu_j\otimes\mathrm{vol}_{A^-})`$ with $`\nu_j`$ measurable (Claim 2), and $`E_j`$ is measurable (Claim 1). By Claim 5,

```math
\eta_j(E_j)=(\mu_j\otimes\mathrm{vol}_{A^-})\bigl(\nu_j^{-1}(E_j)\bigr)=(\mu_j\otimes\mathrm{vol}_{A^-})\Bigl(\prod_{i\in I_j}\{x:a^{-1}x\in R\}\times\{\beta\in A^-:a^{-1}\beta\in R\}\Bigr).
```

This is a measurable rectangle, so its measure is the product of the measures of its factors. By Claim 4 with $`u=a^{-1}`$ (a unit with $`\overline{a^{-1}}=a^{-1}`$, by (0a)) and by (0b),

```math
\eta_j(E_j)=\bigl(\mathrm{mod}(a^{-1})^{-1}\bigr)^{|I_j|}\cdot\bigl(\mathrm{mod}(a^{-1})^{1/2}\bigr)^{-1}=\mathrm{mod}(a)^{|I_j|}\cdot\mathrm{mod}(a)^{1/2},
```

where the last step uses $`\mathrm{mod}(a^{-1})=\mathrm{mod}(a)^{-1}`$ with $`0<\mathrm{mod}(a)<\infty`$, so that $`((\mathrm{mod}(a)^{-1})^{1/2})^{-1}=\mathrm{mod}(a)^{1/2}`$. By [the floor count](grh_card_succ_le_floor_of.md), $`|I_j|=k+1+2(\varrho-(j+1))`$ with $`k=|\kappa|`$; since $`j<\varrho`$ the truncated difference $`\max\{\varrho-(j+1),0\}`$ is this same number. So $`\eta_j(E_j)=\mathrm{mod}(a)^{k+1+2\max\{\varrho-(j+1),0\}}\mathrm{mod}(a)^{1/2}=\mathrm{mod}^{(j)}(a)`$ by the definition of the [floor modulus](../definitions/grh_floor_modulus.md). $`\square`$

**Conclusion (induction on $`j`$).** We prove, for every $`j\in\mathbb N`$: if $`j\le\varrho`$ then $`\alpha_j(K)=\prod_{l< j}\mathrm{mod}^{(l)}(a)`$.

For $`j=0`$, $`\alpha_0=\delta_1`$ and $`1\in K`$ (Claim 1), so $`\alpha_0(K)=1`$, the empty product.

Assume the assertion for $`j`$ and let $`j+1\le\varrho`$. Then $`j<\varrho`$ and $`j\le\varrho`$. By the definition of the [ascending convolution](../definitions/grh_asc_conv.md), Claim 3 with the s-finite measure $`\theta=\eta_j`$ (Claim 2), the induction hypothesis and Claim 6,

```math
\alpha_{j+1}(K)=(\alpha_j*\eta_j)(K)=\alpha_j(K)\,\eta_j(E_j)=\Bigl(\prod_{l< j}\mathrm{mod}^{(l)}(a)\Bigr)\mathrm{mod}^{(j)}(a)=\prod_{l< j+1}\mathrm{mod}^{(l)}(a).
```

This completes the induction and proves $`\alpha_j(\Gamma_{J_T}(a))=\prod_{l< j}\mathrm{mod}^{(l)}(a)`$ for $`j\le\varrho`$. $`\blacksquare`$

## Formalization

```lean
lemma ascConv_unitaryLevel (hg : g.1 ∈ R ∧ star g.1 = g) j : j ≤ 𝔰.ϱ →
  ascConv heisenbergMeasure j (SetLike.coe (unitaryLevel R g T.splitGram)) = ∏ l ∈ .range j,
  F.floorModulus l g
```
