---
type: theorem
title: "Differentiation under the integral sign with an integrable bound on the derivative"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorem 2.27(b), §2.3 Integration of Complex Functions, p. 56 (PDF p. 84)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`(X,\mathcal M,\mu)`$ be a measure space, let $`a< b`$ be real numbers, and let $`f\colon X\times[a,b]\to\mathbb C`$ be a function such that $`x\mapsto f(x,t)`$ is $`\mu`$-integrable for every $`t\in[a,b]`$. Put $`F(t)=\int_X f(x,t)\,d\mu(x)`$. Suppose that for every $`x\in X`$ the function $`t\mapsto f(x,t)`$ is differentiable on $`[a,b]`$ (one-sided at the endpoints), and that there is a $`\mu`$-integrable function $`g\colon X\to[0,\infty)`$ with

```math
\Bigl|\frac{\partial f}{\partial t}(x,t)\Bigr|\le g(x)\qquad\text{for all }x\in X,\ t\in[a,b].
```

Then $`F`$ is differentiable on $`[a,b]`$, the function $`x\mapsto\frac{\partial f}{\partial t}(x,t)`$ is $`\mu`$-integrable for every $`t`$, and

```math
F'(t)=\int_X\frac{\partial f}{\partial t}(x,t)\,d\mu(x)\qquad(t\in[a,b]).
```
