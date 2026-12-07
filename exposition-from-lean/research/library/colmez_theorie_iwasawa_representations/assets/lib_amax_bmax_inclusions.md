---
type: theorem
title: "A_max embeds in B_max compatibly with Frobenius and Galois"
status: draft
source:
  kind: paper
  paper_id: colmez_theorie_iwasawa_representations
  location: "§III.2, p. 24 (PDF p. 24) (A_max as a subring of B_dR^+, B_max^+ = A_max[1/p], B_max = B_max^+[1/t], actions extend by continuity); proof of Lemme III.3.8, p. 28 (PDF p. 28) (phi(omega/p)); §III.4, p. 29 (PDF p. 29) (phi commutes with G_K on B_max) [numbering of the author's version]"
depends_on: []
uses_definitions: [lib_amax_bmax]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime and let $`A_{\max}`$, $`B_{\max}^+=A_{\max}[1/p]`$ and $`B_{\max}=B_{\max}^+[1/t]`$ be [Colmez's period rings](../definitions/lib_amax_bmax.md), with $`G_{\mathbb Q_p}=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ acting by ring automorphisms and the Frobenius $`\varphi`$ acting by ring endomorphisms. Then:

1. the natural ring homomorphisms $`A_{\max}\to B_{\max}^+\to B_{\max}`$ are injective;
2. $`A_{\max}`$ is stable under $`\varphi`$ and under every $`g\in G_{\mathbb Q_p}`$, which act on $`A_{\max}`$ and on $`B_{\max}`$ by $`\mathbb Z_p`$-algebra endomorphisms, and the actions on $`B_{\max}`$ extend those on $`A_{\max}`$: for every $`n\in\mathbb N`$, $`g\in G_{\mathbb Q_p}`$ and $`a\in A_{\max}`$, the image of $`\varphi^n(g(a))`$ in $`B_{\max}`$ is $`\varphi^n(g(\bar a))`$, where $`\bar a`$ is the image of $`a`$;
3. $`\varphi`$ commutes with every $`g\in G_{\mathbb Q_p}`$ on $`A_{\max}`$ and on $`B_{\max}`$.
