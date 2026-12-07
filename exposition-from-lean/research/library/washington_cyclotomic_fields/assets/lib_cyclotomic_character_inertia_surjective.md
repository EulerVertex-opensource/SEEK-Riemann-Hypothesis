---
type: theorem
title: "The $\\ell$-adic cyclotomic character maps inertia at $\\ell$ onto $\\mathbb Z_\\ell^\\times$"
status: draft
source:
  kind: textbook
  paper_id: washington_cyclotomic_fields
  location: "Finite levels only: Chapter 2, discussion after Theorem 2.13, p. 15 (PDF p. 29); the profinite statement for chi_l on G_Q is not in the source"
depends_on: [lib_cyclotomic_prime_power_totally_ramified, lib_cyclotomic_galois_group, lib_cyclotomic_unramified_away_from_n]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\overline{\mathbb Q}`$ be an algebraic closure of $`\mathbb Q`$, let $`G_{\mathbb Q}=\mathrm{Gal}(\overline{\mathbb Q}/\mathbb Q)`$, and let $`\ell`$ be a prime. The $`\ell`$-adic cyclotomic character $`\chi_\ell\colon G_{\mathbb Q}\to\mathbb Z_\ell^\times`$ is the continuous homomorphism determined by

```math
\sigma(\zeta)=\zeta^{\chi_\ell(\sigma)\bmod \ell^k}\qquad\text{for every }k\ge1\text{ and every }\zeta\in\overline{\mathbb Q}\text{ with }\zeta^{\ell^k}=1 .
```

Let $`v`$ be a place of $`\overline{\mathbb Q}`$ above $`\ell`$, given by a valuation ring $`B\subset\overline{\mathbb Q}`$ whose maximal ideal contains $`\ell`$, and let $`I_v\subseteq G_{\mathbb Q}`$ be its inertia group, the set of $`\sigma`$ with $`\sigma(B)=B`$ acting trivially on the residue field of $`B`$. Then for every $`a\in\mathbb Z_\ell^\times`$ there exists $`\sigma\in I_v`$ with

```math
\chi_\ell(\sigma)=a,
```

and every element of $`I_v`$ fixes every root of unity of order prime to $`\ell`$. In particular, if $`N=\ell^mN'`$ with $`\ell\nmid N'`$ and $`a\in\mathbb Z`$ satisfies $`\ell\nmid a`$, there is $`\sigma\in I_v`$ with $`\sigma(\zeta)=\zeta^{a}`$ for every $`\ell^m`$-th root of unity $`\zeta`$ and $`\sigma(\zeta)=\zeta`$ for every $`N'`$-th root of unity $`\zeta`$; if moreover $`a\equiv1\pmod N`$, then $`\sigma`$ fixes every $`N`$-th root of unity.
