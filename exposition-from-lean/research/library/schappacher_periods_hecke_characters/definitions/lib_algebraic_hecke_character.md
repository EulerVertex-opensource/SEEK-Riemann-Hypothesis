---
type: definition
title: "Algebraic Hecke characters (type $A_0$) and their unitary normalization"
status: draft
source:
  kind: textbook
  paper_id: schappacher_periods_hecke_characters
  location: "Ch. 0, §1 Definition, p. 1 (PDF p. 15); §3, weight (3.1), p. 3 (PDF p. 17); §5 Adèles, pp. 6-7 (PDF pp. 20-21)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field, let $`T=\mathrm{Hom}(K,\mathbb C)`$ be its set of field embeddings, let $`I_K`$ be its idele group and $`\mathbb A_{K,f}^\times`$ its group of finite ideles, and embed $`K^\times`$ diagonally in both. Let $`\|\cdot\|_{\mathbb A}=\prod_v|\cdot|_v`$ be the idelic norm, with normalized absolute values, so that $`|z|_v=|z|^2`$ at a complex place. Write $`\|a\|_f=\prod_{v\nmid\infty}|a_v|_v`$ for $`a\in\mathbb A_{K,f}^\times`$.

**Definition.** Let $`m\colon T\to\mathbb Z`$. An algebraic Hecke character of $`K`$ (a Hecke character of type $`A_0`$) with infinity type $`m`$ is a homomorphism $`\theta\colon\mathbb A_{K,f}^\times\to\mathbb C^\times`$ with open kernel such that

```math
\theta(x)=\prod_{\sigma\in T}\sigma(x)^{-m(\sigma)}\qquad\text{for every }x\in K^\times.
```

Equivalently, $`\theta`$ is the finite part of the continuous character $`\chi\colon I_K/K^\times\to\mathbb C^\times`$ given by

```math
\chi(\alpha)=\theta(\alpha_f)\,\chi_\infty(\alpha_\infty),\qquad\chi_\infty(\alpha_\infty)=\prod_{\sigma\in T}\sigma(\alpha_\infty)^{m(\sigma)},
```

where $`\alpha_f`$ and $`\alpha_\infty`$ are the finite and archimedean parts of $`\alpha`$, and $`\sigma(\alpha_\infty)\in\mathbb C^\times`$ denotes the component of $`\alpha_\infty\in(K\otimes_{\mathbb Q}\mathbb R)^\times`$ at the place of $`\sigma`$, conjugated when $`\sigma`$ is the conjugate of the chosen complex embedding there. The algebraic Hecke characters form a group under pointwise multiplication, and their infinity types add.

**Unitary normalization on a CM field.** Let $`K`$ be a CM field. For each complex place $`w`$ choose an embedding $`\Phi_w`$ inducing it, and write $`\overline{\Phi_w}`$ for its complex conjugate. Suppose that $`m(\Phi_w)+m(\overline{\Phi_w})=k`$ for every $`w`$, with $`k\in\mathbb Z`$ independent of $`w`$. Then $`\psi=\chi\,\|\cdot\|_{\mathbb A}^{-k/2}`$ is a unitary Hecke character. Its finite part $`\psi_f=\theta\,\|\cdot\|_f^{-k/2}`$ has open kernel and satisfies

```math
\psi_f(x)\prod_{w}\Bigl(\frac{\Phi_w(x)}{|\Phi_w(x)|}\Bigr)^{m(\Phi_w)-m(\overline{\Phi_w})}=1\qquad(x\in K^\times).
```

Conversely, let $`\psi_f\colon\mathbb A_{K,f}^\times\to\mathbb C^\times`$ be a homomorphism with open kernel satisfying this identity, for some $`m`$ with $`m(\Phi_w)+m(\overline{\Phi_w})=k`$. Then

```math
\theta(a)=\psi_f(a)\,\|a\|_f^{k/2}\qquad(a\in\mathbb A_{K,f}^\times)
```

is an algebraic Hecke character with infinity type $`m`$. The two constructions are inverse to each other.

Sources differ in the sign of the infinity type: some write $`\theta(x)=\prod_\sigma\sigma(x)^{m(\sigma)}`$ on $`K^\times`$. The two conventions differ by $`m\mapsto-m`$. In particular, Schappacher's infinity type $`\sum_\sigma n_\sigma\sigma`$ corresponds to $`n_\sigma=-m(\sigma)`$. Schappacher also imposes his identity $`\chi_{\mathrm S}((\alpha))=\prod_\sigma\sigma(\alpha)^{n_\sigma}`$ (writing $`\chi_{\mathrm S}`$ for his character) only for totally positive $`\alpha`$ (with $`\alpha\equiv1`$ modulo the conductor), which allows sign characters at the real places. The definition above requires the identity for every $`x\in K^\times`$, so it agrees with Schappacher's when $`K`$ is totally imaginary (in particular when $`K`$ is a CM field) and gives a smaller class when $`K`$ has a real place.
