---
type: lemma
title: "Images of ℤ-integral elements under a ring homomorphism into an ultrametric normed field have norm at most 1"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "norm_le_one_of_isIntegral"
  module: "Lib.ClassField.Places.UnramifiedCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/UnramifiedCharacters.lean"
  lines: "20-21"
  statement_hash: "1c9c41b1a978"
  proof_hash: "4b320241cdc4"
---

## Statement

Let $`F`$ be a normed field whose metric is ultrametric, so $`\|a+b\|\le\max(\|a\|,\|b\|)`$ for all $`a,b\in F`$. Let $`R`$ be a commutative ring and let $`\iota:R\to F`$ be a ring homomorphism. For every $`x\in R`$, if $`x`$ is integral over $`\mathbb Z`$, then

```math
\|\iota(x)\|\le 1 .
```

Here $`x`$ is integral over $`\mathbb Z`$ if there is a monic $`f\in\mathbb Z[T]`$ with $`f(x)=0`$ in $`R`$. The field $`F`$ may have any characteristic.

## Proof

Write $`y=\iota(x)\in F`$.

**Step 1: integers have norm at most 1 in $`F`$.** We have $`\|1\|=1`$ and $`\|-a\|=\|a\|`$. By the ultrametric inequality, $`\|a+1\|\le\max(\|a\|,1)`$. Induction on $`m\ge 0`$ gives $`\|m\cdot 1_F\|\le 1`$. Negation then gives $`\|m\cdot 1_F\|\le 1`$ for all $`m\in\mathbb Z`$.

**Step 2: apply $`\iota`$ to the integral equation.** Since $`x`$ is integral over $`\mathbb Z`$, there are an integer $`n\ge 0`$ and integer coefficients $`a_i`$ for $`0\le i< n`$ with

```math
x^n+\sum_{i=0}^{n-1}(a_i\cdot 1_R)\,x^i=0 \quad\text{in } R .
```

As $`\iota`$ is a ring homomorphism, $`\iota(a_i\cdot 1_R)=a_i\cdot 1_F`$. Hence

```math
y^n=-\sum_{i=0}^{n-1}(a_i\cdot 1_F)\,y^i .
```

If $`n=0`$, the integral equation for $`x`$ says $`1=0`$ in $`R`$, so $`R`$ is the zero ring. Then $`x=0`$ and $`\iota(x)=0`$, so $`\|y\|=0\le1`$. Assume from now on that $`n\ge1`$.

**Step 3: contradiction if $`\|y\|>1`$.** Suppose $`\|y\|>1`$. Repeated use of the ultrametric inequality gives

```math
\|y\|^n=\|y^n\|\le\max_{0\le i< n}\|a_i\cdot 1_F\|\,\|y\|^i\le\max_{0\le i< n}\|y\|^i=\|y\|^{n-1}.
```

The last equality holds because $`\|y\|>1`$, so $`i\mapsto\|y\|^i`$ is increasing. Since $`\|y\|>1`$ and $`\|y\|^{n-1}>0`$, we get $`\|y\|^{n-1}<\|y\|^n`$. This contradicts the display above. Therefore $`\|y\|\le 1`$, that is, $`\|\iota(x)\|\le1`$. $`\qquad\blacksquare`$

**Valuation formulation.** The norm defines a valuation $`v:F\to\mathbb R_{\ge0}`$ by $`v(a)=\|a\|`$ because the metric is ultrametric. Pulling back along $`\iota`$ gives the valuation $`v\circ\iota`$ on $`R`$. Its ring of integers is the subring $`O=\{z\in R:v(\iota(z))\le1\}`$. The argument of Steps 2 and 3 shows more generally that an element integral over the ring of integers of a valuation has valuation at most $`1`$. In the tower $`\mathbb Z\to O\to R`$, integrality of $`x`$ over $`\mathbb Z`$ implies integrality over $`O`$. Thus $`v(\iota(x))\le1`$, which is $`\|\iota(x)\|\le1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/UnramifiedCharacters.lean#L20-L21)

```lean
lemma norm_le_one_of_isIntegral {R} [CommRing R] (ι : R →+* F) {x} : IsIntegral ℤ x → ‖ι x‖ ≤ 1 :=
    ((integer.integers (valuation.comap ι)).mem_of_integral ·.tower_top)
```
