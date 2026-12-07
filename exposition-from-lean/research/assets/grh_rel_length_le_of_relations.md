---
type: lemma
title: "Colength bound from unit relations among few elements"
status: draft
source:
  kind: note
depends_on: [lib_length_additive_submodule_quotient]
uses_definitions: []
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.relLength_le_of_relations"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "191-207"
---

## Statement

Let $`p`$ be a prime, let $`V`$ be a $`\mathbb Z_p`$-module, let $`L,L'\subseteq V`$ be $`\mathbb Z_p`$-submodules, and let $`t,m\in\mathbb N`$. Assume:

1. $`p^t x\in L'`$ for every $`x\in L`$;
2. for all $`x_0,\dots,x_m\in V`$ with $`x_j\in L`$ and $`p\,x_j\in L'`$ for every $`j`$, there are $`a_0,\dots,a_m\in\mathbb Z_p`$ and an index $`j_0`$ with $`a_{j_0}=1`$ and $`\sum_{j=0}^m a_jx_j\in L'`$.

Then

```math
\mathrm{length}_{\mathbb Z_p}\bigl(L/(L\cap L')\bigr)\le t\,m .
```

## Proof

Throughout, $`\mathrm{length}=\mathrm{length}_{\mathbb Z_p}`$ takes values in $`\mathbb N\cup\{\infty\}`$. It is the supremum of the integers $`n`$ for which a strictly increasing chain of $`n+1`$ submodules exists, as in [additivity of length](../library/eisenbud_commutative_algebra/assets/lib_length_additive_submodule_quotient.md). We use one standard fact about $`\mathbb Z_p=\{a\in\mathbb Q_p:|a|_p\le1\}`$. If $`a\in\mathbb Z_p\setminus p\mathbb Z_p`$, then $`|a|_p=1`$, so $`|a^{-1}|_p=1`$ and $`a`$ is a unit of $`\mathbb Z_p`$.

Fix $`p`$, $`V`$, $`L`$ and $`m`$. We prove the following by induction on $`t\in\mathbb N`$: for every submodule $`L'\subseteq V`$ that satisfies hypotheses 1 and 2 with this $`t`$, $`\mathrm{length}(L/(L\cap L'))\le tm`$.

**Base case $`t=0`$.** Hypothesis 1 says $`x=p^0x\in L'`$ for every $`x\in L`$, so $`L\subseteq L'`$. Then $`L/(L\cap L')=0`$ has length $`0\le0\cdot m`$.

**Induction step.** Assume the assertion for $`t`$, and let $`L'`$ satisfy hypotheses 1 and 2 with exponent $`t+1`$. Put

```math
T=\{x\in L:\ px\in L'\}.
```

This is a $`\mathbb Z_p`$-submodule of $`L`$, being the intersection of $`L`$ with the preimage of $`L'`$ under multiplication by $`p`$.

*Claim 1. The pair $`(L,T)`$ satisfies hypotheses 1 and 2 with exponent $`t`$.* Hypothesis 1: let $`x\in L`$. Then $`p^tx\in L`$, and $`p\cdot p^tx=p^{t+1}x\in L'`$ by hypothesis 1 for $`L'`$, so $`p^tx\in T`$. Hypothesis 2: let $`x_0,\dots,x_m\in V`$ with $`x_j\in L`$ and $`px_j\in T`$ for all $`j`$. Put $`x'_j=px_j`$. Then $`x'_j\in T\subseteq L`$, and $`px'_j\in L'`$ by the definition of $`T`$. Hypothesis 2 for $`L'`$, applied to $`x'_0,\dots,x'_m`$, gives $`a_0,\dots,a_m\in\mathbb Z_p`$ and $`j_0`$ with $`a_{j_0}=1`$ and $`\sum_ja_jx'_j\in L'`$. Put $`s=\sum_ja_jx_j`$. Then $`s\in L`$, since every $`x_j\in L`$, and $`ps=\sum_ja_jx'_j\in L'`$. So $`s\in T`$, which is hypothesis 2 for $`T`$ with the same $`a_j`$ and $`j_0`$.

By Claim 1 and the induction hypothesis applied to $`T`$ in place of $`L'`$, and since $`L\cap T=T`$,

```math
\mathrm{length}(L/T)\le tm. \qquad\text{(1)}
```

*Claim 2. For submodules $`T\subseteq L`$ and $`L'`$ of $`V`$,*

```math
\mathrm{length}\bigl(L/(L\cap L')\bigr)\le\mathrm{length}(L/T)+\mathrm{length}\bigl(T/(T\cap L')\bigr).
```

