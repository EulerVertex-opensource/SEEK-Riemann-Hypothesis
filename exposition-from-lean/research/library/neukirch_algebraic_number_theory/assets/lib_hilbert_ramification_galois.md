---
type: theorem
title: "Primes in a Galois extension: transitivity and the formula n = efr"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I, Prop. (9.1), p. 54 (PDF p. 70) (transitivity); Def. (9.2) and index r = (G : G_𝔓), p. 54 (PDF p. 70); equality of e_i, f_i and 𝔭 = (∏ σ𝔓)^e, p. 55 (PDF p. 71); n = efr and #G_𝔓 = ef, proof of Prop. (9.3), p. 56 (PDF p. 72)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a finite Galois extension of number fields of degree $`n`$ with group $`G=\mathrm{Gal}(L/K)`$, let $`\mathcal O_K\subseteq\mathcal O_L`$ be the rings of integers, and let $`\mathfrak p`$ be a nonzero prime ideal of $`\mathcal O_K`$. Then $`G`$ acts on the set of prime ideals $`\mathfrak P`$ of $`\mathcal O_L`$ lying above $`\mathfrak p`$ (that is, with $`\mathfrak P\cap\mathcal O_K=\mathfrak p`$) by $`\mathfrak P\mapsto\sigma\mathfrak P`$, and this action is transitive. Consequently, if $`\mathfrak P_1,\dots,\mathfrak P_r`$ are the distinct primes above $`\mathfrak p`$, they all have the same ramification index $`e`$ and the same residue degree $`f=[\mathcal O_L/\mathfrak P_i:\mathcal O_K/\mathfrak p]`$, one has
```math
\mathfrak p\mathcal O_L=(\mathfrak P_1\cdots\mathfrak P_r)^e,
```
and
```math
n=efr.
```
Moreover, for each $`\mathfrak P`$ above $`\mathfrak p`$ the decomposition group $`G_{\mathfrak P}=\{\sigma\in G:\sigma\mathfrak P=\mathfrak P\}`$ has order $`ef`$ and index $`r`$ in $`G`$.
