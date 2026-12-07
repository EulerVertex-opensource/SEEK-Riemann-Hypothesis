---
type: lemma
title: "The linear terms of size and count reproduce the main term M"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.7, (II.58)–(II.59), pp. 50–51"
uses_definitions: [normalized_period_omega_e, weighted_prime_sum_and_main_term]
tags: [part-ii, size, main-term]
---

# The linear terms of size and count reproduce the main term M

Suppose, at a fixed translate $u$, the size and count bounds (II.58) hold:

$$
h_B\le\sum_{t\in T}\sum_{j=1}^ma_t(\log a_t-1-\log\Omega_E)-\sum_{t\in T}a_t\log\mathcal T+E_{\rm size},\qquad
\log\mathcal T\ge\sum_{j=1}^m\big(\langle\log w_{u,j}\rangle+\log v-\log\pi\big)+m\ell_g-E_{\rm cnt},
$$

with $v=\mathrm{rd}_E/2$, $\ell_g=\log(g_0g_1)$ and $h_B=\mu_{\rm CC}+h-F_0$. Then $h_B+m\ell_g\sum_ta_t\le\sum_{t,j}M_{u,t,j}+E_{\rm size}+E_{\rm cnt}\sum_ta_t$; the coefficient of $a_t$ at step $j$ is

$$
\log a_t-1-\log\Omega_E-\langle\log w_{u,j}\rangle-\log v+\log\pi=\log a_t-1-\gamma+c_{\chi_d}-\langle\log w_{u,j}\rangle .
$$

## Proof

Transcribed from the source (the passage that gives the argument):

Write $\mathcal T$ for the positive auxiliary level attached to one choice of lattice data. It is different from the set $T$ of derivative labels. Let $\ell_g=\log(g_0g_1)$ for the two auxiliary level primes $g_0,g_1$. The size and count bounds \[7, 19\] have the following form at a fixed translate, with $\Omega_E$ and $v=\mathrm{rd}_E/2$ as in (II.54). Here $h_B$ stands for the combination $\mu_{\rm CC}+h-F_0$ of three quantities defined after the display, and $E_{\rm size},E_{\rm cnt}$ are the respective error allowances:
$$
\begin{aligned}
h_B &\le \sum_{t\in T}\sum_{j=1}^m a_t(\log a_t-1-\log\Omega_E)
-\sum_{t\in T}a_t\log\mathcal T+E_{\rm size},\\
\log\mathcal T &\ge
\sum_{j=1}^m\big(\langle\log w_{u,j}\rangle+\log v-\log\pi\big)
+m\ell_g-E_{\rm cnt}.
\end{aligned}
$$
 *(equations (II.58))* The three quantities in $h_B=\mu_{\rm CC}+h-F_0$ are these. First, $h$ is an upper bound for the height of the pairing map, the average over the archimedean places of the logarithm of the squared operator norm (section 6.5). Second, $\mu_{\rm CC}$ is the mean slope of the common lattice in which all the pairing maps take their values. Third, $F_0$ is the part of the local divisibility that comes from the places other than those of the top weights.

Neither offset survives. The term $F_0$ also appears, with the opposite sign, in the slope of the source lattice after gluing (section 6.8), and the two cancel. The term $\mu_{\rm CC}$ is the slope of the target in the inequality of section 6.10, where it appears on both sides. So one may read (II.58) as a bound for the height $h$ alone, as in Part I. An earlier formulation \[18\] writes the same pair of inequalities for a single quantity.

The local divisibility comparison bounds the prime sum by $h_B+m\ell_g\sum_t a_t$ plus losses; the second term is a level correction. Insert the *lower* bound for $\log\mathcal T$ in the first line of (II.58). Since each $a_t$ is positive, this gives an upper bound. The terms $m\ell_g\sum_t a_t$ cancel, and the coefficient of $a_t$ at step $j$ is
$$
\begin{aligned}
&\log a_t-1-\log\Omega_E-\langle\log w_{u,j}\rangle-\log v+\log\pi\\
&\hspace{10mm}=\log a_t-1-\gamma+c_{\chi_d}-\langle\log w_{u,j}\rangle .
\end{aligned}
$$
 *(equations (II.59))* The equality is (II.54). Thus the sum of the surviving terms is exactly $\sum_{t,j}M_{u,t,j}$. The two errors in this substitution are $E_{\rm size}+E_{\rm cnt}\sum_t a_t$. Other local and lattice losses must still be added to them. The main term $M$ needs all three: Stirling's formula ($\log a-1$), the period (II.54) ($-\gamma+c_{\chi_d}$), and the count ($-\langle\log w\rangle$).
