---
type: lemma
title: "Mean square of theta sums over quadratic symbols"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 6.2, eqs. (6.1)-(6.2), p. 12"
depends_on: []
uses_definitions: [theta_detection_integral, jacobi_symbol_family]
tags: [part1_analytic]
---
Fix $\delta>0$. For either parity $j$, any $|\alpha(n)|\le1$, and $u\ge1/T$,

$$
\sum_{1\le v\le T^2}|\theta_{j,\alpha b_v}(u)|^2 \ll_{\delta} T^2u^{-2\delta}. \tag{6.1}
$$
Consequently, writing $J_j(c,T)$ for the integral defining $J$ with coefficients $c$ and parity $j$,

$$
\sum_{1\le v\le T^2}J_j(\alpha b_v,T)\ll_\delta T^{2+\delta}. \tag{6.2}
$$
## Proof

Gaussian decay permits termwise expansion at fixed $u$. For a pair
$n,m$ the character sum is $\sum_{v\le T^2}b_v(nm)$. When $(nm)^\circ$
is square, its modulus is at most $T^2$. Using $|w_j(y)|\ll_A y^{-A}$
with $A=1/2+\delta$ bounds the pair's contribution by
$O_\delta(T^2u^{-2\delta}(nm)^{-1/2-\delta})$. Write
$n=2^h t k^2$ and $m=2^i t l^2$, with $t$ odd squarefree and $k,l$ odd.
Summation in $h,i$ gives geometric series. The exponents of $t,k,l$
are all $-1-2\delta$, so the remaining sums converge.

When $(nm)^\circ$ is nonsquare, $b_v(nm)$ is a fixed sign times a
nonprincipal character of $v$ modulo $(nm)^\circ$. P\'olya--Vinogradov
[MV, Theorem 9.18] gives an interval sum
$\ll ((nm)^\circ)^{1/2}(1+\log((nm)^\circ))\ll_\delta(nm)^{1/2+\delta/2}$.
Taking $A=3/2+\delta$ gives
$O_\delta(u^{-2-2\delta}(nm)^{-1-\delta/2})$ per pair. Summing in
$n,m$ and using $u^{-2}\le T^2$ proves (6.1).

Write $J_j(c,T)$ for the integral defining $J$ with coefficients $c$
and parity $j$. Cauchy--Schwarz in $v$ applied to
(6.1) bounds the sum of absolute values by
$O_\delta(T^2u^{-\delta})$ for both $\alpha$ and $\mu\alpha$.
Integration gives

$$
\sum_{v\le T^2,\ v\ge1} J_j(\alpha b_v,T)
\ll_\delta T^2\int_{1/T}^\infty u^{-\delta-1}\,du
\ll_\delta T^{2+\delta}. \tag{6.2}
$$
