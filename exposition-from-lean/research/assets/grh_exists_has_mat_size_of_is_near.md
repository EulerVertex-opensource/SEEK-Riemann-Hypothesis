---
type: lemma
title: "A floor-group element making a near element and its Weyl translate small"
status: draft
source:
  kind: note
depends_on: [grh_exists_floor_group_mul_unipotent_below, grh_conj_mem_unipotent_below, grh_unipotent_below_le_unitri_group, grh_mem_unitri_group_of_mem_floor_group, grh_is_near_mul_iff, grh_weyl_elem_mul_left_comm, grh_head_entries_mem_of_size, grh_mem_of_size_mono, grh_sub_mem_of_size, grh_unitri_group_mul_vec_dual]
uses_definitions: [grh_place_2, grh_shape_n, grh_split_gram, grh_level_2, grh_gauge, grh_is_head, grh_is_near, grh_weyl_elem, grh_has_mat_size, grh_size_2, grh_floor_of, grh_fi_level, grh_e_star]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.exists_hasMatSize_of_isNear"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "203-209"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)). Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, and write $`G=U(J_T)`$ for its unitary group. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$, with size sets $`B_i`$ ($`i\in\mathbb N`$). For $`j\in\mathbb N`$ write $`H_j`$ for the subgroup of $`G`$ fixing every basis vector whose floor is less than $`j`$.

Let $`j\le\varrho`$, let $`p\colon\mathbb N\to A^\times`$ be a [head of length](../definitions/grh_is_head.md) $`j`$ for $`\Gamma`$, and let $`w_p=w_{T,j}(p)`$ be the [Weyl element](../definitions/grh_weyl_elem.md) of length $`j`$. Let $`g\in G`$. If $`g`$ is [near](../definitions/grh_is_near.md) at $`j`$ and $`w_p^{-1}g`$ is near at $`j`$, then there is $`\sigma\in H_j`$ such that the matrix $`\sigma g`$ [has size](../definitions/grh_has_mat_size.md) $`60n^2`$ and the matrix $`\sigma w_p^{-1}g`$ has size $`99n^2`$.

## Proof

Throughout, $`Q_j`$ denotes the subgroup of $`G`$ unitriangular on the first $`j`$ frame vectors (as in the definition of [nearness](../definitions/grh_is_near.md)), $`\mathcal N_{< j}`$ the block-unitriangular subgroup of the [factorization lemma](grh_exists_floor_group_mul_unipotent_below.md), and $`B_{\mathrm{box}}\subseteq G`$ the box of $`F`$. The group $`H_j`$ of the statement is the subgroup of the $`x\in G`$ with $`x_{uv}=\delta_{uv}`$ for every index $`v`$ of floor less than $`j`$; this is the group $`H_j`$ in the cited lemmas. All sizes refer to the size of $`\Gamma`$, whose sets are the $`B_i`$. The place structure supplies the trace-one element $`\tau`$ needed in the factorization lemma.

**Step 1 (choice of $`\sigma`$).** Since $`g`$ is near at $`j`$, there is $`\xi\in Q_j`$ with $`\xi g\in B_{\mathrm{box}}`$. By the [factorization](grh_exists_floor_group_mul_unipotent_below.md) $`Q_j=H_j\,\mathcal N_{< j}`$ (which applies since $`J_T`$ is Hermitian and invertible), there are $`\gamma\in H_j`$ and $`\nu\in\mathcal N_{< j}`$ with $`\xi=\gamma\nu`$. Put $`\sigma=\gamma\in H_j`$; this is the element claimed in the statement.

**Step 2 (the element $`s`$).** Put $`s=\sigma\nu\sigma^{-1}\in G`$. Since $`\sigma\in H_j`$ and $`\nu\in\mathcal N_{< j}`$, [conjugation](grh_conj_mem_unipotent_below.md) by $`H_j`$ preserves $`\mathcal N_{< j}`$, so $`s\in\mathcal N_{< j}`$. By the [inclusion](grh_unipotent_below_le_unitri_group.md) $`\mathcal N_{< j}\subseteq Q_j`$ (with $`l=j`$) also $`s\in Q_j`$. Moreover

```math
s(\sigma g)=\sigma\nu\sigma^{-1}\sigma g=\sigma\nu g=\xi g\in B_{\mathrm{box}}.
```

**Step 3 (the Weyl translate is still near).** By [the inclusion](grh_mem_unitri_group_of_mem_floor_group.md) $`H_j\subseteq Q_j`$, $`\sigma\in Q_j`$. Since $`w_p^{-1}g`$ is near at $`j`$, [invariance of nearness under left multiplication](grh_is_near_mul_iff.md) by $`Q_j`$ shows that $`\sigma(w_p^{-1}g)`$ is near at $`j`$. Since $`\sigma\in H_j`$, [the Weyl element commutes past](grh_weyl_elem_mul_left_comm.md) $`H_j`$ (with $`l=j`$), giving

