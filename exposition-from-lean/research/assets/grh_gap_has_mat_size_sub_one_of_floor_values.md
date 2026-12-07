---
type: lemma
title: "Size bound for the difference of two nearby positions from floor values"
status: draft
source:
  kind: note
depends_on: [grh_mem_of_size_mono, grh_mem_unitri_group_of_mem_bessel_u, grh_unitri_group_mul_vec_dual, grh_head_entries_mem_of_size]
uses_definitions: [grh_place_2, grh_shape_n, grh_shape_form, grh_split_gram, grh_level_2, grh_bessel_u, grh_gauge, grh_is_head, grh_has_mat_size, grh_is_near, grh_weyl_elem, grh_floor_values, grh_e_star]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.hasMatSize_sub_one_of_floorValues"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "215-233"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$ with modulus $`\mathrm{mod}_A`$, additive character $`\psi`$ and constant $`c`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g`$, box $`B_{\mathrm{box}}`$ and positions $`C_{\mathrm{pos}}`$, and let $`\mathsf U\le G`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md). Let $`\Gamma`$ and $`S`$ be [gauges](../definitions/grh_gauge.md) for $`F`$, with size sets $`B^\Gamma_i`$ and $`B^S_i`$. Let $`j\le\varrho`$ and let $`p,q\colon\mathbb N\to A^\times`$ be [heads of length](../definitions/grh_is_head.md) $`j`$ for $`S`$. If $`j\ne0`$, assume that $`g^{-1}c\in B^\Gamma_1`$ for every $`c\in B^S_{10n}`$. Let $`x,y\in G`$ and assume:

1. there are $`u,v\in\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$, $`v(xy)\in B_{\mathrm{box}}`$, and such that $`g^{-1}\bigl(v(xy)-ux\bigr)`$ [has size](../definitions/grh_has_mat_size.md) $`2`$ for $`\Gamma`$ (as a matrix);
2. $`w_{T,j}(p)^{-1}x`$ and $`w_{T,j}(q)^{-1}(xy)`$ are [near](../definitions/grh_is_near.md) at $`j`$, where $`w_{T,j}`$ is the [Weyl element](../definitions/grh_weyl_elem.md);
3. for every $`a\in\{0,\ldots,\varrho-1\}`$ with $`j\le a`$ there is a unit $`c\in A^\times`$ with $`c\in\mathfrak g_a(x,xy)`$, the set of [floor values](../definitions/grh_floor_values.md), and $`c^{-1}\in B^\Gamma_1`$.

Then $`g^{-1}(y-1)`$ has size $`99n`$ for $`\Gamma`$.

## Proof

Put $`n=\varrho+1`$. Unqualified sizes refer to $`\Gamma`$, and we write $`B_i=B^\Gamma_i`$. We use the following consequences of the size axioms. Sizes are monotone in $`i`$ ([monotonicity](grh_mem_of_size_mono.md)). If $`X`$ and $`Z`$ have size $`i`$, then $`X\pm Z`$ has size $`i+1`$. If $`X`$ has size $`i`$ and $`Z`$ has size $`i'`$, then $`XZ`$ and $`Xv`$ (for $`v\in B_{i'}^I`$) have size $`i+i'+1`$, since each entry is a sum of $`|I|=r`$ products. For $`x\in G`$ we have $`x^{-1}=J_T^{-1}x^*J_T`$, and the entries of $`J_T^{\pm1}`$ lie in $`B_1`$. So if $`M(x)`$ has size $`i`$, then $`M(x^{-1})`$ has size $`i+4`$. By the gauge axioms, $`g\in B_1`$, $`\bar g=g`$, every element of $`B_{\mathrm{box}}`$ has size $`1`$ for $`\Gamma`$ (and for $`S`$), and $`\mathcal B_F\subseteq B_1^I`$. Recall that $`\mathsf U\subseteq Q_l`$ for every $`l`$ ([the Bessel unipotent subgroup lies in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$). Write $`(E_i)_{i\in I}`$ for the standard basis vectors and $`e^*_a`$ for the [indices of the last block](../definitions/grh_e_star.md).

