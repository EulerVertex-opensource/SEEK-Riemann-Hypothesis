---
type: theorem
title: "Finiteness of local Galois cohomology and of continuous cocycles"
status: draft
source:
  kind: textbook
  paper_id: serre_galois_cohomology
  location: "Ch. II, §5.2, Proposition 14, p. 91 (PDF p. 98); setting at the start of §5, p. 90 (PDF p. 97)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$ for some prime $`p`$, or $`K=\mathbb R`$ or $`\mathbb C`$, let $`G_K`$ be its absolute Galois group with the profinite topology, and let $`M`$ be a finite abelian group with a continuous action of $`G_K`$ (for the discrete topology on $`M`$). Then the continuous cohomology group $`H^1(G_K,M)`$ is finite. Consequently the group $`Z^1(G_K,M)`$ of continuous $`1`$-cocycles $`c\colon G_K\to M`$, $`c(\sigma\tau)=c(\sigma)+\sigma c(\tau)`$, is finite: the group of coboundaries $`B^1(G_K,M)`$ is the image of $`M`$ under $`m\mapsto(\sigma\mapsto\sigma m-m)`$, hence finite, and $`Z^1(G_K,M)/B^1(G_K,M)=H^1(G_K,M)`$.
