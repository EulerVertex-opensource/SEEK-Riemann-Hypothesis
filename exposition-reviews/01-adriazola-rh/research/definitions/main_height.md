---
type: definition
title: "Definition (common main height of an admissible datum)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 8, eq. (8.1), p. 15"
depends_on: [admissible_datum, signed_excess]
tags: [part2_determinant]
---
For $h\in\mathbb N$ put $j(h)=\log(h!)+h\log(M/\Omega)$,
where $\Omega=2\pi e^{c_K}/\mathrm{rd}_E$. Set $u(t)=t\bmod q_1$ if $t$ is a
unit modulo $q_1$, and $u(t)=1$ otherwise. With $v_+=\max(v,0)$ set

$$
S(y,\tau)=\sum_{1\le\nu\le a}\Lambda(\nu)(1-\chi_d(\nu))
(y/\nu-\kappa(u(-\nu)\tau))_+,
\qquad S_0=a(\log a-\log\bar\kappa+c_1).
$$

Here $c_1=c_{d,1}$ is the modulus-one centering constant in (2.1). Explicitly
$c_1=\Re[(L'/L)(1,\chi_d)-((s-1)\zeta(s))'/((s-1)\zeta(s))|_{s=1}-1]$,
where $(s-1)\zeta(s)$ has its regular value at $1$. Thus $c_1=-c_K-1$.
With the normalization of (2.5), the signed excess
and the common main height are

$$
\mathcal T_D=\sum_{\tau\in\Phi_a}(S(a,\tau)-S_0),\qquad
H=mk\sum_{\tau\in\Phi}\bigl(j(\kappa(\tau))-S(\kappa(\tau),\tau)\bigr). \tag{8.1}
$$

Write $U=faL^3$ and $V=faL^4$. The arguments of $S$ and the sets of places
in these two sums differ. Both determinant estimates use exactly this $H$.