Put $`M=L/(L\cap L')`$ and let $`\pi\colon L\to M`$ be the projection. Let $`N=\pi(T)`$. The restriction $`\pi|_T\colon T\to N`$ is surjective with kernel $`T\cap(L\cap L')=T\cap L'`$, because $`T\subseteq L`$. So $`N\cong T/(T\cap L')`$. Next, $`M/N\cong L/(T+(L\cap L'))`$. This is the quotient of $`L/T`$ by the submodule $`(T+(L\cap L'))/T`$. By [additivity of length](../library/eisenbud_commutative_algebra/assets/lib_length_additive_submodule_quotient.md), with its consequences that quotients do not increase length and isomorphic modules have equal length,

```math
\mathrm{length}(M)=\mathrm{length}(N)+\mathrm{length}(M/N)\le\mathrm{length}\bigl(T/(T\cap L')\bigr)+\mathrm{length}(L/T).
```

*Claim 3. $`\mathrm{length}(T/(T\cap L'))\le m`$.* Put $`Q=T/(T\cap L')`$ and let $`\bar x`$ denote the class of $`x\in T`$. First, $`pQ=0`$. Indeed, for $`x\in T`$ we have $`px\in L'`$, and also $`px\in T`$: $`px\in L`$, and $`p(px)\in L'`$ because $`L'`$ is a submodule containing $`px`$. So $`px\in T\cap L'`$.

Suppose $`\mathrm{length}(Q)>m`$. Then there is a strict chain of submodules $`Q_0\subsetneq Q_1\subsetneq\dots\subsetneq Q_{m+1}`$ of $`Q`$. For $`k=1,\dots,m+1`$ choose $`y_k\in Q_k\setminus Q_{k-1}`$, and choose $`x_{k-1}\in T`$ with $`\bar x_{k-1}=y_k`$. For $`j=0,\dots,m`$ we have $`x_j\in T`$, so $`x_j\in L`$ and $`px_j\in L'`$. Hypothesis 2 for $`L'`$ gives $`a_0,\dots,a_m\in\mathbb Z_p`$ and $`j_0`$ with $`a_{j_0}=1`$ and $`\sum_ja_jx_j\in L'`$. This sum lies in $`T`$, since every $`x_j`$ does, so it lies in $`T\cap L'`$. Writing $`b_k=a_{k-1}`$, we get

```math
\sum_{k=1}^{m+1}b_ky_k=0\quad\text{in }Q,\qquad b_{j_0+1}=1.
```

Since $`1\notin p\mathbb Z_p`$, the set of $`k`$ with $`b_k\notin p\mathbb Z_p`$ is nonempty; let $`k^*`$ be its largest element. For $`k>k^*`$ write $`b_k=pc_k`$ with $`c_k\in\mathbb Z_p`$; then $`b_ky_k=c_k(py_k)=0`$ because $`pQ=0`$. Hence $`b_{k^*}y_{k^*}=-\sum_{k< k^*}b_ky_k`$. As $`b_{k^*}\notin p\mathbb Z_p`$, it is a unit of $`\mathbb Z_p`$, and

```math
y_{k^*}=-b_{k^*}^{-1}\sum_{k< k^*}b_ky_k\in Q_{k^*-1},
```

because $`y_k\in Q_k\subseteq Q_{k^*-1}`$ for $`k< k^*`$, and $`Q_{k^*-1}`$ is a submodule. This contradicts the choice $`y_{k^*}\notin Q_{k^*-1}`$. So no strict chain of $`m+2`$ submodules exists, and $`\mathrm{length}(Q)\le m`$.

*Conclusion of the step.* By Claim 2 (with $`T\subseteq L`$), (1) and Claim 3,

```math
\mathrm{length}\bigl(L/(L\cap L')\bigr)\le tm+m=(t+1)m.
```

This completes the induction. Applying it to the given $`L'`$ and $`t`$ proves the lemma. $`\blacksquare`$

## Formalization

```lean
lemma relLength_le_of_relations t (e : ∀ x ∈ L, p ^ t • x ∈ L') (h : ∀ x : Fin (m + 1) → V,
  (∀ j, x j ∈ L ∧ (p : ℤ_[p]) • x j ∈ L') → ∃ᵉ (a : _ → ℤ_[p]) (j), a j = 1 ∧ ∑ j, a j • x j ∈ L') :
  relLength L L' ≤ ↑(t * m)
```
