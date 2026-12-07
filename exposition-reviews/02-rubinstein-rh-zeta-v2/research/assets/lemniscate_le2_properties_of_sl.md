---
type: proposition
title: "Proposition Le2 (properties of $\\mathrm{sl}$)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le2, p. 226"
depends_on: [lemniscate_le1_square_lattice]
uses_definitions: [lemniscate_sine_def]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le2 (properties of $\mathrm{sl}$)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $\varpi=2\int_0^1dt/\sqrt{1-t^4}=2.62205\ldots$*

1.  $\mathrm{sl}'^2=1-\mathrm{sl}^4$ *and* $\mathrm{sl}''=-2\,\mathrm{sl}^3$.

2.  *$\varpi'=\varpi$, and for $0\le u\le\varpi/2$ the number $t=\mathrm{sl}(u)$ is the solution in $[0,1]$ of $u=\int_0^tds/\sqrt{1-s^4}$. So $\mathrm{sl}$ is [the lemniscate sine](../definitions/lemniscate_sine_def.md) of §I.3, and $\mathrm{sl}(\varpi/2)=1$.*

3.  $\mathrm{sl}(-u)=-\mathrm{sl}(u)$, $\mathrm{sl}(iu)=i\,\mathrm{sl}(u)$, $\mathrm{sl}(u+\varpi)=\mathrm{sl}(u+i\varpi)=-\mathrm{sl}(u)$.

4.  *The zeros of $\mathrm{sl}$ are the points of $\mathcal P$ and the poles are the points of $u_0+\mathcal P$; all are simple.*

5.  $\mathrm{sl}(u+u_0)\,\mathrm{sl}(u)=-i$. *The residue of $\mathrm{sl}$ at the pole $u_0+(a+bi)\varpi$ is $-i(-1)^{a+b}$.*

## Proof

Transcribed from the source:

*Proof.* (a) Differentiate (III.374): $2\,\mathrm{sl}\,\mathrm{sl}'=-\wp'/\wp^2$. Square and use $\wp'^2=4\wp^3-4\wp$: $\mathrm{sl}'^2=(\wp^2-1)/\wp^2=1-\mathrm{sl}^4$. Differentiating once more and dividing by $2\,\mathrm{sl}'$ gives $\mathrm{sl}''=-2\,\mathrm{sl}^3$.

(b) By Lemma Le1, on $0<u\le\varpi'/2$ the function $1/\wp$ increases from $0$ to $1$. So $\mathrm{sl}$, which is positive near $0$, increases from $0$ to $1$ there, and $\mathrm{sl}'=+\sqrt{1-\mathrm{sl}^4}$. Hence $u=\int_0^{\mathrm{sl}(u)}ds/\sqrt{1-s^4}$, and at $u=\varpi'/2$ this reads $\varpi'/2=\varpi/2$.

(c) Each of $-\mathrm{sl}(-u)$, $-i\,\mathrm{sl}(iu)$ has the square $1/\wp(u)$ and the expansion $u+O(u^5)$; so each equals $\mathrm{sl}(u)$. The quotient $\mathrm{sl}(u+\varpi)/\mathrm{sl}(u)$ is meromorphic with square $1$, so it is a constant $\pm1$. At $u=-\varpi/2$ it is $\mathrm{sl}(\varpi/2)/\mathrm{sl}(-\varpi/2)=-1$. Finally $\mathrm{sl}(u+i\varpi)=i\,\mathrm{sl}(-iu+\varpi)=-i\,\mathrm{sl}(-iu)=-\mathrm{sl}(u)$.

(d) This was shown in the Definition.

(e) The function $\wp(u+u_0)\wp(u)$ is elliptic. At a point of $\mathcal P$ the double pole of $\wp(u)$ meets the double zero of $\wp(u+u_0)$, and at a point of $u_0+\mathcal P$ the roles are exchanged; so it has no poles and is constant. At $u=\varpi/2$ its value is $\wp(\varpi+\tfrac12i\varpi)\cdot1=-1$ by (III.373). Hence $(\mathrm{sl}(u+u_0)\mathrm{sl}(u))^2=-1$, and the product is a constant, $i$ or $-i$. To find the sign we compute $\wp$ on the diagonal. For real $x$, $\wp((1+i)x)=(1+i)^{-2}\wp_1(x)=-\tfrac i2\wp_1(x)$, where $\wp_1$ is the Weierstrass function of the lattice $(1+i)^{-1}\mathcal P$. That lattice is stable under conjugation, so $\wp_1$ is real on the real axis. It is positive for small $x>0$, and its first positive zero is at $(1+i)x=u_0$, that is at $x=\varpi/2$. So $\wp(u_0/2)$ is a negative multiple of $i$. Since $\wp(u_0/2)^2=\wp(-u_0/2)\wp(u_0/2)=-1$, we get $\wp(u_0/2)=-i$ and $\mathrm{sl}(u_0/2)^2=i$. At $u=-u_0/2$ the product is $\mathrm{sl}(u_0/2)\mathrm{sl}(-u_0/2)=-i$. So $\mathrm{sl}(u_0+x)=-i/\mathrm{sl}(x)=-i/x+O(x^3)$: the residue at $u_0$ is $-i$, and by (c) it is multiplied by $-1$ under each of the translations $\varpi$, $i\varpi$. 
