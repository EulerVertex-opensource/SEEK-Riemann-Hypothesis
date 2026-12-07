---
type: lemma
title: "The box of a standard level has group measure at most 1 + 2^(-n)"
status: draft
source:
  kind: note
depends_on: [grh_stack_measure_zero_eq, grh_asc_conv_unitary_level, grh_asc_conv_heisenberg_measure_invariant, grh_ae_asc_conv_mem_unipotent_below, grh_unipotent_below_le_unitri_group, grh_is_std_level_gauge, grh_quadric_measure_cone_le, grh_has_fibre_bound_floor_quadric_of_le, grh_floor_mass_le_one, grh_upper_measure_is_near_le]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_shape_n, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_group_measure, grh_integral_place_r, grh_place_2, grh_shape_k, grh_is_lattice_level, grh_ideal_zeta, grh_stack_measure, grh_asc_conv, grh_desc_conv, grh_heisenberg_measure, grh_floor_measure, grh_weyl_law, grh_upper_measure, grh_is_near, grh_floor_modulus, grh_gauge, grh_size_2, grh_vecs_of_size, grh_has_fibre_bound, grh_quadric_measure, grh_floor_pairs, grh_floor_mass_le]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.groupMeasure_boxSet_le"
  module: "New.Filling.StandardLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StandardLevel.lean"
  lines: "230-235"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with box $`B_{\mathrm{box}}`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. Then

```math
\mathsf M(B_{\mathrm{box}})\le 1+2^{-n}
```

in $`[0,\infty]`$.

## Proof

**Step 0 (notation and standing facts).** Write $`J=J_T`$, $`G=U(J)`$, $`K=B_{\mathrm{box}}`$, $`R`$ for the [integral subring](../definitions/grh_integral_place_r.md), $`\mathrm{mod}=\mathrm{mod}_A`$, $`\lambda=\mathrm{vol}_A`$ and $`\zeta=\zeta_R(m)`$ for the [ideal zeta sum](../definitions/grh_ideal_zeta.md). Let $`\eta_l`$ be the [Heisenberg measures](../definitions/grh_heisenberg_measure.md) ($`\eta_l=\delta_1`$ for $`l\ge\varrho`$), $`\theta_l`$ the [floor measures](../definitions/grh_floor_measure.md) of $`F`$, $`\alpha_j=\eta_0*\cdots*\eta_{j-1}`$ the [ascending convolution](../definitions/grh_asc_conv.md) ($`\alpha_0=\delta_1`$, $`\alpha_{j+1}=\alpha_j*\eta_j`$), and $`\theta_{\ge0}=\theta_{\varrho+1}*\cdots*\theta_0`$ the [upper measure](../definitions/grh_upper_measure.md) at $`l=0`$, a [descending convolution](../definitions/grh_desc_conv.md) of $`\varrho+2`$ factors. Convolution is $`\mu*\nu=\mathrm{mult}_*(\mu\otimes\nu)`$ with $`\mathrm{mult}(x,y)=xy`$. For $`l\in\mathbb N`$ let $`Q_l\le G`$ be the subgroup unitriangular on the first $`l`$ frame vectors and $`\mathcal N_{< j}\le G`$ the subgroup unipotent below floor $`j`$ (both as in [the inclusion lemma](grh_unipotent_below_le_unitri_group.md)). For $`j\in\mathbb N`$ and $`d\in G`$ put

```math
E_j(d)=\{x\in G:\exists\,u\in Q_j,\ u(xd)\in K\},
```

so that $`x\in E_j(d)`$ means that $`xd`$ is [near](../definitions/grh_is_near.md) at $`j`$. All arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$.

