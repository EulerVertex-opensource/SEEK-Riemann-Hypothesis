---
type: definition
title: "The period rings $A_{\\max}$, $B_{\\max}^+$ and $B_{\\max}$"
status: draft
source:
  kind: paper
  paper_id: colmez_theorie_iwasawa_representations
  location: "§III.2 (definition of A_max, B_max^+, B_max), p. 24 (PDF p. 24); generator omega of ker theta in §III.1, p. 24 (PDF p. 24); Lemme III.3.9 (t/([eps]-1) a unit of A_max) with its proof, pp. 28-29 (PDF pp. 28-29) [numbering of the author's version]"
depends_on: [lib_tilt_oc, lib_ainf, lib_fontaine_theta, lib_ainf_cyclotomic_elements]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`C=\mathbb C_p`$ with ring of integers $`\mathcal O_C`$, let $`\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$ be its tilt, let $`A_{\inf}=W(\mathcal O_C^\flat)`$ with Teichmüller lifts $`[x]`$, and let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be Fontaine's map. Let $`\xi\in A_{\inf}`$ be a generator of the principal ideal $`\ker\theta`$; for instance $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$, where $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\dots)\in\mathcal O_C^\flat`$ comes from a compatible system of primitive $`p`$-power roots of unity.

Since $`p`$ is a nonzerodivisor on $`A_{\inf}/\xi A_{\inf}\cong\mathcal O_C`$, the map $`A_{\inf}[X]\to A_{\inf}[1/p]`$, $`X\mapsto\xi/p`$, induces an isomorphism
```math
A_{\inf}[X]/(pX-\xi)\;\xrightarrow{\ \sim\ }\;A_{\inf}[\xi/p]\subseteq A_{\inf}[1/p].
```
The ring $`A_{\max}`$ is the $`p`$-adic completion of this ring:
```math
A_{\max}=\varprojlim_{n\ge1}A_{\inf}[\xi/p]/p^nA_{\inf}[\xi/p],
```
with the reduction maps as transition maps. Equivalently, $`A_{\max}`$ is the ring of sums $`\sum_{n\ge0}a_n(\xi/p)^n`$ with $`a_n\in A_{\inf}`$ and $`a_n\to0`$ $`p`$-adically. It is a $`p`$-torsion-free, $`p`$-adically complete $`A_{\inf}`$-algebra (hence a $`\mathbb Z_p`$-algebra, compatibly with $`\mathbb Z_p\to A_{\inf}`$), and it does not depend on the choice of the generator $`\xi`$, since two generators differ by a unit of $`A_{\inf}`$.

Put
```math
B_{\max}^+=A_{\max}[1/p],
```
the localization of $`A_{\max}`$ at the powers of $`p`$, with its structure maps from $`A_{\max}`$, $`A_{\inf}`$ and $`\mathbb Z_p`$ obtained by composing with the localization map. Let $`t=\log[\varepsilon]=\sum_{n\ge1}(-1)^{n+1}([\varepsilon]-1)^n/n`$, a series that converges in $`A_{\max}`$. Then
```math
B_{\max}=B_{\max}^+[1/t],
```
the localization of $`B_{\max}^+`$ at the powers of $`t`$. Because $`t=([\varepsilon]-1)\cdot u`$ with $`u=\sum_{n\ge1}(-1)^{n+1}([\varepsilon]-1)^{n-1}/n\in1+pA_{\max}`$ a unit of $`A_{\max}`$, one has equally
```math
B_{\max}=B_{\max}^+\bigl[1/([\varepsilon]-1)\bigr].
```
