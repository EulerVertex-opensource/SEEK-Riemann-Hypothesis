---
type: lemma
title: "Reciprocity of the two normalisations of the Hecke polynomial at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hecke_poly_2, grh_hecke_poly_eval, grh_fin_place, grh_fin_place_q]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "eval_heckePoly"
  module: "Lib.Adelic.CuspForms.HeckePolyEval"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/HeckePolyEval.lean"
  lines: "8-10"
  statement_hash: "a7b3b6c139e4"
  proof_hash: "fdf8fc698a21"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite set, put $`N = |n|`$, let $`w`$ be a finite place of $`E`$ (a nonzero prime of $`\mathcal O_E`$), and let $`q = q_w = \mathrm{N}(w) \in \mathbb N`$ be its absolute norm. Let $`t : \mathbb N \to \mathbb C`$ be any sequence. (The sequence entries and the evaluation point are complex. This choice follows from the two polynomial constructions: the evaluated Hecke polynomial takes a complex parameter $`X`$ and a sequence valued in a $`\mathbb C`$-module $`W`$, and the Hecke polynomial needs $`t`$ and $`x`$ in the same commutative ring $`R`$. So $`R = W = \mathbb C`$.) Then for every $`x \in \mathbb C`$ with $`x \neq 0`$:

```math
\mathrm{eval}_x\Big(\sum_{j=0}^{N} (-1)^j\, q^{\binom{j}{2}}\, t_j\, T^{\,N-j}\Big) \;=\; x^{N}\cdot \sum_{i=0}^{N} \big((-x^{-1})^{i}\, q^{\binom{i}{2}}\big)\, t_i .
```

Here the left side is the evaluation at $`x`$ of $`P_{q,N,t}\in \mathbb C[T]`$. The right side is $`x^N`$ times $`\mathcal H_w[t](x^{-1})`$, where the scalar $`(-x^{-1})^i q^{\binom i2}\in\mathbb C`$ acts on $`t_i\in\mathbb C`$ by multiplication. In symbols: $`P_{q,N,t}(x) = x^{N}\,\mathrm{Hecke\,evaluation}(n,w,t)(x^{-1})`$ for $`x\ne 0`$.

## Proof

Write $`c_j := (-1)^j q^{\binom j2} t_j \in \mathbb C`$, with $`q`$ cast from $`\mathbb N`$ to $`\mathbb C`$.

**Step 1 (left side).** Evaluation $`\mathrm{eval}_x:\mathbb C[T]\to\mathbb C`$ is a ring homomorphism, so it commutes with finite sums. It acts by $`a\mapsto a`$ on constant polynomials and by $`T^{k}\mapsto x^{k}`$ on powers of $`T`$. Hence

```math
\mathrm{eval}_x\,P_{q,N,t} \;=\; \sum_{j\in \{0,\ldots,N\}} c_j\, x^{N-j}.
```

**Step 2 (right side).** Since $`\mathbb C`$ acts on itself by multiplication ($`a\cdot b = ab`$), the definition of $`\mathcal H_w[t]`$ gives

```math
\mathrm{Hecke\,evaluation}(n,w,t)(x^{-1}) \;=\; \sum_{i\in \{0,\ldots,N\}} (-x^{-1})^{i}\, q^{\binom i2}\, t_i .
```

Multiplying by $`x^N`$ and distributing over the finite sum gives

```math
x^{N}\,\mathrm{Hecke\,evaluation}(n,w,t)(x^{-1}) \;=\; \sum_{i\in \{0,\ldots,N\}} x^{N}\,(-x^{-1})^{i}\, q^{\binom i2}\, t_i .
```

**Step 3 (termwise comparison).** Both sides are sums over the same index set $`\{0,\ldots,N\}`$, so it suffices to show the summands agree for each $`i`$ in it. Fix such an $`i`$. Then $`i\le N`$, since $`i<N+1`$. Because $`x\neq 0`$, the quotient rule for powers gives

```math
x^{N-i} \;=\; x^{N}\,(x^{i})^{-1} \;=\; x^{N}\,(x^{-1})^{i}.
```

Here $`(x^i)^{-1}=(x^{-1})^i`$ is the standard identity for inverses of powers. Also $`(-x^{-1})^i = (-1)^i (x^{-1})^i`$. Therefore

```math
x^{N}(-x^{-1})^{i} q^{\binom i2} t_i \;=\; (-1)^i\, q^{\binom i2}\, t_i\; x^{N}(x^{-1})^{i} \;=\; (-1)^i\, q^{\binom i2}\, t_i\, x^{N-i} \;=\; c_i\, x^{N-i},
```

where the middle equality is the identity above and the rest is commutativity and associativity in $`\mathbb C`$. This is the $`i`$-th summand of Step 1.

