---
type: lemma
title: "Hermite normal form over a valuation pair"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_valuation_pair]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsValuationPair.hermite"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "58-69"
---

## Statement

Let $`A`$ be a commutative ring and $`R\subseteq A`$ a subring that is a [valuation pair](../definitions/grh_is_valuation_pair.md). Let $`n`$ and $`k`$ be finite index sets, let $`\iota\colon k\hookrightarrow n`$ be an injection, let $`y\in\mathrm{Mat}_{n\times k}(A)`$, and let $`\mathrm{wt}\colon k\to\mathbb N`$ (by default $`\mathrm{wt}=0`$). Then there are $`U\in\mathrm{GL}_n(R)`$, the integral general linear group inside $`\mathrm{GL}_n(A)`$, and $`D\in\mathrm{Mat}_{k\times k}(A)`$ such that

1. $`D`$ is block triangular for $`\mathrm{wt}`$: $`D_{ab}=0`$ whenever $`\mathrm{wt}(b)<\mathrm{wt}(a)`$;
2. $`y=U_\iota\,D`$, where $`U_\iota\in\mathrm{Mat}_{n\times k}(A)`$ consists of the columns of $`U`$ indexed by $`\iota(k)`$;
3. $`(U^{-1})^{\iota}\,y=D`$, where $`(U^{-1})^{\iota}\in\mathrm{Mat}_{k\times n}(A)`$ consists of the rows of $`U^{-1}`$ indexed by $`\iota(k)`$.

## Proof

We construct $`W\in\mathrm{GL}_n(R)`$ such that $`Wy`$ vanishes outside the rows $`\iota(k)`$ and its rows $`\iota(k)`$ form a block triangular matrix; then $`U=W^{-1}`$ works.

**Claim (one elimination step).** For $`p,q\in A`$ there is $`M\in\mathrm{GL}_2(R)`$ with $`M\binom pq=\binom g0`$ for some $`g\in A`$.

*Proof.* By the [valuation pair](../definitions/grh_is_valuation_pair.md) property there is an idempotent $`e\in R`$ with $`Rp+Rq\subseteq Rg`$, where $`g=(1-e)p+eq`$. Write $`p=rg`$ and $`q=sg`$ with $`r,s\in R`$. Since $`eg=eq`$ and $`(1-e)g=(1-e)p`$, we get $`ep=req`$ and $`(1-e)q=s(1-e)p`$. Put
```math
M=\begin{pmatrix}1-e&e\\ e-(1-e)s&(1-e)-er\end{pmatrix}.
```
Then $`M\binom pq=\binom{g}{e(p-rq)+(1-e)(q-sp)}=\binom g0`$. Moreover $`M=eM_1+(1-e)M_2`$ with $`M_1=\begin{pmatrix}0&1\\1&-r\end{pmatrix}`$ and $`M_2=\begin{pmatrix}1&0\\-s&1\end{pmatrix}`$, and $`e(1-e)=0`$, so $`\det M=-e+(1-e)`$, whose square is $`1`$. Hence $`M\in\mathrm{GL}_2(R)`$.

**Elimination.** Enumerate $`k`$ as $`a_1,\dots,a_t`$ with $`\mathrm{wt}(a_1)\le\dots\le\mathrm{wt}(a_t)`$, and put $`s_l=\{a_1,\dots,a_l\}`$. We construct $`W_0=1,W_1,\dots,W_t\in\mathrm{GL}_n(R)`$ such that, for every $`l`$ and every $`c\le l`$, the column $`a_c`$ of $`W_ly`$ vanishes in all rows outside $`\iota(s_c)`$. Given $`W_{l-1}`$, put $`a=a_l`$ and treat the rows $`i\notin\iota(s_l)`$ one at a time. For such a row $`i`$, apply the Claim to the entries of the current matrix in rows $`\iota(a)`$ and $`i`$ of column $`a`$, and multiply on the left by the element of $`\mathrm{GL}_n(R)`$ acting by $`M`$ on the coordinates $`\iota(a),i`$ and as the identity on the others. This makes the entry in row $`i`$ of column $`a`$ zero and changes only rows $`\iota(a)`$ and $`i`$. In a column $`a_c`$ with $`c< l`$, both rows are zero before the step, since $`i\notin\iota(s_l)`$ and $`\iota(a)\notin\iota(s_c)`$, so they stay zero. Rows treated earlier for column $`a`$ are not touched again. After all rows $`i\notin\iota(s_l)`$ have been treated, we obtain $`W_l`$ with the required property.

**Conclusion.** Let $`W=W_t`$ and let $`D\in\mathrm{Mat}_{k\times k}(A)`$ have entries $`D_{bc}=(Wy)_{\iota(b),c}`$. For $`c\in k`$, the column $`c`$ of $`Wy`$ vanishes outside $`\iota(s_{c'})`$, where $`c=a_{c'}`$, and every element of $`s_{c'}`$ has weight at most $`\mathrm{wt}(c)`$. Hence $`Wy`$ is zero outside the rows $`\iota(k)`$, and $`D_{bc}=0`$ whenever $`\mathrm{wt}(c)<\mathrm{wt}(b)`$, which is property 1. Put $`U=W^{-1}\in\mathrm{GL}_n(R)`$. Since only the rows $`\iota(k)`$ of $`Wy`$ are nonzero,
```math
y=W^{-1}(Wy)=U_\iota D,
```
which is property 2, and the rows $`\iota(k)`$ of $`U^{-1}y=Wy`$ are $`D`$, which is property 3.

## Formalization

```lean
lemma IsValuationPair.hermite y (wt : k → ℕ := 0) : ∃ᵉ (U ∈ intGL n R) (D : Matrix k k A),
    D.BlockTriangular wt ∧ y = U.1.submatrix id ι * D ∧ U⁻¹.1.submatrix ι id * y = D :=
```
