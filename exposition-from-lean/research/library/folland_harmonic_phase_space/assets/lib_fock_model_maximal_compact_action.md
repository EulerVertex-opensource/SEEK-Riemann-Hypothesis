---
type: theorem
title: "Action of the maximal compact subgroup on polynomials in the Fock model"
status: draft
source:
  kind: paper
  paper_id: folland_harmonic_phase_space
  location: "Ch. 4 §2, Prop. (4.39), p. 184 (PDF p. 194), with Thm. (4.37)-(4.38), p. 183 (PDF p. 193); U(p,q) in Sp: Ch. 4 §7, p. 216 (PDF p. 226); Folland's embedding of U(p,q) in Sp differs from the node's by complex conjugation of U(p,q)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p,q\ge0`$, $`n=p+q`$, $`J=\mathrm{diag}(1_p,-1_q)`$ and $`U(p,q)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$, with maximal compact subgroup $`K=U(p)\times U(q)`$. Let $`\omega`$ be the restriction of the Segal–Shale–Weil (oscillator) representation of the metaplectic group to the inverse image $`\widetilde U(p,q)`$ of $`U(p,q)\subset\mathrm{Sp}_{2n}(\mathbb R)`$, realized on the Fock space of entire functions on $`\mathbb C^n`$ square integrable against $`\pi^{-n}e^{-|w|^2}dw`$, in which, for $`X\in\mathfrak u(p,q)`$ and a polynomial $`f`$, $`d\omega(X)f=\sum_{a,b}X_{ab}R_aL_bf+\tfrac12\mathrm{tr}(X)f`$ with $`R_a=w_a`$, $`L_a=\partial/\partial w_a`$ for $`a\le p`$ and $`R_a=-\partial/\partial w_a`$, $`L_a=w_a`$ for $`a>p`$. Write $`w=(w',w'')`$ with $`w'\in\mathbb C^p`$, $`w''\in\mathbb C^q`$. The inverse image of $`K`$ is
```math
\widetilde K=\{(k_1,k_2,c)\in U(p)\times U(q)\times\mathbb C^\times:\ c^2=\det k_1\det k_2\},
```
identified so that for $`X=\mathrm{diag}(X_1,X_2)\in\mathfrak u(p)\oplus\mathfrak u(q)`$ the one-parameter subgroup lifting $`t\mapsto\exp tX`$ is $`t\mapsto(\exp tX_1,\exp tX_2,e^{t\mathrm{tr}(X)/2})`$. Then $`\widetilde K`$ preserves the space of polynomials of each degree, acting by a determinant character times a linear substitution of the variables:
```math
\bigl(\omega(k_1,k_2,c)f\bigr)(w',w'')=c\,(\det k_2)^{-1}\,f\bigl(k_1^{\mathsf T}w',\ k_2^{-1}w''\bigr).
```
In particular the constants span the $`\widetilde K`$-type $`\det^{1/2}\otimes\det^{-1/2}`$.
