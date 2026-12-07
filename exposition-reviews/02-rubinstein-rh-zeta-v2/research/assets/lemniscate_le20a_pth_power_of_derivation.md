---
type: proposition
title: "Proposition Le20a (the $p$-th power of the derivation)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le20a, p. 243–244"
depends_on: [lemniscate_le18_divisibility_at_inert_primes, lemniscate_le20, lemniscate_le4_taylor_coefficients]
uses_definitions: [lemniscate_taylor_coefficients_a_n]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le20a (the $p$-th power of the derivation)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $R=\mathbb Z[X,Y]/(Y^2-1+X^4)$, with the derivation $D$ given by $DX=Y$, $DY=-2X^3$. For every odd prime $p$ and every $f\in R$,
$$
D^pf\equiv A_p\,Df\pmod{pR}. \tag{III.424}
$$
 Consequently:*

1.  *$A_{n+p-1}\equiv A_p\,A_n\pmod p$ for every $n\ge1$.*

2.  *If $p\equiv3\bmod4$ then $D^pR\subset pR$, and $p^{\lfloor n/p\rfloor}$ divides $A_n$ for every $n\ge1$.*

3.  *If $p\equiv1\bmod4$ then $p$ divides some $A_n$ with $n\equiv1\bmod4$ if and only if it divides one of $A_1,A_5,\ldots,A_{p-4}$. In particular $A_{4k+1}\equiv3^k\pmod5$ for every $k\ge0$, and none of $5$, $13$, $17$, $29$ divides an $A_n$ with $n\equiv1\bmod4$.*

## Proof

Transcribed from the source:

*Proof.* The rule is well defined on $R$: it is a derivation of $\mathbb Z[X,Y]$, and $D(Y^2-1+X^4)=2Y\cdot(-2X^3)+4X^3Y=0$. Since $\mathrm{sl}'^2=1-\mathrm{sl}^4$ and $\mathrm{sl}''=-2\,\mathrm{sl}^3$, the map $X\mapsto\mathrm{sl}$, $Y\mapsto\mathrm{sl}'$ carries $D$ to $d/du$. So $\mathrm{sl}^{(n)}=(D^nX)(\mathrm{sl},\mathrm{sl}')$, and $A_n$ is the value of $D^nX$ at $X=0$, $Y=1$; this evaluation is a ring homomorphism $R\to\mathbb Z$.

Let $\bar R=R/pR=\mathbb F_p[X,Y]/(Y^2-1+X^4)$. Every element of $\bar R$ is $P+P_1Y$ with unique polynomials $P,P_1\in\mathbb F_p[X]$. The ring $\bar R$ has no zero divisors, because $1-X^4$ is not a square in $\mathbb F_p[X]$: it has no repeated root, its derivative $-4X^3$ vanishing only at $0$. We prove (III.424) in four steps.

*Step 1: $D^p$ is a derivation of $\bar R$.* By Leibniz's rule $D^p(fg)=\sum_{i=0}^p\binom piD^if\cdot D^{p-i}g$, and $p$ divides $\binom pi$ for $0<i<p$.

*Step 2: $D^pX=QY$ with a polynomial $Q\in\mathbb F_p[X]$ of degree at most $p-1$.* For a polynomial $P$ in $X$ we have $DP=P'Y$ and
$$
D^2P=P''Y^2+P'\cdot(-2X^3)=(1-X^4)P''-2X^3P'. \tag{III.425}
$$
 So $D^2$ maps polynomials in $X$ of degree at most $k$ to polynomials in $X$ of degree at most $k+2$. Since $p-1$ is even, $P=D^{p-1}X$ is a polynomial in $X$ of degree at most $p$, and $D^pX=P'Y$. Put $Q=P'$.

*Step 3: $D^p=Q\,D$ on $\bar R$.* Both sides are derivations, and they agree on $X$. For any derivation $\delta$ of $\bar R$, applying $\delta$ to $Y^2=1-X^4$ gives $2Y\,\delta(Y)=-4X^3\,\delta(X)$. So $2Y\,(D^pY-Q\,DY)=-4X^3\,(D^pX-Q\,DX)=0$, and since $2Y\ne0$ and $\bar R$ has no zero divisors, the two derivations agree on $Y$ also. A derivation is determined by its values on $X$ and $Y$.

*Step 4: $Q$ is the constant $A_p$.* The maps $D$ and $D^p=Q\,D$ commute. Now $D(Q\,DX)=D(QY)=Q'Y^2-2X^3Q$ and $Q\,D(DX)=Q\,DY=-2X^3Q$. So $Q'\,(1-X^4)=0$, hence $Q'=0$. A polynomial over $\mathbb F_p$ with zero derivative is a polynomial in $X^p$; as $Q$ has degree less than $p$, it is a constant. The value of $D^pX=QY$ at $X=0$, $Y=1$ is $A_p$ modulo $p$. This proves (III.424).

(i) Apply (III.424) to $f=D^{n-1}X$ and evaluate at $(0,1)$. (ii) By Lemma Le4, $A_p=0$ when $p\not\equiv1\bmod4$, so $D^pR\subset pR$. Since $D$ is additive, $D^{kp}R\subset p^kR$ for every $k\ge0$, and with $k=\lfloor n/p\rfloor$ the element $D^nX=D^{n-kp}(D^{kp}X)$ lies in $p^kR$; evaluate. (iii) By Proposition Le20 (ii), $A_p$ is prime to $p$. Every $n\equiv1\bmod4$ is $n_0+j(p-1)$ with $n_0\in\{1,5,\ldots,p-4\}$ and $j\ge0$, because $p-1$ is divisible by $4$; and $A_n\equiv A_p^{\,j}A_{n_0}$ by (i). For $p=5$: $n_0=1$, $A_1=1$ and $A_5=-12\equiv3$. The residues of $A_1,A_5,\ldots,A_{p-4}$ are $(1,1,8)$ modulo $13$, $(1,5,15,14)$ modulo $17$ and $(1,17,8,13,6,20,28)$ modulo $29$; none is zero.[^22] 
