---
type: definition
title: "Hermitian form, its alternating form $E=\\mathrm{Im}H$, and positivity"
status: draft
source:
  kind: textbook
  paper_id: birkenhake_complex_abelian_varieties
  location: "Lemma 2.1.7, §2.1, p. 29 (PDF 39); Λ(L) and K(L) = Λ(L)/Λ, §2.4, p. 37 (PDF 47); e_L = e(−2πi Im H), Prop. 6.3.1 and following lines, pp. 151-152 (PDF 161-162)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`V`$ be a finite-dimensional complex vector space. A Hermitian form on $`V`$ is a map $`H\colon V\times V\to\mathbb C`$ that is complex linear in the first variable and satisfies $`H(v,u)=\overline{H(u,v)}`$ for all $`u,v\in V`$; it is then complex antilinear in the second variable. Its imaginary part

```math
E=\mathrm{Im}H\colon V\times V\to\mathbb R
```

is a real alternating bilinear form satisfying $`E(iu,iv)=E(u,v)`$ for all $`u,v\in V`$. Conversely, every real alternating form $`E`$ on $`V`$ with $`E(iu,iv)=E(u,v)`$ is the imaginary part of a unique Hermitian form, namely

```math
H(u,v)=E(iu,v)+iE(u,v),
```

so $`H\mapsto\mathrm{Im}H`$ is an isomorphism of real vector spaces between Hermitian forms and such alternating forms. The Hermitian form $`H`$ is positive definite, that is $`H(u,u)>0`$ for every $`u\ne0`$, if and only if

```math
E(iu,u)>0\qquad\text{for every }u\in V,\ u\ne0,
```

because $`H(u,u)=E(iu,u)`$.

If $`\Lambda\subset V`$ is a lattice (a discrete subgroup of rank $`2\dim_{\mathbb C}V`$) and $`E(\Lambda,\Lambda)\subseteq\mathbb Z`$, the form $`E`$ is called a Riemann form for $`\Lambda`$ when $`H`$ is positive definite. Put

```math
\Lambda(H)=\{v\in V:E(v,\lambda)\in\mathbb Z\text{ for all }\lambda\in\Lambda\}\supseteq\Lambda .
```

The pairing, with values in the unit circle,

```math
e_E(u,v)=\exp\bigl(-2\pi i\,E(u,v)\bigr)\qquad(u,v\in V)
```

is alternating and bimultiplicative, and on $`\Lambda(H)\times\Lambda(H)`$ it is trivial whenever one argument lies in $`\Lambda`$, so it descends to an alternating pairing on $`\Lambda(H)/\Lambda`$. This quotient is a finite group when $`E`$ is nondegenerate, in particular when $`E`$ is a Riemann form; for degenerate $`E`$ (for example $`E=0`$) it is infinite.
