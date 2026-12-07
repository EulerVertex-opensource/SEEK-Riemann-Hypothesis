---
type: theorem
title: "Local inversion theorem for continuously differentiable maps"
status: draft
source:
  kind: textbook
  paper_id: dieudonne_foundations_modern_analysis
  location: "(10.2.5), §10.2 (Implicit functions), p. 273 (PDF p. 284); derivative formula via (8.2.1) or (10.2.1.1), p. 270 (PDF p. 281)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E`$ be a finite-dimensional real normed space, let $`U\subseteq E`$ be open, and let $`\Phi\colon U\to E`$ be continuously differentiable. Let $`a\in U`$ and assume that the derivative $`D\Phi(a)\colon E\to E`$ is invertible. Then there are open sets $`U_0\subseteq U`$ containing $`a`$ and $`V_0\subseteq E`$ containing $`\Phi(a)`$ such that $`\Phi`$ restricts to a bijection $`U_0\to V_0`$, and the inverse map $`\psi\colon V_0\to U_0`$ is continuously differentiable with

```math
D\psi(\Phi(a))=D\Phi(a)^{-1}.
```
