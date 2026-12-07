---
type: lemma
title: "An idempotent kernel with a moment kills functions invariant under a dilated radical"
status: draft
source:
  kind: note
depends_on: [lib_bochner_integral_basic, lib_tonelli_nonnegative, lib_fubini_tonelli, lib_left_translation_continuous_lp]
uses_definitions: []
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "integral_idem_mul_eq_zero"
  module: "Lib.DiscreteSeries.CuspKernel.CircleMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/CircleMean.lean"
  lines: "104-148"
---

## Statement

Let $`G`$ be a second countable, locally compact topological group with its Borel $`\sigma`$-algebra, and let $`\mu`$ be a left Haar measure on $`G`$. All integrals over $`G`$ are Bochner integrals with respect to $`\mu`$, with value zero for a nonintegrable integrand. Let $`e\colon G\to\mathbb C`$ be an idempotent kernel, that is:

- $`e`$ is continuous and $`\mu`$-integrable;
- $`e(g^{-1})=\overline{e(g)}`$ for every $`g\in G`$, and $`e(1)\ne0`$;
- for all $`x,y\in G`$,

```math
\int_G e(z)\,e\bigl((zx)^{-1}y\bigr)\,d\mu(z)=\frac{e(x^{-1})}{e(1)}\,e(y).
```

Let $`H,\ell\colon G\to\mathbb R`$ be functions and let $`D`$ be a subgroup of $`G\times\mathbb C^\times`$. Assume:

1. the function $`g\mapsto|e(g)|\,\ell(g)`$ is $`\mu`$-integrable;
2. $`H`$ is continuous;
3. $`|H(xg)-H(x)|\le\ell(g)`$ for all $`x,g\in G`$;
4. $`H(rg)=-\log|c|+H(g)`$ for every $`(r,c)\in D`$ and every $`g\in G`$;
5. for every neighbourhood $`W`$ of $`1`$ in $`G`$ there is $`c\in\mathbb C^\times`$ with $`\log|c|\ne0`$ such that for every $`x\in G`$ there is $`b\in W`$ with $`(xbx^{-1},c)\in D`$.

Let $`f\colon G\to\mathbb C`$ be a bounded continuous function such that $`f(rg)=f(g)`$ for every $`g\in G`$ and every $`r\in G`$ with $`(r,1)\in D`$. Then for every $`x\in G`$,

```math
\int_G e(g)\,f(xg)\,d\mu(g)=0.
```

## Proof

