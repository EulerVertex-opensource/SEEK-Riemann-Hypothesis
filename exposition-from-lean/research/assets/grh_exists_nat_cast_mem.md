---
type: lemma
title: "Every rational prime belongs to a finite prime of a number field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "FinPlace.exists_natCast_mem"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "15-17"
  statement_hash: "bda7fb43e8ed"
  proof_hash: "ee2f0f61e27a"
---

## Statement

For every number field $`F`$ and every prime natural number $`p`$, there exists a finite place $`w\in\Sigma_f(F)`$ such that

```math
p\cdot 1_{\mathcal O_F}\in \mathfrak p_w.
```

Here $`\mathcal O_F`$ is the ring of integers of $`F`$, and $`\Sigma_f(F)=\mathrm{Spec}^{(1)}(\mathcal O_F)`$ consists of its nonzero prime ideals; $`\mathfrak p_w`$ denotes the underlying ideal.

## Proof

Let $`F`$ be a number field, so $`F`$ has characteristic zero and $`n=[F:\mathbb Q]<\infty`$. Let $`\mathcal O_F`$ be the integral closure of $`\mathbb Z`$ in $`F`$, and let $`p\in\mathbb N`$ be prime. The unique unital ring homomorphism $`\mathbb Z\to F`$ is injective because $`\mathrm{char}(F)=0`$. Its image lies in $`\mathcal O_F`$ because the image of each $`m\in\mathbb Z`$ is a root of the monic polynomial $`T-m\in\mathbb Z[T]`$. Write $`\iota\colon\mathbb Z\hookrightarrow\mathcal O_F`$ for the resulting inclusion.

**Step 1 ($`p\mathcal O_F`$ is a proper ideal).**
Set $`p\mathcal O_F=\iota(p)\mathcal O_F\subseteq\mathcal O_F`$. Suppose that $`1_{\mathcal O_F}\in p\mathcal O_F`$, so $`1_{\mathcal O_F}=\iota(p)x`$ for some $`x\in\mathcal O_F`$. Since $`x`$ is integral over $`\mathbb Z`$, a monic polynomial over $`\mathbb Z`$ vanishes at $`x`$. Its degree $`d`$ is at least one because the constant monic polynomial $`1`$ does not vanish in $`F`$. Thus there are $`c_0,\dots,c_{d-1}\in\mathbb Z`$ such that

```math
x^d+\sum_{k=0}^{d-1}\iota(c_k)x^k=0
```

in $`\mathcal O_F`$. Multiplying by $`\iota(p)^d`$, substituting $`\iota(p)x=1_{\mathcal O_F}`$, and using that $`\iota`$ is a unital ring homomorphism gives

```math
\iota\Bigl(1+p\sum_{k=0}^{d-1}c_k p^{d-1-k}\Bigr)=0.
```

Since $`d-1-k\ge0`$ for $`0\le k\le d-1`$, the sum $`m=\sum_{k=0}^{d-1}c_k p^{d-1-k}`$ is an integer. Injectivity of $`\iota`$ gives $`1+pm=0`$ in $`\mathbb Z`$. This implies $`p\mid 1`$, contradicting $`p\ge2`$. Hence $`1_{\mathcal O_F}\notin p\mathcal O_F`$.

**Step 2 ($`p\mathcal O_F`$ is contained in a prime ideal).**
Let $`R=\mathcal O_F/p\mathcal O_F`$, and let $`\pi\colon\mathcal O_F\to R`$ be the quotient ring homomorphism. Since $`1_{\mathcal O_F}\notin p\mathcal O_F`$, the ring $`R`$ is nonzero, commutative, and unital. Since $`p`$ is prime, $`\mathbb F_p=\mathbb Z/(p)`$ is a field. The scalar action $`(a+(p))\cdot(y+p\mathcal O_F)=\iota(a)y+p\mathcal O_F`$ makes $`R`$ an $`\mathbb F_p`$-vector space. It is well defined because $`\iota(p)\mathcal O_F=p\mathcal O_F`$.

We show that $`\dim_{\mathbb F_p}R\le n`$. Take any $`y_1,\dots,y_{n+1}\in\mathcal O_F`$. The inclusion $`\mathbb Z\hookrightarrow F`$ extends uniquely to a field embedding $`\mathbb Q\hookrightarrow F`$, making $`F`$ an $`n`$-dimensional $`\mathbb Q`$-vector space. Hence $`y_1,\dots,y_{n+1}`$ are $`\mathbb Q`$-linearly dependent. There exist $`q_1,\dots,q_{n+1}\in\mathbb Q`$, not all zero, with $`\sum_{i=1}^{n+1}q_i y_i=0`$ in $`F`$. Write $`q_i=u_i/D`$ with a common denominator $`D\in\mathbb Z_{>0}`$ and integers $`u_1,\dots,u_{n+1}`$ not all zero. Multiplying by $`D`$ in $`F`$ gives

