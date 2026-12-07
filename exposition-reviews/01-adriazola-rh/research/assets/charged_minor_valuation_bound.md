---
type: lemma
title: "Charged-minor valuation bound"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.2, pp. 59-60"
depends_on: [charged_filling_determinant_cost, multivariate_vacuum_normal_form]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
With the change matrices of the charged-filling lemma, every minor derivative of the normal-form series satisfies

$$
v(D_{i',y}F)+w(i')\ge
\gamma B-v(\pi)\sum_{e\ \mathrm{retained},\tau}K_e(\tau)
-fN^3(1+\log_p\max(B,1)).
$$
Since each $K_e(\tau)\ge0$, the same inequality holds with the sum on the right taken over all $e\in I^\circ$. With $B^\circ=\sum_\tau(t_\tau+b_\tau)$ (the unerased boxes) and $\gamma=v(\pi)\sum_{e\in I^\circ,e>0}p^{-e}$, this weaker right side has the exact expansion

$$
\begin{aligned}\gamma B-v(\pi)\sum_{e\in I^\circ,\tau}K_e(\tau)
&=\gamma(B-B^\circ)-\mathbf1_{p=d}\tfrac12\sum_\tau K_0(\tau)\\
&\quad+v(\pi)\sum_{\substack{e\in I^\circ\\e>0}}\sum_\tau
\left[(t_\tau/p^e-t_{\tau_e}-c_{\tau_e})_+
+(b_\tau/p^e-b_{\tau_e})_+-c_\tau/p^e\right].\end{aligned}
$$
The same estimate holds for every entry of the corresponding Schur row.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (cites [brunsvetter, Proposition 4.1 and Theorem 4.11] for the standard basis theorem):

Introduce variables $s_{\tau h k r}$ for $k<h$ and $r$ an output row.
In the normal form substitute $z_{\tau r a}=\sum_{h,k}p^{w_{\tau h r}}
\beta_{\tau h k a}s_{\tau h k r}$. Every relevant coupling is divisible by $\pi$.
For a nonexempt pair this follows from the row congruences and Frobenius additivity modulo $\pi$. For an exempt pair the charges contribute a factor $p$. Thus $F(\varpi z(s))$ is integral through degree $B$, by $v(s_0\pi)=1/(p-1)$. The product of column determinants in the $s$-variables defines a homogeneous differential operator $Q_B(\partial)$ of degree $B$ with integral coefficients. On a monomial of degree multi-index $\alpha$ its value at zero uses $\prod_i\alpha_i!$. There are at most $fN^3$ variables, so Legendre's formula gives

$$
v\big(Q_B(\partial)F(\varpi z(s))|_{s=0}\big)
\ge \frac{B}{p-1}-fN^3(1+\log_p\max(B,1)).
$$
The chain rule and alternation in the $h$ directions yield the factor $\varpi^B$, one determinant for each column, and $p^{w(i')}$, where $w(i')$ is the sum of charges on the filling $i'$. After division the original minor derivative $D_{i',y}F$ therefore satisfies

$$
v(D_{i',y}F)+w(i')\ge
 \gamma B-v(\pi)\sum_{e\ \mathrm{retained},\tau}K_e(\tau)
       -fN^3(1+\log_p\max(B,1)).
$$

Each cost is nonnegative so one can include all $e\in I^\circ$ on the right. If $B^\circ=\sum_\tau(t_\tau+b_\tau)$ counts the unerased boxes, then
$\gamma=v(\pi)\sum_{e\in I^\circ,e>0}p^{-e}$ by the geometric series.
Termwise $u-\min(u,v)=(u-v)_+$ gives the exact identity

$$
\begin{aligned}
\gamma B-v(\pi)\sum_{e\in I^\circ,\tau}K_e(\tau)
 &=\gamma(B-B^\circ)-\mathbf1_{p=d}\tfrac12\sum_\tau K_0(\tau)\\
 &\quad+v(\pi)\sum_{\substack{e\in I^\circ\\e>0}}\sum_\tau
 \left[(t_\tau/p^e-t_{\tau_e}-c_{\tau_e})_+
 +(b_\tau/p^e-b_{\tau_e})_+-c_\tau/p^e\right].
\end{aligned}
$$

The separate ramified subtraction records the unpowered pairing at $e=0$.
This is the charged-minor bound used in the comparison with the prime sum.

For the Schur entry fix an output filling $i'$ and let $a_i$ be the jets of the entries in that row. Evaluating the product of column minors on $zy$ gives
$D_{i',y}F=\sum_i a_i b_i(y)$ by the action in the standard bitableau basis. Here each $b_i$ is a basis minor product times a common determinant power. The standard basis theorem [brunsvetter, Proposition 4.1 and Theorem 4.11] gives independence of these polynomials over the residue field, and multiplication by the common nonzero determinant polynomial preserves it. If some $a_i\ne0$, divide by a coefficient of maximal norm and reduce. The resulting polynomial is nonzero over the infinite residue field, so some integral $y$ gives $|D_{i',y}F|=\max_i|a_i|$. This proves the same estimate for every entry of this row. The all-zero case is immediate.
