---
type: theorem
title: "Annihilator of $\\widehat{\\mathcal O}_K$ under the standard finite character is the inverse different"
status: draft
source:
  kind: paper
  paper_id: tate_fourier_analysis
  location: "Local input: §2.2, Lemma 2.2.3, p. 309 (scan p. 163); adelic form: §4.1, paragraph before Theorem 4.1.1, p. 328 (scan p. 173). Items 2⇔3 and the consequence for a principal different are not in the source."
depends_on: [lib_local_character_annihilator_inverse_different]
uses_definitions: [lib_standard_additive_character_adeles]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with ring of integers $`\mathcal O_K`$ and different $`\mathfrak D=\mathfrak D_{K/\mathbb Q}`$, an ideal of $`\mathcal O_K`$ with inverse $`\mathfrak D^{-1}=\{x\in K:\mathrm{Tr}_{K/\mathbb Q}(x\mathcal O_K)\subseteq\mathbb Z\}`$. Let $`\mathbb A_{K,f}`$ be the ring of finite adeles, $`\widehat{\mathcal O}_K=\prod_{\mathfrak p}\mathcal O_{\mathfrak p}`$, with $`K`$ embedded diagonally, and let $`\psi_f\colon\mathbb A_{K,f}\to\mathbb C^\times`$ be the standard finite additive character, so $`\psi_f(a+u)=\exp(2\pi i\mathrm{Tr}_{K/\mathbb Q}(a))`$ for $`a\in K`$ and $`u\in\widehat{\mathcal O}_K`$. Put $`\widehat{\mathfrak D}^{-1}=\prod_{\mathfrak p}\mathfrak D_{\mathfrak p}^{-1}=\mathfrak D^{-1}\widehat{\mathcal O}_K`$, where $`\mathfrak D_{\mathfrak p}=\mathfrak D\mathcal O_{\mathfrak p}`$ is the local different. Then for every $`x\in\mathbb A_{K,f}`$ the following are equivalent:

1. $`\psi_f(ux)=1`$ for every $`u\in\widehat{\mathcal O}_K`$;
2. $`x\in\widehat{\mathfrak D}^{-1}`$;
3. $`dx\in\widehat{\mathcal O}_K`$ for every $`d\in\mathfrak D`$.

The same holds with $`\psi_f`$ replaced by $`x\mapsto\psi_f(-x)`$.

Consequently, if $`\mathfrak D=\varpi\mathcal O_K`$ is principal and $`c\in\mathcal O_K^\times`$ (for instance $`c=-1`$), the character $`\psi'(x)=\psi_f(c\varpi^{-1}x)`$ of $`\mathbb A_{K,f}`$ satisfies, for every $`a\in\mathbb A_{K,f}`$,

```math
\bigl(\psi'(ra)=1\ \text{for all }r\in\widehat{\mathcal O}_K\bigr)\quad\Longleftrightarrow\quad a\in\widehat{\mathcal O}_K .
```

In particular $`\psi'`$ is trivial on $`\widehat{\mathcal O}_K`$.
