---
type: lemma
title: "Laplace transform of a power function on the half-line"
status: draft
source:
  kind: note
  location: "Appendix A, item A.4 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "laplace_pow"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "47-50"
---

## Statement

Let $`s\in\mathbb C`$ with $`\mathrm{Re}(-s)<0`$, i.e. $`\mathrm{Re}s>0`$, and let $`k\in\mathbb N`$. Then the Lebesgue (Bochner) integral over $`(0,\infty)\subset\mathbb R`$, with values in $`\mathbb C`$ and the real variable $`t`$ cast to $`\mathbb C`$, satisfies

```math
\int_{t\in(0,\infty)} t^{k}\,e^{-st}\,dt=\frac{k!}{s^{k+1}} .
```

The quantifier order is: $`s`$, then the hypothesis $`\mathrm{Re}(-s)<0`$, then $`k`$. The ambient parameters ($`N`$, $`\chi`$, $`d`$, $`E`$) do not occur in the statement.

## Proof

**Setup.** Let $`\mu`$ be Lebesgue measure restricted to $`(0,\infty)`$ and let $`X(t)=t`$. For $`z\in\mathbb C`$ put

```math
M(z)=\int e^{zX}\,d\mu=\int_{(0,\infty)} e^{zt}\,dt ,
```

which is the complex moment generating function of $`X`$ under $`\mu`$. Here $`\mu`$ is not a probability measure, and the differentiation lemma is stated for a general measure.

**Step 1: the integrability set contains the open half-line $`(-\infty,0)`$.** For real $`a<0`$ the function $`t\mapsto e^{at}`$ is integrable on $`(0,\infty)`$, by the integrability of decaying real exponentials on the half-line. So $`(-\infty,0)\subseteq\{a\in\mathbb R:\ e^{aX}\text{ is }\mu\text{-integrable}\}`$. The set $`(-\infty,0)`$ is open, so it lies in the interior of the integrability set, which contains every open subset of that set. Since $`z:=-s`$ has $`\mathrm{Re}z<0`$, we get that $`\mathrm{Re}z`$ lies in the interior of the integrability set.

**Step 2: differentiate under the integral.** The differentiation formula for the complex moment generating function applies at $`z=-s`$. It gives, for every $`k`$,

```math
M^{(k)}(-s)=\int_{(0,\infty)} t^{k}e^{-st}\,dt .
```

The lemma's proof is a standard domination argument. On a neighbourhood where $`\mathrm{Re}w\le-\delta<0`$ we have $`|t^k e^{wt}|\le t^k e^{-\delta t}`$, which is integrable on $`(0,\infty)`$. So differentiating under the integral sign is legitimate.

**Step 3: closed form on the open half-plane.** For $`\mathrm{Re}a<0`$, the half-line integral formula for a complex exponential with lower endpoint $`c=0`$ gives

```math
\int_0^\infty e^{at}\,dt=\frac{-e^{a\cdot 0}}{a}=-\frac1a .
```

Hence $`M`$ agrees with $`g(z)=-1/z`$ on the set $`U=\{z:\mathrm{Re}z<0\}`$. This set is open by continuity of the real-part map. Two functions that agree on an open set have equal iterated derivatives there. So $`M^{(k)}(z)=g^{(k)}(z)`$ for all $`z\in U`$, in particular at $`z=-s`$, since $`\mathrm{Re}(-s)<0`$.

**Step 4: compute $`g^{(k)}`$.** On $`\mathbb C\setminus\{0\}`$ we have $`g(z)=-z^{-1}`$. Induction on $`k`$ gives

```math
g^{(k)}(z)=(-1)^{k+1}\,k!\,z^{-(k+1)} .
```
- For $`k=0`$ this reads $`-z^{-1}`$.
- If it holds for $`k`$, then $`\frac{d}{dz}\big[(-1)^{k+1}k!\,z^{-(k+1)}\big]=(-1)^{k+1}k!\cdot(-(k+1))\,z^{-(k+2)}=(-1)^{k+2}(k+1)!\,z^{-(k+2)}`$.

The induction uses repeated application of the derivative, the quotient rule for subtracting integer exponents of a nonzero base, the rule for moving a minus sign through division, the successor power rule, and the field laws.

**Step 5: evaluate at $`z=-s`$.** We have $`s\neq 0`$ because $`\mathrm{Re}s>0`$. Then $`(-s)^{-(k+1)}=\big((-1)^{k+1}s^{k+1}\big)^{-1}=(-1)^{k+1}s^{-(k+1)}`$ by the power rule for the negative of a base. Therefore

```math
g^{(k)}(-s)=(-1)^{k+1}k!\,(-1)^{k+1}s^{-(k+1)}=\frac{k!}{s^{k+1}},
```

using $`((-1)^{k+1})^2=1`$.

**Conclusion.** Combining Steps 2, 3 and 5:

```math
\int_{(0,\infty)}t^ke^{-st}\,dt=M^{(k)}(-s)=g^{(k)}(-s)=\frac{k!}{s^{k+1}}. \qquad\blacksquare
```

The integrand is integrable here, so the integral takes its Lebesgue value under the convention that assigns $`0`$ to nonintegrable functions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L47-L50)

```lean
lemma laplace_pow (h : (-s).re < 0) k : ∫ t : ℝ in Ioi 0, t ^ k * exp (-s * t) = k ! / s ^ (k + 1)
  := (iteratedDeriv_complexMGF (interior_maximal (@integrableOn_exp_mul_Ioi · · 0) isOpen_Iio h) _ ▸
  EqOn.iteratedDeriv_of_isOpen (@integral_exp_mul_complex_Ioi · · 0) (isOpen_re_lt 0) k h).trans (by
 simp [neg_div, iteratedDeriv_eq_iterate, zpow_sub₀ (h.ne ∘ congr rfl), neg_pow s, pow_succ, field])
```
