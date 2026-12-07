---
type: definition
title: "The $\\ell$-adic character attached to an algebraic Hecke character"
status: draft
source:
  kind: textbook
  paper_id: serre_abelian_ladic_representations
  location: "Ch. II, §2.3, definition (***) of ε_ℓ, p. II-11 (PDF p. 61); §2.4, Exercise, p. II-17 (PDF p. 67); §2.5, φ_ℓ = φ ∘ ε_ℓ, p. II-18 (PDF p. 68)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with finite idele group $`\mathbb A_{K,f}^\times`$, and let $`\mathrm{Art}_K\colon\mathbb A_K^\times\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ be the global Artin map, normalized so that uniformizers at finite places map to arithmetic Frobenius elements. An algebraic Hecke character of $`K`$, in finite-idelic form, is a pair $`(\chi,m)`$ consisting of a homomorphism $`\chi\colon\mathbb A_{K,f}^\times\to\mathbb C^\times`$ with open kernel and integers $`m=(m_\sigma)_\sigma`$, indexed by the field embeddings $`\sigma\colon K\to\mathbb C`$ (the infinity type), such that

```math
\chi(a)=\prod_\sigma\sigma(a)^{m_\sigma}\qquad\text{for every }a\in K^\times,
```

with $`a`$ embedded diagonally. These pairs form a group under pointwise multiplication of the characters and addition of infinity types.

Let $`\ell`$ be a prime and $`\iota\colon\mathbb C\to\overline{\mathbb Q}_\ell`$ a field isomorphism. For each $`\sigma`$ let $`v(\sigma)`$ be the place of $`K`$ above $`\ell`$ at which $`\iota\circ\sigma`$ is continuous, and extend $`\iota\circ\sigma`$ continuously to $`K_{v(\sigma)}`$. The $`\ell`$-adic character attached to $`(\chi,m)`$ and $`\iota`$ is the unique continuous homomorphism

```math
\psi_{\chi,\iota}\colon\mathrm{Gal}(\overline K/K)\to\overline{\mathbb Q}_\ell^\times
```

such that, for every idele $`x`$ with finite part $`x_f`$ and components $`x_v`$,

```math
\psi_{\chi,\iota}\bigl(\mathrm{Art}_K(x)\bigr)=\iota\bigl(\chi(x_f)\bigr)\prod_\sigma(\iota\circ\sigma)\bigl(x_{v(\sigma)}\bigr)^{-m_\sigma}.
```

Its existence and uniqueness is the theorem on the Galois character attached to an algebraic Hecke character. By uniqueness, $`(\chi,m)\mapsto\psi_{\chi,\iota}`$ is a group homomorphism from algebraic Hecke characters to continuous characters of $`\mathrm{Gal}(\overline K/K)`$.
