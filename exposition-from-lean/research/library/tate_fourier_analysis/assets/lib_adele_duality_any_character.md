---
type: theorem
title: "Duality of $\\mathbb A_E/E$ with $E$ for any nontrivial character"
status: draft
source:
  kind: paper
  paper_id: tate_fourier_analysis
  location: "Standard-character case: §4.1, Theorem 4.1.1, p. 328 (scan p. 173); Theorem 4.1.4, p. 331 (scan p. 174); remark after Lemma 4.2.1, p. 332 (scan p. 175). The arbitrary nontrivial character ψ_E and the matrix version are not in the source."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E`$ be a number field with adele ring $`\mathbb A_E`$, with $`E`$ embedded diagonally, and let $`\psi_E`$ be a nontrivial continuous unitary character of $`\mathbb A_E`$ that is trivial on $`E`$. Then the map sending $`\xi\in E`$ to the character $`x\mapsto\psi_E(\xi x)`$ of $`\mathbb A_E/E`$ is an isomorphism of $`E`$ onto the Pontryagin dual of the compact group $`\mathbb A_E/E`$. Equivalently, an adele $`a\in\mathbb A_E`$ satisfies $`\psi_E(a\xi)=1`$ for every $`\xi\in E`$ if and only if $`a\in E`$.

Consequently, for integers $`m,n\ge1`$, the map sending $`\xi\in M_{n\times m}(E)`$ to the character

```math
v\longmapsto\psi_E\bigl(\mathrm{tr}(\xi v)\bigr)
```

of $`M_{m\times n}(\mathbb A_E)/M_{m\times n}(E)`$ is an isomorphism of $`M_{n\times m}(E)`$ onto the Pontryagin dual of $`M_{m\times n}(\mathbb A_E)/M_{m\times n}(E)`$, since $`\mathrm{tr}(\xi v)=\sum_{i,j}\xi_{ij}v_{ji}`$ identifies this quotient with the product of $`mn`$ copies of $`\mathbb A_E/E`$.
