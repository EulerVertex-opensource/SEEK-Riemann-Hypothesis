---
type: lemma
title: "The root discriminant of a number field is strictly positive"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "rootDiscr_pos"
  module: "Lib.General.Analysis.ZpowSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/ZpowSum.lean"
  lines: "39-39"
  statement_hash: "234e9d0c1317"
  proof_hash: "7cea774fc6ea"
---

## Statement

Let $`K`$ be a number field, that is, a field of characteristic $`0`$ with $`[K:\mathbb{Q}]<\infty`$. Here $`K`$ is an arbitrary number field. The hypothesis of total complexity is not assumed. Let $`d_K=\mathrm{discr}(K)\in\mathbb{Z}`$ be the discriminant of $`K`$, which is the discriminant of $`\mathcal{O}_K`$ over $`\mathbb{Z}`$. Let $`n=[K:\mathbb{Q}]`$. The root discriminant is the real number

```math
\mathrm{rd}(K)=|d_K|^{1/n},
```

where the real power has exponent $`1/n`$. Claim:

```math
\forall K \text{ a number field},\quad 0<\mathrm{rd}(K).
```

## Proof

Let $`K`$ be a number field, $`d_K=\mathrm{discr}(K)`$ and $`n=[K:\mathbb{Q}]`$.

**Step 1: $`d_K\neq 0`$.** By the definition of a number field, $`n`$ is finite, and $`1_K\neq 0`$ gives $`n\ge 1`$. Each $`\alpha\in K`$ is algebraic over $`\mathbb{Q}`$, since $`1,\alpha,\ldots,\alpha^n`$ are linearly dependent over $`\mathbb{Q}`$. Its minimal polynomial $`f\in\mathbb{Q}[X]`$ is irreducible. In characteristic zero, $`f'\neq 0`$ and $`\deg f'<\deg f`$, so $`\gcd(f,f')=1`$. A Bézout identity for $`f`$ and $`f'`$ rules out a common root in an algebraic closure, so $`f`$ has no repeated roots. Thus $`K/\mathbb{Q}`$ is separable.

For $`a\in K`$, write $`m_a(z)=az`$ for the multiplication endomorphism of the $`\mathbb{Q}`$-vector space $`K`$. By definition, $`\mathrm{Tr}_{K/\mathbb{Q}}(a)=\mathrm{tr}_{\mathbb{Q}}(m_a)`$. The form

```math
B(x,y)=\mathrm{Tr}_{K/\mathbb{Q}}(xy)
```

is $`\mathbb{Q}`$-bilinear by linearity of $`a\mapsto m_a`$ and of the endomorphism trace, and symmetric by commutativity of multiplication in $`K`$.

Multiplication by $`1_K`$ is the identity. Its matrix in any $`\mathbb{Q}`$-basis of $`K`$ is the $`n\times n`$ identity matrix, so

```math
\mathrm{Tr}_{K/\mathbb{Q}}(1_K)=n\neq 0
```

in $`\mathbb{Q}`$. For any $`x\in K`$ with $`x\neq 0`$, taking $`y=x^{-1}`$ gives

```math
B(x,x^{-1})=\mathrm{Tr}_{K/\mathbb{Q}}(1_K)=n\neq 0.
```

Thus the left radical is zero, and symmetry gives the same conclusion for the right radical. Therefore $`B`$ is nondegenerate.

In particular, $`x\mapsto B(x,\cdot)`$ is an injective $`\mathbb{Q}`$-linear map from $`K`$ to its dual. Both spaces have dimension $`n`$, so the map is an isomorphism. In a basis $`(b_i)_{i=1}^n`$ of $`K`$ and its dual basis, its matrix has $`(i,j)`$-entry $`B(b_j,b_i)=\mathrm{Tr}_{K/\mathbb{Q}}(b_i b_j)`$. This Gram matrix is therefore invertible and has nonzero determinant.

Now take $`(b_i)_{i=1}^n`$ to be a $`\mathbb{Z}`$-basis of $`\mathcal{O}_K`$, which is also a $`\mathbb{Q}`$-basis of $`K`$. By the discriminant formula,

```math
d_K=\det\big(\mathrm{Tr}_{K/\mathbb{Q}}(b_i b_j)\big)_{i,j}\neq 0.
```

**Step 2: $`|d_K|>0`$ in $`\mathbb{R}`$.** The integer $`d_K`$ is nonzero, so its image in $`\mathbb{R}`$ is nonzero, because the inclusion $`\mathbb{Z}\hookrightarrow\mathbb{R}`$ is injective. Therefore

```math
|d_K|>0 .
```

The strict inequality follows because the absolute value of a nonzero real number is positive and the embedding preserves the nonvanishing of the discriminant.

**Step 3: positive base gives positive power.** For real $`x>0`$ and any real $`y`$, we have $`x^y=\exp(y\log x)>0`$. Thus every real power of a positive real number is positive. Apply it with $`x=|d_K|`$ and $`y=1/n`$. The value of $`y`$ is irrelevant, so no case split on $`n`$ is needed. This gives

```math
0<|d_K|^{1/n}=\mathrm{rd}(K).
```

The total-complexity hypothesis is not used anywhere. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/ZpowSum.lean#L39-L39)

```lean
lemma rootDiscr_pos : 0 < rootDiscr K := Real.rpow_pos_of_pos (by simp [discr_ne_zero]) _
```
