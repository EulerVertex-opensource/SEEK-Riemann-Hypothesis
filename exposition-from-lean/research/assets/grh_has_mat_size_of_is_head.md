---
type: lemma
title: "Size bounds for an element and its Weyl translate from a head and two near-box conditions"
status: draft
source:
  kind: note
depends_on: [grh_head_entries_mem_of_size, grh_mem_of_size_mono, grh_sub_mem_of_size, grh_unitri_group_mul_vec_dual]
uses_definitions: [grh_size_2, grh_has_mat_size, grh_is_head, grh_weyl_elem, grh_split_gram, grh_bessel_index, grh_shape_n, grh_floor_of, grh_fi_level, grh_e_star, grh_shape_r]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Size.hasMatSize_of_isHead"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "168-174"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$; put $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)). Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md) on the [basis index set](../definitions/grh_bessel_index.md) $`I`$, and let $`G=U(J_T)=\{x\in\mathrm{GL}_I(A):x^*J_Tx=J_T\}`$, where $`x^*`$ is the conjugate transpose. Write $`\mathrm{fl}`$ for the [floor](../definitions/grh_floor_of.md) and $`\mathrm{lev}`$ for the [level](../definitions/grh_fi_level.md) of a basis index, and $`\delta_{uv}`$ for the entries of the identity matrix. For $`j\in\mathbb N`$ let $`L_j(u)=\mathrm{lev}(u)`$ if $`\mathrm{fl}(u)< j`$ and $`L_j(u)=\varrho`$ otherwise, and define the subgroups

```math
\begin{aligned}
Q_j&=\{x\in G\mid x_{uv}=\delta_{uv}\text{ whenever }\mathrm{lev}(v)\le\mathrm{lev}(u)\text{ and }(\max\{\mathrm{fl}(v),\mathrm{lev}(v)\}< j\text{ or }\varrho+1< j)\},\\
\mathcal N_{< j}&=\{x\in G\mid x_{uv}=\delta_{uv}\text{ whenever }L_j(v)\le L_j(u)\}.
\end{aligned}
```

Fix $`j\in\mathbb N`$, $`s,g\in G`$, a function $`p\colon\mathbb N\to A^\times`$, a [size](../definitions/grh_size_2.md) $`S`$ for $`T`$ with size sets $`B_i`$ ($`i\in\mathbb N`$), and a subset $`K\subseteq G`$. Let $`w_p=w_{T,j}(p)\in G`$ be the [Weyl element](../definitions/grh_weyl_elem.md) of length $`j`$. Assume:

1. the matrix of every $`x\in K`$ [has size](../definitions/grh_has_mat_size.md) $`1`$ with respect to $`S`$;
2. $`j\le\varrho`$;
3. there is $`\eta\in Q_j`$ with $`\eta\,(w_p^{-1}g)\in K`$;
4. $`s\in Q_j`$ and $`sg\in K`$;
5. $`J_T`$ is Hermitian and invertible;
6. $`p`$ is a [head of length](../definitions/grh_is_head.md) $`j`$ for $`S`$;
7. $`s\in\mathcal N_{< j}`$.

Then the matrix of $`g`$ has size $`60n^2`$ and the matrix of $`w_p^{-1}g`$ has size $`99n^2`$ with respect to $`S`$.

## Proof

Throughout, $`B_i`$ ($`i\in\mathbb N`$) are the size sets of $`S`$, $`r=|I|`$ is the [rank](../definitions/grh_shape_r.md) of the shape, and $`e^*_a`$ is the [index](../definitions/grh_e_star.md) of $`e^*_a`$ in the last block of $`I`$; similarly $`e_a`$ is the index $`a`$ in the first block. Recall that $`\mathrm{fl}(e_a)=\mathrm{fl}(e^*_a)=a`$, $`\mathrm{lev}(e_a)=a`$, $`\mathrm{lev}(e^*_a)=2\varrho-a>\varrho`$ for $`a<\varrho`$, and every middle index $`m`$ has $`\mathrm{lev}(m)=\varrho`$ and $`\mathrm{fl}(m)\in\{\varrho,\varrho+1\}`$. In particular every $`k\in I`$ with $`\mathrm{lev}(k)>\varrho`$ is of the form $`e^*_b`$ with $`b<\varrho`$ and $`\mathrm{fl}(k)=b`$. Call an index $`k\in I`$ *admissible* if $`j\le\mathrm{fl}(k)`$ or $`\mathrm{lev}(k)\le\varrho`$.

**Claim 1 (size calculus).**

