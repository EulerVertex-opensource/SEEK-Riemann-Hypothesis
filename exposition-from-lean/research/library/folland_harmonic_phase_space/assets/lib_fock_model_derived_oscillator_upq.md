---
type: theorem
title: "Lie algebra action of u(p,q) in the Fock model of the oscillator representation"
status: draft
source:
  kind: paper
  paper_id: folland_harmonic_phase_space
  location: "Ch. 4: Thm. (4.37), p. 183 and Prop. (4.39), p. 184 (PDF pp. 193-194); (4.44)-(4.45), p. 186 (PDF p. 196); U(p,q) in Sp, §4.7, p. 216 (PDF p. 226); Fock space §1.6, pp. 40-45 (PDF pp. 50-55); Folland's embedding of U(p,q) in Sp differs from the node's by complex conjugation of U(p,q); the noncompact terms follow from the kernel (4.38) but are not displayed"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p,q\ge 0`$, $`n=p+q`$, $`J=\mathrm{diag}(1_p,-1_q)`$, $`U(p,q)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$ and $`\mathfrak u(p,q)=\{X\in M_n(\mathbb C):X^*J+JX=0\}`$. Let $`\mathcal F_n`$ be the Fock space of entire functions $`f`$ on $`\mathbb C^n`$ with

```math
\|f\|^2=\pi^{-n}\int_{\mathbb C^n}|f(w)|^2e^{-|w|^2}\,dw<\infty,
```

in which the polynomial ring $`\mathcal P=\mathbb C[w_1,\dots,w_n]`$ is dense. For $`1\le a\le p`$ let $`R_a`$ be multiplication by $`w_a`$ and $`L_a=\partial/\partial w_a`$; for $`p< a\le n`$ let $`R_a=-\partial/\partial w_a`$ and $`L_a`$ be multiplication by $`w_a`$.

Then the restriction of the Segal–Shale–Weil (oscillator) representation of the metaplectic group to the inverse image $`\widetilde U(p,q)`$ of $`U(p,q)\subset\mathrm{Sp}_{2n}(\mathbb R)`$ is realized by a unitary representation $`\omega`$ of $`\widetilde U(p,q)`$ on $`\mathcal F_n`$ with the following properties: $`\mathcal P`$ is the space of $`\widetilde{U(p)\times U(q)}`$-finite vectors, every element of $`\mathcal P`$ is a smooth vector, and for every $`X\in\mathfrak u(p,q)`$ and $`f\in\mathcal P`$

```math
d\omega(X)f=\sum_{a,b=1}^nX_{ab}\,R_aL_bf+\tfrac12\mathrm{tr}(X)\,f,
```

where $`d\omega(X)f=\frac{d}{dt}\big|_{t=0}\,\omega(\exp tX)f`$, the derivative being taken in the norm of $`\mathcal F_n`$ along the one-parameter subgroup of $`\widetilde U(p,q)`$ lifting $`t\mapsto\exp tX`$.
