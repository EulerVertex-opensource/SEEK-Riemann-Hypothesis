---
type: theorem
title: "Hodge–Tate weights of duals and Tate twists"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Hodge-Tate closed under duals and tensor products: Theorem 3.14(2), p. 68-69 (PDF p. 78-79) with Proposition 6.2 and Definition 6.3, §6.1, p. 136 (PDF p. 146); dual identification B ⊗ V* ≅ (B ⊗ V)*: proof of Theorem 3.14(2)(ii), p. 71 (PDF p. 81); graded pieces: p. 137 (PDF p. 147); twists: Lemma 9.5(1) for de Rham/crystalline only, p. 219 (PDF p. 229) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$, let $`\chi\colon G_K\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character, and let $`\mathbb C_p(k)`$ be $`\mathbb C_p`$ with the action $`g\cdot x=\chi(g)^kg(x)`$. For a finite-dimensional continuous $`\mathbb Q_p`$-representation $`V`$ of $`G_K`$, let $`V^\vee=\mathrm{Hom}_{\mathbb Q_p}(V,\mathbb Q_p)`$ with $`(g\lambda)(v)=\lambda(g^{-1}v)`$, and for $`c\in\mathbb Z`$ let $`V(c)=V\otimes_{\mathbb Q_p}\mathbb Q_p(c)`$, where $`G_K`$ acts on $`\mathbb Q_p(c)=\mathbb Q_p`$ by $`\chi^c`$. Suppose $`V`$ is Hodge–Tate with
```math
\mathbb C_p\otimes_{\mathbb Q_p}V\cong\bigoplus_{j=1}^{d}\mathbb C_p(k_j).
```
Then $`V^\vee`$ and $`V(c)`$ are Hodge–Tate, with
```math
\mathbb C_p\otimes_{\mathbb Q_p}V^\vee\cong\bigoplus_{j=1}^{d}\mathbb C_p(-k_j),\qquad
\mathbb C_p\otimes_{\mathbb Q_p}V(c)\cong\bigoplus_{j=1}^{d}\mathbb C_p(k_j+c).
```
In particular the Hodge–Tate weights of $`V^\vee`$ are the negatives of those of $`V`$, and twisting by $`\mathbb Q_p(1)`$ shifts every Hodge–Tate weight by one (in the direction fixed by the sign convention), so $`V^\vee(1)`$ corresponds to the multiset $`\{1-k_j\}`$.
