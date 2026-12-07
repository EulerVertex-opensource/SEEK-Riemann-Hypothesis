---
type: proposition
title: "Proposition Le10 (the formal group of the lemniscate)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le10, p. 234–235"
depends_on: [lemniscate_le2_properties_of_sl, lemniscate_le4_taylor_coefficients, lemniscate_le5_euler_addition_theorem]
uses_definitions: [formal_group_def, lemniscate_sine_def]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le10 (the formal group of the lemniscate)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*The series*
$$
F(X,Y)=\frac{X\sqrt{1-Y^4}+Y\sqrt{1-X^4}}{1+X^2Y^2},\qquad \sqrt{1-X^4}=\sum_{k\ge0}\binom{1/2}{k}(-X^4)^k, \tag{III.399}
$$
 *is a formal group law over $\mathbb Z[\frac12]$. Its logarithm is $\mathrm{arcsl}$ and its exponential is $\mathrm{sl}$: $\ \mathrm{sl}(u+u')=F(\mathrm{sl}\,u,\mathrm{sl}\,u')$. Moreover $F(iX,iY)=iF(X,Y)$ and $F(X,Y)=(X+Y)\,V(X,Y)$ with $V\in\mathbb Z[\frac12][[X,Y]]$, $V(0,0)=1$.*

## Proof

Transcribed from the source:

*Proof.* $\binom{1/2}{k}=(-1)^{k-1}\binom{2k}{k}/(4^k(2k-1))$ lies in $\mathbb Z[\frac12]$, because $\binom{2k}{k}/(2k-1)=2\binom{2k-1}{k}/(2k-1)=2\binom{2k-2}{k-1}/k$ is twice a Catalan number. As power series in $u$, $\mathrm{sl}'=\sqrt{1-\mathrm{sl}^4}$ with the series (III.399), since both sides have square $1-\mathrm{sl}^4$ and constant term $1$. So (III.376) reads $\mathrm{sl}(u+u')=F(\mathrm{sl}\,u,\mathrm{sl}\,u')$; put $u=\mathrm{arcsl}\,X$, $u'=\mathrm{arcsl}\,Y$. The rule $F(iX,iY)=iF(X,Y)$ is visible in (III.399). Since $F(X,-X)=0$, the series $F(X,Y'-X)$ has no term free of $Y'$; dividing it by $Y'$ and substituting back $Y'=X+Y$ gives $V$. 
