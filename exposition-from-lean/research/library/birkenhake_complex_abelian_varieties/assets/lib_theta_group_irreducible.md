---
type: theorem
title: "Irreducibility of the theta group representation on theta functions"
status: draft
source:
  kind: textbook
  paper_id: birkenhake_complex_abelian_varieties
  location: "Irreducibility: Corollary 6.4.3, §6.4, p. 156 (PDF 166); theta group: Prop. 6.1.1 and Remark 6.1.2, p. 147 (PDF 157); K(L): Lemma 3.1.4, p. 48 (PDF 58), Prop. 2.4.8-2.4.9, p. 37 (PDF 47); h⁰ = Pf: Cor. 3.2.8, p. 53 (PDF 63); uniqueness only as Exercise 6.10(3)(a), pp. 174-175 (PDF 184-185)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`V,\Lambda,X=V/\Lambda,H,E=\mathrm{Im}H,\chi`$ be as follows: $`V`$ is a complex vector space of dimension $`g\ge1`$, $`\Lambda\subset V`$ a lattice, $`H`$ a positive definite Hermitian form on $`V`$ with $`E`$ integer valued on $`\Lambda\times\Lambda`$, and $`\chi`$ a semicharacter for $`H`$ on $`\Lambda`$; let $`L=L(H,\chi)`$ be the associated line bundle on $`X`$. Put

```math
\Lambda(L)=\{v\in V:E(v,\lambda)\in\mathbb Z\text{ for all }\lambda\in\Lambda\},\qquad K(L)=\Lambda(L)/\Lambda.
```

Then $`K(L)`$ is finite, isomorphic to $`\bigl(\bigoplus_{i=1}^g\mathbb Z/d_i\mathbb Z\bigr)^2`$ for the elementary divisors $`d_1,\dots,d_g`$ of $`E`$ on $`\Lambda`$, so

```math
|K(L)|=\det\bigl(E(\lambda_i,\lambda_j)\bigr)_{i,j}=(d_1\cdots d_g)^2=\bigl(\dim H^0(X,L)\bigr)^2
```

for any $`\mathbb Z`$-basis $`(\lambda_i)`$ of $`\Lambda`$. Let $`\mathcal G(L)`$ be the theta group of $`L`$, the group of pairs $`(x,\phi)`$ with $`x\in K(L)`$ and $`\phi:L\to t_x^*L`$ an isomorphism of line bundles ($`t_x`$ the translation by $`x`$); it is a central extension of $`K(L)`$ by $`\mathbb C^\times`$. The natural action of $`\mathcal G(L)`$ on $`H^0(X,L)`$ is an irreducible representation, and it is the unique irreducible representation of $`\mathcal G(L)`$ in which the central $`\mathbb C^\times`$ acts by scalar multiplication.
