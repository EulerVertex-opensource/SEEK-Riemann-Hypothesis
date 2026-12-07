---
type: definition
title: "Sign type of an elliptic similitude at the infinite places"
status: draft
depends_on: [grh_is_elliptic_similitude, grh_numbered_roots]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasSignType"
  module: "Lib.LocalGL.TraceFormula.ChangingSigns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/ChangingSigns.lean"
  lines: "73-75"
  statement_hash: "9133e067fc87"
  proof_hash: "d9180c2f32cc"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set, and write $`M_n(R)`$ for the matrices with rows and columns indexed by $`n`$ over $`R`$. Let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$, and let $`\iota\colon E\to\mathbb A_{E,f}`$ be the diagonal embedding. Take $`\varepsilon\colon V_E^\infty\to(n\to\mathbb Z^\times)`$, $`\nu\in\mathbb Q`$, $`y\in\mathrm{GL}_n(E)`$, $`F\subseteq M_n(\mathbb A_{E,f})`$, and $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$. Here $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb Z^\times=\{-1,1\}`$. We use the underlying matrices of $`x`$ and $`y`$ in matrix expressions. A ring map applied to a matrix acts entrywise, and $`A^*`$ denotes conjugate transpose using the CM involution on $`E`$, its induced involution on the finite adeles, or complex conjugation on $`\mathbb C`$, according to the coefficient ring.

Let $`P\in E[T]`$ be the characteristic polynomial of $`y`$. For each infinite place $`w`$, let $`a_w=\alpha_{\Phi_w,P}\colon n\hookrightarrow\mathbb C`$ be the [chosen numbering of the roots](grh_numbered_roots.md) of $`P`$ under $`\Phi_w`$. It enumerates the roots of the coefficientwise image $`\Phi_w(P)`$ when its root multiset consists of exactly $`|n|`$ distinct roots. Otherwise the injection is arbitrary. Let $`p_w\in\mathbb C[T]`$ be the Lagrange interpolating polynomial on all these nodes, with values $`p_w(a_w(i))=\varepsilon(w)(i)`$ for every $`i\in n`$. Explicitly,

```math
p_w(T)=\sum_{i\in n}\varepsilon(w)(i)\prod_{\substack{j\in n\\j\ne i}}\frac{T-a_w(j)}{a_w(i)-a_w(j)}.
```

The signs are viewed in $`\mathbb C`$, and the empty sum is zero. We say that $`y`$ has sign type $`\varepsilon`$ (with multiplier $`\nu`$, Gram set $`F`$, at $`x`$) if there exists a single matrix $`\beta\in M_n(E)`$ satisfying all of the following conditions.

1. The polynomial $`P`$ is irreducible in $`E[T]`$, the rational number $`\nu`$ is nonzero, and $`y^*\beta y=\nu\beta`$ with $`\nu`$ viewed in $`E`$. For every infinite place $`w`$ and every root $`r`$ in the root multiset of $`\Phi_w(P)`$, one has $`r\overline r=\nu`$ with $`\nu`$ viewed in $`\mathbb C`$. That is, $`y`$ [is an elliptic similitude](grh_is_elliptic_similitude.md) of $`\beta`$ with multiplier $`\nu`$.
2. The matrix $`x^*\iota(\beta)x`$ belongs to $`F`$.
3. For every infinite place $`w`$, the complex matrix $`\Phi_w(\beta)\,p_w(\Phi_w(y))`$ is positive definite. Here polynomial evaluation is in the complex matrix algebra, and positive definite means Hermitian with $`v^*Av`$ a strictly positive real number for every nonzero $`v\in\mathbb C^n`$, where $`A`$ is the matrix in question.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/ChangingSigns.lean#L73-L75)

```lean
/-- (x, y) has type ε: y has irreducible characteristic polynomial with complex roots satisfying
r r̄ = ν, and some β over E has yᴴβy = νβ, xᴴβx ∈ F and βp_w(y) positive definite at each
infinite w, p_w interpolating the signs ε_w at the numbered roots. -/
def HasSignType (ε : _ → n → ℤˣ) ν (y : GL n E) (F : Set _) (x : GL n (𝔸f E)) := ∃ β,
  IsEllipticSimilitude ν y β ∧ xᴴ * β.map (↑) * x.1 ∈ F ∧ ∀ w, (β.map (Φ w) *
  (interpolate univ (numberedRoots (Φ w) y.1.charpoly) (ε w ·)).aeval (y.1.map (Φ w))).PosDef
```
