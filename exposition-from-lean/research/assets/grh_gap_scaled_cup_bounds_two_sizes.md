---
type: lemma
title: "Scaled cup bounds for windows of two sizes"
status: draft
source:
  kind: note
depends_on: [grh_scaled_cup_bounds_of_cut_windows]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_different_exp, grh_pairing_side, grh_lift_pairing, grh_cup_bounds, grh_is_in_jump_window, grh_kummer_chart_is_unramified, grh_letter_frob, grh_step_back]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_two_sizes"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "273-286"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, with [letters](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$, ramification number $`e_k`$ (the natural number $`e`$ of its chart) and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with jump sets $`U_i,U'_i\subseteq\mathbb Z`$ at the letters $`i`$, class sets $`C_S,C_{S'}`$ and class maps $`\alpha_S,\alpha_{S'}`$, and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of the Galois lattices of $`S`$ and $`S'`$. For $`H\in\mathbb N`$, $`c\in C_S`$ and $`c'\in C_{S'}`$, say that the scaled cup bound $`(H,c,c')`$ holds for $`P`$ if for every topology on $`\Gamma`$ making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_S(c)`$ and $`p^H\alpha_{S'}(c')`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md).

Let $`\eta,V,W,b,G\in\mathbb N`$, let $`T`$ be a decidable property of letters, let $`\varepsilon`$ assign a sign $`\varepsilon_i\in\{\pm1\}`$ to each letter, and put $`\beta_i=b`$ if $`T(i)`$ holds and $`\beta_i=G`$ otherwise. Assume $`V+4\eta\le W`$, $`1\le\eta`$, and that for every letter $`i`$ the set $`U_i`$ [lies in the jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,-\varepsilon_i,\beta_i,V)`$ and $`U'_i`$ lies in the jump window $`(\eta,\varepsilon_i,\beta_i,V)`$. Let $`K\in\mathbb N`$ and assume moreover that $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md), $`p\ge7`$, $`5W\le G\le b`$, $`b< Kp^2`$, $`2G< Kp`$ and $`W\le K`$. Then the scaled cup bound $`\bigl(10^4K(\lfloor\log_p(2b)\rfloor+1),c,c'\bigr)`$ holds for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$.

## Proof

We apply [scaled cup bounds from cut letters and jump windows](grh_scaled_cup_bounds_of_cut_windows.md) with suitably chosen parameters, and check its twelve hypotheses one by one. Subtraction of natural numbers is truncated at $`0`$ throughout, as in that lemma.

**Notation and elementary facts.** Write $`F`$ for the [Frobenius permutation](../definitions/grh_letter_frob.md) $`i\mapsto i^p`$ of the letters and $`i_a=i^{p^{-a}}=(F^a)^{-1}(i)`$ for the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$. Then $`i_0=i`$ and $`F(i_{a+1})=F\bigl((F^{a+1})^{-1}(i)\bigr)=(F^a)^{-1}(i)=i_a`$ for all $`a\in\mathbb N`$. Put $`L=\lfloor\log_p(2b)\rfloor`$ and $`q=\lfloor b/p\rfloor`$, so $`pq\le b< p(q+1)`$.

Since $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md), $`e_k=1`$ and $`\delta_k=0`$. From the hypotheses: $`p\ge7`$; $`W\ge V+4\eta\ge4`$; $`G\ge5W\ge20`$; $`K\ge W\ge4`$; $`b\ge G\ge20`$. Moreover:

- (E1) $`7q\le pq\le b`$.
- (E2) $`q< Kp`$: otherwise $`b\ge pq\ge Kp^2`$, contradicting $`b< Kp^2`$.
- (E3) $`G\le\beta_i\le b`$ for every letter $`i`$, since $`\beta_i\in\{b,G\}`$ and $`G\le b`$.
- (E4) $`\beta_i+V>\eta`$ for every letter $`i`$, since $`\beta_i\ge G\ge5W\ge5(V+4\eta)>\eta`$. Thus $`\beta_i+V\le\eta`$ fails for every letter $`i`$.

**Parameters.** Define, for each letter $`i`$,

```math
s_i=\begin{cases}q-7K&\text{if }T(F(i)),\\0&\text{otherwise,}\end{cases}\qquad \mathrm{cut}(i)\iff s_i<\beta_i .
```

Apply the lemma with the given $`\eta,V,W,b,\varepsilon,\beta`$, this $`s`$ and $`\mathrm{cut}`$, and with

```math
n=K,\quad J=1,\quad s_0=q+12K,\quad G'=G+W\ (\text{in place of the lemma's }G),\quad X=(2+L)K,\quad \kappa=24X+1,\quad H=10^4K(L+1).
```

Facts about $`s`$ and $`\mathrm{cut}`$:

- (S1) $`s_i\le q`$ for all $`i`$, and if $`T(F(i))`$ then $`q\le s_i+7K`$.
- (S2) If $`T(F(i))`$ fails, or $`T(i)`$ holds, then $`\mathrm{cut}(i)`$. Indeed, in the first case $`s_i=0< G\le\beta_i`$. In the second case $`\beta_i=b`$ and $`s_i\le q< b`$, because $`b>0`$ and $`pq\le b`$ with $`p\ge2`$.
- (S3) For every letter $`i`$, $`\mathrm{cut}(i_1)`$ or $`\mathrm{cut}(i_2)`$. Suppose $`\mathrm{cut}(i_1)`$ fails. By (S2), $`T(F(i_1))=T(i)`$ holds and $`T(i_1)`$ fails. Since $`F(i_2)=i_1`$, $`T(F(i_2))`$ fails, so $`\mathrm{cut}(i_2)`$ by (S2).
- (S4) If $`\mathrm{cut}(i_1)`$ fails, then $`T(i)`$ holds, $`T(i_1)`$ fails (as in (S3)), so $`\beta_i=b`$, $`\beta_{i_1}=G`$, $`s_{i_2}=0`$, and $`s_{i_1}\ge\beta_{i_1}=G>0`$. Since $`s_{i_1}>0`$, the truncation is inactive: $`s_{i_1}=q-7K`$ with $`q-7K\ge G`$, that is, $`q\ge G+7K`$.

**Hypotheses 1 and 2.** $`V+4\eta\le W`$ and $`1\le\eta`$ are assumed, and the jump window conditions are exactly the assumed ones (same $`\eta,V,\varepsilon,\beta`$).

**Hypothesis 3.** With $`\delta_k=0`$ and $`J=1`$: $`(J+1+\delta_k+L)n+\delta_kG'=(2+L)K=X`$, and $`12(J+1)X=24X<24X+1=\kappa`$.

