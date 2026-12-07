---
type: definition
title: "The square law for matrix functions and their partners"
status: draft
depends_on: [grh_is_partner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SquareLaw"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "69-72"
  statement_hash: "bb80b9ba0845"
  proof_hash: "a9d42c4b85d7"
---

## Statement

Let $`R`$ be a finite commutative ring, let $`a,b,n`$ be finite index sets, and let $`\sigma\colon b\sqcup a\xrightarrow{\sim}n`$ be a bijection. Fix a multiplicative character $`\chi\colon R\to\mathbb C`$, a scalar $`c\in\mathbb C`$, and functions $`L\colon\mathrm{Mat}_{a\times n}(R)\to\mathbb C`$ and $`L'\colon\mathrm{Mat}_{n\times b}(R)\to\mathbb C`$. Write $`\mathrm{GL}_I(R)`$ for the group of invertible matrices with rows and columns indexed by $`I`$. We say that $`(L,L')`$ satisfies the square law with constant $`c`$ for $`(\chi,\sigma)`$ if the following three conditions hold.

- For every $`k\in\mathrm{GL}_a(R)`$ and every $`x\in\mathrm{Mat}_{a\times n}(R)`$, $`L(kx)=\chi(\det k)L(x)`$.
- For every $`k\in\mathrm{GL}_b(R)`$ and every $`y\in\mathrm{Mat}_{n\times b}(R)`$, $`L'(yk)=\chi(\det k)L'(y)`$.
- For every $`\Phi\colon\mathrm{Mat}_{a\times n}(R)\to\mathbb C`$ and every $`\Psi\colon\mathrm{Mat}_{n\times b}(R)\to\mathbb C`$ such that $`\Phi`$ and $`\Psi`$ are [partners](grh_is_partner.md) for $`(R,\sigma,\chi)`$, with the full ring $`R`$ as the subring, one has

```math
\sum_{y\in\mathrm{Mat}_{n\times b}(R)}\Psi(y)L'(y)
= c\sum_{x\in\mathrm{Mat}_{a\times n}(R)}\Phi(x)L(x).
```

For this full subring the matrices allowed in the partner condition range over all of $`\mathrm{GL}_n(R)`$. With $`\iota_b`$ and $`\iota_a`$ the inclusions into $`b\sqcup a`$, define $`X_k(i,j)=(k^{-1})_{\sigma(\iota_a(i)),j}`$ for $`(i,j)\in a\times n`$ and $`Y_k(i,j)=k_{i,\sigma(\iota_b(j))}`$ for $`(i,j)\in n\times b`$. The partner condition requires that every $`x`$ with $`\Phi(x)\ne0`$ equal $`X_k`$ for some $`k\in\mathrm{GL}_n(R)`$, that every $`y`$ with $`\Psi(y)\ne0`$ equal $`Y_k`$ for some $`k\in\mathrm{GL}_n(R)`$, and that $`\Phi(X_k)=\chi(\det k)\Psi(Y_k)`$ for every $`k\in\mathrm{GL}_n(R)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SquareLawFourier.lean#L69-L72)

```lean
/-- L and L′ transform by χ∘det under left, respectively right, multiplication by invertible
matrices, and ΣΨL′ = c·ΣΦL for all partners Φ, Ψ (`IsPartner`). -/
structure SquareLaw σ c (L : Matrix a n R → ℂ) (L' : Matrix n b R → ℂ) where
  left_mul (k : GL a R) x : L (k.1 * x) = χ k.1.det * L x
  right_mul (k : GL b R) y : L' (y * k.1) = χ k.1.det * L' y
  partners Φ Ψ : IsPartner ⊤ σ χ Φ Ψ → ∑ y, Ψ y * L' y = c * ∑ x, Φ x * L x
```
