---
type: lemma
title: "Lemma Le17"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Lemma Le17, p. 240"
tags: [part-iii, lemniscate, illustration]
---

# Lemma Le17

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p$ be a prime and $j\ge1$ an integer, $j\ne p^2-1$. Then $v_p(j!)\ge\lfloor j\,p/(p^2-1)\rfloor$. For $j=p^2-1$ one has $v_p(j!)=p-1=j\,p/(p^2-1)-1$.*

## Proof

Transcribed from the source:

*Proof.* Let $j=\sum_{i\ge0}d_ip^i$ with digits $0\le d_i<p$. By Legendre's formula $v_p(j!)=\sum_id_i\frac{p^i-1}{p-1}$, so
$$
(p^2-1)\Big(v_p(j!)-\frac{j\,p}{p^2-1}\Big)=\sum_id_i\big((p+1)(p^i-1)-p^{i+1}\big)
=-p\,d_0-d_1+\sum_{i\ge2}d_i\,(p^i-p-1). \tag{III.418}
$$
 Now $p\,d_0+d_1\le p^2-1$, with equality only if $d_0=d_1=p-1$, and $p^i-p-1>0$ for $i\ge2$. So the right side is $>-(p^2-1)$ unless $j=p^2-1$. Hence $v_p(j!)>j\,p/(p^2-1)-1$, and $v_p(j!)$ is an integer. 
