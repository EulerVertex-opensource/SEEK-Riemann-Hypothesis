---
type: theorem
title: "Lattices with CM by the maximal order are homothetic to fractional ideals"
status: draft
source:
  kind: textbook
  paper_id: silverman_advanced_topics
  location: "Proof of Proposition II.1.2(b), §II.1, p. 101 (PDF p. 113); repeated in the proof of Proposition II.1.4(b), p. 103 (PDF p. 115)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K\subset\mathbb C`$ be an imaginary quadratic field with ring of integers $`\mathcal O_K`$, and let $`\Lambda\subset\mathbb C`$ be a lattice with $`\alpha\Lambda\subseteq\Lambda`$ for every $`\alpha\in\mathcal O_K`$ (equivalently, the elliptic curve $`\mathbb C/\Lambda`$ has endomorphism ring containing, hence equal to, $`\mathcal O_K`$). Then there exist $`u\in\mathbb C^\times`$ and a nonzero fractional ideal $`\mathfrak a`$ of $`K`$ such that
```math
\Lambda=u\,\mathfrak a=\{ua:\ a\in\mathfrak a\}.
```
Every nonzero fractional ideal of $`\mathcal O_K`$ is invertible, since $`\mathcal O_K`$ is a Dedekind domain.
