---
type: lemma
title: "Composition of admissible linear combinations"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_admissible_comb, grh_is_admissible_coeffs, grh_integral_away]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAdmissibleComb.bind"
  module: "New.Seesaw.AdmissibleComb"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleComb.lean"
  lines: "32-40"
  statement_hash: "8d36599acddd"
  proof_hash: "d79440db7130"
---

## Statement

Let $`X`$ and $`Y`$ be arbitrary sets, let $`Z`$ be a complex vector space, and let $`v:X\to Z`$, $`v':Y\to Z`$, $`A\subseteq X`$, and $`A'\subseteq Y`$. For $`n\in\mathbb N`$, write $`\mathbb C^{\mathrm{int},n}`$ for the [subring of complex numbers integral away](../definitions/grh_integral_away.md) from $`n`$, consisting of those $`a\in\mathbb C`$ for which $`\|\iota(a)\|\le 1`$ for every natural prime $`\ell`$ coprime to $`n`$ and every ring homomorphism $`\iota:\mathbb C\to\mathbb C_{\ell}`$, where $`\mathbb C_{\ell}`$ is the completion of an algebraic closure of $`\mathbb Q_\ell`$.

For a map $`w:U\to Z`$ and a subset $`D\subseteq U`$, a vector $`u\in Z`$ is an [admissible combination](../definitions/grh_is_admissible_comb.md) relative to $`(w,D,n,m,p,L)`$ if there is a finitely supported function $`a:U\to\mathbb C`$ with support contained in $`D`$ such that
```math
u=\sum_{t\in\mathrm{supp}(a)}a(t)\,w(t),\qquad m\,a(t)\in \mathbb C^{\mathrm{int},n}\quad\text{for every }t\in U,
```
and, if the proposition $`p`$ holds, then for every ring automorphism $`\sigma`$ of $`\mathbb C`$,
```math
\sum_{t\in\mathrm{supp}(a)}\|\sigma(a(t))\|\le L.
```
Here the natural number $`m`$ acts as its image in $`\mathbb C`$.

Fix $`n,d\in\mathbb N`$, a proposition $`p`$, a real number $`B`$, and $`z\in Z`$. Suppose $`z`$ is an admissible combination relative to $`(v,A,n,d,p,B)`$. For every $`e\in\mathbb N`$, $`C\in\mathbb R`$, $`d'\in\mathbb N`$, and $`B'\in\mathbb R`$, assume that every $`x\in A`$ has $`v(x)`$ admissible relative to $`(v',A',n,d',p,B')`$, that $`dd'\mid e`$, and that $`p`$ implies $`B|B'|\le C`$. Then $`z`$ is an admissible combination relative to $`(v',A',n,e,p,C)`$.

## Proof

Choose a coefficient function $`c:X\to\mathbb C`$ witnessing the admissibility of $`z`$, and put $`S=\mathrm{supp}(c)`$. Since $`S\subseteq A`$, for each $`x\in S`$ choose a coefficient function $`r_x:Y\to\mathbb C`$ witnessing the admissibility of $`v(x)`$. Put $`T=\bigcup_{x\in S}\mathrm{supp}(r_x)`$. This is a finite subset of $`A'`$. Define
```math
a(y)=\sum_{x\in S}c(x)r_x(y)\qquad(y\in Y).
```
Every summand vanishes outside $`T`$, so $`a`$ has finite support contained in $`T`$. Extending the coefficient sums to $`T`$ only adds zero terms. Distributing scalar multiplication over addition, using associativity of the scalar action, and interchanging the two finite sums gives
```math
\begin{aligned}
\sum_{y\in\mathrm{supp}(a)}a(y)\,v'(y)
&=\sum_{y\in T}\left(\sum_{x\in S}c(x)r_x(y)\right)v'(y)\\
&=\sum_{x\in S}c(x)\left(\sum_{y\in T}r_x(y)\,v'(y)\right)\\
&=\sum_{x\in S}c(x)\,v(x)=z.
\end{aligned}
```
By divisibility, choose $`k\in\mathbb N`$ with $`e=dd'k`$. For every $`y\in Y`$, interpreting the natural numbers as complex scalars, we obtain
```math
e\,a(y)=\sum_{x\in S}k\,(d\,c(x))\,(d'\,r_x(y)).
```
The factors $`d\,c(x)`$ and $`d'\,r_x(y)`$ belong to $`\mathbb C^{\mathrm{int},n}`$ by the two coefficient admissibility conditions. The subring $`\mathbb C^{\mathrm{int},n}`$ contains the image of $`k`$ and is closed under multiplication and finite sums. Hence $`e\,a(y)\in \mathbb C^{\mathrm{int},n}`$ for every $`y`$. This calculation requires no division, so it also applies when any of the denominator parameters is zero.

Now suppose $`p`$ holds and fix a ring automorphism $`\sigma`$ of $`\mathbb C`$. Since $`\sigma(0)=0`$, sums of the norms of the transformed coefficients are unchanged by extending the index set from the relevant support to $`T`$. By additivity and multiplicativity of $`\sigma`$, the triangle inequality, and multiplicativity of the complex norm,
```math
\begin{aligned}
\sum_{y\in\mathrm{supp}(a)}\|\sigma(a(y))\|
&=\sum_{y\in T}\|\sigma(a(y))\|\\
&\le\sum_{x\in S}\|\sigma(c(x))\|\sum_{y\in T}\|\sigma(r_x(y))\|\\
&\le |B'|\sum_{x\in S}\|\sigma(c(x))\|\\
&\le B|B'|\le C.
\end{aligned}
```
For the first inequality, bound the norm of each sum over $`x`$ by the sum of the norms and then exchange the finite sums over $`x`$ and $`y`$. For the second, the inner sum is bounded by $`B'`$ by admissibility of $`r_x`$, and $`B'\le |B'|`$. Each multiplier $`\|\sigma(c(x))\|`$ is nonnegative. The third inequality uses admissibility of $`c`$ and nonnegativity of $`|B'|`$. This verifies the required bound for every $`\sigma`$ under $`p`$, completing the admissibility proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleComb.lean#L32-L40)

```lean
/-- If z is an admissible combination of the v x, x ∈ A (denominator d, size B), and each such v
x is an admissible combination of the v' (d', B'), then so is z, with any denominator e divisible by
dd' and, under p, any size C ≥ B|B'|. -/
lemma bind {e C} d' B' (H : ∀ x ∈ A, IsAdmissibleComb v' A' n d' p B' (v x)) (hd :
  d * d' ∣ e := by simp) (hB : p → B * |B'| ≤ C := by simp) : IsAdmissibleComb v' A' n e p C z := by
  obtain ⟨⟨c, hc, ⟨⟩⟩, ⟨⟩⟩ := h, hd; choose! r hr e using H
  use c.support.sum (⇑c • r), ⟨?_, ?_, ?_⟩ <;> intros <;> simp_all [↓← @linearCombination_apply α',
    sum, hc.1, Finset.mul_sum] <;> (try apply sum_mem) <;> try grind [IsAdmissibleCoeffs,
    Finset.sum_eq_zero, mul_mem, natCast_mem, mul_comm, mul_assoc]
  grw [← hB, ← hc.3 ⟨⟩, sum_mul, sum, ← le_abs_self, norm_sum_le, Finset.sum_comm, norm_mul_le]
  gcongr
  grw [← (hr _ (hc.1 _ ‹_›)).3 ⟨⟩, mul_sum, ← Finset.sum_filter_ne_zero, sum]; gcongr; aesop_cat
```
