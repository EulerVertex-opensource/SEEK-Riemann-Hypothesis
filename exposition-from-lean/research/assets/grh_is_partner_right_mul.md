---
type: lemma
title: "Right multiplication law for the second partner function"
status: draft
source:
  kind: note
depends_on: [grh_exists_first_cols_eq_mul]
uses_definitions: [grh_is_partner, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPartner.right_mul"
  module: "Lib.General.LinearAlgebra.PartnerAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartnerAlgebra.lean"
  lines: "121-123"
  statement_hash: "4adedfbb15b4"
  proof_hash: "4a2c6b01c14d"
---

## Statement

Let $`R`$ be a commutative ring, let $`a,b,n`$ be finite index sets, let $`O\subseteq R`$ be a subring, and let $`e\colon b\sqcup a\to n`$ be a bijection. For a finite index set $`s`$, write $`\mathrm{GL}_s(O)`$ for the integral general linear group, the image in $`\mathrm{GL}_s(R)`$ of the invertible $`s\times s`$ matrices over $`O`$. For $`k\in\mathrm{GL}_n(R)`$, let $`k[\ast,b]\in R^{n\times b}`$ be the columns of $`k`$ indexed by $`e(\mathrm{inl}(i))`$ for $`i\in b`$, and let $`k^{-1}[a,\ast]\in R^{a\times n}`$ be the rows of $`k^{-1}`$ indexed by $`e(\mathrm{inr}(i))`$ for $`i\in a`$.

Let $`\chi`$ be a multiplicative character of $`R`$ with values in $`\mathbb C`$ (multiplicative, $`\chi(1)=1`$, and zero off the units), and let $`\Phi\colon R^{a\times n}\to\mathbb C`$ and $`\Psi\colon R^{n\times b}\to\mathbb C`$. Assume that every $`x`$ with $`\Phi(x)\ne0`$ equals $`k^{-1}[a,\ast]`$ for some $`k\in\mathrm{GL}_n(O)`$, and that every $`y`$ with $`\Psi(y)\ne0`$ equals $`k[\ast,b]`$ for some $`k\in\mathrm{GL}_n(O)`$. Assume also that for every $`k\in\mathrm{GL}_n(O)`$,
```math
\Phi(k^{-1}[a,\ast])=\chi(\det k)\,\Psi(k[\ast,b]).
```
That is, $`\Phi`$ and $`\Psi`$ are [partners](../definitions/grh_is_partner.md) for $`(O,e,\chi)`$. Then for every $`g\in\mathrm{GL}_b(O)`$ and every $`y\in R^{n\times b}`$,
```math
\Psi(yg)\,\chi(\det g)=\Psi(y).
```
Matrix products and determinants use the underlying matrices over $`R`$.

## Proof

We may assume $`\Psi(y)\ne0`$ or $`\Psi(yg)\ne0`$. Then the support condition, combined with right multiplication by $`e_*\mathrm{diag}(g^{\pm1},1)\in\mathrm{GL}_n(O)`$ (where $`e_*`$ denotes [relabelling along the given bijection](../definitions/grh_reindex_gl.md)), gives $`y=k[\ast,b]`$ for some $`k\in\mathrm{GL}_n(O)`$. The matrix $`j=k\cdot e_*\mathrm{diag}(g,1)\in\mathrm{GL}_n(O)`$ satisfies $`j[\ast,b]=yg`$, $`j^{-1}[a,\ast]=k^{-1}[a,\ast]`$ and $`\det j=\det k\det g`$. So the partner identity for $`j`$ and for $`k`$ gives $`\chi(\det k)\chi(\det g)\Psi(yg)=\chi(\det k)\Psi(y)`$, and $`\chi(\det k)\ne0`$ because $`\det k`$ is a unit.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartnerAlgebra.lean#L121-L123)

```lean
lemma right_mul g (m : g ∈ intGL b O) y : Ψ (y * g.1) * χ g.1.det = Ψ y := by grind +splitImp
  [χ.apply_ne_zero_iff, inv_mem m, exists_firstCols_eq_mul e (f := 1), Matrix.one_mul,
    mul_nonsing_inv_cancel_right]
```