**Claim (back substitution).** Let $`\nu\in\mathsf U`$, let $`r\in A^\times`$ with $`\bar r=r`$ and $`r\in B_1`$, and let $`c\in\mathbb N`$. Suppose that for every $`a<\varrho`$ there is $`w_a\in B_c^I`$ with $`w_a(e^*_b)=\delta_{ab}`$ for all $`b\le a`$ and $`r^{-1}(1-\nu)w_a\in B_c^I`$. Then $`r^{-1}(1-\nu^{-1})`$ has size $`c+4+(2c+8)\varrho`$.

*A row recursion.* Let $`X`$ be an $`I\times I`$ matrix and $`m\in I`$, and let $`d,c'\in\mathbb N`$. Suppose that $`X_{mk}\in B_d`$ for every $`k`$ outside the last block. Suppose also that for each $`a<\varrho`$ there is $`w_a\in B_{c'}^I`$ with $`w_a(e^*_b)=\delta_{ab}`$ for $`b\le a`$ and $`(Xw_a)_m\in B_d`$. Then the whole row $`m`$ of $`X`$ has size $`d+(c'+3)\varrho`$. Indeed, we show $`X_{m,e^*_a}\in B_{d+(c'+3)(\varrho-a)}`$ by descending induction on $`a`$. We have

```math
X_{m,e^*_a}=(Xw_a)_m-\sum_kX_{mk}\bigl(w_a(k)-\delta_{k,e^*_a}\bigr).
```

The terms with $`k=e^*_b`$, $`b\le a`$, vanish. Every other $`k`$ lies outside the last block or equals $`e^*_b`$ with $`b>a`$, so by hypothesis or induction $`X_{mk}\in B_{d+(c'+3)(\varrho-a-1)}`$. Also $`w_a(k)-\delta_{k,e^*_a}\in B_{c'+1}`$. Counting one step for each product, for the sum and for the difference gives the stated size.

*Proof of the claim.* Put $`Y=r^{-1}(1-\nu)`$ and $`X=r^{-1}(1-\nu^{-1})`$. Since $`\nu^{-1}=J_T^{-1}\nu^*J_T`$ and $`\bar r=r`$, we have $`X=J_T^{-1}Y^*J_T`$, so

```math
X_{ab}=\sum_{k,l}(J_T^{-1})_{ak}\,\overline{Y_{lk}}\,(J_T)_{lb}.
```

Let $`b`$ lie outside the last block. Then $`(J_T)_{lb}\ne0`$ only for $`l`$ in the middle block or $`l=e^*_{b'}`$. For such $`l`$ and every $`k`$ outside the last block, $`\mathrm{lev}(k)\le\varrho\le\mathrm{lev}(l)`$, so $`\nu_{lk}=\delta_{lk}`$ and $`Y_{lk}=0`$. The row recursion with $`d=c'=c`$ and the vectors $`w_a`$ shows that these rows of $`Y`$ have size $`c+(c+3)\varrho`$. Hence $`X_{ab}\in B_{c+(c+3)\varrho+4}`$ for every $`a`$ and every $`b`$ outside the last block.

Next, $`\nu\in Q_\varrho`$, and $`w_a`$ vanishes at $`e^*_{b'}`$ for $`b'< b\le a`$. So [the action](grh_unitri_group_mul_vec_dual.md) of $`Q_j`$ on the dual coordinates gives $`(\nu w_a)(e^*_b)=w_a(e^*_b)=\delta_{ab}`$ for $`b\le a`$. Moreover $`\nu w_a=w_a-r\cdot r^{-1}(1-\nu)w_a\in B_{c+2}^I`$ and $`X\nu w_a=-r^{-1}(1-\nu)w_a\in B_c^I`$. The row recursion for $`X`$, with $`d=c+(c+3)\varrho+4`$, $`c'=c+2`$ and the vectors $`\nu w_a`$, gives size $`c+4+(c+3)\varrho+(c+5)\varrho`$, as claimed.

**Main argument.** Take $`u,v`$ as in hypothesis 1 and put $`\nu=vu^{-1}\in\mathsf U`$. Since $`(1-\nu^{-1})vxy=vxy-uxy`$,

```math
g^{-1}(y-1)=(ux)^{-1}\Bigl[g^{-1}\bigl(v(xy)-ux\bigr)-g^{-1}(1-\nu^{-1})\,v(xy)\Bigr].
```

We verify the hypothesis of the claim for $`\nu`$, $`r=g`$ and $`c=6`$. Let $`a<\varrho`$.

