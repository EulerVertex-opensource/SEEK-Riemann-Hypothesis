---
type: lemma
title: "Lemma 4 of III.5 (from the differences to beta; exceptional monomials)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §3, Lemma 4, (III.89), p. 89"
depends_on: [difference_series_weight]
uses_definitions: [hypothesis_b_integrality]
tags: [part-iii, divisibility, conditional]
---

# Lemma 4 of III.5 (from the differences to beta; exceptional monomials)

Assume (B). Call a monomial *exceptional* if it is $X_s^{\ell^\alpha}X_{s'}^{\ell^{\alpha'}}$ with $s$ even, $s'$ odd, $(\alpha,\alpha')\ne(0,0)$ and $s+\alpha=s'+\alpha'$ in $\mathbb Z/d$. Then every coefficient $c_n$ of $\beta$ satisfies

$$
v(c_n)\ge\frac1{\ell-1}-|n|\rho-\mathrm{ex}(n),\qquad\mathrm{ex}(n)=1\text{ if }X^n\text{ is exceptional, }0\text{ otherwise}.
$$

## Proof

Transcribed from the source:

*Proof.* Write $X^n=X_{\rm ev}^{\,u}X_{\rm od}^{\,u'}$ with multi-indices $u,u'$ on the even and the odd sites. By (III.87), the coefficient of $x_{\rm ev}^{\,j}\,y_{\rm ev}^{\,u-j}\,x_{\rm od}^{\,u'}$ in $\Delta_1\beta$ is $c_n\prod_s\binom{u_s}{j_s}$, for every $j$ with $0\le j\le u$, $j\ne0$, $j\ne u$. By Lemma 3, $v(c_n)\ge\frac1{\ell-1}-|n|\rho-\mu(u)$, where $\mu(u)$ is the least valuation of such a product of binomial coefficients; this holds if $|u|\ge2$. If $u$ involves two sites, take $j$ equal to $u$ at one site and $0$ elsewhere: $\mu(u)=0$. Let $u$ be supported at one site, with $u_s$ not a power of $\ell$. If $u_s$ has at least two nonzero digits in base $\ell$, let $j$ be its leading digit times the corresponding power of $\ell$; if $u_s$ is $\ell^k$ times one digit between $2$ and $\ell-1$, let $j=\ell^k$. By Lucas's congruence $\binom{u_s}{j}$ is prime to $\ell$, so $\mu(u)=0$. If $u_s=\ell^\alpha$ with $\alpha\ge1$ then $\mu(u)=1$, attained at $j=\ell^{\alpha-1}$. The same holds for $u'$ and $\Delta_2\beta$. By (B3), $|u|\ge2$ or $|u'|\ge2$. So $\mathrm{ex}(n)=0$ unless $u$ and $u'$ are each a power of $\ell$ at one site, not both equal to $1$. In that case $X^n=X_s^{\ell^\alpha}X_{s'}^{\ell^{\alpha'}}$, and if $c_n\ne0$ then (B2) gives $\ell^{s+\alpha}\equiv\ell^{s'+\alpha'}$ modulo $\ell^d-1$, that is $s+\alpha=s'+\alpha'$ in $\mathbb Z/d$. 
