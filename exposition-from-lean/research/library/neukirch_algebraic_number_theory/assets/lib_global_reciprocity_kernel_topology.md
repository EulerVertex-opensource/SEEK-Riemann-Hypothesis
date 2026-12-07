---
type: theorem
title: "Kernel of the global reciprocity map and the topological isomorphism"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. VI §5, Exercise 1, p. 394 (PDF p. 406) (C_K/D_K ≅ G(K^ab|K), exercise only); Ch. VI §1, Exercises 7-10, p. 367-368 (PDF p. 379-380) (structure of D_K, exercises only); Ch. VI, Thm. (5.5), p. 391 (PDF p. 403), Cor. (5.7), p. 393 (PDF p. 405), Thm. (6.1), p. 395 (PDF p. 407)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with idele group $`I_K`$, with $`K^\times\subseteq I_K`$ embedded diagonally, and idele class group $`C_K=I_K/K^\times`$. Let $`I_{K,\infty}^0=\prod_{v\text{ real}}\mathbb R_{>0}\times\prod_{v\text{ complex}}\mathbb C^\times`$, viewed in $`I_K`$ with component $`1`$ at every finite place; it is the connected component of the identity of $`I_K`$. Let $`D_K`$ be the connected component of the identity of $`C_K`$, and let
```math
(\,\cdot\,,K^{\mathrm{ab}}/K)\colon I_K\longrightarrow\mathrm{Gal}(K^{\mathrm{ab}}/K)
```
be the global norm residue symbol, the product of the local norm residue symbols. Then:
1. $`(\,\cdot\,,K^{\mathrm{ab}}/K)`$ is a continuous surjective homomorphism, trivial on $`K^\times`$;
2. $`D_K`$ is the closure in $`C_K`$ of the image of $`I_{K,\infty}^0`$, and the kernel of $`(\,\cdot\,,K^{\mathrm{ab}}/K)`$ is the closure of $`K^\times I_{K,\infty}^0`$ in $`I_K`$, whose image in $`C_K`$ is $`D_K`$;
3. the induced map

   $`\displaystyle C_K/D_K\;\xrightarrow{\ \sim\ }\;\mathrm{Gal}(K^{\mathrm{ab}}/K)`$

   is an isomorphism of topological groups, where $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ carries the Krull topology.