*Case $`a< j`$.* Then $`j\ne0`$. Hypothesis 2 says that $`Q_j\,w_{T,j}(p)^{-1}x`$ meets $`B_{\mathrm{box}}`$, and $`u\in Q_j`$ with $`ux\in B_{\mathrm{box}}`$. So [the size bound for head entries](grh_head_entries_mem_of_size.md), for $`S`$ with $`K=B_{\mathrm{box}}`$, gives $`u_{i,e^*_a}\in B^S_{10n}`$ for all $`i`$. In the same way, with $`q`$ and $`xy`$, it gives $`v_{i,e^*_a}\in B^S_{10n}`$. By the assumption on $`S`$, $`g^{-1}u_{i,e^*_a}`$ and $`g^{-1}v_{i,e^*_a}`$ lie in $`B_1`$. Let $`w_a=uE_{e^*_a}`$. Its entries are $`g\cdot g^{-1}u_{i,e^*_a}\in B_2`$, and $`g^{-1}(1-\nu)w_a=g^{-1}(uE_{e^*_a}-vE_{e^*_a})\in B_2^I`$. Since $`u\in Q_j`$ and $`b\le a< j`$, the action of $`Q_j`$ on the dual coordinates gives $`w_a(e^*_b)=\delta_{ab}`$ for $`b\le a`$.

*Case $`j\le a`$.* Hypothesis 3 gives a unit $`c_a`$ with $`c_a^{-1}\in B_1`$ and $`c_a\in\mathfrak g_a(x,xy)`$. By the definition of the [floor values](../definitions/grh_floor_values.md), there is $`w\in A^I`$ with $`x^{-1}w\in\mathcal B_F`$, $`g^{-1}(x^{-1}w-(xy)^{-1}w)\in\mathcal B_F`$, $`w(e^*_b)=0`$ for $`b< a`$ and $`w(e^*_a)=c_a`$. Let $`w_a=c_a^{-1}uw`$. Since $`uw=(ux)(x^{-1}w)`$ has size $`3`$, $`w_a\in B_4^I`$. Also

```math
g^{-1}(1-\nu)uw=g^{-1}\bigl(ux-v(xy)\bigr)\,x^{-1}w+v(xy)\,g^{-1}\bigl(x^{-1}w-(xy)^{-1}w\bigr).
```

The two terms have sizes $`4`$ and $`3`$, so $`g^{-1}(1-\nu)w_a\in B_6^I`$. Since $`u\in Q_{a+1}`$, the action of $`Q_{a+1}`$ on the dual coordinates gives $`(uw)(e^*_b)=w(e^*_b)`$ for $`b\le a`$, hence $`w_a(e^*_b)=\delta_{ab}`$.

The claim therefore shows that $`g^{-1}(1-\nu^{-1})`$ has size $`10+20\varrho`$. Multiplying by $`v(xy)`$, of size $`1`$, gives size $`12+20\varrho`$. Subtracting from $`g^{-1}(v(xy)-ux)`$, of size $`2`$, gives size $`13+20\varrho`$. Finally, $`(ux)^{-1}`$ has size $`5`$, so $`g^{-1}(y-1)`$ has size $`19+20\varrho\le99n`$.

## Formalization

```lean
lemma hasMatSize_sub_one_of_floorValues {q} (S : Gauge F) (hj : j ≤ 𝔰.ϱ) (hp : S.IsHead j p) (hq :
  S.IsHead j q) (hS : j ≠ 0 → ∀ c ∈ S.ofSize (10 * 𝔰.n), F.g⁻¹ * c ∈ Γ.ofSize 1) : (∃ u ∈ T.besselU,
  ∃ v ∈ T.besselU, u * x ∈ F.boxSet ∧ v * (x * y) ∈ F.boxSet ∧ Γ.HasMatSize 2 (F.g⁻¹.1 • ((v *
  (x * y)).1.1 - (u * x).1.1))) → F.IsNear j ((weylElem j p)⁻¹ * x) → F.IsNear j ((weylElem j q)⁻¹ *
  (x * y)) → (∀ a, j ≤ a.1 → ∃ c : Aˣ, ↑c ∈ F.floorValues a x y ∧ ↑c⁻¹ ∈ Γ.ofSize 1) → Γ.HasMatSize
  (99 * 𝔰.n) (F.g⁻¹.1 • (y.1.1 - 1)) :=
```
