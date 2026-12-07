---
type: definition
title: "Hecke operators $e_K\\circ\\pi(a)$ on $K$-fixed vectors"
status: draft
source:
  kind: textbook
  paper_id: casselman_admissible_representations
  location: "§2.1, p. 20 (PDF p. 20) (projection P_K); §2.2, p. 23 (PDF p. 23) (H(G,K), pi(f), convention pi(S)); proof of Prop. 2.2.4(a), p. 25 (PDF p. 25) ('P_K(pi(g)u) differs from pi(KgK)u only by a constant'); §4.1, p. 38 (PDF p. 38) (V_a^{K_0} = P_{K_0}(pi(a)V^{K_0}) = pi(K_0aK_0)V) [draft of 1 May 1995]"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a locally profinite group (for instance the $`F`$-points of a connected reductive group over a nonarchimedean local field $`F`$), let $`(\pi,V)`$ be a smooth complex representation of $`G`$, so that every $`v\in V`$ is fixed by an open subgroup of $`G`$, and let $`K\subseteq G`$ be a compact open subgroup with normalized Haar measure $`dk`$ of total mass $`1`$. The projection onto the $`K`$-fixed vectors $`V^K`$ is

```math
e_K v=\int_K\pi(k)v\,dk,
```

a finite average since $`v`$ is fixed by an open subgroup of $`K`$. For $`a\in G`$, the Hecke operator attached to $`a`$ is the endomorphism of $`V^K`$

```math
U_a=e_K\circ\pi(a)\big|_{V^K}.
```

With the Haar measure on $`G`$ giving $`K`$ volume $`1`$ and $`\pi(f)v=\int_Gf(g)\pi(g)v\,dg`$, one has $`\pi(\mathbf 1_{KaK})=[KaK:K]\,U_a`$ on $`V^K`$, where $`[KaK:K]`$ is the number of left cosets $`gK`$ in $`KaK`$.
