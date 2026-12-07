---
type: theorem
title: "Complex differentiable functions of several variables are analytic"
status: draft
source:
  kind: textbook
  paper_id: hormander_complex_analysis_several_variables
  location: "Ch. II, §2.1, Definition 2.1.1, p. 23 (PDF p. 32); §2.2, Theorem 2.2.1, p. 26 (PDF p. 35); Theorem 2.2.6, p. 27 (PDF p. 36); Hartogs, Theorem 2.2.8, p. 28 (PDF p. 37); one-variable Definition 1.1.1, p. 1 (PDF p. 10)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`N\ge0`$, let $`\Omega\subseteq\mathbb C^N`$ be open, and let $`f\colon\Omega\to\mathbb C`$ be complex differentiable at every point of $`\Omega`$: for every $`p\in\Omega`$ there is a complex-linear map $`\lambda_p\colon\mathbb C^N\to\mathbb C`$ with $`f(p+w)=f(p)+\lambda_p(w)+o(\lVert w\rVert)`$ as $`w\to0`$. Then $`f`$ is complex analytic on $`\Omega`$: for every $`p\in\Omega`$ there are a polydisc $`P\subseteq\Omega`$ centred at $`p`$ and complex coefficients $`a_\alpha`$, $`\alpha\in\mathbb N^N`$, such that the power series $`\sum_\alpha a_\alpha(z-p)^\alpha`$ converges absolutely on $`P`$ with sum $`f(z)`$. The same holds for any finite-dimensional complex normed space in place of $`\mathbb C^N`$, by choosing a complex-linear isomorphism with $`\mathbb C^N`$.