(0a) *The box.* $`F`$ is a standard level, hence a [lattice level](../definitions/grh_is_lattice_level.md), so $`K=\Gamma_J(1)=G\cap\mathrm{GL}_I(R)`$: the $`x\in G`$ such that $`x`$ and $`x^{-1}`$ have all entries in $`R`$ (for $`a=1`$ the condition on $`a^{-1}(x-1)`$ follows from $`x\in\mathrm{GL}_I(R)`$, since $`1\in R`$). It contains $`1`$, and it is a subgroup since $`\mathrm{GL}_I(R)`$ is closed under products and inverses. It is open in $`G`$: the topology of $`G`$ is that of a subgroup of $`\mathrm{GL}_I(A)`$, for which $`x\mapsto x_{pq}`$ and $`x\mapsto(x^{-1})_{pq}`$ are continuous, so $`K`$ is a finite intersection of preimages of the open set $`R`$ under continuous maps. Consequently, for every subset $`S\subseteq G`$ the set $`\{y\in G:\exists\xi\in S,\ \xi y\in K\}=\bigcup_{\xi\in S}\xi^{-1}K`$ is open, hence Borel, because left translations are homeomorphisms of $`G`$. In particular each $`E_j(d)=\bigl(\bigcup_{\xi\in Q_j}\xi^{-1}K\bigr)d^{-1}`$ is open. Moreover $`G`$ is second countable (as a subspace of $`A^{I\times I}\times A^{I\times I}`$ via $`x\mapsto(x,x^{-1})`$, with $`A`$ Polish), so the Borel $`\sigma`$-algebra of $`G\times G`$ is the product $`\sigma`$-algebra, and $`\mathrm{mult}^{-1}(K)`$ is measurable because $`\mathrm{mult}`$ is continuous.

(0b) *s-finiteness.* The Haar measures $`\lambda`$ and $`\mathrm{vol}_{A^-}`$ on the locally compact second countable groups $`A`$ and $`A^-`$ are $`\sigma`$-finite, so finite products of them are $`\sigma`$-finite and their pushforwards are s-finite; this covers $`\eta_l`$ for $`l<\varrho`$, and $`\eta_l=\delta_1`$ is finite for $`l\ge\varrho`$. The [Weyl law](../definitions/grh_weyl_law.md) is a pushforward of a measure with a measurable density with respect to $`\lambda`$, hence s-finite (a $`\sigma`$-finite measure with a measurable density is s-finite). The level measures $`\theta`$ and $`\mu_H`$ are s-finite by the definition of a [level](../definitions/grh_level_2.md), and $`\delta_1`$ is finite. Since a product of two s-finite measures is s-finite and pushforwards preserve s-finiteness, every convolution of s-finite measures is s-finite. Hence every $`\theta_l`$, every $`\alpha_j`$ and $`\theta_{\ge0}`$ are s-finite.

(0c) *Constants.* The modulus is a multiplicative monoid homomorphism, so $`\mathrm{mod}(1)=1`$ ([place structure](../definitions/grh_place_2.md)); the [integral place](../definitions/grh_integral_place.md) structure gives $`\lambda(R)=1`$.

