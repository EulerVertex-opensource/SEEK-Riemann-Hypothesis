---
type: lemma
title: "Lemma Le1 (the square lattice)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Lemma Le1, p. 225"
tags: [part-iii, lemniscate, illustration]
---

# Lemma Le1 (the square lattice)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*There is exactly one real number $\varpi'>0$ such that the lattice $\mathcal P=\varpi'\mathbb Z[i]$ has $g_2=4$ and $g_3=0$. For this lattice $\wp(iu)=-\wp(u)$, the function $\wp$ is real on the real axis, and*
$$
\wp(\tfrac12\varpi')=1,\qquad \wp(\tfrac12i\varpi')=-1,\qquad \wp(u_0)=0\quad\text{where }u_0=\tfrac12(1+i)\varpi' . \tag{III.373}
$$
 *On the interval $0<u\le\frac12\varpi'$ the function $\wp$ decreases from $+\infty$ to $1$.*

## Proof

Transcribed from the source:

*Proof.* Let $\mathcal L=\lambda\mathbb Z[i]$ with $\lambda>0$. Multiplication by $i$ permutes $\mathcal L$ and multiplies $\omega^{-6}$ by $-1$; so $g_3=0$. In the series for $\wp(iu)$ put $\omega=i\omega'$: each term is multiplied by $i^{-2}=-1$, so $\wp(iu)=-\wp(u)$. Complex conjugation permutes $\mathcal L$, so $\wp(\bar u)=\overline{\wp(u)}$ and $\wp$ is real on the real axis. Put $e_1=\wp(\lambda/2)$, a real number. Then $\wp(i\lambda/2)=-e_1$. The sum of the roots of $4x^3-g_2x$ is $0$, so the third root is $0$; the roots are distinct, so $e_1\ne0$; and $4x^3-g_2x=4x(x-e_1)(x+e_1)$ gives $g_2=4e_1^2>0$. Since $g_2(\lambda\mathbb Z[i])=\lambda^{-4}g_2(\mathbb Z[i])$, exactly one $\lambda=\varpi'$ gives $g_2=4$. Then $e_1=\pm1$, and the third half-period value is $\wp(u_0)=0$. On $0<u<\varpi'/2$ the function $\wp$ is real and finite and $\wp'\ne0$. Since $\wp'^2=4\wp(\wp^2-1)$, the function $\wp$ does not take the values $0,1,-1$ there. It tends to $+\infty$ as $u\to0$. So $\wp>1$ on this interval, $\wp'<0$, and $e_1=\wp(\varpi'/2)\ge1$. Hence $e_1=1$. 
