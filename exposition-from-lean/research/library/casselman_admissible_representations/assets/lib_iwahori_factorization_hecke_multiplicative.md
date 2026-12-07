---
type: theorem
title: "Hecke operators at contracting elements are multiplicative"
status: draft
source:
  kind: textbook
  paper_id: casselman_admissible_representations
  location: "Lemma 4.1.5, §4.1, p. 39 (PDF p. 39), with the setup of §4.1 on p. 38 (PDF p. 38); uses Lemma 1.5.1, p. 16; Hecke algebra and pi(f) in §2.2, p. 23 (PDF p. 23) [draft of 1 May 1995]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a nonarchimedean local field and $`G`$ the group of $`F`$-points of a connected reductive group over $`F`$. Let $`P=MN`$ be a parabolic subgroup with Levi factor $`M`$ and unipotent radical $`N`$, let $`N^-`$ be the unipotent radical of the opposite parabolic, and let $`A`$ be the group of $`F`$-points of the maximal split torus in the center of $`M`$. Let $`K`$ be a compact open subgroup of $`G`$ with an Iwahori factorization, meaning that multiplication
```math
(K\cap N^-)\times(K\cap M)\times(K\cap N)\longrightarrow K
```
is a bijection. Put $`N_0=K\cap N`$, $`N_0^-=K\cap N^-`$, and
```math
A^-=\{a\in A:\ aN_0a^{-1}\subseteq N_0,\ a^{-1}N_0^-a\subseteq N_0^-\}.
```
Then for all $`a,b\in A^-`$,
```math
KaK\cdot KbK=KabK,
```
and, with the Haar measure on $`G`$ normalized so that $`K`$ has volume $`1`$, the characteristic functions satisfy
```math
\mathbf 1_{KaK}*\mathbf 1_{KbK}=\mathbf 1_{KabK}
```
in the Hecke algebra of compactly supported bi-$`K`$-invariant functions on $`G`$ under convolution. Consequently, for every smooth representation $`(\pi,V)`$ of $`G`$, the operators $`\pi(\mathbf 1_{KaK})`$, $`a\in A^-`$, on the space $`V^K`$ of $`K`$-fixed vectors satisfy $`\pi(\mathbf 1_{KaK})\pi(\mathbf 1_{KbK})=\pi(\mathbf 1_{KabK})`$. Here $`\pi(f)v=\int_G f(g)\pi(g)v\,dg`$ for a Hecke algebra function $`f`$.