Write $`C_b(G)`$ for the complex Banach space of bounded continuous functions $`G\to\mathbb C`$ with the sup norm $`\|\cdot\|`$, $`\|e\|_1=\int_G|e|\,d\mu<\infty`$, and $`R=\{r\in G:(r,1)\in D\}`$. The hypothesis $`e(g^{-1})=\overline{e(g)}`$ is not needed below. Only standard measure theory is cited: [the basic properties of the Bochner integral and dominated convergence](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md), [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md), [Fubini's theorem](../library/folland_real_analysis/assets/lib_fubini_tonelli.md), and [the continuity of left translation](../library/folland_abstract_harmonic_analysis/assets/lib_left_translation_continuous_lp.md) on $`L^p`$.

**Claim 0 (measure-theoretic setting).** (a) $`\mu`$ is $`\sigma`$-finite. (b) The Borel $`\sigma`$-algebra of $`G\times G`$ equals the product of the Borel $`\sigma`$-algebras, so every continuous function on $`G\times G`$ is measurable for $`\mu\otimes\mu`$. (c) For every $`a\in G`$ and every $`\mu`$-integrable (or nonnegative measurable) $`F`$, $`\int_GF(ah)\,d\mu(h)=\int_GF(h)\,d\mu(h)`$. (d) For every $`k\in L^1(G)`$ continuous and every $`\phi\in C_b(G)`$, $`g\mapsto k(g)\phi(g)`$ is integrable and $`|\int k\phi\,d\mu|\le\|k\|_1\|\phi\|`$.

*Proof.* (a) Let $`\mathcal B`$ be a countable base of $`G`$ and $`\mathcal B'\subseteq\mathcal B`$ the sets with compact closure. Every $`x\in G`$ has an open neighbourhood $`V`$ with compact closure; some $`B\in\mathcal B`$ has $`x\in B\subseteq V`$, and $`\overline B`$ is closed in the compact $`\overline V`$, so $`B\in\mathcal B'`$. Thus the countably many sets of $`\mathcal B'`$ cover $`G`$, and each has finite Haar measure since compact sets do. (b) The product $`\sigma`$-algebra is contained in the Borel one because the projections are continuous. Conversely, the products $`B\times B'`$ with $`B,B'\in\mathcal B`$ form a countable base of $`G\times G`$, so every open subset of $`G\times G`$ is a countable union of measurable rectangles. (c) Left invariance of $`\mu`$ means that the pushforward of $`\mu`$ under $`h\mapsto ah`$ is $`\mu`$; the formula is the change of variables for this pushforward. (d) $`k\phi`$ is continuous, hence strongly measurable as $`G`$ is second countable, and $`|k\phi|\le\|\phi\|\,|k|`$; apply parts 1 and 2 of the Bochner integral result. $`\square`$

**Claim 1 (the operator $`T`$).** For $`\phi\in C_b(G)`$ put $`(T\phi)(x)=\int_Ge(g)\,\phi(xg)\,d\mu(g)`$. Then $`T\phi\in C_b(G)`$, $`T`$ is linear, and $`\|T\phi\|\le\|e\|_1\|\phi\|`$.

*Proof.* For fixed $`x`$, $`g\mapsto\phi(xg)`$ lies in $`C_b(G)`$ with sup norm $`\le\|\phi\|`$, so by Claim 0(d) the integral exists and $`|(T\phi)(x)|\le\|e\|_1\|\phi\|`$. Linearity follows from linearity of the integral. For continuity, $`G`$ is second countable, hence first countable, so it suffices to show $`(T\phi)(x_k)\to(T\phi)(x)`$ whenever $`x_k\to x`$. For every $`g`$, $`e(g)\phi(x_kg)\to e(g)\phi(xg)`$ by continuity of $`\phi`$ and of multiplication, and $`|e(g)\phi(x_kg)|\le\|\phi\|\,|e(g)|`$ with $`|e|`$ integrable; dominated convergence (part 3 of the Bochner integral result) gives the claim. $`\square`$

**Claim 2.** For every $`y\in G`$, $`\int_Ge(z)\,e(z^{-1}y)\,d\mu(z)=e(y)`$.

*Proof.* Take $`x=1`$ in the convolution identity: $`(z\cdot1)^{-1}y=z^{-1}y`$ and $`e(1^{-1})/e(1)=e(1)/e(1)=1`$, since $`e(1)\ne0`$. $`\square`$

**Claim 3.** $`T(T\phi)=T\phi`$ for every $`\phi\in C_b(G)`$.

*Proof.* Fix $`x`$. By Claim 0(c) with $`a=g`$ applied to $`h\mapsto e(g^{-1}h)\phi(xh)`$,

```math
(T(T\phi))(x)=\int_Ge(g)\int_Ge(h)\,\phi(xgh)\,d\mu(h)\,d\mu(g)=\int_G\int_Ge(g)\,e(g^{-1}h)\,\phi(xh)\,d\mu(h)\,d\mu(g).
```

The function $`\Lambda(g,h)=e(g)e(g^{-1}h)\phi(xh)`$ is continuous on $`G\times G`$, hence $`\mu\otimes\mu`$-measurable by Claim 0(b). By Tonelli (legitimate by Claim 0(a)) and Claim 0(c),

```math
\int_{G\times G}|\Lambda|\,d(\mu\otimes\mu)\le\|\phi\|\int_G|e(g)|\int_G|e(g^{-1}h)|\,d\mu(h)\,d\mu(g)=\|\phi\|\,\|e\|_1^2<\infty .
```

So Fubini lets us exchange the order of integration, and by Claim 2

```math
(T(T\phi))(x)=\int_G\Bigl(\int_Ge(g)\,e(g^{-1}h)\,d\mu(g)\Bigr)\phi(xh)\,d\mu(h)=\int_Ge(h)\,\phi(xh)\,d\mu(h)=(T\phi)(x).\qquad\square
```

**Claim 4 (the subspace $`P`$).** Let $`P=\{\phi\in C_b(G):\ T\phi=\phi,\ \phi(r\,\cdot)=\phi\text{ for all }r\in R\}`$, a linear subspace of $`C_b(G)`$ with the sup norm. If $`\phi\in C_b(G)`$ satisfies $`\phi(rg)=\phi(g)`$ for all $`r\in R`$, $`g\in G`$, then $`T\phi\in P`$.

*Proof.* $`P`$ is an intersection of kernels of linear maps. $`T(T\phi)=T\phi`$ by Claim 3, and for $`r\in R`$, $`(T\phi)(rx)=\int e(g)\phi(rxg)\,d\mu(g)=\int e(g)\phi(xg)\,d\mu(g)=(T\phi)(x)`$. $`\square`$

**Claim 5 (choices).** Let $`W=\{y\in G:\ \int_G|e(y^{-1}g)-e(g)|\,d\mu(g)<\tfrac12\}`$. Since $`e\in L^1(G)`$, [continuity of left translation](../library/folland_abstract_harmonic_analysis/assets/lib_left_translation_continuous_lp.md) on $`L^1`$ (with $`p=1`$, $`\varepsilon=\frac12`$) shows that $`W`$ is a neighbourhood of $`1`$. Hypothesis 5 gives $`\tau\in\mathbb C^\times`$ with $`L:=\log|\tau|\ne0`$ and, for each $`x\in G`$, an element $`b(x)\in W`$ with $`(x\,b(x)\,x^{-1},\tau)\in D`$. Put $`b_1=b(1)`$; then $`(b_1,\tau)\in D`$. By hypothesis 3, $`0\le|H(xg)-H(x)|\le\ell(g)`$, so $`\ell\ge0`$. Put $`\kappa=\pi/|L|`$ and $`C=\int_G\kappa\,|e(g)|\,\ell(g)\,d\mu(g)`$, finite by hypothesis 1, and fix an integer $`n\ge1`$ with $`n>C`$. Define

```math
\theta(y)=\frac{\pi\,H(y)}{n\,L},\qquad m(y)=\exp\bigl(i\,\theta(y)\bigr)\qquad(y\in G).
```

Then $`m\in C_b(G)`$ (as $`H`$ is continuous), $`|m(y)|=1`$, and with $`\zeta=\exp(-i\pi/n)`$:

- $`m(b_1y)=\zeta\,m(y)`$ for all $`y`$: by hypothesis 4 with $`(b_1,\tau)\in D`$, $`H(b_1y)=H(y)-L`$, so $`\theta(b_1y)=\theta(y)-\pi/n`$;
- $`m(ry)=m(y)`$ for $`r\in R`$: hypothesis 4 with $`(r,1)`$ gives $`H(ry)=H(y)-\log1=H(y)`$;
- $`|m(xg)-m(x)|\le\kappa\,\ell(g)/n`$ for all $`x,g`$: for real $`a,a'`$, $`|\exp(ia)-\exp(ia')|=|\int_{a'}^{a}i\exp(it)\,dt|\le|a-a'|`$, and $`|\theta(xg)-\theta(x)|=\frac{\pi}{n|L|}|H(xg)-H(x)|\le\kappa\,\ell(g)/n`$ by hypothesis 3.

**Claim 6 (the operator $`U`$).** For $`\phi\in C_b(G)`$ put $`(U\phi)(x)=\phi(b_1x)`$. Then $`U`$ is linear, $`\|U\phi\|=\|\phi\|`$, and $`U(P)\subseteq P`$.

*Proof.* Linearity and the norm identity are clear ($`x\mapsto b_1x`$ is a bijection of $`G`$). Let $`\phi\in P`$. Then $`(T(U\phi))(x)=\int e(g)\phi(b_1xg)\,d\mu(g)=(T\phi)(b_1x)=\phi(b_1x)=(U\phi)(x)`$. For $`r\in R`$, $`(b_1rb_1^{-1},1)=(b_1,\tau)(r,1)(b_1,\tau)^{-1}\in D`$, so $`b_1rb_1^{-1}\in R`$ and $`(U\phi)(rg)=\phi(b_1rb_1^{-1}\,b_1g)=\phi(b_1g)=(U\phi)(g)`$. $`\square`$

**Claim 7 (the operator $`S`$).** For $`\phi\in C_b(G)`$ put $`S\phi=T(m\phi)`$. Then $`S`$ is linear, $`\|S\phi\|\le\|e\|_1\|\phi\|`$, and $`S(P)\subseteq P`$.

*Proof.* $`m\phi\in C_b(G)`$ with $`\|m\phi\|=\|\phi\|`$, so the first two statements follow from Claim 1. For $`\phi\in P`$ and $`r\in R`$, $`(m\phi)(rg)=m(rg)\phi(rg)=m(g)\phi(g)`$ by Claim 5, so $`S\phi=T(m\phi)\in P`$ by Claim 4. $`\square`$

**Claim 8.** For $`\phi\in P`$, $`\|\phi-U\phi\|\le\frac12\|\phi\|`$.

*Proof.* Fix $`x\in G`$ and write $`b=b(x)`$. Since $`(xbx^{-1},\tau)\in D`$ and $`(b_1,\tau)\in D`$, also $`(xbx^{-1},\tau)(b_1,\tau)^{-1}=(xbx^{-1}b_1^{-1},1)\in D`$, i.e. $`r:=xbx^{-1}b_1^{-1}\in R`$. Hence $`\phi(xb)=\phi(r\,b_1x)=\phi(b_1x)`$. Using $`T\phi=\phi`$ and Claim 0(c) with $`a=b`$ applied to $`h\mapsto e(b^{-1}h)\phi(xh)`$,

```math
\phi(b_1x)=\phi(xb)=\int_Ge(g)\,\phi(xbg)\,d\mu(g)=\int_Ge(b^{-1}g)\,\phi(xg)\,d\mu(g),\qquad\phi(x)=\int_Ge(g)\,\phi(xg)\,d\mu(g).
```

Subtracting and using the norm inequality of the Bochner integral and $`b\in W`$,

```math
|\phi(x)-(U\phi)(x)|\le\int_G|e(g)-e(b^{-1}g)|\,|\phi(xg)|\,d\mu(g)\le\tfrac12\|\phi\|.
```

Taking the supremum over $`x`$ gives the claim. $`\square`$

**Claim 9.** For $`\phi\in P`$ and $`k\ge0`$, $`US^k\phi=\zeta^kS^kU\phi`$. In particular $`US^n\phi=-S^nU\phi`$.

*Proof.* First, for every $`\psi\in C_b(G)`$, by Claim 5,

```math
(US\psi)(x)=\int_Ge(g)\,m(b_1xg)\,\psi(b_1xg)\,d\mu(g)=\zeta\int_Ge(g)\,m(xg)\,(U\psi)(xg)\,d\mu(g)=\zeta\,(SU\psi)(x).
```

Then by induction on $`k`$, using linearity of $`S`$: $`US^{k+1}\phi=US(S^k\phi)=\zeta\,SUS^k\phi=\zeta\,S(\zeta^kS^kU\phi)=\zeta^{k+1}S^{k+1}U\phi`$. Finally $`\zeta^n=\exp(-i\pi)=-1`$. $`\square`$

**Claim 10.** $`S^n\phi=0`$ for every $`\phi\in P`$.

*Proof.* By Claims 6 and 7, $`S`$ and $`U`$ map $`P`$ into $`P`$, and by Claim 7, $`N:=\sup\{\|S^n\phi\|:\phi\in P,\ \|\phi\|\le1\}\le\|e\|_1^n<\infty`$, so $`\|S^n\psi\|\le N\|\psi\|`$ for all $`\psi\in P`$. Let $`\phi\in P`$. By Claim 9,

```math
2S^n\phi=\bigl(S^n\phi-US^n\phi\bigr)+S^n\bigl(\phi-U\phi\bigr),
```

since the right side equals $`2S^n\phi-US^n\phi-S^nU\phi=2S^n\phi+S^nU\phi-S^nU\phi`$. Both $`S^n\phi`$ and $`\phi-U\phi`$ lie in $`P`$, so Claim 8 gives

```math
2\|S^n\phi\|\le\tfrac12\|S^n\phi\|+N\|\phi-U\phi\|\le\tfrac12N\|\phi\|+\tfrac12N\|\phi\|=N\|\phi\|.
```

Taking the supremum over $`\phi\in P`$ with $`\|\phi\|\le1`$ gives $`2N\le N`$, so $`N=0`$. $`\square`$

**Claim 11.** If $`\phi\in P`$ and $`S\phi=0`$, then $`\phi=0`$.

*Proof.* Fix $`x\in G`$. The function $`m\phi-m(x)\phi`$ lies in $`C_b(G)`$, and by linearity of $`T`$, $`T\phi=\phi`$ and $`T(m\phi)=0`$,

```math
\bigl(T(m\phi-m(x)\phi)\bigr)(x)=(T(m\phi))(x)-m(x)(T\phi)(x)=-m(x)\phi(x),
```

whose modulus is $`|\phi(x)|`$. On the other hand, by the norm inequality and Claim 5,

```math
\Bigl|\int_Ge(g)\bigl(m(xg)-m(x)\bigr)\phi(xg)\,d\mu(g)\Bigr|\le\int_G|e(g)|\,\frac{\kappa\,\ell(g)}{n}\,\|\phi\|\,d\mu(g)=\frac{C}{n}\,\|\phi\|.
```

Hence $`|\phi(x)|\le\frac Cn\|\phi\|`$ for all $`x`$, so $`\|\phi\|\le\frac Cn\|\phi\|`$. If $`\|\phi\|>0`$ this gives $`1\le C/n`$, contradicting $`n>C`$. So $`\|\phi\|=0`$. $`\square`$

**Conclusion.** Let $`f`$ be as in the statement and $`x\in G`$. By hypothesis $`f(rg)=f(g)`$ for all $`r\in R`$, so $`Tf\in P`$ by Claim 4. By Claim 10, $`S^n(Tf)=0`$. For $`j=n-1,n-2,\dots,0`$, the element $`S^j(Tf)`$ lies in $`P`$ (Claim 7) and $`S(S^j(Tf))=S^{j+1}(Tf)=0`$ by the previous step, so $`S^j(Tf)=0`$ by Claim 11. For $`j=0`$ this says $`Tf=0`$, hence

```math
\int_Ge(g)\,f(xg)\,d\mu(g)=(Tf)(x)=0.\qquad\blacksquare
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/CircleMean.lean#L104-L148)

```lean
lemma integral_idem_mul_eq_zero [IsTopologicalGroup G] [SecondCountableTopology G]
    [LocallyCompactSpace G] [BorelSpace G] [(@volume G _).IsHaarMeasure] (H ℓ : G → ℝ) (D :
  Subgroup _) (k : IsIdempotentKernel e) (hℓ : Integrable fun g ↦ ‖e g‖ * ℓ g) (hH : Continuous H)
  (hl : ∀ x g, |H (x * g) - H x| ≤ ℓ g) (hP : ∀ z ∈ D, ∀ g, H (z.1 * g) = -‖z.2.1‖.log + H g)
  (hb : ∀ W ∈ nhds 1, ∃ c : ℂˣ, ‖c.1‖.log ≠ 0 ∧ ∀ x, ∃ b ∈ W, (x * b * x⁻¹, c) ∈ D) (f : G →ᵇ ℂ)
  (hN : ∀ r, (r, 1) ∈ D → ∀ g, f (r * g) = f g) x : ∫ g, e g * f (x * g) = 0 := by
```
