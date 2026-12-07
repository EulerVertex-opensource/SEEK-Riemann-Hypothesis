---
type: theorem
title: "Artin's global reciprocity law for ideles"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. VI, Thm. (5.5) and the definition of the global norm residue symbol after it, p. 391 (PDF p. 403); Prop. (5.6), p. 391-393 (PDF p. 403-405); Cor. (5.7), p. 393 (PDF p. 405); product [ ,L|K] for finite and infinite abelian L|K, p. 387-388 (PDF p. 399-400); archimedean symbol: Ch. V §1, p. 321 (PDF p. 334); limit statement C_K/D_K ≅ G(K^ab|K) only as Ch. VI §5, Exercise 1, p. 394 (PDF p. 406)"
depends_on: [lib_local_reciprocity_law]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with idele group $`I_K`$ and idele class group $`C_K=I_K/K^\times`$, where $`K^\times`$ is embedded diagonally. For a finite abelian extension $`L/K`$ and an idele $`\alpha=(\alpha_v)`$ put

```math
(\alpha,L/K)=\prod_v(\alpha_v,L_w/K_v),
```

where for each place $`v`$ of $`K`$ a place $`w`$ of $`L`$ above $`v`$ is chosen, $`(\,\cdot\,,L_w/K_v)`$ is the local norm residue symbol (at an archimedean place, the sign symbol for $`\mathbb C/\mathbb R`$ and the trivial symbol otherwise), with values in the decomposition group $`\mathrm{Gal}(L_w/K_v)\subseteq\mathrm{Gal}(L/K)`$; almost all factors are $`1`$. Then:

1. (reciprocity law) $`(x,L/K)=1`$ for every $`x\in K^\times`$;
2. the induced homomorphism $`C_K\to\mathrm{Gal}(L/K)`$ is surjective with kernel $`N_{L/K}C_L`$, so that

```math
I_K/K^\times N_{L/K}I_L\;\cong\;\mathrm{Gal}(L/K).
```

Passing to the limit over $`L`$, one obtains a continuous homomorphism $`(\,\cdot\,,K^{\mathrm{ab}}/K)\colon I_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$, trivial on $`K^\times`$ and equal to the product of the local symbols $`(\alpha_v,K_v^{\mathrm{ab}}/K_v)`$; the induced map $`C_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ is surjective, and its kernel is the connected component of the identity in $`C_K`$.
