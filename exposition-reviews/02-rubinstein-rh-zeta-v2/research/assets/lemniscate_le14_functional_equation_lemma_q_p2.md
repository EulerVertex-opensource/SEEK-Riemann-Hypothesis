---
type: lemma
title: "Lemma Le14 (the functional equation lemma, a special case)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Lemma Le14, p. 237–238"
depends_on: [lemniscate_le4_taylor_coefficients]
tags: [part-iii, lemniscate, illustration]
---

# Lemma Le14 (the functional equation lemma, a special case)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Standing convention of §III.12.5, in force throughout the lemma: $p$ is a prime with $p\equiv3\bmod4$ and $q=p^2$. Transcribed from the source:

*Let $\mathcal O$ be $\mathbb Z_{(p)}$, or the ring $\mathbb Z[i]_{(p)}$ of the numbers $x/y$ with $x\in\mathbb Z[i]$, $y\in\mathbb Z$, $p\nmid y$, where $p\equiv3\bmod4$. Let $\varepsilon\in\{1,-1\}$, and let $l(t)=t+\cdots$ and $\tilde l(t)=t+\cdots$ be power series with coefficients in the fraction field of $\mathcal O$ such that*
$$
l(t)-\frac\varepsilon p\,l(t^q)\in\mathcal O[[t]]\qquad\text{and}\qquad
\tilde l(t)-\frac\varepsilon p\,\tilde l(t^q)\in\mathcal O[[t]]. \tag{III.409}
$$

1.  *If $A,B$ are power series without constant term, in any number of variables, with coefficients in $\mathcal O$ and $A-B\in p\,\mathcal O[[\ldots]]$, then $l(A)-l(B)\in p\,\mathcal O[[\ldots]]$.*

2.  *The series $l^{-1}\circ\tilde l$ has coefficients in $\mathcal O$.*

## Proof

Transcribed from the source:

*Proof.* In both rings every element $x$ satisfies $x^q\equiv x$ modulo $p\mathcal O$: for $\mathbb Z_{(p)}$ by Fermat's theorem, and for $\mathbb Z[i]_{(p)}$ because $\mathbb Z[i]/p\mathbb Z[i]$ is a field with $q$ elements when $p\equiv3\bmod4$, so that its $q-1$ nonzero elements form a group and satisfy $x^{q-1}=1$. (This ring has the $p^2$ elements $a+bi$ with $0\le a,b<p$. The number $-1$ is not a square modulo $p$: from $y^2\equiv-1$ one would get $y^{p-1}\equiv(-1)^{(p-1)/2}=-1$, against Fermat's theorem. So $a^2+b^2\not\equiv0$ modulo $p$ unless $p$ divides $a$ and $b$, and a nonzero class $a+bi$ has the inverse $(a-bi)/(a^2+b^2)$.) So for a polynomial $V$ over $\mathcal O$ we have $V(T)^q\equiv V(T^q)$ modulo $p\,\mathcal O[T]$. Write $l=\sum l_mt^m$ and $\varphi(t)=l(t)-\frac\varepsilon pl(t^q)$.

(a) Comparing coefficients, $l_m=\varphi_m+\frac\varepsilon pl_{m/q}$, where $l_{m/q}=0$ if $q\nmid m$. By induction, $p^el_m\in\mathcal O$ if $q^{e+1}\nmid m$. If $A=B+pC$ then $A^p=B^p+p^2(\ldots)$, and by induction $A^m-B^m\in p^{1+e'}\mathcal O[[\ldots]]$ where $p^{e'}$ is the exact power of $p$ in $m$. If $q^e$ divides $m$ then $e'\ge2e\ge e$. So every term $l_m(A^m-B^m)$ lies in $p\,\mathcal O[[\ldots]]$.

(b) Let $U=l^{-1}\circ\tilde l=T+\sum_{n\ge2}u_nT^n$. Let $n\ge2$, suppose $u_j\in\mathcal O$ for $j<n$, and let $V$ be the polynomial $T+\cdots+u_{n-1}T^{n-1}$. We compute modulo $T^{n+1}$. Since $l(U)=\tilde l$,
$$
\tilde l(T)=\varphi(U(T))+\frac\varepsilon p\,l\big(U(T)^q\big)\equiv\varphi(V(T))+u_nT^n+\frac\varepsilon p\,l\big(V(T)^q\big), \tag{III.410}
$$
 because $U^q-V^q$ is divisible by $T^{n+q-1}$. By (a), $l(V(T)^q)=l(V(T^q))+p\,W$ with $W$ over $\mathcal O$. And $V(T^q)\equiv U(T^q)$ modulo $T^{qn}$, so $l(V(T^q))\equiv l(U(T^q))=\tilde l(T^q)$. Hence
 $$
 u_nT^n\equiv\Big(\tilde l(T)-\frac\varepsilon p\,\tilde l(T^q)\Big)-\varphi(V(T))-\varepsilon W(T)\pmod{T^{n+1}}. \tag{III.411}
 $$
  The right side has coefficients in $\mathcal O$. So $u_n\in\mathcal O$. 
