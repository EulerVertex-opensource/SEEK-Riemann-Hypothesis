---
type: lemma
title: "Scaled cup bounds for sparse thick letters"
status: draft
source:
  kind: note
depends_on: [grh_scaled_cup_bounds_of_cut_windows]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_different_exp, grh_pairing_side, grh_lift_pairing, grh_cup_bounds, grh_is_in_jump_window, grh_kummer_chart_is_unramified, grh_letter_frob, grh_step_back]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_sparse_thick"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "253-270"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, with [letters](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$, ramification number $`e_k`$ (the natural number $`e`$ of its chart) and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with jump sets $`U_i,U'_i\subseteq\mathbb Z`$ at the letters $`i`$, class sets $`C_S,C_{S'}`$ and class maps $`\alpha_S,\alpha_{S'}`$, and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of the Galois lattices of $`S`$ and $`S'`$. For $`H\in\mathbb N`$, $`c\in C_S`$ and $`c'\in C_{S'}`$, say that the scaled cup bound $`(H,c,c')`$ holds for $`P`$ if for every topology on $`\Gamma`$ making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_S(c)`$ and $`p^H\alpha_{S'}(c')`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md).

Let $`\eta,V,W,b,G\in\mathbb N`$, let $`T`$ be a decidable property of letters, let $`\varepsilon`$ assign a sign $`\varepsilon_i\in\{\pm1\}`$ to each letter, and put $`\beta_i=b`$ if $`T(i)`$ holds and $`\beta_i=G`$ otherwise. Assume $`V+4\eta\le W`$, $`1\le\eta`$, and that for every letter $`i`$ the set $`U_i`$ [lies in the jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,-\varepsilon_i,\beta_i,V)`$ and $`U'_i`$ lies in the jump window $`(\eta,\varepsilon_i,\beta_i,V)`$. Let $`J,X\in\mathbb N`$ and assume moreover:

- $`e_k\cdot2b\le p^{J+1}X`$ and $`8e_k\le p^{J+1}`$;
- either $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md) and $`p\ge7`$, or $`\varepsilon_i=\varepsilon_{i'}`$ for all letters $`i,i'`$;
- $`G+V\le\eta`$ and $`11(p^J+1)W\le b`$;
- for every letter $`i`$ and all $`s,t\in[1,J]`$, if $`T(i)`$ and $`T(i^{p^s})`$ hold then $`T(i^{p^{s+t}})`$ fails, where $`i\mapsto i^p`$ is the [Frobenius permutation](../definitions/grh_letter_frob.md) of the letters;
- $`4\bigl(J+1+\delta_k+\lfloor\log_p(2b)\rfloor\bigr)W\le X`$.

Then the scaled cup bound $`\bigl(10^4X(J+1),c,c'\bigr)`$ holds for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$.

## Proof

Throughout, $`F`$ is the [Frobenius permutation](../definitions/grh_letter_frob.md) of the letters, $`i^{p^t}=F^t(i)`$, and $`i^{p^{-a}}=(F^a)^{-1}(i)`$ is the [letter](../definitions/grh_step_back.md) $`a`$ steps back from $`i`$. Since $`F`$ is a permutation, $`F^m\circ(F^a)^{-1}=(F^{a-m})^{-1}`$ for $`m\le a`$, so

```math
\bigl(i^{p^{-a}}\bigr)^{p^m}=i^{p^{-(a-m)}}\quad(m\le a),\qquad \bigl(x^{p^s}\bigr)^{p^t}=x^{p^{s+t}},\qquad i^{p^{-0}}=i .
```

The proof applies [scaled cup bounds from cut letters and jump windows](grh_scaled_cup_bounds_of_cut_windows.md) (called the cut-window lemma below) with suitable parameters, and checks its twelve hypotheses.

**Step 0: elementary inequalities.** From $`V+4\eta\le W`$ and $`\eta\ge1`$ we get $`W\ge4`$ and $`\eta\le W`$. From $`G+V\le\eta`$ we get $`G\le\eta\le W`$. From $`11(p^J+1)W\le b`$ we get $`b\ge22W`$, hence $`W\le b`$ and $`5W+8\le b`$ (as $`17W\ge68\ge8`$), and also $`11p^JW\le b`$. From $`4(J+1+\delta_k+\lfloor\log_p(2b)\rfloor)W\le X`$ we get $`X\ge4W\ge16`$, so $`X(J+1)\ge1`$. Each $`\beta_i`$ is $`b`$ or $`G`$, so $`\beta_i\le b`$. Finally, if $`\beta_i+V>\eta`$ for a letter $`i`$ then $`T(i)`$ holds, since otherwise $`\beta_i=G`$ and $`G+V\le\eta`$.

