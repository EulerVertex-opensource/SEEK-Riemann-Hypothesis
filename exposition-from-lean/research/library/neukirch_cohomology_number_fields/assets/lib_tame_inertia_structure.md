---
type: theorem
title: "Structure of tame inertia"
status: draft
source:
  kind: textbook
  paper_id: neukirch_cohomology_number_fields
  location: "Ch. VII, §5: Proposition (7.5.1), p. 409 (PDF p. 423); the discussion before Proposition (7.5.2) and (7.5.2), pp. 409-410 (PDF pp. 423-424); Theorem (7.5.3) (Iwasawa), pp. 410-411 (PDF pp. 424-425); notation p. 408 (PDF p. 422); local field: VII §1, p. 371 (PDF p. 385) [2nd ed., corrected version 2.3, May 2020]. The explicit characters θ_n (Kummer theory) and their properties are not stated in the source and need a short argument (rechecked 2026-12-01)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a field complete with respect to a discrete valuation, with finite residue field $`k`$ of characteristic $`p`$ and with $`q`$ elements. Let $`K^s`$ be a separable closure of $`K`$, $`G_K=\mathrm{Gal}(K^s/K)`$, $`I\subseteq G_K`$ the inertia subgroup, and $`P\subseteq I`$ the wild inertia subgroup, which is the unique pro-$`p`$ Sylow subgroup of $`I`$. Equivalently, $`P=\mathrm{Gal}(K^s/K^t)`$ for the maximal tamely ramified extension $`K^t\subseteq K^s`$ of $`K`$, that is, $`P`$ is the kernel of the restriction map $`G_K\to\mathrm{Gal}(K^t/K)`$; it lies in $`I`$, and $`I/P`$ is the inertia subgroup of $`\mathrm{Gal}(K^t/K)`$. Let $`\pi`$ be a uniformizer of $`K`$.

For every integer $`n\ge1`$ prime to $`p`$ and every root $`\pi^{1/n}\in K^s`$ of $`X^n-\pi`$, the map

```math
\theta_n\colon I\to\mu_n,\qquad \sigma\mapsto\frac{\sigma(\pi^{1/n})}{\pi^{1/n}},
```

is a continuous surjective homomorphism onto the group $`\mu_n`$ of $`n`$-th roots of unity in $`K^s`$. It does not depend on the choice of $`\pi`$ or of the root $`\pi^{1/n}`$, and its kernel contains $`P`$. The maps are compatible, $`\theta_{nm}^{\,m}=\theta_n`$ for all positive integers $`n,m`$ prime to $`p`$, and together they induce a topological isomorphism

```math
I/P\;\xrightarrow{\ \sim\ }\;\varprojlim_{p\nmid n}\mu_n\;\cong\;\prod_{\ell\ne p}\mathbb Z_\ell(1).
```

In particular $`I/P`$ is procyclic, and $`\sigma\in I`$ generates $`I/P`$ topologically if and only if $`\theta_n(\sigma)`$ is a primitive $`n`$-th root of unity for every $`n`$ prime to $`p`$. If $`\varphi\in G_K`$ induces the Frobenius $`x\mapsto x^q`$ on the residue field of $`K^s`$, then for every $`\sigma\in I`$ and every $`n`$ prime to $`p`$,

```math
\theta_n(\varphi\sigma\varphi^{-1})=\theta_n(\sigma)^{q};
```

equivalently, $`\varphi\tau\varphi^{-1}=\tau^{q}`$ in $`I/P`$ for every $`\tau\in I/P`$.