```math
w_p^{-1}(\sigma g)=\sigma(w_p^{-1}g).
```

Hence $`w_p^{-1}(\sigma g)`$ is near at $`j`$: there is $`\eta\in Q_j`$ with $`\eta\,\bigl(w_p^{-1}(\sigma g)\bigr)\in B_{\mathrm{box}}`$.

**Step 4 (size bounds).** Put $`h=\sigma g\in G`$. By Steps 2 and 3 we have $`s\in\mathcal N_{< j}`$, $`s\in Q_j`$, $`sh\in B_{\mathrm{box}}`$, $`\eta\in Q_j`$ and $`\eta\,(w_p^{-1}h)\in B_{\mathrm{box}}`$. By the defining property of the [gauge](../definitions/grh_gauge.md), the matrix of every element of $`B_{\mathrm{box}}`$ has size $`1`$.

**Claim (size bounds from a head).** The matrix of $`h`$ has size $`60n^2`$ and the matrix of $`w_p^{-1}h`$ has size $`99n^2`$.

We first collect the size calculus used in the proof of the claim. Write $`I`$ for the basis index set, $`r=|I|`$, $`\mathrm{fl}`$ for the [floor](../definitions/grh_floor_of.md) and $`\mathrm{lev}`$ for the [level](../definitions/grh_fi_level.md) of a basis index, $`e^*_a`$ for the [index](../definitions/grh_e_star.md) of $`e^*_a`$, and $`\delta_{ik}`$ for the entries of the identity matrix. For $`i\in I`$ put $`L_j(i)=\mathrm{lev}(i)`$ if $`\mathrm{fl}(i)< j`$ and $`L_j(i)=\varrho`$ otherwise; then $`\mathcal N_{< j}`$ consists of the $`x\in G`$ with $`x_{ik}=\delta_{ik}`$ whenever $`L_j(k)\le L_j(i)`$.

- (S1) If $`\alpha\in B_i`$ and $`i\le i'`$, then $`\alpha\in B_{i'}`$ ([monotonicity](grh_mem_of_size_mono.md)). If $`\alpha,\beta\in B_i`$, then $`\alpha-\beta\in B_{i+1}`$ ([subtraction](grh_sub_mem_of_size.md)). The sets $`B_i`$ contain $`0,1`$ and are stable under negation and the involution (axioms of a [size](../definitions/grh_size_2.md)).
- (S2) Let $`(x_l)_{l\in I}`$ and $`(y_l)_{l\in I}`$ be families in $`A`$ with $`y_l\in B_{i'}`$ for all $`l`$ and $`x_l\in B_i`$ whenever $`y_l\ne0`$. Then $`\sum_lx_ly_l\in B_{i+i'+1}`$. Indeed, each term lies in $`B_{i+i'}`$ (it is $`0`$ if $`y_l=0`$, and a product of elements of $`B_i`$ and $`B_{i'}`$ otherwise), and a sum of $`r\le r+1`$ elements of $`B_{i+i'}`$ lies in $`B_{i+i'+1}`$. In particular, if $`X`$ has size $`i`$ and $`Y`$ has size $`i'`$, then $`XY`$ has size $`i+i'+1`$.

*Part (a): head entries.* All hypotheses of [the size bound for head entries](grh_head_entries_mem_of_size.md) hold with the size of $`\Gamma`$, $`K=B_{\mathrm{box}}`$, the element $`h`$ in place of $`g`$, and the elements $`s`$ and $`\eta`$: the elements of $`B_{\mathrm{box}}`$ have entries in $`B_1`$; $`j\le\varrho`$; $`\eta\in Q_j`$ with $`\eta(w_p^{-1}h)\in B_{\mathrm{box}}`$; $`s\in Q_j`$ with $`sh\in B_{\mathrm{box}}`$; $`J_T`$ is Hermitian and invertible; and $`p`$ is a head of length $`j`$ for $`\Gamma`$. Hence, for every $`a< j`$,

```math
p(a)\in B_{10n},\qquad p(a)^{-1}\in B_{10n},\qquad s_{i,e^*_a}\in B_{10n}\quad(i\in I).
```

