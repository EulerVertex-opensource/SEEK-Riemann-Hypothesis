---
type: theorem
title: "Uniform boundedness principle (Banach-Steinhaus)"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorem 5.13(b) (The Uniform Boundedness Principle), §5.3 The Baire Category Theorem and its Consequences (PDF p. 218)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`X`$ be a Banach space and $`Y`$ a normed vector space, both over $`\mathbb K=\mathbb R`$ or $`\mathbb C`$, and let $`\mathcal A`$ be a family of bounded linear maps $`X\to Y`$. If $`\sup_{T\in\mathcal A}\|Tx\|<\infty`$ for every $`x\in X`$, then $`\sup_{T\in\mathcal A}\|T\|<\infty`$, where $`\|T\|`$ is the operator norm.
