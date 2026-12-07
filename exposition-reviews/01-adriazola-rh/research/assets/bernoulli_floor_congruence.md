---
type: lemma
title: "A common integer from Bernoulli polynomials"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.5, \"A common integer from Bernoulli polynomials\", pp. 79-80"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_d_finite]
---
Write $C=q_1d$, $Y=C+t+3$ and $G_F=\operatorname{Gal}(\overline{\mathbb Q}/F)$.
Let $\chi_\ell$ be the cyclotomic character and $c$ a fixed complex conjugation.
For a finite extension of $\mathbb Q_\ell$ with integer ring $\mathcal O$ put
$A_n=\mathcal O/\ell^n\mathcal O$.
We use the integral valuation $v_{\mathcal O}$ with $v_{\mathcal O}(\pi)=1$.
The module $Z_e(E,n)$ consists of continuous cocycles for $A_n(-e)$
which vanish on inertia away from $\ell$. For $e>0$ they satisfy
$z(cgc^{-1})=-z(g)$ and vanish on the kernel of $\chi_\ell$ in every
decomposition group above $\ell$. For $e=0$ they vanish on inertia
above $\ell$ as well and there is no parity requirement. These are
cocycles before quotienting by coboundaries. We establish the uniform bound in Appendix D using ordinary
cyclotomic class groups at small primes and the refined Coates--Sinnott
theorem at large primes.

For $1\le e<t$ write $r=e+1$, $H=(\mathbb Z/C\mathbb Z)^\times$, $D_r=(r+2)!(r+1)$, and $b(a)=D_rC^rB_r(a/C)$ for $0\le a<C$, where $B_j(X)$ is the Bernoulli polynomial with $B_1(0)=-1/2$. Define $g(a)=2b(a)+(-1)^e\mathbf 1_{a=1}+\mathbf 1_{a=-1}$ for $a\in H$ and $T=(g(v/w))_{w,v\in H}$ (least nonnegative representatives); its eigenvalue on a character $\psi$ of $H$ is $\lambda_\psi=2\sum_{a\in H}\psi(a)b(a)+(-1)^e+\psi(-1)$. Set

$$
X_e=|\det T|\prod_{u\in\{C+1,\,2C+1\}}
(u^e-1)(u^{e+1}-1).
$$
Then $1\le X_e\le2^{Y^6}$, and for every character $\psi$ of $H$ with $\psi(-1)=-(-1)^e$ there is $v$ in the ring of character values with $X_e=v\lambda_\psi$ such that, for every $u\equiv1\bmod C$ and every $m\ge1$ coprime to $u$, in the ring of character values,

$$
(u^{e+1}-1) X_e\equiv
2w\sum_{a=0}^{Cm-1}\Big\lfloor\frac{ua}{Cm}\Big\rfloor a^e\psi(a)
\pmod m,\qquad w=vD_r r C u^e ;
$$
the multiplier $w$ is independent of $m$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For $1\le e<t$ write $r=e+1$, $H=(\mathbb Z/C\mathbb Z)^\times$,
$D_r=(r+2)!(r+1)$, and put

$$
b(a)=D_r C^r B_r(a/C),\qquad 0\le a<C.
$$
Here $B_j(X)$ is the Bernoulli polynomial with $B_1(0)=-1/2$.
The polynomial $P(X)=(r+2)!C^{r+1} B_{r+1}(X/C)$ has integral
coefficients. Indeed $(j+1)!B_j(0)$ is integral by induction in the
Bernoulli recursion $(j+1)B_j(0)=-\sum_{i<j}{j+1\choose i}B_i(0)$ for $j\ge1$.
Also $P'(a)=b(a)$ and $P(X+C)-P(X)=D_r C X^r$. Telescoping and using
the integral Taylor expansion modulo $(Cm)^2$ give, for each $m\ge1$,

$$
D_r\sum_{i=0}^{m-1}(a+iC)^r\equiv m b(a)\pmod{m^2}.
$$
For $u\equiv1\bmod C$ prime to $m$, multiplication by $u$ permutes residues
modulo $Cm$ and preserves every character $\psi$ modulo $C$. Replacing
$ua$ by $ua-Cm\lfloor ua/(Cm)\rfloor$ in this permutation, expanding the
$r$th power modulo $(Cm)^2$, multiplying by $D_r$ and using the last
congruence residue class by residue class gives

$$
(u^r-1)\sum_{a\bmod C}\psi(a)b(a)
\equiv D_r r C u^{r-1}
\sum_{a=0}^{Cm-1}\Big\lfloor\frac{ua}{Cm}\Big\rfloor a^{r-1}\psi(a)
\pmod m .
$$
The division by $m$ here takes place after a congruence modulo $m^2$
in the ring of character values.

Define $g(a)=2b(a)+(-1)^e{\bf1}_{a=1}+{\bf1}_{a=-1}$ for $a\in H$
and $T=(g(v/w))_{w,v\in H}$, using least nonnegative representatives.
Its eigenvalue on a character $\psi$ is
$\lambda_\psi=2\sum_{a\in H}\psi(a)b(a)+(-1)^e+\psi(-1)$.
The identity $\zeta(1-r,x)=-B_r(x)/r$ expresses the sum as
$-D_r C r L(-e,\psi)$. This value vanishes exactly for
$\psi(-1)=(-1)^e$. Indeed the functional equation for the primitive
inducing character reduces nonvanishing in the other parity to the
Euler product at $1+e>1$, and the extra Euler factors at $-e$ are nonzero.
Thus $\det T\ne0$. The adjugate identity evaluated at the identity
entry of the character vector shows $\lambda_\psi\mid\det T$ in the
ring of character values, including at primes dividing $|H|$.

Set

$$
X_e=|\det T|\prod_{u\in\{C+1,\,2C+1\}}(u^e-1)(u^{e+1}-1).
$$

The two choices of $u$ are coprime; hence at each prime $\ell$ there
is a choice prime to $\ell$ for which both factors jointly divide $X_e$.
If $\psi(-1)=-(-1)^e$, choose $v$ with $X_e=v\lambda_\psi$.
For every $u\equiv1\bmod C$ and every $m\ge1$ coprime to $u$, the resulting congruence is

$$
(u^{e+1}-1) X_e\equiv
 2w\sum_{a=0}^{Cm-1}\Big\lfloor\frac{ua}{Cm}\Big\rfloor a^e\psi(a)
 \pmod m,\qquad w=vD_r r C u^e .
$$
The multiplier $w$ is independent of $m$.

Here $1\le X_e\le 2^{Y^6}$. In fact the Fourier series of $B_r$ for
$r\ge2$ gives $|B_r(x)|\le 2r!\zeta(r)/(2\pi)^r\le r!$ on $[0,1]$.
As $r+2\le Y$ and $C\le Y$, the entries of $T$ have modulus at most
$4Y^{3Y+1}$. The Leibniz formula bounds its determinant by
$Y^Y(4Y^{3Y+1})^Y$; the four extra factors contribute at most
$(2Y+1)^{4r}$. Their product has binary logarithm below $Y^6$
for $Y\ge 8$, as holds here.
