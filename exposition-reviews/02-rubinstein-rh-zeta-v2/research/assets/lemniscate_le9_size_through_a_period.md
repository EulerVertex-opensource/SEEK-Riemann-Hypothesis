---
type: theorem
title: "Theorem Le9 (size through a period)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Theorem Le9, p. 232–233"
depends_on: [lemniscate_le2_properties_of_sl]
uses_definitions: [lemniscate_taylor_coefficients_a_n]
tags: [part-iii, lemniscate, illustration]
---

# Theorem Le9 (size through a period)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $n=4k+1$.*

1.  *For every constant $1<C_0<\sqrt5$,*
    $$
    \frac{A_n}{n!}=(-1)^k\,4\,\Big(\frac{\sqrt2}{\varpi}\Big)^{n+1}\big(1+O(C_0^{-n})\big),\qquad
    \frac{\varpi}{\sqrt2}=1.8540746\ldots \tag{III.394}
    $$
     *Consequently $\log|A_n|=\log n!-(n+1)\log(\varpi/\sqrt2)+\log4+O(C_0^{-n})$.*

2.  *Let $\delta_n$ be the relative error in (III.394), that is $A_n/n!=(-1)^k\,4\,(\sqrt2/\varpi)^{n+1}(1+\delta_n)$. For every constant $1<C_1<\sqrt{13}$,*
    $$
    \delta_n=-2\cdot5^{-(n+1)/2}\cos\big((n+1)\arctan\tfrac12\big)+3^{-(n+1)}+O(C_1^{-n}) . \tag{III.395}
    $$
     *Consequently $|\delta_n|\le2\cdot5^{-(n+1)/2}+O(3^{-n})$. The cosine in (III.395) is never $1$ or $-1$, so the first term of (III.395) is smaller than $2\cdot5^{-(n+1)/2}$ in absolute value for every $n$: the constant $2$ is not attained. It cannot be replaced by a smaller constant.*

## Proof

Transcribed from the source:

*Proof.* By Proposition Le2 (d) and (e) the poles of $\mathrm{sl}$ are the points $P=u_0+(a+bi)\varpi=\frac12\varpi\,((2a+1)+(2b+1)i)$ with integers $a,b$; they are simple, and the residue at $P$ is $-i\,s(P)$ with $s(P)=(-1)^{a+b}$. The distance of $P$ from $0$ is $\frac12\varpi\sqrt{(2a+1)^2+(2b+1)^2}$. The sums of two odd squares are, in order, $2,10,18,26,\ldots$, and the poles on the first four circles are these: the four points $i^ju_0$ ($j=0,1,2,3$) for the sum $2$; the eight points $i^ju_1$ and $i^ju_2$ for the sum $10$, where $u_1=\frac12\varpi(1+3i)$ and $u_2=\frac12\varpi(3+i)$; the four points $3\,i^ju_0$ for the sum $18$; and the eight points $\frac12\varpi(\pm1\pm5i)$, $\frac12\varpi(\pm5\pm i)$ for the sum $26$. So the numbers of poles on these circles are $4,8,4,8$, and their radii are $\varpi/\sqrt2$ times $1,\sqrt5,3,\sqrt{13}$. If $P$ is a pole then so is $iP$, and $s(iP)=-s(P)$: for $P$ as above, $iP=u_0+((-b-1)+ai)\varpi$.

Let $\varrho$ be one of the radii $\frac12\varpi\sqrt{10}$, $\frac12\varpi\sqrt{26}$. The function
$$
\mathrm{sl}(u)+\sum_{|P|<\varrho}\frac{i\,s(P)}{u-P}, \tag{III.396}
$$
 the sum over the poles $P$ with $|P|<\varrho$, is holomorphic in $|u|<\varrho$, and by Cauchy's inequality its coefficient of $u^n$ is $O(r^{-n})$ for every $r<\varrho$. The coefficient of $u^n$ in $-i\,s(P)/(u-P)$ is $i\,s(P)\,P^{-n-1}$. For $n=4k+1$ one has $i^{-(n+1)}=-1$, so $s(iP)(iP)^{-n-1}=s(P)P^{-n-1}$: the four poles $i^jP$ contribute the same, together $4i\,s(P)P^{-n-1}$.

(i) Take $\varrho=\frac12\varpi\sqrt{10}$. The only poles with $|P|<\varrho$ are the $i^ju_0$, and $s(u_0)=1$. So $A_n/n!=4i\,u_0^{-n-1}+O(r^{-n})$ for every $r<\frac12\varpi\sqrt{10}$. Now $u_0=(\varpi/\sqrt2)e^{i\pi/4}$ and $e^{-i\pi(4k+2)/4}=-i(-1)^k$, so $4i\,u_0^{-n-1}=(-1)^k4(\sqrt2/\varpi)^{n+1}$, and $r\sqrt2/\varpi$ is any number below $\sqrt5$.

(ii) Take $\varrho=\frac12\varpi\sqrt{26}$. The poles with $|P|<\varrho$ are the sixteen points $i^ju_0$, $i^ju_1$, $i^ju_2$, $3\,i^ju_0$, with $s(u_0)=1$, $s(u_1)=s(u_2)=-1$ and $s(3u_0)=1$ (here $(a,b)$ is $(0,0)$, $(0,1)$, $(1,0)$, $(1,1)$). So
$$
\frac{A_n}{n!}=4i\,u_0^{-n-1}\Big(1-\Big(\frac{u_0}{u_1}\Big)^{n+1}-\Big(\frac{u_0}{u_2}\Big)^{n+1}+3^{-(n+1)}\Big)+O(r^{-n}) \tag{III.397}
$$
 for every $r<\frac12\varpi\sqrt{26}$. Here $u_0/u_1=(1+i)/(1+3i)=(2-i)/5$ and $u_0/u_2=(1+i)/(3+i)=(2+i)/5$, and $(2\pm i)/5=5^{-1/2}e^{\pm i\vartheta}$ with $\vartheta=\arctan\frac12$. So the two middle terms add up to $-2\cdot5^{-(n+1)/2}\cos((n+1)\vartheta)$. This is (III.395), and the bound for $|\delta_n|$ follows.

Suppose that $m\vartheta$ is a multiple of $\pi$ for an integer $m\ge1$. Then $\big((2+i)/(2-i)\big)^m=e^{2im\vartheta}=1$, that is $(3+4i)^m=5^m$. But $(3+4i)^2=(3+4i)+5(-2+4i)$, so by induction $(3+4i)^m\equiv3+4i$ modulo $5\mathbb Z[i]$ for all $m\ge1$, and $3+4i\notin5\mathbb Z[i]$. So $\vartheta/\pi$ is irrational. In particular $\cos((n+1)\vartheta)\ne\pm1$. And the numbers $(n+1)\vartheta=2\vartheta+k\cdot4\vartheta$ come arbitrarily close to multiples of $\pi$, because the multiples of an irrational number come arbitrarily close, modulo $1$, to every real number (by the pigeonhole principle). For such $n$ the first term of (III.395) is close to $\pm2\cdot5^{-(n+1)/2}$, and the other terms are $O(3^{-n})$. So no constant smaller than $2$ will do. 
