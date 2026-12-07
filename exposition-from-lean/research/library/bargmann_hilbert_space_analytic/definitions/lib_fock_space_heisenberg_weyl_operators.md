---
type: definition
title: "Fock space, its inner product, and the Heisenberg (Weyl) operators"
status: draft
source:
  kind: paper
  paper_id: bargmann_hilbert_space_analytic
  location: "§1b (1.2), (1.5)-(1.6), pp. 192-193 (PDF pp. 6-7); §1c (1.8)-(1.10), pp. 193-194 (PDF pp. 7-8); §3a (3.5)-(3.7a), p. 205 (PDF p. 19); irreducibility: Folland, Harmonic Analysis in Phase Space, Prop. (1.43)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge0`$, let $`W=\mathbb C^n`$, and let $`d\mu(w)=\pi^{-n}e^{-|w|^2}\,dw`$, where $`dw`$ is Lebesgue measure on $`\mathbb C^n\cong\mathbb R^{2n}`$ and $`|w|^2=\sum_j|w_j|^2`$. The Fock (Bargmann–Segal) space $`\mathcal F_n`$ is the space of entire functions $`F`$ on $`\mathbb C^n`$ with $`\int_W|F|^2\,d\mu<\infty`$. It is a Hilbert space for the inner product

```math
\langle F,G\rangle=\int_W\overline{F(w)}\,G(w)\,\pi^{-n}e^{-|w|^2}\,dw,
```

the polynomials are dense in it, and the monomials $`w^\alpha/\sqrt{\alpha!}`$ form an orthonormal basis. It has the reproducing kernel $`e^{z\cdot\bar y}`$, $`z\cdot\bar y=\sum_j z_j\bar y_j`$:

```math
F(z)=\int_W F(y)\,e^{z\cdot\bar y}\,d\mu(y)\qquad(F\in\mathcal F_n,\ z\in W).
```

For $`x\in W`$ the Weyl (Heisenberg) operator $`\mathcal W(x)`$ on $`\mathcal F_n`$ is

```math
\bigl(\mathcal W(x)F\bigr)(w)=e^{\bar x\cdot w-|x|^2/2}\,F(w-x).
```

Each $`\mathcal W(x)`$ is unitary, and $`\mathcal W(x)\mathcal W(y)=e^{(\bar x\cdot y-x\cdot\bar y)/2}\,\mathcal W(x+y)`$, so that $`(x,t)\mapsto e^{it}\mathcal W(x)`$ is the Fock model of the Schrödinger representation of the Heisenberg group of $`W`$ with symplectic form $`\mathrm{Im}(\bar x\cdot y)`$; it is irreducible.

In the Gaussian-weighted picture $`c(w)=F(w)e^{-|w|^2/2}`$, the map $`F\mapsto c`$ is a unitary isomorphism of $`\mathcal F_n`$ onto the closed subspace of $`L^2(W,\pi^{-n}dw)`$ of functions satisfying

```math
c(z)=\int_W c(y)\,e^{(z\cdot\bar y-\bar z\cdot y)/2}\,e^{-|z-y|^2/2}\,\pi^{-n}\,dy\qquad(z\in W),
```

the inner product becomes $`\langle c,c'\rangle=\int_W\overline{c(w)}\,c'(w)\,\pi^{-n}dw`$, and the Weyl operators act by

```math
\bigl(\mathcal W(x)c\bigr)(z)=e^{(\bar x\cdot z-x\cdot\bar z)/2}\,c(z-x).
```

Replacing $`w_j`$ by $`\bar w_j`$ for $`j`$ in a subset of the coordinates gives the equivalent model on functions that are antiholomorphic in those coordinates; in it the factors $`e^{(\bar x_j z_j-x_j\bar z_j)/2}`$ and $`e^{(z_j\bar y_j-\bar z_jy_j)/2}`$ for those $`j`$ are replaced by their complex conjugates. For a Hermitian form of signature $`(p,q)`$ on $`\mathbb C^n`$ this is the Fock model adapted to $`U(p,q)`$.