```math
\sum_{i=1}^{n+1}\iota(u_i)y_i=0
```

in $`\mathcal O_F\subseteq F`$. The set of nonnegative integers $`s`$ such that $`p^s\mid u_i`$ for all $`i`$ contains $`0`$, since $`p^0=1`$. Fix an index $`j`$ with $`u_j\ne0`$. Every such $`s`$ satisfies $`p^s\le |u_j|`$, so the set is finite because $`p\ge2`$. Let $`r`$ be its maximum and set $`b_i=u_i/p^r\in\mathbb Z`$. If every $`b_i`$ were divisible by $`p`$, then $`r+1`$ would belong to the set. Thus $`p\nmid b_{i_0}`$ for some index $`i_0`$. We have

```math
\iota(p)^r\sum_{i=1}^{n+1}\iota(b_i)y_i=\sum_{i=1}^{n+1}\iota(u_i)y_i=0
```

in $`F`$. Since $`F`$ is a field of characteristic zero and $`p\ge2`$, we have $`\iota(p)^r\ne0`$. Cancelling gives $`\sum_{i=1}^{n+1}\iota(b_i)y_i=0`$ in $`\mathcal O_F`$. Applying $`\pi`$ gives

```math
\sum_{i=1}^{n+1}(b_i+(p))\cdot\pi(y_i)=0
```

in $`R`$, with $`b_{i_0}+(p)\ne0`$ in $`\mathbb F_p`$. Since $`\pi`$ is surjective, any $`n+1`$ elements of $`R`$ are $`\mathbb F_p`$-linearly dependent. Hence $`\dim_{\mathbb F_p}R\le n`$ and $`|R|\le p^n<\infty`$.

The set of proper ideals of $`R`$ is finite and contains $`(0)`$ because $`1_R\ne0_R`$. A proper ideal $`\overline P`$ of largest cardinality is maximal. Hence $`R/\overline P`$ is a field and therefore an integral domain, so $`\overline P`$ is prime. Let $`P=\pi^{-1}(\overline P)\subseteq\mathcal O_F`$. The inverse image is an ideal because $`\pi`$ is a ring homomorphism. It is proper because $`\pi(1_{\mathcal O_F})=1_R\notin\overline P`$. If $`xy\in P`$, then $`\pi(x)\pi(y)\in\overline P`$, so $`\pi(x)\in\overline P`$ or $`\pi(y)\in\overline P`$. Thus $`x\in P`$ or $`y\in P`$, proving that $`P`$ is prime. Moreover, $`p\mathcal O_F=\ker\pi\subseteq P`$.

**Step 3 ($`\iota^{-1}(P)=(p)`$).**
Since $`\iota`$ is a unital ring homomorphism and $`P`$ is prime, the inverse image $`\iota^{-1}(P)`$ is an ideal of $`\mathbb Z`$ with $`1_{\mathbb Z}\notin\iota^{-1}(P)`$, because $`\iota(1_{\mathbb Z})=1_{\mathcal O_F}\notin P`$. Since $`\iota(p)\in p\mathcal O_F\subseteq P`$, we have $`p\in\iota^{-1}(P)`$ and therefore $`(p)\subseteq\iota^{-1}(P)`$. Conversely, let $`m\in\iota^{-1}(P)`$. If $`p\nmid m`$, then $`\gcd(m,p)=1`$ since $`p`$ is prime. Bézout's identity gives $`u,v\in\mathbb Z`$ with $`um+vp=1`$, which forces $`1\in\iota^{-1}(P)`$ and gives a contradiction. Hence $`p\mid m`$, so $`m\in(p)`$. Thus

```math
\iota^{-1}(P)=(p).
```

Since $`p\in(p)`$, this equality implies $`\iota(p)=p\cdot1_{\mathcal O_F}\in P`$. As $`p`$ is prime, $`p\ne0`$. Injectivity of $`\iota`$ gives $`\iota(p)\ne0`$. Thus $`P`$ is not the zero ideal.

Consequently $`P`$, together with its primality and nonzeroness, defines an element $`w`$ of the set of nonzero prime ideals of $`\mathcal O_F`$, hence of $`\Sigma_f(F)`$. Its underlying ideal is $`P`$, so $`p\cdot1_{\mathcal O_F}\in \mathfrak p_w`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L15-L17)

```lean
lemma FinPlace.exists_natCast_mem : ∃ w : FinPlace F, ↑p ∈ w.1 :=
  (span {(p : ℤ)}).nonempty_primesOver (S := 𝓞 F).elim
  fun ⟨P, i, ⟨e⟩⟩ ↦ ⟨⟨P, i, (by simp [·, NeZero.ne] at e)⟩, by simpa using e.le⟩
```
