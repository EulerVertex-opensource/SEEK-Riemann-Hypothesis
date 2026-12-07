---
type: definition
title: "Definition (Colmez crystalline and maximal period rings)"
status: draft
source:
  kind: paper
  paper_id: colmez_theorie_iwasawa_representations
  location: "§III.1 'Les anneaux R, Ainf, B+dR, le corps BdR et les éléments ε, t et ω', pp. 23–24 (PDF pp. 23–24); §III.2 'Les anneaux Bcris, Bmax et Bcont', p. 24 (PDF p. 24) (checked 2026-12-01)"
depends_on: []
tags: [published_premise, batch13_source_registration]
---

## Statement

Fix a prime $`p`$ and let $`C=\widehat{\overline{\mathbb Q}_p}`$, denoted $`\mathbb C_p`$ by Colmez, with valuation ring $`\mathcal O_C`$ and valuation $`v_p`$ normalized by $`v_p(p)=1`$. Let $`R=\varprojlim_{x\mapsto x^p}\mathcal O_C/p`$. Use its multiplicative compatible-coordinate model from §III.1: an element $`x`$ is written $`(x^{(0)},x^{(1)},\ldots)`$ in $`\mathcal O_C`$ with $`(x^{(n+1)})^p=x^{(n)}`$. Multiplication is coordinatewise, addition is given by $`(x+y)^{(n)}=\lim_{m\to\infty}(x^{(n+m)}+y^{(n+m)})^{p^m}`$, and $`v_R(x)=v_p(x^{(0)})`$.

Put $`A_{\inf}=W(R)`$, the ring of $`p`$-typical Witt vectors, and write $`[x]`$ for the Teichmüller representative of $`x\in R`$. The map $`\theta\colon A_{\inf}\to\mathcal O_C`$ is defined by $`\theta(\sum_{n\ge0}p^n[x_n])=\sum_{n\ge0}p^nx_n^{(0)}`$. Extend it to $`B_{\inf}^+=A_{\inf}[1/p]\to C`$ and put $`B_{\mathrm{dR}}^+=\varprojlim_{m\ge1}B_{\inf}^+/(\ker\theta)^m`$. Choose a compatible system $`\varepsilon=(1,\varepsilon^{(1)},\ldots)\in R`$ of $`p`$-power roots of unity with $`\varepsilon^{(1)}\ne1`$. The logarithm series $`t=\log[\varepsilon]=\sum_{n\ge1}(-1)^{n-1}([\varepsilon]-1)^n/n`$ converges in $`B_{\mathrm{dR}}^+`$. Let $`\omega`$ be a generator of $`\ker(\theta\colon A_{\inf}\to\mathcal O_C)`$, and let $`\varphi`$ denote Witt-vector Frobenius.

Inside $`B_{\mathrm{dR}}^+`$, $`A_{\max}`$ consists of convergent sums $`\sum a_n(\omega/p)^n`$, and $`A_{\mathrm{cris}}`$ of sums $`\sum a_n\omega^n/n!`$, with $`a_n\in A_{\inf}`$ tending to zero. Set $`B_{\max}=A_{\max}[1/p,1/t]`$ and $`B_{\mathrm{cris}}=A_{\mathrm{cris}}[1/p,1/t]`$. Both carry the extended Galois and Frobenius actions.

## Source scope

Own-word extraction from the cited location; source-faithfulness and approval remain pending. The two series definitions and their coefficient-convergence condition are retained from the source. The cited series-definition paragraphs do not separately specify a topology for the phrase $`a_n\to0`$ in $`A_{\inf}`$. No replacement by a merely $`p`$-adic condition is imposed here; an explicit coefficient-topology clarification remains open.
