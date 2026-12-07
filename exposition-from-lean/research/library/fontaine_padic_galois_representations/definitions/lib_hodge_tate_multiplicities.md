---
type: definition
title: "Hodge–Tate multiplicities and Hodge–Tate weights"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Def. 6.6 (Hodge-Tate numbers), §6.1, p. 137 (PDF p. 147); Def. 6.3 and Prop. 6.4, p. 136 (PDF p. 146); decomposition in the proof of Prop. 6.5, p. 137; Example 6.7, p. 137; weight of C(i) in Example 4.37, p. 103 (PDF p. 113) [numbering of the authors' 2022 manuscript]"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$, let $`\mathbb C_p`$ be the completion of $`\overline{\mathbb Q}_p`$, let $`G_K=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$ act continuously on $`\mathbb C_p`$, and let $`\chi\colon G_K\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character. For a $`\mathbb C_p`$-representation $`W`$ of $`G_K`$ (a finite-dimensional $`\mathbb C_p`$-vector space with a continuous semilinear $`G_K`$-action) and $`i\in\mathbb Z`$, let $`W(i)`$ be $`W`$ with the action $`g\cdot w=\chi(g)^i g(w)`$.

Let $`E`$ be a finite extension of $`\mathbb Q_p`$, let $`V`$ be a finite-dimensional $`E`$-vector space with a continuous $`E`$-linear action of $`G_K`$, and let $`\tau\colon E\to\overline{\mathbb Q}_p`$ be a field embedding. Choose a finite extension $`L\subseteq\overline{\mathbb Q}_p`$ of $`K`$ containing $`\tau(E)`$. Then $`W_\tau=V\otimes_{E,\tau}\mathbb C_p`$, with $`g(v\otimes c)=gv\otimes g(c)`$, is a $`\mathbb C_p`$-representation of $`G_L`$ of dimension $`\dim_EV`$. For $`i\in\mathbb Z`$ the Hodge–Tate multiplicity of $`i`$ at $`\tau`$ is

```math
m_\tau(V,i)=\dim_L\bigl(W_\tau(i)\bigr)^{G_L}.
```

It does not depend on the choice of $`L`$, since by Galois descent $`(W_\tau(i))^{G_{L'}}=L'\otimes_L(W_\tau(i))^{G_L}`$ for every finite extension $`L'/L`$. One always has $`\sum_{i\in\mathbb Z}m_\tau(V,i)\le\dim_EV`$, and $`V`$ is Hodge–Tate at $`\tau`$ when equality holds; then

```math
W_\tau\cong\bigoplus_{i\in\mathbb Z}\mathbb C_p(-i)^{m_\tau(V,i)}
```

as $`\mathbb C_p`$-representations of $`G_L`$. The Hodge–Tate weights of $`V`$ at $`\tau`$ form the finite multiset in which each $`i\in\mathbb Z`$ occurs $`m_\tau(V,i)`$ times. With this sign convention the cyclotomic character $`\mathbb Q_p(1)`$ has Hodge–Tate weight $`-1`$; the opposite sign convention is also in common use, and replaces every weight by its negative.

Equivalently, when $`V`$ is Hodge–Tate at $`\tau`$, $`m_\tau(V,i)`$ is the $`L`$-dimension of the space of additive maps $`f\colon V\to\mathbb C_p`$ with $`f(ev)=\tau(e)f(v)`$ for $`e\in E`$, $`v\in V`$, and

```math
f(gv)=\chi(g)^{-i}\,g\bigl(f(v)\bigr)\qquad(g\in G_L,\ v\in V),
```

since this space is $`\bigl((V^\vee\otimes_{E,\tau}\mathbb C_p)(-i)\bigr)^{G_L}`$ and the weights of the dual $`V^\vee`$ are the negatives of those of $`V`$. Letting $`L`$ run over all finite extensions of $`K`$ in $`\overline{\mathbb Q}_p`$, the union of these spaces is a $`\overline{\mathbb Q}_p`$-vector space of dimension $`m_\tau(V,i)`$.
