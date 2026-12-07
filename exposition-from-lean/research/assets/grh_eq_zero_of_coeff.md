---
type: lemma
title: "A continuous periodic function whose compatible Fourier coefficients vanish is zero"
status: draft
source:
  kind: note
depends_on: [lib_stone_weierstrass_torus]
uses_definitions: [grh_is_dual_family_2, grh_quot_mean]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsDualFamily.eq_zero_of_coeff"
  module: "Lib.General.Analysis.FundamentalDomain"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/FundamentalDomain.lean"
  lines: "85-90"
---

## Statement

Let $`B`$ be an abelian topological group, $`B_0\subseteq B`$ a subgroup such that the quotient $`B/B_0`$ is compact, $`I`$ an abelian group, and $`(\chi_i)_{i\in I}`$, $`\chi_i\colon B\to\mathbb C`$, a [dual family](../definitions/grh_is_dual_family_2.md) for $`B_0`$. Equip $`B/B_0`$ with its Borel structure and its Haar probability measure, and for a function $`h\colon B\to\mathbb C`$ write

```math
\mathrm{mean}(h)=\int_{B/B_0}h(\hat q)\,dq,
```

with $`\hat q\in B`$ a chosen representative of the coset $`q`$. Let $`F\colon B\to\mathbb C`$ be continuous and $`B_0`$-periodic ($`F(\gamma+x)=F(x)`$ for $`\gamma\in B_0`$, $`x\in B`$). Assume that for every $`i\in I`$ the following holds: if $`\chi_i(a)=c`$ for every $`a\in B`$ and $`c\in\mathbb C`$ such that $`c\,F(x+a)=F(x)`$ for all $`x\in B`$, then $`\mathrm{mean}(x\mapsto\chi_i(x)F(x))=0`$. Then $`F(x)=0`$ for every $`x\in B`$.

## Proof

Write $`K=B/B_0`$ with the quotient topology, $`\pi\colon B\to K`$ for the quotient map, and $`\mu`$ for the Haar probability measure on the Borel sets of $`K`$. So $`\mu(K)=1`$ and $`\mu(E+k)=\mu(E)`$ for every Borel set $`E`$ and every $`k\in K`$. The mean is the [Haar mean over chosen representatives](../definitions/grh_quot_mean.md): $`\mathrm{mean}(h)=\int_K h(\hat q)\,d\mu(q)`$ with $`\pi(\hat q)=q`$. Conditions 1–5 below refer to the [definition of a dual family](../definitions/grh_is_dual_family_2.md).

**Claim 1 (descent to $`K`$).** Let $`G\colon B\to\mathbb C`$ be continuous and $`B_0`$-periodic. There is a unique function $`\bar G\colon K\to\mathbb C`$ with $`G=\bar G\circ\pi`$. It is continuous and bounded, and

```math
\mathrm{mean}(G)=\int_K\bar G\,d\mu,
```

where the integrand is integrable. Moreover, for each $`k\in K`$ the translation $`t_k\colon q\mapsto q+k`$ is a homeomorphism of $`K`$.

*Proof.* If $`x-y\in B_0`$, then $`G(x)=G((x-y)+y)=G(y)`$ by periodicity, so $`\bar G(\pi(x))=G(x)`$ is well defined. For $`V\subseteq\mathbb C`$ open, $`\pi^{-1}(\bar G^{-1}(V))=G^{-1}(V)`$ is open in $`B`$, so $`\bar G^{-1}(V)`$ is open in the quotient topology. Thus $`\bar G`$ is continuous. Since $`K`$ is compact, $`\bar G(K)`$ is compact, so $`\bar G`$ is bounded. Being continuous, it is Borel measurable, and it is integrable because $`\mu(K)=1`$. Since $`\pi(\hat q)=q`$, we have $`G(\hat q)=\bar G(q)`$, which gives the formula; in particular the mean of $`G`$ does not depend on the choice of representatives. For the last assertion, write $`k=\pi(a)`$. For $`V\subseteq K`$ open, $`\pi^{-1}(V+k)=\pi^{-1}(V)+a`$ is open in $`B`$, because translation by $`a`$ is a homeomorphism of the topological group $`B`$. Hence $`t_k`$ is an open map. It is a bijection with inverse $`t_{-k}`$, which is open by the same argument, so $`t_k`$ is a homeomorphism. $`\square`$

**Claim 2 (character facts).** For all $`i\in I`$, $`x\in B`$:

- (a) $`\chi_0(x)=1`$;
- (b) $`\overline{\chi_i(x)}=\chi_{-i}(x)`$;
- (c) $`\chi_iF`$ is continuous and $`B_0`$-periodic, and so is $`H_{i,a}\colon x\mapsto\chi_i(x)F(x+a)`$ for every $`a\in B`$.