- (S1) If $`\alpha\in B_i`$ and $`i\le i'`$, then $`\alpha\in B_{i'}`$ ([monotonicity](grh_mem_of_size_mono.md)). If $`\alpha,\beta\in B_i`$, then $`\alpha-\beta\in B_{i+1}`$ ([subtraction](grh_sub_mem_of_size.md)). Each $`B_i`$ contains $`0`$ and $`1`$ and is stable under negation and the involution (axioms of a [size](../definitions/grh_size_2.md)).
- (S2) Let $`(x_l)_{l\in I}`$ and $`(y_l)_{l\in I}`$ be families in $`A`$ with $`y_l\in B_{i'}`$ for all $`l`$, and $`x_l\in B_i`$ whenever $`y_l\ne0`$. Then $`\sum_lx_ly_l\in B_{i+i'+1}`$. In particular, if the $`I\times I`$ matrices $`X`$ and $`Z`$ have size $`i`$ and $`i'`$, then $`XZ`$ has size $`i+i'+1`$.

*Proof.* (S1) is the cited lemmas and the axioms. For (S2), each term $`x_ly_l`$ lies in $`B_{i+i'}`$: if $`y_l=0`$ it is $`0\in B_{i+i'}`$, and otherwise it is a product of an element of $`B_i`$ and an element of $`B_{i'}`$, which lies in $`B_{i+i'}`$ by the product axiom. The sum has $`r\le r+1`$ terms, so it lies in $`B_{i+i'+1}`$ by the sum axiom. For matrices apply this to $`(XZ)_{ik}=\sum_lX_{il}Z_{lk}`$ with $`x_l=X_{il}`$, $`y_l=Z_{lk}`$. $`\square`$

**Claim 2 (head entries).** For every $`a< j`$,

```math
p(a)\in B_{10n},\qquad p(a)^{-1}\in B_{10n},\qquad s_{i,e^*_a}\in B_{10n}\quad(i\in I).
```

*Proof.* All hypotheses of [the size bound for head entries](grh_head_entries_mem_of_size.md) hold with the same $`j,s,g,p,S,K`$ and the given $`a`$: every entry of every $`x\in K`$ lies in $`B_1`$ (hypothesis 1); $`j\le\varrho`$ (hypothesis 2); $`\eta\in Q_j`$ with $`\eta(w_p^{-1}g)\in K`$ (hypothesis 3); $`s\in Q_j`$ with $`sg\in K`$ (hypothesis 4); $`J_T`$ is Hermitian and invertible (hypothesis 5); $`p`$ is a head of length $`j`$ (hypothesis 6); and $`a< j`$ (so $`a<\varrho`$ and $`a`$ is a pair index). Its conclusion, with $`10(\varrho+1)=10n`$, is the claim. $`\square`$

**Claim 3 (row recursion).** Let $`X`$ be an $`I\times I`$ matrix over $`A`$, let $`i\in I`$ and $`d,c'\in\mathbb N`$. Assume (i) $`X_{ik}\in B_d`$ for every admissible $`k`$, and (ii) for every $`a< j`$ there is $`f_a\in A^I`$ with all entries in $`B_{c'}`$, with $`f_a(e^*_b)=\delta_{ab}`$ for all $`b\le a`$, and with $`(Xf_a)_i\in B_d`$. Then the whole row $`i`$ of $`X`$ has size $`d+(c'+3)j`$.

*Proof.* We show by induction on $`t\in\mathbb N`$: $`X_{ik}\in B_{d+(c'+3)t}`$ for every $`k`$ with $`j\le\mathrm{fl}(k)+t`$ or $`\mathrm{lev}(k)\le\varrho`$. For $`t=0`$ this is (i). Let $`t\ge0`$ and let $`k`$ satisfy $`j\le\mathrm{fl}(k)+t+1`$ or $`\mathrm{lev}(k)\le\varrho`$. If $`j\le\mathrm{fl}(k)+t`$ or $`\mathrm{lev}(k)\le\varrho`$, the induction hypothesis and (S1) give the bound. Otherwise $`\mathrm{lev}(k)>\varrho`$, so $`k=e^*_b`$ with $`b<\varrho`$ and $`\mathrm{fl}(k)=b`$, and $`b+t< j\le b+t+1`$, so $`j=b+t+1`$ and $`b< j`$. Put $`f=f_b`$. Since $`\sum_lX_{il}\delta_{lk}=X_{ik}`$,

```math
X_{ik}=(Xf)_i-\sum_{l\in I}X_{il}\bigl(f(l)-\delta_{lk}\bigr).
```

