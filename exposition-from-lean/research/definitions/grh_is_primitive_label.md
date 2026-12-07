---
type: definition
title: "Primitive polynomial label"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsPrimitiveLabel"
  module: "New.Trace.BadShare"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/BadShare.lean"
  lines: "29-30"
  statement_hash: "717dadec7b0b"
  proof_hash: "a69fc5727ec1"
---

## Statement

A primitive label of degree $`r`$ over a finite field is a monic, squarefree, irreducible polynomial of degree $`r`$ with nonzero constant coefficient and a root satisfying the specified primitive-root conditions in the algebraic closure.

Let $`k`$ be a finite field, $`r\in\mathbb N`$, and $`c\in k[X]`$. Write $`q=|k|`$ and $`N=q^r-1`$, where subtraction is natural-number subtraction (truncated at zero). We say that $`c`$ is a primitive label of degree $`r`$ if
```math
\begin{aligned}
c\text{ is a primitive label of degree }r\iff{}& c\text{ is monic}\;\land\; c\text{ is squarefree}\;\land\;\deg c=r\;\land\;c(0)\ne0\\
&\land\;c\text{ is irreducible}\\
&\land\;\exists\xi\in\overline{k},\quad c(\xi)=0\;\land\;\xi^N=1\;\land\;\bigl(\forall\ell\in\mathbb N,\ \xi^\ell=1\Rightarrow N\mid\ell\bigr).
\end{aligned}
```
The first line says that $`c`$ is a label of degree $`r`$. Here $`c(\xi)`$ evaluates the coefficients through the canonical embedding $`k\to\overline{k}`$. Squarefree means that for every $`d\in k[X]`$, $`d^2\mid c`$ implies that $`d`$ is a unit. Irreducible means that $`c`$ is not a unit and, for every $`u,v\in k[X]`$, $`c=uv`$ implies that $`u`$ or $`v`$ is a unit. Polynomial units are precisely the nonzero constant polynomials. The degree is taken with the convention $`\deg 0=0`$; for nonzero polynomials it is the usual degree. No restriction $`r>0`$ is imposed: when $`r=0`$, $`N=0`$, with $`\xi^0=1`$ and $`0\mid\ell`$ meaning $`\ell=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/BadShare.lean#L29-L30)

```lean
def IsPrimitiveLabel r (c : k[X]) := IsLabel r c ∧ Irreducible c ∧
  ∃ ξ : AlgebraicClosure k, c.aeval ξ = 0 ∧ IsPrimitiveRoot ξ (.card k ^ r - 1)
```
