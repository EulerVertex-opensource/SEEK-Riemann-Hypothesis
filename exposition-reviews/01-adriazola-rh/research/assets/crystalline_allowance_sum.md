---
type: lemma
title: "Summing the explicit crystalline-loss allowance"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.4, p. 78"
depends_on: [admissible_data_every_scale]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_d_finite]
---
Write $h=r^8$, $M=p_0p_1$, and let $\Pi$ be the product of the
positive integers in $(b-30h^3,b+30h^3]$, with $b$ identified
with its integer value. The local allowance for crystalline defects is

$$
\lambda_\ell=4\cdot10^6 f(m/k)
\left[bv_\ell(M)+v_\ell\bigl((2b)!\,\Pi^{h^3}\bigr)\right].
$$
Then for every finite prime set $F$,

$$
\begin{aligned}\sum_{\ell\in F}\lambda_\ell\log\ell
&\le 4\cdot10^6 f(m/k)
\bigl[b\log M+2b\log(2b)+60h^6\log(b+30h^3)\bigr]\\
&\le 4\cdot10^6 e^{180} f(m/k)bL .\end{aligned}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For every positive integer $A$ and finite prime set $F$ unique
factorization gives $\sum_{\ell\in F}v_\ell(A)\log\ell\le\log A$.
The interval has at most $60h^3$ members. Therefore

$$
\begin{aligned}
\sum_{\ell\in F}\lambda_\ell\log\ell
 &\le 4\cdot10^6 f(m/k)
   \bigl[b\log M+2b\log(2b)+60h^6\log(b+30h^3)\bigr]\\
 &\le 4\cdot10^6 e^{180} f(m/k)bL .
\end{aligned}
$$

Indeed $p_i\le b^{11}$, $r\le3x^5\le x^6$, and
$b\ge x^{10^{12}}$, so $60h^6\le b$, $30h^3\le b$ and
$\log(2b)\le2L$. The bracket is already at most $28bL$.
This computes the sum of the proposed local allowances. The
comparison of crystalline cocycles with these allowances for the
main summands enters the generator-wise congruence estimate.