If $`f(l)-\delta_{lk}\ne0`$, then $`l\ne e^*_{b'}`$ for every $`b'\le b`$, because $`f(e^*_{b'})=\delta_{b'b}=\delta_{e^*_{b'},k}`$. Hence either $`\mathrm{lev}(l)\le\varrho`$, or $`\mathrm{lev}(l)>\varrho`$ and $`l=e^*_{b'}`$ with $`b'>b`$, in which case $`\mathrm{fl}(l)+t=b'+t\ge b+1+t=j`$. In both cases $`X_{il}\in B_{d+(c'+3)t}`$ by the induction hypothesis. For every $`l`$, $`f(l)-\delta_{lk}\in B_{c'+1}`$ by (S1), as $`f(l)\in B_{c'}`$ and $`\delta_{lk}\in\{0,1\}\subseteq B_{c'}`$. By (S2) the sum lies in $`B_{d+(c'+3)t+c'+2}`$. Since $`(Xf)_i\in B_d\subseteq B_{d+(c'+3)t+c'+2}`$, (S1) gives $`X_{ik}\in B_{d+(c'+3)t+c'+3}=B_{d+(c'+3)(t+1)}`$. This completes the induction. For $`t=j`$ every $`k\in I`$ satisfies $`j\le\mathrm{fl}(k)+j`$, which proves the claim. $`\square`$

**Claim 4 (the inverse of $`s`$).** Put $`c=10n+1`$. Then $`s^{-1}`$ has size $`c+5+(2c+6)j`$.

*Proof.* Put $`Y=1-s`$ and $`X=1-s^{-1}`$. For $`a< j`$ let $`\epsilon_a\in A^I`$ be the standard basis vector at $`e^*_a`$. Its entries are $`0`$ or $`1`$, so they lie in $`B_c`$, and $`\epsilon_a(e^*_b)=\delta_{ab}`$ for all $`b`$. The vector $`Y\epsilon_a`$ is the column $`e^*_a`$ of $`1-s`$, with entries $`\delta_{i,e^*_a}-s_{i,e^*_a}\in B_{10n+1}=B_c`$ by Claim 2 and (S1).

*Step 4a: rows of $`Y`$ met by admissible columns of $`J_T`$.* Let $`k`$ be admissible and let $`i'\in I`$ with $`(J_T)_{i'k}\ne0`$. We show that row $`i'`$ of $`Y`$ has size $`c+(c+3)j`$. First, $`L_j(m')\le\varrho`$ for every admissible $`m'`$: if $`\mathrm{fl}(m')\ge j`$ then $`L_j(m')=\varrho`$, and otherwise $`L_j(m')=\mathrm{lev}(m')\le\varrho`$. Next, $`L_j(i')\ge\varrho`$. By the block form of the [split Gram matrix](../definitions/grh_split_gram.md), $`(J_T)_{i'k}\ne0`$ forces either that $`i'`$ and $`k`$ both lie in the middle block, or that $`\{i',k\}=\{e_a,e^*_a\}`$ for some $`a<\varrho`$. In the first case $`\mathrm{lev}(i')=\varrho`$, so $`L_j(i')=\varrho`$ whatever the floor. In the second case $`\mathrm{fl}(i')=\mathrm{fl}(k)=a`$ and $`\mathrm{lev}(i')+\mathrm{lev}(k)=2\varrho`$. If $`a\ge j`$, then $`L_j(i')=\varrho`$. If $`a< j`$, then $`k`$ is admissible only through $`\mathrm{lev}(k)\le\varrho`$, so $`L_j(i')=\mathrm{lev}(i')=2\varrho-\mathrm{lev}(k)\ge\varrho`$. Hence $`L_j(m')\le L_j(i')`$ for every admissible $`m'`$, and $`s\in\mathcal N_{< j}`$ (hypothesis 7) gives $`s_{i'm'}=\delta_{i'm'}`$, i.e. $`Y_{i'm'}=0\in B_c`$. Also $`(Y\epsilon_a)_{i'}\in B_c`$ for $`a< j`$. Claim 3 for $`Y`$, row $`i'`$, $`d=c'=c`$ and $`f_a=\epsilon_a`$ shows that row $`i'`$ of $`Y`$ has size $`c+(c+3)j`$.

*Step 4b: admissible columns of $`X`$.* Since $`s\in G`$ we have $`s^{\mathrm H}J_Ts=J_T`$, and since $`J_T`$ is invertible (hypothesis 5), $`s^{-1}=J_T^{-1}s^{\mathrm H}J_T`$. Hence $`X=J_T^{-1}(1-s)^{\mathrm H}J_T=J_T^{-1}Y^{\mathrm H}J_T`$, that is,

```math
X_{ik}=\sum_{l\in I}(J_T^{-1})_{il}\sum_{i'\in I}\overline{Y_{i'l}}\,(J_T)_{i'k}.
```

