---
type: lemma
title: "A good point in every long window for two polar functions"
status: draft
source:
  kind: note
depends_on: [grh_eventually_moment_le]
uses_definitions: [grh_is_polar]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsPolar.exists_window_sub_mul_le"
  module: "New.Endgame.OneSidedCriterion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/OneSidedCriterion.lean"
  lines: "73-99"
---

## Statement

Let $`F,F'\colon\mathbb R\to\mathbb R`$ and $`r,r'\colon\mathbb C\to\mathbb C`$, and assume that $`F`$ is [polar with residues](../definitions/grh_is_polar.md) $`r`$ and $`F'`$ is polar with residues $`r'`$. Then there is $`T\in\mathbb R`$ such that for every real $`t\ge T`$ and every real $`X`$ with $`0\le X\le e^{t}`$ there is $`u\in[t,t^2]`$ with

```math
F(u)-X\,F'(u)\le e^{-t}.
```

## Proof

All integrals are over $`(0,\infty)`$. We use $`\int v^ke^{-sv}\,dv=k!/s^{k+1}`$ for real $`s>0`$ and $`k\in\mathbb N`$.

**Claim (moment bound).** Let $`F`$ be [polar](../definitions/grh_is_polar.md) with residues $`r`$. There is $`\varepsilon>0`$ such that for every $`R\in(3,3+\varepsilon)`$ there is $`t_0`$ with the following property: for every $`t\ge t_0`$ we have $`|F(v)|\le te^v`$ for $`v\ge0`$, and for every $`k\in\mathbb N`$ the function $`v^ke^{-3v}F(v)`$ is integrable and

```math
\Bigl|\int v^ke^{-3v}F(v)\,dv\Bigr|\le\frac{k!\,t}{R^k}.
```

*Proof.* Take $`C`$ and $`\Phi`$ from the definition and put $`g(s)=(s-1)\Phi(s)`$. The closed disc $`|s-4|\le3`$ lies in $`\{\mathrm{Re}s\ge1\}`$, where $`g`$ is analytic, so by compactness $`g`$ is analytic on $`|s-4|<3+\varepsilon`$ for some $`\varepsilon>0`$. Since $`g(1)=0`$, the function $`h(s)=g(s)/(s-1)`$, extended by $`g'(1)`$ at $`s=1`$, is holomorphic on this disc and equals $`\Phi`$ off $`s=1`$. Fix $`R\in(3,3+\varepsilon)`$. The Taylor series of $`h`$ at $`4`$ converges absolutely at radius $`R`$, so $`S=\sum_kR^k|h^{(k)}(4)|/k!<\infty`$. On $`\mathrm{Re}s>2`$, differentiation under the integral sign, justified by $`|F(v)|\le Ce^v`$, gives $`\Phi^{(k)}(s)=\int(-v)^kF(v)e^{(1-s)v}\,dv`$ with an absolutely integrable integrand. At $`s=4`$, where $`h=\Phi`$ nearby, this gives $`|\int v^ke^{-3v}F(v)\,dv|=|h^{(k)}(4)|\le k!\,S/R^k`$. Take $`t_0=\max(C,S)`$.

Apply the claim to $`F`$ and to $`F'`$ and fix $`R`$ with $`3< R<4`$ admissible for both. Put $`\delta=\log R-\log3>0`$, and let $`T\ge9`$ be so large that $`T\ge99/\delta`$ and the claim holds for both functions at every $`t\ge T`$. Fix $`t\ge T`$ and $`X\in[0,e^t]`$, and put $`k=\lceil t^2/9\rceil`$, so that $`t^2/9\le k\le t^2/9+1`$ and $`k\delta\ge t\cdot(t\delta)/9\ge11t`$. Note that

```math
t+tX+1\le(t+1)e^t\le e^{2t}. \qquad\text{(K)}
```

Suppose, for a contradiction, that $`F(u)-XF'(u)>e^{-t}`$ for every $`u\in[t,t^2]`$. For $`v>0`$ put

```math
G(v)=v^k\Bigl(e^{7t-Rv}+e^{2t-t^2-v}+e^{-3v}\bigl(F(v)-XF'(v)-e^{-t}\bigr)\Bigr).
```

We show $`G\ge0`$. For $`v\in[t,t^2]`$ all three summands are positive. For $`v\notin[t,t^2]`$ the claim, $`X\ge0`$, $`e^{-t}\le e^v`$ and (K) give

```math
e^{-3v}\bigl(F(v)-XF'(v)-e^{-t}\bigr)\ge-e^{-2v}(t+tX+1)\ge-e^{2t-2v},
```

and $`2t-2v`$ is at most $`7t-Rv`$ when $`0< v< t`$ (as $`(R-2)v<2t`$) and at most $`2t-t^2-v`$ when $`v>t^2`$; so the first two summands dominate. Hence $`\int G\ge0`$. All pieces of $`G`$ are integrable, and evaluating the Laplace moments and bounding the two moments of $`F`$ and $`F'`$ by the claim (using $`X\ge0`$) we get

```math
e^{-t}\frac{k!}{3^{k+1}}\le e^{7t}\frac{k!}{R^{k+1}}+e^{2t-t^2}k!+\frac{k!\,(t+tX)}{R^k}< e^{7t}\frac{k!}{R^{k+1}}+e^{2t-t^2}k!+\frac{k!\,e^{2t}}{R^k}, \qquad(*)
```

the last step by (K). We show that each term on the right is at most $`e^{-t}k!/3^{k+2}`$, which contradicts $`(*)`$. After dividing by $`k!`$ and taking logarithms the three inequalities read:

1. $`8t+\log3\le(k+1)\delta`$, which holds as $`(k+1)\delta\ge11t\ge8t+\log3`$;
2. $`(k+2)\log3\le t^2-3t`$, which holds as the left side is at most $`1.0987\,(t^2/9+3)\le0.1221\,t^2+3.3`$ and the right side is at least $`\tfrac23t^2`$ for $`t\ge9`$;
3. $`3t+2\log3\le k\delta`$, which holds as $`k\delta\ge11t`$.

This contradiction shows that some $`u\in[t,t^2]`$ satisfies $`F(u)-XF'(u)\le e^{-t}`$.

## Formalization

```lean
lemma IsPolar.exists_window_sub_mul_le {E r E' r'} (h : IsPolar E r) (h' :
  IsPolar E' r') : ∀ᶠ t in atTop, ∀ X ∈ Icc 0
  t.exp, ∃ u ∈ Icc t (t ^ 2), E u - X * E' u ≤ (-t).exp :=
```