**Step 1: the parameters.** Define the property $`\mathcal C`$ of letters by: $`\mathcal C(i)`$ holds if and only if $`T(i^{p^t})`$ fails for every $`t\in[1,J]`$. Apply the cut-window lemma with the given $`p,\Gamma,k,S,S',P,c,c'`$, $`\eta,V,W,X,b,J,\varepsilon,\beta`$ and

```math
\mathcal C,\qquad s_i=0\ \text{for all }i,\qquad n=2W,\qquad G_{\rm lem}=2W,\qquad s_0=\lfloor 3b/5\rfloor,\qquad \kappa=12(J+1)X+1,\qquad H=10^4X(J+1).
```

Its conclusion is exactly the claimed scaled cup bound $`\bigl(10^4X(J+1),c,c'\bigr)`$. It remains to check its hypotheses 1 to 12 (numbered as in that lemma), with $`\mathrm{cut}=\mathcal C`$.

**Step 2: hypotheses 1 to 10.**

1. $`V+4\eta\le W`$ and $`1\le\eta`$ are assumed.
2. The window conditions are assumed, with the same $`\beta_i`$ and $`\varepsilon_i`$.
3. $`(J+1+\delta_k+\lfloor\log_p(2b)\rfloor)\cdot2W+\delta_k\cdot2W=2W(J+1+2\delta_k+\lfloor\log_p(2b)\rfloor)\le4W(J+1+\delta_k+\lfloor\log_p(2b)\rfloor)\le X`$. Next, $`12(J+1)X<12(J+1)X+1=\kappa`$.
4. $`e_k\cdot2b\le p^{J+1}X`$ and $`8e_k\le p^{J+1}`$ are assumed.
5. $`W\le2W=n`$ and $`W\le2W=G_{\rm lem}`$. For every letter, $`\beta_i+s_i+W\le b+W\le2b`$ by Step 0.
6. Since $`p\ge2`$, $`G_{\rm lem}=2W\le(p-1)\cdot2W=(p-1)n`$.
7. Let $`\mathrm{cut}(i)=\mathcal C(i)`$ hold. We check the first alternative: $`s_i=0`$, and for $`t\in[1,J]`$ the property $`T(i^{p^t})`$ fails by $`\mathcal C(i)`$. So $`\beta_{i^{p^t}}=G`$ and $`\beta_{i^{p^t}}+W=G+W\le2W=G_{\rm lem}`$ by Step 0.
8. Let $`p\ge5`$, so $`p-3\ge2`$. Since $`\lfloor3b/5\rfloor\ge(3b-4)/5`$, we get $`(p-3)s_0\ge2(3b-4)/5`$. Also $`\beta_i+W\le b+W`$, and $`b+W\le(6b-8)/5`$ is equivalent to $`5W+8\le b`$, which holds by Step 0. Hence $`\beta_i+W\le(p-3)s_0`$.
9. $`s_i+W=W\le2pW=pn`$.
10. Since $`X(J+1)\ge1`$ (Step 0), $`51\kappa=612X(J+1)+51\le663X(J+1)\le10^4X(J+1)=H`$.

**Step 3: a consequence of sparseness.** *Claim A: for every letter $`i`$ and $`a\in\mathbb N`$, if $`\mathcal C(i^{p^{-a}})`$ fails and $`T(i^{p^{-a}})`$ holds, then $`\mathcal C(i^{p^{-(a+J+1)}})`$ holds.* Put $`y=i^{p^{-a}}`$ and $`x=i^{p^{-(a+J+1)}}`$. Since $`\mathcal C(y)`$ fails, there is $`t\in[1,J]`$ with $`T(y^{p^t})`$. Suppose, for a contradiction, that $`T(x^{p^m})`$ holds for some $`m\in[1,J]`$. Put $`z=x^{p^m}=i^{p^{-(a+J+1-m)}}`$ and $`s=J+1-m\in[1,J]`$. Then $`z^{p^s}=i^{p^{-a}}=y`$, so $`T(z)`$ and $`T(z^{p^s})`$ both hold. The sparseness hypothesis (with base letter $`z`$ and $`s,t\in[1,J]`$) then shows that $`T(z^{p^{s+t}})`$ fails. But $`z^{p^{s+t}}=y^{p^t}`$, a contradiction. Hence $`\mathcal C(x)`$ holds.

**Step 4: hypothesis 11.** Fix a letter $`i`$. If $`\mathcal C(i^{p^{-(J+1)}})`$ holds, take $`l=J+1\in(0,2J+1]`$. Otherwise there is $`m\in[1,J]`$ with $`T\bigl((i^{p^{-(J+1)}})^{p^m}\bigr)`$, that is, $`T(i^{p^{-a}})`$ with $`a=J+1-m\in[1,J]`$. If $`\mathcal C(i^{p^{-a}})`$ holds, take $`l=a\in(0,2J+1]`$. Otherwise Claim A gives $`\mathcal C(i^{p^{-(a+J+1)}})`$, and we take $`l=a+J+1\in[J+2,2J+1]`$.