Let $`k`$ be admissible. In the inner sum, $`(J_T)_{i'k}\in B_1`$ for all $`i'`$ (size axiom), and whenever $`(J_T)_{i'k}\ne0`$ we have $`\overline{Y_{i'l}}\in B_{c+(c+3)j}`$ by Step 4a and stability under the involution. By (S2) the inner sum lies in $`B_{c+(c+3)j+2}`$ for every $`l`$. Since $`(J_T^{-1})_{il}\in B_1`$ for all $`l`$ (size axiom), (S2) gives $`X_{ik}\in B_{c+(c+3)j+4}`$ for every $`i\in I`$ and every admissible $`k`$.

*Step 4c: all of $`X`$.* For $`a< j`$ let $`f_a=s\epsilon_a`$, the column $`e^*_a`$ of $`s`$. Its entries lie in $`B_{10n}\subseteq B_c`$ by Claim 2 and (S1). Let $`b\le a`$. Then $`b< j`$, and $`\epsilon_a(e^*_{b'})=0`$ for every $`b'< b`$ (since $`b'< b\le a`$). As $`s\in Q_j`$ (hypothesis 4), [the action](grh_unitri_group_mul_vec_dual.md) of $`Q_j`$ on dual coordinates gives $`f_a(e^*_b)=(s\epsilon_a)(e^*_b)=\epsilon_a(e^*_b)=\delta_{ab}`$. Moreover

```math
Xf_a=(1-s^{-1})s\epsilon_a=(s-1)\epsilon_a=-Y\epsilon_a,
```

whose entries lie in $`B_c\subseteq B_{c+4+(c+3)j}`$ by stability under negation and (S1). Claim 3 for $`X`$, any row $`i`$, $`d=c+4+(c+3)j`$ (hypothesis (i) is Step 4b), $`c'=c`$ and the vectors $`f_a`$ shows that $`X`$ has size $`c+4+(c+3)j+(c+3)j=c+4+(2c+6)j`$. Finally $`s^{-1}=1-X`$, whose entries $`\delta_{ik}-X_{ik}`$ lie in $`B_{c+5+(2c+6)j}`$ by (S1). $`\square`$

**Claim 5 (size of $`w_p^{-1}`$).** The matrix of $`w_p^{-1}`$ has size $`10n`$.

*Proof.* By the definition of the [Weyl element](../definitions/grh_weyl_elem.md), $`w_p^{-1}`$ is given by the matrix $`M(\bar p)`$, $`\bar p(a)=\overline{p(a)}`$. For $`a< j`$ its column at $`e_a`$ has the single nonzero entry $`\overline{p(a)}`$, and its column at $`e^*_a`$ has the single nonzero entry $`\bigl(\overline{\overline{p(a)}}\bigr)^{-1}=p(a)^{-1}`$. Its other columns are those of the identity matrix. So every entry is $`0`$, $`1`$, $`\overline{p(a)}`$ or $`p(a)^{-1}`$ with $`a< j`$; these lie in $`B_{10n}`$ by the axioms, Claim 2 and stability under the involution. $`\square`$

**Conclusion.** Since $`g=s^{-1}(sg)`$ and $`sg\in K`$ has size $`1`$ (hypotheses 4 and 1), Claim 4 and (S2) show that $`g`$ has size $`c+5+(2c+6)j+1+1=10n+8+(20n+8)j`$. As $`j\le\varrho=n-1`$ (hypothesis 2), this is at most $`10n+8+(20n+8)(n-1)=20n^2-2n\le60n^2`$, so $`g`$ has size $`60n^2`$ by (S1). By Claim 5 and (S2), $`w_p^{-1}g`$ has size $`10n+60n^2+1`$, and $`10n+60n^2+1\le99n^2`$ because $`n\ge1`$ gives $`10n+1\le11n^2\le39n^2`$. By (S1), $`w_p^{-1}g`$ has size $`99n^2`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L168-L174)

```lean
variable {K : Set (U _)} (o : ∀ ⦃x⦄, x ∈ K → S.HasMatSize 1 x.1.1) (hj : j ≤ 𝔰.ϱ)
  (h' : ∃ η ∈ unitriGroup j, η * ((weylElem j p)⁻¹ * g) ∈ K) (h : s ∈ unitriGroup j ∧ s * g ∈ K)
include o hj h' h

/-- Let K consist of elements of size 1, j ≤ ϱ, s ∈ 𝒩_{<j}, sg ∈ K, and let Q_j w_p⁻¹g meet K.
If p is a head, then g has size 60(ϱ+1)² and w_p⁻¹g has size 99(ϱ+1)². -/
lemma hasMatSize_of_isHead [IsHermUnit T.splitGram]
    (hp : S.IsHead j p) (hν : s ∈ unipotentBelow j) :
  S.HasMatSize (60 * 𝔰.n ^ 2) g.1.1 ∧ S.HasMatSize (99 * 𝔰.n ^ 2) ((weylElem j p)⁻¹ * g).1.1 :=
```
