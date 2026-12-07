---
type: theorem
title: "Siegel–Walfisz theorem"
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: "§22, (2) p. 132 and (4) p. 133 (PDF pp. 143–144); π(x; q, a) analogue in words, p. 133; ψ(x; q, a) defined in §20 (1), p. 121 (PDF p. 132); li x on p. 54 (PDF p. 65); noneffectivity: §21, p. 127 (PDF p. 138)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

For $`x\ge2`$, integers $`q\ge1`$ and $`a`$ with $`\gcd(a,q)=1`$, put
```math
\psi(x;q,a)=\sum_{\substack{n\le x\\ n\equiv a\ (\mathrm{mod}\ q)}}\Lambda(n),\qquad
\pi(x;q,a)=\#\{p\le x:\ p\text{ prime},\ p\equiv a\ (\mathrm{mod}\ q)\},
```
where $`\Lambda`$ is the von Mangoldt function, and let $`\mathrm{li}(x)=\int_2^x dt/\log t`$. For every $`A>0`$ there is a constant $`c=c(A)>0`$ such that, uniformly for $`x\ge2`$, $`1\le q\le(\log x)^A`$ and $`\gcd(a,q)=1`$,
```math
\psi(x;q,a)=\frac{x}{\varphi(q)}+O_A\!\left(x\exp\bigl(-c\sqrt{\log x}\bigr)\right),\qquad
\pi(x;q,a)=\frac{\mathrm{li}(x)}{\varphi(q)}+O_A\!\left(x\exp\bigl(-c\sqrt{\log x}\bigr)\right).
```
The implied constants depend only on $`A`$. The proof rests on Siegel's theorem and is noneffective: with existing knowledge, it does not allow numerical values to be assigned to these constants.