**Step 4.** Summing the termwise equalities over $`i\in\{0,\ldots,N\}`$ gives the claimed identity. The termwise comparison uses the membership $`i\in\{0,\ldots,N\}\Rightarrow i\le N`$.

**Remark.** Assume $`N\ge1`$ and fix $`E`$, $`n`$, and $`w`$ as in [Lemma A.107](grh_eval_hecke_poly.md). For any sequence $`t:\mathbb N\to\mathbb C`$, evaluate both sides of the identity at $`x=0`$.

**Left side.** Write $`c_j=(-1)^j q^{\binom{j}{2}}t_j`$ for $`0\le j\le N`$, with $`q`$ viewed in $`\mathbb C`$. As in Step 1 of [Lemma A.107](grh_eval_hecke_poly.md), the ring homomorphism $`\mathrm{eval}_0:\mathbb C[T]\to\mathbb C`$ sends constants $`a`$ to $`a`$ and powers $`T^k`$ to $`0^k`$. In particular, $`T^0=1`$ maps to $`1`$, so $`0^0=1`$, while $`0^k=0`$ for $`k\ge1`$. For $`0\le j<N`$ we have $`N-j\ge1`$, so $`0^{N-j}=0`$. For $`j=N`$ we have $`0^{N-N}=0^0=1`$. Thus

```math
\mathrm{eval}_0\Big(\sum_{j=0}^{N}(-1)^j\,q^{\binom{j}{2}}\,t_j\,T^{N-j}\Big)
= \sum_{j=0}^{N}c_j\,0^{N-j}
= c_N
= (-1)^N q^{\binom{N}{2}}t_N.
```

**Right side.** Use the expression from Step 2 of [Lemma A.107](grh_eval_hecke_poly.md). By the conventions $`0^{-1}=0`$ and $`0^0=1`$, we have $`(-0^{-1})^0=0^0=1`$ and $`(-0^{-1})^i=0^i=0`$ for $`1\le i\le N`$. Since $`q^{\binom{0}{2}}=q^0=1`$, the finite sum $`\sum_{i=0}^{N}\big((-0^{-1})^i q^{\binom{i}{2}}\big)t_i`$ equals $`t_0\in\mathbb C`$. Because $`N\ge1`$, we have $`0^N=0`$, and hence

```math
0^N\cdot\sum_{i=0}^{N}\big((-0^{-1})^i\,q^{\binom{i}{2}}\big)\,t_i
= 0\cdot t_0
= 0.
```

**Positivity of $`q`$ and choice of $`t`$.** By [Definition A.97](../definitions/grh_fin_place.md), the finite place $`w`$ of the number field $`E`$ corresponds to a nonzero prime ideal $`\mathfrak p_w\subset\mathcal O_E`$. By [Definition A.106](../definitions/grh_fin_place_q.md), its absolute norm $`q=q_w=\mathrm{N}(\mathfrak p_w)=\#(\mathcal O_E/\mathfrak p_w)`$ is a finite integer at least $`2`$. In particular, $`q>0`$ and $`q\ne0`$ in $`\mathbb C`$. Take $`t:\mathbb N\to\mathbb C`$ with $`t_N=1`$, for instance $`t_j=1`$ for every $`j\in\mathbb N`$. Then

```math
c_N=(-1)^N q^{\binom{N}{2}}\cdot 1
= (-1)^N q^{\binom{N}{2}}
\ne 0,
```

since $`(-1)^N\in\{\pm1\}`$ and $`q^{\binom{N}{2}}`$ is a positive real number. Indeed, for $`N=1`$ we have $`\binom{1}{2}=0`$ and $`q^0=1`$. For $`N\ge2`$ we have $`\binom{N}{2}\ge1`$, so $`q>0`$ gives a positive power. The right side is $`0`$ at $`x=0`$, so the identity fails there for this choice of $`t`$. Thus the hypothesis $`x\ne0`$ is needed when $`N\ge1`$.

The only property of $`E`$ or $`w`$ used here is that $`q`$ is a positive natural number. For $`N\ge2`$, this positivity is necessary for failure at $`x=0`$. Under the convention $`\mathbb N=\{0,1,2,\ldots\}`$, if $`q=0`$ and $`N\ge2`$, then $`\binom{N}{2}\ge1`$ and $`c_N=(-1)^N 0^{\binom{N}{2}}t_N=0`$ for every $`t`$. Both sides at $`x=0`$ are then equal to $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/HeckePolyEval.lean#L8-L10)

```lean
lemma eval_heckePoly {E n} [Field E] [NumberField E] [Fintype n] (w : FinPlace E) t {x} (h :
  x ≠ 0) : (heckePoly w.q (Fintype.card n) t).eval x = x ^ Fintype.card n * heckePolyEval n w t
  x⁻¹ := by erw [Polynomial.eval_finsetSum, Finset.mul_sum]; congr!; simp_all [pow_sub₀]; ring
```
