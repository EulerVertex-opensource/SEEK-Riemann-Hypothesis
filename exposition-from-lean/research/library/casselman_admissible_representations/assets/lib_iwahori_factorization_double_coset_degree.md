---
type: theorem
title: "Degree of the double coset of a contracting element"
status: draft
source:
  kind: textbook
  paper_id: casselman_admissible_representations
  location: "Lemma 1.5.1, §1.5, p. 16 (PDF p. 16); definitions: Iwahori factorization and A^- in §1.4, pp. 13-14 (PDF pp. 13-14); delta_P in §1.5, p. 16 [draft of 1 May 1995]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a nonarchimedean local field with normalized absolute value $`|\cdot|_F`$, and $`G`$ the group of $`F`$-points of a connected reductive group over $`F`$. Let $`P=MN`$ be a parabolic subgroup with Levi factor $`M`$ and unipotent radical $`N`$, let $`N^-`$ be the unipotent radical of the opposite parabolic, and let $`A`$ be the group of $`F`$-points of the maximal split torus in the center of $`M`$. Let $`\delta_P(m)=|\det(\mathrm{Ad}(m)|_{\mathrm{Lie}N})|_F`$ be the modulus character of $`P`$ on $`M`$. Let $`K`$ be a compact open subgroup of $`G`$ with an Iwahori factorization, meaning that multiplication $`(K\cap N^-)\times(K\cap M)\times(K\cap N)\to K`$ is a bijection, put $`N_0=K\cap N`$, $`N_0^-=K\cap N^-`$, and
```math
A^-=\{a\in A:\ aN_0a^{-1}\subseteq N_0,\ a^{-1}N_0^-a\subseteq N_0^-\}.
```
Then for every $`a\in A^-`$,
```math
K\cap aKa^{-1}=N_0^-\,(K\cap M)\,(aN_0a^{-1}),
```
and the number of left $`K`$-cosets in $`KaK`$ is
```math
[KaK:K]=[K:K\cap aKa^{-1}]=[N_0:aN_0a^{-1}]=\delta_P(a)^{-1}.
```