*Part (b): a row recursion.* Let $`X`$ be an $`I\times I`$ matrix over $`A`$, let $`i\in I`$ and $`d,c'\in\mathbb N`$. Assume that $`X_{ik}\in B_d`$ for every $`k`$ with $`j\le\mathrm{fl}(k)`$ or $`\mathrm{lev}(k)\le\varrho`$. Assume also that for every $`a< j`$ there is $`f_a\in A^I`$ with all entries in $`B_{c'}`$, with $`f_a(e^*_b)=\delta_{ab}`$ for all $`b\le a`$, and with $`(Xf_a)_i\in B_d`$. We show by induction on $`t\in\mathbb N`$ that $`X_{ik}\in B_{d+(c'+3)t}`$ for every $`k`$ with $`j\le\mathrm{fl}(k)+t`$ or $`\mathrm{lev}(k)\le\varrho`$. For $`t=0`$ this is the first assumption. Let $`t\ge0`$ and let $`k`$ satisfy $`j\le\mathrm{fl}(k)+t+1`$ or $`\mathrm{lev}(k)\le\varrho`$. If $`j\le\mathrm{fl}(k)+t`$ or $`\mathrm{lev}(k)\le\varrho`$, the induction hypothesis and (S1) give the bound. Otherwise $`\mathrm{lev}(k)>\varrho`$, so $`k=e^*_b`$ for some $`b<\varrho`$, and $`\mathrm{fl}(k)=b`$ with $`j=b+t+1`$; in particular $`b< j`$. Put $`f=f_b`$. Then

```math
X_{ik}=(Xf)_i-\sum_{l\in I}X_{il}\bigl(f(l)-\delta_{lk}\bigr).
```

If $`f(l)-\delta_{lk}\ne0`$, then $`l\ne e^*_{b'}`$ for every $`b'\le b`$, since $`f(e^*_{b'})=\delta_{b'b}=\delta_{e^*_{b'},k}`$. Hence either $`\mathrm{lev}(l)\le\varrho`$, or $`l=e^*_{b'}`$ with $`b'>b`$, and then $`\mathrm{fl}(l)+t\ge b+1+t=j`$. In both cases $`X_{il}\in B_{d+(c'+3)t}`$ by the induction hypothesis. Moreover $`f(l)-\delta_{lk}\in B_{c'+1}`$ by (S1). By (S2) the sum lies in $`B_{d+(c'+3)t+c'+2}`$. Since $`(Xf)_i\in B_d`$, (S1) gives $`X_{ik}\in B_{d+(c'+3)(t+1)}`$. This completes the induction. Taking $`t=j`$, every $`k`$ qualifies, so the whole row $`i`$ of $`X`$ has size $`d+(c'+3)j`$.

*Part (c): the inverse of $`s`$.* Put $`c=10n+1`$, $`Y=1-s`$ and $`X=1-s^{-1}`$. For $`a< j`$ let $`\epsilon_a\in A^I`$ be the standard basis vector at $`e^*_a`$. Its entries are $`0`$ or $`1`$, and $`\epsilon_a(e^*_b)=\delta_{ab}`$ for $`b\le a`$. The vector $`Y\epsilon_a`$ is the column $`e^*_a`$ of $`1-s`$, with entries $`\delta_{i,e^*_a}-s_{i,e^*_a}\in B_c`$ by Part (a) and (S1).

Let $`k\in I`$ satisfy $`j\le\mathrm{fl}(k)`$ or $`\mathrm{lev}(k)\le\varrho`$, and let $`i'\in I`$ satisfy $`(J_T)_{i'k}\ne0`$. We show that row $`i'`$ of $`Y`$ has size $`c+(c+3)j`$. First, for every $`m'\in I`$ with $`j\le\mathrm{fl}(m')`$ or $`\mathrm{lev}(m')\le\varrho`$ we have $`L_j(m')\le\varrho`$: if $`\mathrm{fl}(m')\ge j`$ then $`L_j(m')=\varrho`$, and otherwise $`L_j(m')=\mathrm{lev}(m')\le\varrho`$. Next, $`L_j(i')\ge\varrho`$. By the block form of $`J_T`$, either $`i'`$ and $`k`$ both lie in the middle block, or $`\{i',k\}=\{e_a,e^*_a\}`$ for some $`a<\varrho`$. In the first case $`\mathrm{lev}(i')=\varrho`$, so $`L_j(i')=\varrho`$. In the second case $`\mathrm{fl}(i')=\mathrm{fl}(k)`$ and $`\mathrm{lev}(i')+\mathrm{lev}(k)=2\varrho`$. If $`\mathrm{fl}(i')\ge j`$, then $`L_j(i')=\varrho`$. Otherwise $`\mathrm{fl}(k)< j`$, so $`\mathrm{lev}(k)\le\varrho`$ and $`L_j(i')=\mathrm{lev}(i')=2\varrho-\mathrm{lev}(k)\ge\varrho`$. Hence $`L_j(m')\le L_j(i')`$, and $`s\in\mathcal N_{< j}`$ gives $`s_{i'm'}=\delta_{i'm'}`$, that is, $`Y_{i'm'}=0\in B_c`$. Part (b) for $`Y`$, row $`i'`$, $`d=c'=c`$ and the vectors $`\epsilon_a`$ shows that row $`i'`$ of $`Y`$ has size $`c+(c+3)j`$.