**Hypothesis 4.** $`e_k\cdot2b=2b<2Kp^2\le(2+L)Kp^2=p^{J+1}X`$, and $`8e_k=8<49\le p^2=p^{J+1}`$.

**Hypothesis 5.** $`W\le K=n`$ and $`W\le G+W=G'`$. For a letter $`i`$: by (E3), (S1), (E1) and $`5W\le G\le b`$ we have $`35(s_i+W)\le35q+35W\le5b+7b<35b`$. Hence $`\beta_i+s_i+W\le b+b=2b`$.

**Hypothesis 6.** From $`2G< Kp`$ and $`W\le K`$, $`2(G+W)< Kp+2K\le2(p-1)K`$. The last step is $`4K\le pK`$, true as $`p\ge4`$. So $`G'\le(p-1)n`$.

**Hypothesis 7.** Let $`\mathrm{cut}(i)`$. If $`T(F(i))`$ fails, then $`s_i=0`$ and $`\beta_{F(i)}=G`$, so $`\beta_{F^t(i)}+W\le G+W=G'`$ for the only $`t\in[1,J]=\{1\}`$. This is the first alternative. If $`T(F(i))`$ holds, we use the second alternative. Here $`s_i<\beta_i`$ is $`\mathrm{cut}(i)`$, $`k`$ is unramified, and $`p\ge7\ge5`$. By (S1), $`s_0=q+12K\le s_i+19K\le s_i+48K\le s_i+\kappa`$, since $`\kappa=24(2+L)K+1\ge48K`$.

**Hypothesis 8.** We have $`p\ge5`$, and must show $`\beta_i+W\le(p-3)s_0`$. Since $`\beta_i+W\le b+K`$ and $`b\le pq+p-1`$, it suffices to show $`pq+p-1+K\le(p-3)(q+12K)=pq-3q+12(p-3)K`$, that is, $`p-1+K+3q\le12(p-3)K`$. By (E2), $`3q\le3Kp-3`$, and $`p-1\le pK`$ as $`K\ge1`$. So the left side is less than $`4pK+K`$. Finally $`12(p-3)K-(4pK+K)=K(8p-37)>0`$ for $`p\ge5`$.

