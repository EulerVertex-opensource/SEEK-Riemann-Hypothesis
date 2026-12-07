---
type: theorem
title: "Green's theorem: products of distinct cuspidal characters of $\\mathrm{GL}_n$ over a finite field are irreducible"
status: draft
source:
  kind: textbook
  paper_id: macdonald_symmetric_functions
  location: "Ch. IV: §1 p. 269 (PDF p. 280); (4.1), (4.5), (4.7) and Example, pp. 276-279 (PDF pp. 287-290); (6.8) and Example 1, p. 286 (PDF p. 297)"
depends_on: [lib_parabolic_induction_class_functions_gl]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathbb F_q`$ be a finite field with algebraic closure $`\overline{\mathbb F}_q`$, and let $`R=\bigoplus_{n\ge0}R_n`$ be the algebra of complex class functions on the groups $`G_n=\mathrm{GL}_n(\mathbb F_q)`$, with the product $`u\circ v`$ given by inducing $`u\times v`$ from the maximal parabolic subgroup of block upper triangular matrices. For $`n\ge1`$ let $`L_n`$ be the group of complex characters of $`\mathbb F_{q^n}^\times`$, and let $`L=\varinjlim L_n`$, the limit taken along the transposes of the norm maps $`\mathbb F_{q^{nm}}^\times\to\mathbb F_{q^n}^\times`$. The Frobenius $`\xi\mapsto\xi^q`$ acts on $`L`$; let $`\Theta`$ be the set of its orbits, and call the size $`d(\theta)`$ of an orbit $`\theta`$ its degree. An orbit $`\theta`$ of degree $`d`$ is represented by a character $`\xi`$ of $`\mathbb F_{q^d}^\times`$ with $`\xi,\xi^q,\dots,\xi^{q^{d-1}}`$ distinct.

(Green.) For each $`\theta\in\Theta`$ of degree $`d`$ there is an irreducible cuspidal character $`\sigma_\theta`$ of $`G_d`$. Its value at every element $`g\in G_d`$ whose characteristic polynomial is irreducible over $`\mathbb F_q`$, with roots $`x,x^q,\dots,x^{q^{d-1}}\in\mathbb F_{q^d}^\times`$, is

```math
\sigma_\theta(g)=(-1)^{d-1}\sum_{i=0}^{d-1}\xi\bigl(x^{q^i}\bigr)\qquad(\xi\in\theta).
```

The irreducible characters of $`G_n`$ are parametrized by the partition-valued functions $`\lambda`$ on $`\Theta`$ with $`\sum_\theta d(\theta)|\lambda(\theta)|=n`$. If $`\theta_1,\dots,\theta_r\in\Theta`$ are pairwise distinct with $`d(\theta_1)+\dots+d(\theta_r)=n`$, then the product

```math
\sigma_{\theta_1}\circ\sigma_{\theta_2}\circ\dots\circ\sigma_{\theta_r}\in R_n
```

is an irreducible character of $`G_n`$, namely the one with $`\lambda(\theta_i)=(1)`$ for each $`i`$ and $`\lambda(\theta)=\varnothing`$ otherwise. In particular, products attached to distinct sets $`\{\theta_1,\dots,\theta_r\}`$ are distinct irreducible characters.
