---
type: theorem
title: "Minkowski bound for ideal classes"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I, §5, Exercise 3, p. 34 (PDF p. 50) (element version, exercise only); passage from elements to ideal classes: proof of Ch. I, Thm. (6.3), p. 36 (PDF p. 52)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field of degree $`n`$ with $`s`$ pairs of complex conjugate embeddings, discriminant $`d_K`$ and ring of integers $`\mathcal O_K`$. Every ideal class of $`K`$ contains a nonzero ideal $`\mathfrak a\subseteq\mathcal O_K`$ with

```math
(\mathcal O_K:\mathfrak a)\le\frac{n!}{n^n}\Bigl(\frac4\pi\Bigr)^{s}\sqrt{|d_K|}.
```