*Proof.* (a) By condition 2, $`\chi_0(x)=\chi_{0+0}(x)=\chi_0(x)^2`$. By condition 4, $`\chi_0(x)\ne0`$, so $`\chi_0(x)=1`$. (b) By condition 2 and (a), $`\chi_i(x)\chi_{-i}(x)=\chi_0(x)=1`$. By condition 4, $`\chi_i(x)\overline{\chi_i(x)}=|\chi_i(x)|^2=1`$. Dividing the two identities by $`\chi_i(x)\ne0`$ gives $`\overline{\chi_i(x)}=\chi_{-i}(x)`$. (c) Products and translates of continuous functions are continuous; $`\chi_i`$ is continuous by condition 1 and $`F`$ by hypothesis. For $`\gamma\in B_0`$: $`\chi_i(\gamma+x)F(\gamma+x)=\chi_i(x)F(x)`$ by condition 1 and periodicity of $`F`$. Also $`\chi_i(\gamma+x)F(\gamma+x+a)=\chi_i(x)F(\gamma+(x+a))=\chi_i(x)F(x+a)`$. $`\square`$

**Claim 3 (translation identity).** For every $`i\in I`$ and $`a\in B`$,

```math
\chi_i(a)\,\mathrm{mean}(H_{i,a})=\mathrm{mean}(\chi_iF).
```

*Proof.* Put $`G=\chi_iF`$, which is continuous and periodic by Claim 2(c), and let $`k=\pi(a)`$. Then $`\pi(\hat q+a)=q+k`$, so $`G(\hat q+a)=\bar G(q+k)=(\bar G\circ t_k)(q)`$. The translation $`t_k`$ is a homeomorphism (Claim 1), hence Borel measurable with Borel inverse. For every Borel set $`E`$, $`\mu(t_k^{-1}(E))=\mu(E-k)=\mu(E)`$, so the image measure of $`\mu`$ under $`t_k`$ is $`\mu`$. By the change of variables formula for image measures,

```math
\int_K G(\hat q+a)\,d\mu(q)=\int_K\bar G\circ t_k\,d\mu=\int_K\bar G\,d\mu=\mathrm{mean}(G).
```

On the other hand, condition 3 gives $`G(x+a)=\chi_i(x)\chi_i(a)F(x+a)=\chi_i(a)H_{i,a}(x)`$ for all $`x`$. The function $`q\mapsto H_{i,a}(\hat q)`$ is integrable by Claims 1 and 2(c), so by linearity of the integral

```math
\int_K G(\hat q+a)\,d\mu(q)=\chi_i(a)\int_K H_{i,a}(\hat q)\,d\mu(q)=\chi_i(a)\mathrm{mean}(H_{i,a}).
```

Comparing the two displays proves the claim. $`\square`$

**Claim 4 (all coefficients vanish).** For every $`i\in I`$, $`\mathrm{mean}(\chi_iF)=0`$.

*Proof.* Fix $`i`$ and suppose $`M:=\mathrm{mean}(\chi_iF)\ne0`$. Let $`a\in B`$ and $`c\in\mathbb C`$ satisfy $`cF(x+a)=F(x)`$ for all $`x\in B`$. Then $`cH_{i,a}(x)=\chi_i(x)\,cF(x+a)=\chi_i(x)F(x)`$ for all $`x`$. The two functions are equal, so they have the same mean, and linearity gives $`c\mathrm{mean}(H_{i,a})=M`$. Using Claim 3,

```math
\chi_i(a)\,M=\chi_i(a)\,c\mathrm{mean}(H_{i,a})=c\bigl(\chi_i(a)\mathrm{mean}(H_{i,a})\bigr)=c\,M .
```

Since $`M\ne0`$, $`\chi_i(a)=c`$. As $`a`$ and $`c`$ were arbitrary, the premise of the hypothesis holds for this $`i`$, and the hypothesis gives $`M=0`$, a contradiction. $`\square`$

By Claim 1 applied to $`\chi_iF=(\bar\chi_i\bar F)\circ\pi`$, Claim 4 reads

```math
\int_K\bar\chi_i\,\bar F\,d\mu=0\qquad(i\in I).
```

**Claim 5 (separation; $`K`$ is Hausdorff).** If $`p,q\in K`$ satisfy $`\bar\chi_i(p)=\bar\chi_i(q)`$ for all $`i\in I`$, then $`p=q`$. Consequently $`K`$ is a compact Hausdorff space.

