---
type: definition
title: "The Bloch–Kato finite local condition $H^1_f$"
status: draft
source:
  kind: paper
  paper_id: bloch_lfunctions_tamagawa_numbers
  location: "§3, definition (3.7.2), p. 353 (PDF p. 21); lattice version (3.7.3), p. 354 (PDF p. 22); K finite over Q_p, p. 352 (PDF p. 20); B_crys (1.10), p. 339 (PDF p. 7)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ with absolute Galois group $`G_K`$, and let $`B_{\mathrm{cris}}`$ be Fontaine's crystalline period ring with its continuous action of $`G_K`$. Let $`V`$ be a $`p`$-adic representation of $`G_K`$ (a finite-dimensional $`\mathbb Q_p`$-vector space with a continuous linear $`G_K`$-action), and let $`G_K`$ act diagonally on $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$. Cohomology $`H^1(K,-)`$ is continuous cochain cohomology of $`G_K`$.

The finite part of $`H^1(K,V)`$ is

```math
H^1_f(K,V)=\ker\Bigl(H^1(K,V)\longrightarrow H^1(K,B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)\Bigr),
```

the map being induced by $`v\mapsto1\otimes v`$. On cocycles: a continuous $`1`$-cocycle $`c\colon G_K\to V`$ represents a class in $`H^1_f(K,V)`$ if and only if there is $`y\in B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ with

```math
1\otimes c(g)=g\,y-y\qquad\text{for all }g\in G_K.
```

If $`T\subseteq V`$ is a $`G_K`$-stable $`\mathbb Z_p`$-lattice, then $`H^1_f(K,T)`$ is the inverse image of $`H^1_f(K,V)`$ under the natural map $`H^1(K,T)\to H^1(K,V)`$; for a quotient $`T/p^mT`$ ($`m\ge1`$), we define $`H^1_f(K,T/p^mT)`$ to be the image of $`H^1_f(K,T)`$ in $`H^1(K,T/p^mT)`$. This last definition is a convention adopted here; Bloch and Kato do not define $`H^1_f`$ for the finite quotients $`T/p^mT`$.