**Step 5: hypothesis 12.** Fix a letter $`i`$ and $`l\in\mathbb N`$ such that $`\mathcal C(i^{p^{-l}})`$ holds and $`\mathcal C(i^{p^{-a}})`$ fails for all $`0< a< l`$.

*Claim B: if $`a< l`$ and $`T(i^{p^{-a}})`$ holds, then $`a=0`$ or $`a+J+1=l`$.* Let $`0< a< l`$. First, $`a+J+1\le l`$. Otherwise $`1\le l-a\le J`$, and $`(i^{p^{-l}})^{p^{l-a}}=i^{p^{-a}}`$ satisfies $`T`$, which contradicts $`\mathcal C(i^{p^{-l}})`$. Second, $`a+J+1< l`$ is impossible. Since $`0< a< l`$, $`\mathcal C(i^{p^{-a}})`$ fails, so Claim A gives $`\mathcal C(i^{p^{-(a+J+1)}})`$. Then $`0< a+J+1< l`$ would contradict the minimality assumption on $`l`$. Hence $`a+J+1=l`$.

Now distinguish two cases.

*Case 1: for every $`a< l`$, $`\varepsilon_{i^{p^{-a}}}=\varepsilon_i`$ or $`\beta_{i^{p^{-a}}}+V\le\eta`$.* Take $`t=0`$. Since $`i^{p^{-0}}=i`$, alternative (a) holds.

*Case 2: there is $`t< l`$ with $`\varepsilon_{i^{p^{-t}}}\ne\varepsilon_i`$ and $`\beta_{i^{p^{-t}}}+V>\eta`$.* Then $`t\ne0`$, because $`i^{p^{-0}}=i`$. Also $`T(i^{p^{-t}})`$ holds by Step 0, so $`\beta_{i^{p^{-t}}}=b`$. By Claim B, $`t+J+1=l`$. If $`\varepsilon`$ is constant, then $`\varepsilon_{i^{p^{-t}}}=\varepsilon_i`$, a contradiction, so this subcase does not occur. Otherwise, by the hypothesis on the signs, $`k`$ is unramified and $`p\ge7`$. We check alternative (b) for this $`t`$:

- $`k`$ is unramified and $`p\ge5`$;
- $`s_{i^{p^{-l}}}=0`$, $`t+J+1=l`$, and $`s_i=0`$;
- the size bound. Since $`p\ge2`$, $`\sum_{a=0}^{J-1}p^a=(p^J-1)/(p-1)\le p^J-1`$, so $`\sum_{a=0}^{J}p^a\le2p^J-1`$. Hence, using $`W>0`$ and $`11p^JW\le b`$ (Step 0),

  $`\displaystyle s_0+G_{\rm lem}\sum_{a=0}^{J}p^a\le\frac{3b}{5}+2W(2p^J-1)<\frac{3b}5+4p^JW\le\frac{3b}5+\frac{4b}{11}=\frac{53b}{55}\le b=\beta_{i^{p^{-t}}};`$

- let $`a< l`$ with $`a\ne t`$. If $`T(i^{p^{-a}})`$ fails, then $`\beta_{i^{p^{-a}}}=G`$, so $`\beta_{i^{p^{-a}}}+V=G+V\le\eta`$ and $`\beta_{i^{p^{-a}}}+W=G+W\le2W=G_{\rm lem}`$ (Step 0). Both required statements follow. If $`T(i^{p^{-a}})`$ holds, Claim B gives $`a=0`$ or $`a+J+1=l`$. The latter means $`a=t`$, which is excluded, so $`a=0`$. Then $`\varepsilon_{i^{p^{-a}}}=\varepsilon_i\ne\varepsilon_{i^{p^{-t}}}`$, and $`t< a=0`$ is impossible, so the implication holds vacuously.

So hypothesis 12 holds in all cases. This covers $`l=0`$, where Case 1 applies vacuously.

**Conclusion.** All hypotheses of the cut-window lemma hold for the parameters of Step 1. Hence the scaled cup bound $`\bigl(10^4X(J+1),c,c'\bigr)`$ holds for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$.

## Formalization

```lean
lemma SidePairing.scaledCupBounds_sparse_thick (hε : IsUnramified ∧ 7 ≤ p ∨ ∀ i i', ε i = ε i')
  (hG : G + V ≤ η) (hb : 11 * (p ^ J + 1) * W ≤ b) (hth : ∀ i, ∀ s ∈ Icc 1 J, ∀ t ∈ Icc 1 J, T i →
  T ((k.letterFrob ^ s) i) → ¬T ((k.letterFrob ^ (s + t)) i)) (he : 4 * (J + 1 + k.differentExp +
  p.log (2 * b)) * W ≤ X) c c' : h.ScaledCupBounds (10 ^ 4 * (X * (J + 1))) c c' :=
```
