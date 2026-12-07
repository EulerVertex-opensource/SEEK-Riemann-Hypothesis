---
type: theorem
title: "The tilt ring of the integers of C is a valuation ring with algebraically closed fraction field"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Prop. 5.2, Prop. 5.3, Def. 5.4 and Thm. 5.5, §5.1.1-5.1.2, pp. 113-115 (PDF pp. 123-125); Prop. 5.7, §5.1.2, p. 117 (PDF p. 127) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`C=\mathbb C_p`$ be the completion of an algebraic closure of $`\mathbb Q_p`$, with ring of integers $`\mathcal O_C`$ and $`p`$-adic valuation $`v`$ normalized by $`v(p)=1`$. Let
```math
R=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C,
```
the ring of sequences $`(x_n)_{n\ge0}`$ in $`\mathcal O_C/p\mathcal O_C`$ with $`x_{n+1}^p=x_n`$ for all $`n`$. Then $`R`$ is a perfect ring of characteristic $`p`$. For $`x=(x_n)\in R`$ and any lifts $`\widehat x_n\in\mathcal O_C`$ of the $`x_n`$, the limit $`x^{(0)}=\lim_{m\to\infty}\widehat x_m^{\,p^m}`$ exists in $`\mathcal O_C`$ and does not depend on the lifts, and $`v_R(x)=v(x^{(0)})`$ is a valuation on $`R`$ for which $`R`$ is a complete valuation ring. Its fraction field $`\mathrm{Frac}R`$ is an algebraically closed field of characteristic $`p`$, complete for $`v_R`$.
