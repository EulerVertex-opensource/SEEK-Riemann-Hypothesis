---
type: proposition
title: "Norm bound through the chain of kernels"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition 9.3, p. 23"
depends_on: [single_vacuum_kernel_bound, row_length_bound, level_choice_bound, branching_restriction_bound]
uses_definitions: [hypothesis_aloc_seesaw_kernels, main_height, signed_excess, datum_spaces_and_maps, b0_short_form]
tags: [part2_determinant]
---
Suppose $|v(u)|_{\sigma,\mathrm w}^2\le e^{B_0}$ at every source point for fixed $\sigma$. Under the preceding estimates, the single-kernel and class bounds below give

$$
|B_{1,\Psi_1}(v)(y)|_{\sigma,\mathrm w}^2\le
\exp(B_0+H-m\mathcal T_D+2\mathfrak g+U)\qquad(y\in U(Y_m)(\mathbb A_f)). \tag{9.9}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

At a fixed translation and tuple of classes the $i$th kernel multiplies the norm by at most $\exp(x^{50}+J_i/2)$, uniformly in all points. At each intermediate rank, bounding the maximal-level class number and then multiplying by the congruence index gives at most $\exp(x^{29}(1+\log q))$ classes for a level containing principal level $q$. Indeed, each maximal-level class splits into at most $q^{2f(2n_m)^2}$ classes, by reduction of its matrices modulo $G$. For the prescribed levels this bounds the number by $\exp(x^{30})$. There are therefore at most $\exp(mx^{30})$ tuples and the coefficient sum costs at most $\exp(x^{60})$. The triangle inequality and the uniform input bound give an upper bound for the norm before restriction of

$$
\exp\!\left(B_0/2+mx^{30}+x^{60}+mx^{50}
+\tfrac12\sum_{i<m}J_i\right).
$$
Square this expression, apply the branch estimate, and then use (9.7). The logarithm of the bound becomes at most

$$
B_0+H-m\mathcal T_D+2\mathfrak g+U/2+
\bigl[x^{70}+fmh_0\log N+2(mx^{30}+x^{60}+mx^{50})+32faL\bigr].
$$
To bound the bracket, $32faL\le U/4$ since $L^2\ge128$. For the other terms the admissible size bounds, with $\lambda=\log L$, give

$$
f\le e^{11X_*+\lambda/5+C_P},\quad
m\le e^{X_*/2+2},\quad h_0\le e^{40X_*+25},\quad
\log N\le e^{X_*/2+\lambda+32}.
$$
Here $C_P$ bounds the constants of the fixed parameters $(q_0,d)$, $C_P\le\lambda$, $\lambda\le X_*/100$, and $X_*\ge59$. Thus $fmh_0\log N\le e^{52X_*+6\lambda/5+C_P+59}\le x^{54}$. Also $2(mx^{30}+x^{60}+mx^{50})\le6x^{60}\le x^{61}$. Including restriction, their sum is at most $x^{70}+x^{54}+x^{61}\le x^{71}$. Finally $a=xe^L$ and $L\ge10^{12}X_*$ give $x^{71}\le U/4$. The bracket uses at most $U/2$, which together with the row error in (9.7) accounts for the full $U$. (Source note: Single-kernel, branch and composite estimates.) This proves (9.9).