**Hypothesis 9.** Let $`i`$ be a letter. If $`T(F(i))`$ holds and $`q\ge7K`$, then $`s_i+W=q-7K+W\le q-6K< Kp`$ by (E2) and $`W\le K`$. Otherwise $`s_i=0`$ and $`s_i+W\le K\le pK`$.

**Hypothesis 10.** $`51\kappa=1224(2+L)K+51\le2448(L+1)K+51`$. Since $`K\ge4`$, $`51<52\le13K\le13(L+1)K`$. Hence $`51\kappa\le2461(L+1)K\le10^4K(L+1)=H`$.

**Hypothesis 11.** By (S3), for every letter $`i`$ some $`l\in\{1,2\}\subseteq(0,2J+1]=(0,3]`$ has $`\mathrm{cut}(i_l)`$.

**Hypothesis 12.** Let $`i`$ be a letter and $`l\in\mathbb N`$ with $`\mathrm{cut}(i_l)`$, and with $`\mathrm{cut}(i_a)`$ failing for $`0< a< l`$. Take $`t=0`$, so $`i_t=i`$. By (E4), the clause "$`\beta_{i_a}+V\le\eta`$" is always false. We distinguish cases on $`l`$.

- $`l=0`$: alternative (a) is vacuous, since there is no $`a<0`$.
- $`l=1`$: alternative (a) asks only, for $`a=0`$, that $`\varepsilon_{i_0}=\varepsilon_{i}`$. This holds trivially.
- $`l\ge3`$: then $`a=1`$ and $`a=2`$ both lie in $`(0,l)`$, so $`\mathrm{cut}(i_1)`$ and $`\mathrm{cut}(i_2)`$ both fail. This contradicts (S3), so this case does not occur.
- $`l=2`$: then $`\mathrm{cut}(i_1)`$ fails, so (S4) applies. If $`\varepsilon_{i_1}=\varepsilon_i`$, alternative (a) holds: for $`a=0`$ trivially, and for $`a=1`$ by assumption. Otherwise $`\varepsilon_{i_1}\ne\varepsilon_i`$, and we verify alternative (b) with $`t=0`$, $`J=1`$ and $`G'`$ in place of $`G`$:
  - $`k`$ is unramified and $`p\ge5`$;
  - $`s_{i_l}=s_{i_2}=0`$ by (S4);
  - $`t+J+1=2=l`$, and $`t=0`$;
  - $`s_0+G'\sum_{a=0}^{1}p^a<\beta_{i_0}=b`$, shown below;
  - the only $`a<2`$ with $`a\ne0`$ is $`a=1`$. For it, $`\varepsilon_{i_1}\ne\varepsilon_{i}`$; and since $`0<1`$ we need $`\beta_{i_1}+W\le G'`$, which holds because $`\beta_{i_1}=G`$ by (S4), so $`\beta_{i_1}+W=G+W=G'`$.

  For the size inequality we must show $`q+12K+(G+W)(p+1)< b`$. By (E1) and (S4), $`b-q\ge(p-1)q\ge(p-1)(G+7K)`$. Using $`W\le K`$ and then $`2G< Kp`$,

  $`\displaystyle (p-1)(G+7K)-12K-(p+1)(G+W)=7(p-1)K-12K-2G-(p+1)W\ge6pK-20K-2G>5pK-20K\ge0 .`$

  Hence $`b-q>12K+(p+1)(G+W)`$, which is the claim.

All hypotheses of the lemma hold. Hence the scaled cup bound $`\bigl(10^4K(\lfloor\log_p(2b)\rfloor+1),c,c'\bigr)`$ holds for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$. $`\blacksquare`$

## Formalization

```lean
lemma SidePairing.scaledCupBounds_two_sizes (hk : IsUnramified) (hp : 7 ≤ p) (h₀ : 5 * W ≤ G) (hG :
  G ≤ b) (hb : b < K * p ^ 2 ∧
  2 * G < K * p ∧ W ≤ K) c c' : h.ScaledCupBounds (10 ^ 4 * (K * (p.log (2 * b) + 1))) c c' :=
```
