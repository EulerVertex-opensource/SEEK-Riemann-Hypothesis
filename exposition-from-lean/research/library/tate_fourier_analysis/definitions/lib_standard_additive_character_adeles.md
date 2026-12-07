---
type: definition
title: "Standard additive character of the adele ring"
status: draft
source:
  kind: paper
  paper_id: tate_fourier_analysis
  location: "Tate, §2.2, p. 309 (scan p. 163), definition of λ before Lemma 2.2.2, definition of Λ after its proof, and Lemma 2.2.3; §4.1, p. 328 (scan p. 173), Definition 4.1.1, definition of Λ(x), and Theorem 4.1.1; Lemma 4.1.3 (1)–(2), p. 329 (scan p. 173); Lemma 4.1.5 and its proof, p. 331 (scan p. 174)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with adele ring $`\mathbb A_K=K_\infty\times\mathbb A_{K,f}`$, where $`K_\infty=\prod_{v\mid\infty}K_v`$ and $`\mathbb A_{K,f}=\prod'_{\mathfrak p}K_{\mathfrak p}`$ is the ring of finite adeles, the restricted product with respect to the local rings of integers $`\mathcal O_{\mathfrak p}`$. Write $`\widehat{\mathcal O}_K=\prod_{\mathfrak p}\mathcal O_{\mathfrak p}`$ and embed $`K`$ diagonally in $`\mathbb A_K`$ and in $`\mathbb A_{K,f}`$. Let $`\mathbb T=\{z\in\mathbb C:|z|=1\}`$.

For a prime $`p`$ and $`y\in\mathbb Q_p`$, let $`\lambda_p(y)\in\mathbb Z[1/p]`$ be a rational number with $`y-\lambda_p(y)\in\mathbb Z_p`$; it is well defined modulo $`\mathbb Z`$. The local characters $`\psi_v\colon K_v\to\mathbb T`$ are

```math
\psi_v(x)=\exp\bigl(-2\pi i\mathrm{Tr}_{K_v/\mathbb R}(x)\bigr)\quad(v\mid\infty),
\qquad
\psi_{\mathfrak p}(x)=\exp\bigl(2\pi i\,\lambda_p(\mathrm{Tr}_{K_{\mathfrak p}/\mathbb Q_p}(x))\bigr)\quad(\mathfrak p\mid p).
```

At a real place $`\mathrm{Tr}_{K_v/\mathbb R}(x)=x`$, and at a complex place, identified with $`\mathbb C`$, $`\mathrm{Tr}_{\mathbb C/\mathbb R}(z)=z+\bar z=2\mathrm{Re}z`$. Each $`\psi_{\mathfrak p}`$ is trivial on $`\mathcal O_{\mathfrak p}`$, since $`\mathrm{Tr}_{K_{\mathfrak p}/\mathbb Q_p}(\mathcal O_{\mathfrak p})\subseteq\mathbb Z_p`$, so the products

```math
\psi_f(x_f)=\prod_{\mathfrak p}\psi_{\mathfrak p}(x_{\mathfrak p}),\qquad
\psi(x)=\prod_{v\mid\infty}\psi_v(x_v)\cdot\psi_f(x_f)
```

have almost all factors equal to $`1`$. They define continuous characters $`\psi_f\colon\mathbb A_{K,f}\to\mathbb T`$ and $`\psi\colon\mathbb A_K\to\mathbb T`$, the standard (finite) additive characters. The character $`\psi`$ is nontrivial and trivial on $`K`$.

The finite part has the following description. Since $`\mathbb A_{K,f}=K+\widehat{\mathcal O}_K`$, every $`x\in\mathbb A_{K,f}`$ can be written $`x=a+u`$ with $`a\in K`$ and $`u\in\widehat{\mathcal O}_K`$, and then

```math
\psi_f(x)=\exp\bigl(2\pi i\mathrm{Tr}_{K/\mathbb Q}(a)\bigr),
```

independently of the choice of $`a`$, because two choices differ by an element of $`\mathcal O_K`$, whose trace is an integer. Consequently, for $`x=(x_\infty,x_f)\in\mathbb A_K`$,

```math
\psi(x)=\exp\Bigl(-2\pi i\sum_{v\mid\infty}\mathrm{Tr}_{K_v/\mathbb R}(x_v)\Bigr)\,\psi_f(x_f).
```