*Proof.* Choose $`x,y\in B`$ with $`\pi(x)=p`$ and $`\pi(y)=q`$. By condition 3, $`\chi_i(x)=\chi_i(x-y)\chi_i(y)`$. Since $`\chi_i(x)=\chi_i(y)\ne0`$ (condition 4), we get $`\chi_i(x-y)=1`$ for every $`i`$. By condition 5, $`x-y\in B_0`$, so $`p=q`$. Now let $`p\ne q`$. Pick $`i`$ with $`\bar\chi_i(p)\ne\bar\chi_i(q)`$ and disjoint open discs $`D_1\ni\bar\chi_i(p)`$, $`D_2\ni\bar\chi_i(q)`$. Then $`\bar\chi_i^{-1}(D_1)`$ and $`\bar\chi_i^{-1}(D_2)`$ are disjoint open neighbourhoods of $`p`$ and $`q`$, since $`\bar\chi_i`$ is continuous by Claim 1. Compactness of $`K`$ is a hypothesis. $`\square`$

**Claim 6 (open sets have positive measure).** Every nonempty open $`U\subseteq K`$ satisfies $`\mu(U)>0`$.

*Proof.* Fix $`u\in U`$. Every $`q\in K`$ lies in $`(q-u)+U`$, so the translates $`k+U`$ ($`k\in K`$) cover $`K`$, and they are open by Claim 1. By compactness, $`K=\bigcup_{j=1}^n(k_j+U)`$ for some $`k_1,\dots,k_n`$. Hence $`1=\mu(K)\le\sum_{j=1}^n\mu(k_j+U)=n\,\mu(U)`$, so $`\mu(U)\ge1/n>0`$. $`\square`$

**Claim 7 (Fourier uniqueness).** $`\bar F=0`$ on $`K`$.

*Proof.* Let $`\mathcal A\subseteq C(K,\mathbb C)`$ be the complex linear span of $`\{\bar\chi_i:i\in I\}`$. By condition 2, $`\bar\chi_i\bar\chi_j=\bar\chi_{i+j}`$, so $`\mathcal A`$ is a subalgebra. By Claim 2(a), it contains the constant $`\bar\chi_0=1`$, hence all constants. By Claim 2(b), $`\overline{\sum_i c_i\bar\chi_i}=\sum_i\bar c_i\,\bar\chi_{-i}\in\mathcal A`$, so $`\mathcal A`$ is closed under complex conjugation. By Claim 5, it separates the points of the compact Hausdorff space $`K`$. By the complex [Stone–Weierstrass theorem](../library/folland_real_analysis/assets/lib_stone_weierstrass_torus.md), $`\mathcal A`$ is uniformly dense in $`C(K,\mathbb C)`$.

Consider the linear functional $`\Lambda(g)=\int_K g\,\bar F\,d\mu`$ on $`C(K,\mathbb C)`$. It is well defined because $`g\bar F`$ is continuous and bounded. Since $`\mu(K)=1`$, $`|\Lambda(g)|\le\|g\|_\infty\|\bar F\|_\infty`$. By the display after Claim 4 and linearity, $`\Lambda`$ vanishes on $`\mathcal A`$. Take $`g_n\in\mathcal A`$ with $`\|g_n-\overline{\bar F}\|_\infty\to0`$. Then $`|\Lambda(\overline{\bar F})|=|\Lambda(\overline{\bar F}-g_n)|\le\|\overline{\bar F}-g_n\|_\infty\|\bar F\|_\infty\to0`$. Hence

```math
\int_K|\bar F|^2\,d\mu=\Lambda(\overline{\bar F})=0 .
```

Suppose $`\bar F(p)\ne0`$ for some $`p`$. Put $`\varepsilon=|\bar F(p)|^2/2>0`$. The set $`U=\{q\in K:|\bar F(q)|^2>\varepsilon\}`$ is open (by continuity) and contains $`p`$. Since $`|\bar F|^2\ge0`$, Claim 6 gives $`\int_K|\bar F|^2\,d\mu\ge\varepsilon\,\mu(U)>0`$, a contradiction. So $`\bar F=0`$. $`\square`$

**Conclusion.** For every $`x\in B`$, $`F(x)=\bar F(\pi(x))=0`$ by Claims 1 and 7.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/FundamentalDomain.lean#L85-L90)

```lean
variable {B} {I : outParam _} [AddCommGroup B] [TopologicalSpace B]
  [AddCommGroup I] {B₀ : AddSubgroup B} {F : B → ℂ}
  {χ : outParam (I → B → ℂ)}
variable [IsTopologicalAddGroup B] [CompactSpace (B ⧸ B₀)] [hχ : IsDualFamily B₀ χ]

lemma IsDualFamily.eq_zero_of_coeff (hF : IsContPeriodic B₀ F) (h : ∀ i,
  (∀ a c, (∀ x, c * F (x + a) = F x) → χ i a = c) → quotMean B₀ (fun x ↦ χ i x * F x) = 0) x :
  F x = 0 :=
```