**Step 1 (factorization of the group measure).** By definition the [group measure](../definitions/grh_group_measure.md) is the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf M=\mathsf m_{0,\varrho+2}`$. By [the factorization of the stack measure](grh_stack_measure_zero_eq.md) with $`j=\varrho+2`$,

```math
\mathsf M=\alpha_{\varrho+2}*(\theta_{\varrho+1}*\cdots*\theta_0)=\alpha_{\varrho+2}*\theta_{\ge0},
```

since the upper measure at $`l=0`$ is the descending convolution of $`\varrho+2-0=\varrho+2`$ floor measures starting at floor $`0`$.

**Step 2 (Heisenberg mass of the box).** For every measure $`\mu`$ on $`G`$, $`\mu*\delta_1=\mathrm{mult}_*(\mu\otimes\delta_1)`$ is the pushforward of $`\mu`$ by $`x\mapsto x\cdot1=x`$, so $`\mu*\delta_1=\mu`$. Since $`\eta_\varrho=\eta_{\varrho+1}=\delta_1`$,

```math
\alpha_{\varrho+2}=(\alpha_\varrho*\eta_\varrho)*\eta_{\varrho+1}=\alpha_\varrho .
```

The unit $`a=1`$ lies in $`R`$ and satisfies $`\bar a=a`$, and $`j=\varrho\le\varrho`$. So [the ascending convolution of a congruence subgroup](grh_asc_conv_unitary_level.md) gives $`\alpha_\varrho(\Gamma_J(1))=\prod_{l<\varrho}\mathrm{mod}^{(l)}(1)`$. By the definition of the [floor modulus](../definitions/grh_floor_modulus.md), $`\mathrm{mod}^{(l)}(1)=\mathrm{mod}(1)^{k+1+2(\varrho-(l+1))}\mathrm{mod}(1)^{1/2}=1`$ by (0c), with $`k=|\kappa|`$. Using (0a),

```math
\alpha_{\varrho+2}(K)=\alpha_\varrho(\Gamma_J(1))=1 .
```

**Step 3 (unfolding).** *Claim.* $`\mathsf M(K)\le\alpha_{\varrho+2}(K)\,\theta_{\ge0}(E_{\varrho+2}(1))`$.

*Proof.* Put $`j=\varrho+2`$, $`\alpha=\alpha_j`$ and $`\theta=\theta_{\ge0}`$. By Step 1, (0a) and Tonelli's theorem for the s-finite measures $`\alpha`$ and $`\theta`$ (0b),

```math
\mathsf M(K)=(\alpha\otimes\theta)(\mathrm{mult}^{-1}K)=\int_G f(y)\,d\theta(y),\qquad f(y)=\alpha(\{x\in G:xy\in K\}).
```

The same computation with $`\theta`$ replaced by the Dirac measure $`\delta_s`$ gives $`(\alpha*\delta_s)(K)=\alpha(\{x:xs\in K\})`$ for every $`s\in G`$.

Let $`E'=\{y\in G:\exists\xi\in\mathcal N_{< j},\ \xi y\in K\}`$, a Borel set by (0a). Let $`y\in E'`$ and choose $`\xi\in\mathcal N_{< j}`$ with $`\xi y\in K`$. For $`x\in G`$ we have $`xy=(x\xi^{-1})(\xi y)`$; since $`K`$ is a subgroup containing $`\xi y`$ (0a), $`xy\in K`$ if and only if $`x\xi^{-1}\in K`$. As $`\xi^{-1}\in\mathcal N_{< j}`$, [the invariance lemma](grh_asc_conv_heisenberg_measure_invariant.md) gives $`\alpha*\delta_{\xi^{-1}}=\alpha`$, hence

```math
f(y)=\alpha(\{x:x\xi^{-1}\in K\})=(\alpha*\delta_{\xi^{-1}})(K)=\alpha(K).
```

Let $`y\notin E'`$. Then no $`x\in\mathcal N_{< j}`$ satisfies $`xy\in K`$, so $`\{x:xy\in K\}\subseteq G\setminus\mathcal N_{< j}`$, which is $`\alpha`$-null by [almost-everywhere membership](grh_ae_asc_conv_mem_unipotent_below.md) in $`\mathcal N_{< j}`$; thus $`f(y)=0`$. Hence $`f=\alpha(K)\mathbf 1_{E'}`$.

By [the inclusion lemma](grh_unipotent_below_le_unitri_group.md) (with $`l=j=\varrho+2`$), $`\mathcal N_{<\varrho+2}\subseteq Q_{\varrho+2}`$, so $`E'\subseteq\{y:\exists u\in Q_{\varrho+2},\ u(y\cdot1)\in K\}=E_{\varrho+2}(1)`$. Both sets are Borel, and monotonicity of the integral gives

```math
\mathsf M(K)=\alpha(K)\,\theta(E')\le\alpha(K)\,\theta(E_{\varrho+2}(1)). \qquad\square
```

**Step 4.** *Claim.* $`\zeta\le2`$.

*Proof.* The standard-level hypothesis gives $`\zeta^n\le1+2^{-n}`$ with $`n=\varrho+1\ge1`$, and $`1+2^{-n}\le\tfrac32`$. Suppose $`\zeta>2`$. If $`\zeta=\infty`$ then $`\zeta^n=\infty`$. Otherwise $`\zeta\ge1`$, so $`\zeta^n=\zeta\cdot\zeta^{n-1}\ge\zeta>2`$. In both cases $`\zeta^n>\tfrac32\ge1+2^{-n}`$, a contradiction. $`\square`$

**Step 5 (uniform floor bounds).** *Claim.* For every $`a\in\{0,\ldots,n-1\}`$ and every $`d\in G`$, $`\theta_a(E_{a+1}(d))\le\zeta`$.

*Proof.* (i) *Gauge.* By [the gauge of a standard level](grh_is_std_level_gauge.md) with depth $`\alpha=1`$ (which satisfies $`1\in R`$ and $`\bar1=1`$), $`F`$ has a [gauge](../definitions/grh_gauge.md) $`\Gamma`$ whose [size](../definitions/grh_size_2.md) sets are $`B_r=\{x\in A:1^rx\in R\}=R`$ for every $`r\in\mathbb N`$. Hence the [vectors of size](../definitions/grh_vecs_of_size.md) $`r`$ on a finite index set $`D`$ form $`B_r^D=R^D`$.

