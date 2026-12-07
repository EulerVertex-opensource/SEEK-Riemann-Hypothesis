---
type: theorem
title: "Local reciprocity law"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. V, Thm. (1.3), §1, p. 320 (PDF p. 333), and the definition of the local norm residue symbol, p. 321 (PDF p. 334); unramified case: Ch. IV, Prop. (5.7), p. 295 (PDF p. 309), and Prop. (6.5), p. 303 (PDF p. 317); units onto inertia: Ch. V, Thm. (6.2), p. 354 (PDF p. 367); infinite extensions: Ch. IV §6, p. 303 (PDF p. 317); K^ab: Ch. V §1, Exercise 11, p. 326 (PDF p. 339); archimedean: p. 321 (PDF p. 334)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$ with unit group $`U_K=\mathcal O_K^\times`$ and normalized valuation $`v_K`$, and let $`L/K`$ be a finite abelian extension. The local norm residue symbol $`(\,\cdot\,,L/K)\colon K^\times\to\mathrm{Gal}(L/K)`$ is a surjective homomorphism with kernel $`N_{L/K}L^\times`$, so that

```math
K^\times/N_{L/K}L^\times\;\cong\;\mathrm{Gal}(L/K).
```

It maps $`U_K`$ onto the inertia group of $`L/K`$, and if $`L/K`$ is unramified then $`(a,L/K)=\varphi^{v_K(a)}`$, where $`\varphi`$ is the Frobenius automorphism of $`L/K`$. The symbols for varying $`L`$ are compatible under restriction and define a continuous homomorphism $`(\,\cdot\,,K^{\mathrm{ab}}/K)\colon K^\times\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ with dense image, mapping $`U_K`$ onto the inertia group of $`K^{\mathrm{ab}}/K`$.

For the archimedean local fields the symbol is defined as follows: $`(a,\mathbb C/\mathbb R)`$ is complex conjugation if $`a<0`$ and the identity if $`a>0`$, and the symbol of $`\mathbb C^\times`$ is trivial.
