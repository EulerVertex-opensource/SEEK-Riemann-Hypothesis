---
type: theorem
title: "Galois characters of algebraic Hecke characters are potentially crystalline"
status: draft
source:
  kind: paper
  paper_id: conrad_lifting_global_representations
  location: "Proposition B.4, Appendix B, p. 35 (PDF p. 35); Proposition B.3, Appendix B, p. 33 (PDF p. 33); Lemma 4.1 and its proof, §4, pp. 11-12 (PDF pp. 11-12) [numbering of the author's preprint (2011)]"
depends_on: [lib_galois_character_of_algebraic_hecke_character]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field, $`p`$ a prime and $`\iota\colon\mathbb C\to\overline{\mathbb Q}_p`$ a field isomorphism. Let $`\chi\colon\mathbb A_{K,f}^\times\to\mathbb C^\times`$ be a homomorphism with open kernel such that $`\chi(a)=\prod_\sigma\sigma(a)^{m_\sigma}`$ for all $`a\in K^\times`$, with integers $`m_\sigma`$ indexed by the embeddings $`\sigma\colon K\to\mathbb C`$. Let $`\psi\colon\mathrm{Gal}(\overline K/K)\to\overline{\mathbb Q}_p^\times`$ be the continuous character with

```math
\psi\bigl(\mathrm{Art}_K(x)\bigr)=\iota\bigl(\chi(x_f)\bigr)\prod_\sigma(\iota\circ\sigma)\bigl(x_{v(\sigma)}\bigr)^{-m_\sigma}
```

for every idele $`x`$ with finite part $`x_f`$ and component $`x_w`$ at each place $`w`$ of $`K`$, where $`\mathrm{Art}_K`$ sends uniformizers to arithmetic Frobenius elements and $`v(\sigma)`$ is the place above $`p`$ induced by $`\iota\circ\sigma`$. Fix a place $`v`$ of $`K`$ above $`p`$ and write $`\chi_v`$ for the restriction of $`\chi`$ to $`K_v^\times`$, embedded as finite ideles with component $`1`$ away from $`v`$. Then:

1. The restriction $`\psi|_{G_{K_v}}`$ is potentially crystalline. It becomes crystalline on $`G_L`$ for every finite extension $`L/K_v`$ such that $`\chi_v\circ N_{L/K_v}`$ is trivial on $`\mathcal O_L^\times`$.
2. For every field embedding $`\tau\colon K_v\to\overline{\mathbb Q}_p`$, the Hodge–Tate weight of $`\psi|_{G_{K_v}}`$ at $`\tau`$ is $`m_\sigma`$, where $`\sigma=\iota^{-1}\circ\tau|_K`$, with the convention that the $`p`$-adic cyclotomic character has Hodge–Tate weight $`1`$.
3. The Weil–Deligne representation attached to $`\psi|_{G_{K_v}}`$ by Fontaine's theory has trivial monodromy and corresponds, under local class field theory, to the character $`\iota\circ\chi_v`$ of $`K_v^\times`$, for the matching normalizations of the Artin map and of Fontaine's functor fixed in the source.