Since $`J_T`$ is invertible and $`s^{\mathrm H}J_Ts=J_T`$, we have $`s^{-1}=J_T^{-1}s^{\mathrm H}J_T`$, hence $`X=J_T^{-1}Y^{\mathrm H}J_T`$ and

```math
X_{ik}=\sum_{l\in I}(J_T^{-1})_{il}\sum_{i'\in I}\overline{Y_{i'l}}\,(J_T)_{i'k}.
```

For $`k`$ as above, the inner sum lies in $`B_{c+(c+3)j+2}`$ by (S2), since $`(J_T)_{i'k}\in B_1`$ and $`\overline{Y_{i'l}}\in B_{c+(c+3)j}`$ whenever $`(J_T)_{i'k}\ne0`$. Since $`(J_T^{-1})_{il}\in B_1`$, (S2) again gives $`X_{ik}\in B_{c+(c+3)j+4}`$ for every $`i`$.

Now let $`f_a=s\epsilon_a`$ for $`a< j`$, the column $`e^*_a`$ of $`s`$. Its entries lie in $`B_{10n}\subseteq B_c`$ by Part (a). For $`b\le a`$ we have $`b< j`$ and $`\epsilon_a(e^*_{b'})=0`$ for $`b'< b`$. Since $`s\in Q_j`$, [the action](grh_unitri_group_mul_vec_dual.md) of $`Q_j`$ on the dual coordinates gives $`f_a(e^*_b)=\epsilon_a(e^*_b)=\delta_{ab}`$. Moreover $`Xf_a=(1-s^{-1})s\epsilon_a=(s-1)\epsilon_a=-Y\epsilon_a`$, whose entries lie in $`B_c\subseteq B_{c+(c+3)j+4}`$ by (S1). Part (b) for $`X`$, any row $`i`$, $`d=c+4+(c+3)j`$, $`c'=c`$ and the vectors $`f_a`$ shows that $`X`$ has size $`c+4+(2c+6)j`$. Hence $`s^{-1}=1-X`$ has size $`c+5+(2c+6)j`$ by (S1).

*Part (d): conclusion.* Since $`h=s^{-1}(sh)`$ and $`sh\in B_{\mathrm{box}}`$ has size $`1`$, (S2) shows that $`h`$ has size $`c+7+(2c+6)j=10n+8+(20n+8)j`$. As $`j\le\varrho=n-1`$, this is at most $`10n+8+(20n+8)(n-1)=20n^2-2n\le60n^2`$. So $`h`$ has size $`60n^2`$ by (S1). By the definition of the [Weyl element](../definitions/grh_weyl_elem.md), $`w_p^{-1}`$ is given by the matrix $`M(\bar p)`$. Its column at $`e_a`$, for $`a< j`$, has the single nonzero entry $`\overline{p(a)}`$. Its column at $`e^*_a`$, for $`a< j`$, has the single nonzero entry $`\bigl(\overline{\overline{p(a)}}\bigr)^{-1}=p(a)^{-1}`$. Its other columns are those of the identity. By Part (a) and the stability of $`B_{10n}`$ under the involution, $`w_p^{-1}`$ has size $`10n`$. By (S2), $`w_p^{-1}h`$ has size $`10n+60n^2+1\le99n^2`$, using $`n\ge1`$. By (S1) it has size $`99n^2`$. This proves the claim.

By the claim, $`\sigma g=h`$ has size $`60n^2`$ and $`w_p^{-1}(\sigma g)`$ has size $`99n^2`$. By the identity of Step 3, $`w_p^{-1}(\sigma g)=\sigma(w_p^{-1}g)`$, so $`\sigma\,w_p^{-1}g`$ has size $`99n^2`$. Together with $`\sigma\in H_j`$ from Step 1 this proves the statement.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L203-L209)

```lean
lemma exists_hasMatSize_of_isNear (hj : j ≤ 𝔰.ϱ) (hp : Γ.IsHead j p) : F.IsNear j g →
  F.IsNear j ((weylElem j p)⁻¹ * g) → ∃ σ ∈ GT j, Γ.HasMatSize (60 * 𝔰.n ^ 2) (σ * g).1.1 ∧
  Γ.HasMatSize (99 * 𝔰.n ^ 2) (σ * ((weylElem j p)⁻¹ * g)).1.1 :=
```
