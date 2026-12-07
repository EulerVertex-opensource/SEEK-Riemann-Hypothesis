---
type: lemma
title: "Left multiplication of a partner function by an integral invertible matrix"
status: draft
source:
  kind: note
depends_on: [grh_exists_first_cols_eq_mul]
uses_definitions: [grh_is_partner]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsPartner.left_mul"
  module: "Lib.General.LinearAlgebra.PartnerAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartnerAlgebra.lean"
  lines: "116-119"
---

## Statement

Let $`R`$ be a commutative ring, let $`O\subseteq R`$ be a subring, let $`a`$, $`b`$, $`n`$ be finite index sets, and let $`e\colon b\sqcup a\xrightarrow{\sim}n`$ be a bijection. Let $`\chi`$ be a multiplicative character of $`R`$ with values in $`\mathbb C`$, and let $`\Phi\colon\mathrm{Mat}_{a\times n}(R)\to\mathbb C`$ and $`\Psi\colon\mathrm{Mat}_{n\times b}(R)\to\mathbb C`$ be [partners](../definitions/grh_is_partner.md) for $`(O,e,\chi)`$. Then for every $`g\in\mathrm{GL}_a(R)`$ lying in the integral general linear group $`\mathrm{GL}_a(O)`$ and every $`x\in\mathrm{Mat}_{a\times n}(R)`$,

```math
\chi(\det g)\,\Phi(gx)=\Phi(x).
```

## Proof

Write $`X_k`$ and $`Y_k`$ as in the definition of [partners](../definitions/grh_is_partner.md), for $`k\in\mathrm{GL}_n(O)`$.

Suppose first that $`x=X_k`$ for some $`k\in\mathrm{GL}_n(O)`$. By [the block-replacement lemma](grh_exists_first_cols_eq_mul.md), applied with the identity in the $`b`$ block and with $`g`$ in the $`a`$ block, there is $`j\in\mathrm{GL}_n(O)`$ with

```math
Y_j=Y_k,\qquad X_j=gX_k,\qquad \det(j)\det(g)=\det(k).
```

The partner identity at $`j`$ and at $`k`$ and the multiplicativity of $`\chi`$ give

```math
\chi(\det g)\,\Phi(gx)=\chi(\det g)\chi(\det j)\,\Psi(Y_j)=\chi(\det k)\,\Psi(Y_k)=\Phi(x).
```

Suppose now that $`x`$ is not of the form $`X_k`$. Then $`\Phi(x)=0`$ by the support condition on $`\Phi`$. If $`\Phi(gx)\ne0`$, the same condition gives $`gx=X_k`$ for some $`k\in\mathrm{GL}_n(O)`$. Since $`g^{-1}\in\mathrm{GL}_a(O)`$, the block-replacement lemma with $`g^{-1}`$ in the $`a`$ block gives $`j\in\mathrm{GL}_n(O)`$ with $`X_j=g^{-1}X_k=x`$, a contradiction. Hence $`\Phi(gx)=0`$ and both sides vanish.

## Formalization

```lean
/-- If Φ, Ψ are partners for χ, then χ(det g)·Φ(gx) = Φ(x) for all g in GL_a(O) and all a × n
matrices x. -/
lemma left_mul {g x} (m : g ∈ intGL a O) : χ g.1.det * Φ (g.1 * x) = Φ x
```