(ii) *Cone estimate.* Fix $`a`$ and let $`\mathcal Q=\mathcal Q_{a,m+1}=\{0,\ldots,m\}\sqcup\{i\in\{0,\ldots,\varrho-1\}:a\le i\}`$ be the [pair index set](../definitions/grh_floor_pairs.md) of the level $`F\in\mathcal L(\iota,T,m+1)`$ at floor $`a`$. Then $`|\mathcal Q|\ge m+1`$. Let $`H_0`$ be the hyperbolic Gram matrix on $`\mathcal Q\sqcup\varnothing\sqcup\mathcal Q`$ with empty middle block, $`D_0=\{0,1\}\sqcup\mathcal Q\sqcup\varnothing\sqcup\mathcal Q`$, and $`\delta_0=\delta_{H_0,0}`$ its [quadric measure](../definitions/grh_quadric_measure.md) at parameter $`0`$. By Step 4, $`\zeta_R(m)\le2`$. [The cone estimate](grh_quadric_measure_cone_le.md), applied with $`\mu=m`$, index set $`\mathcal Q`$ (so $`\mu+1\le|\mathcal Q|`$) and $`\beta=1\in A^\times`$, gives, using (0c),

```math
\delta_0\bigl(\{v\in A^{D_0}:v_l\in R\text{ for all }l\}\bigr)\le\zeta\,\mathrm{mod}(1)^{-(2|\mathcal Q|+1)}=\zeta .
```

By (i) the set on the left is $`B_{12}^{D_0}=B_{7+5}^{D_0}`$.

(iii) *Fibre bound.* [The fibre-bound lemma](grh_has_fibre_bound_floor_quadric_of_le.md), applied to the level $`F\in\mathcal L(\iota,T,m+1)`$ (so its index set at floor $`b=a\le\varrho`$ is exactly $`\mathcal Q`$ and its $`\delta_0`$ is the measure of (ii)), the gauge $`\Gamma`$, size $`j=7`$ and constant $`M=\zeta`$, shows by (ii) that the floor quadric measure $`\mathsf q_a`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`\zeta`$ for $`\Gamma`$ at floor $`a`$ and size $`7`$.

(iv) *Floor mass.* By [the floor-mass bound from a fibre bound](grh_floor_mass_le_one.md) with $`b=a\in\{0,\ldots,n-1\}`$ and $`M=\zeta`$, for every $`d\in G`$,

```math
\theta_a\bigl(\{\sigma\in G:\exists\xi\in Q_{a+1},\ \xi\sigma d\in K\}\bigr)\le\zeta\,\lambda(B_{11})^{|\iota|}=\zeta\,\lambda(R)^{|\iota|}=\zeta,
```

by (i) and (0c). The set on the left is $`E_{a+1}(d)`$. $`\square`$

**Step 6 (the upper measure).** By Step 5, the hypothesis of [the upper convolution mass bound](grh_upper_measure_is_near_le.md) holds with $`V=\zeta`$. Applied with $`l=0`$ and $`c=1`$, it gives

```math
\theta_{\ge0}(E_{n+1}(1))\le\zeta^{\max(n-0,0)}=\zeta^n .
```

Here $`n+1=\varrho+2`$, so $`E_{n+1}(1)=E_{\varrho+2}(1)`$.

**Step 7 (conclusion).** By Steps 3, 2 and 6 and the standard-level inequality $`\zeta_R(m)^n\le1+2^{-n}`$ ([standard level](../definitions/grh_is_std_level.md)),

```math
\mathsf M(B_{\mathrm{box}})\le\alpha_{\varrho+2}(K)\,\theta_{\ge0}(E_{\varrho+2}(1))\le1\cdot\zeta^n\le1+2^{-n},
```

where $`1+2^{-n}`$ is the real number viewed in $`[0,\infty]`$. $`\blacksquare`$

## Formalization

```lean
lemma groupMeasure_boxSet_le : F.groupMeasure F.boxSet ≤ .ofReal (1 + 2⁻¹ ^ 𝔰.n) :=
```
