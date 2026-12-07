---
type: proposition
title: "Proposition (the mean period of the integral lines equals log Omega_E)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §4, Proposition (the mean period), (III.203)–(III.208), pp. 127–128"
depends_on: [different_is_norm_of_ideal, tower_formula_lemma_a, integral_line_lemma_b_with_setting, line_index_lemma_c, product_formula_lemma_d]
uses_definitions: [cm_field_e, normalized_period_omega_e, reference_mean_square_inputs_i1_i5]
tags: [part-iii, size, periods, conditional]
---

# Proposition (the mean period of the integral lines equals log Omega_E)

Fix $\mathfrak b$ with $\mathfrak D=\mathfrak b\bar{\mathfrak b}$, $\mathfrak a_0=\mathfrak b^{-1}$, a number field $M\subset\mathbb C$ containing every $\tau(E)$ and a field of definition of the CM elliptic curve of §III.4 (lattice normalised by $g_2^3-27g_3^2=1$, areas $A_\rho$). Let $\mathcal M\subset M^f$ be spanned over $\mathcal O_M$ by $(\tau(\alpha))_\tau$, $\alpha\in\mathfrak a_0$, $\mathfrak l_\tau=\{z:z\mathbf e_\tau\in\mathcal M\}$, and for nonzero $z\in\mathfrak l_\tau$

$$
\overline{\log\Omega_\tau}=\frac1{[M:\mathbb Q]}\Big(\sum_\rho\log\frac{A_\rho}{\pi|\rho(z)|^2}+2\log[\mathfrak l_\tau:\mathcal O_Mz]\Big).
$$

This does not depend on $z$, $\tau$ or $M$, and

$$
\overline{\log\Omega_\tau}=\frac1{[M:\mathbb Q]}\sum_\rho\log\frac{A_\rho}{\pi}-\log\frac{\mathrm{rd}_E}{\sqrt d}.
$$

Under (I2), (I3) of §III.4 it equals $\gamma+\log(2\pi/\mathrm{rd}_E)-c_d=\log\Omega_E$.

## Proof

Transcribed from the source:

*Proof of the Proposition.* By Lemmas C and D the terms with $z$ cancel:
$$
2\log[\mathfrak l_\tau:\mathcal O_Mz]-\sum_\rho\log|\rho(z)|^2
=-\frac{2[M:\mathbb Q]}{[E:\mathbb Q]}\log\mathrm N(\bar{\mathfrak b}) . \tag{III.206}
$$
 In particular a unit, or any other change of $z$, does not change (III.204). Since $\mathrm N(\mathfrak b)=\mathrm N(\bar{\mathfrak b})$ and $\mathfrak D=\mathfrak b\bar{\mathfrak b}$, $2\log\mathrm N(\bar{\mathfrak b})=\log\mathrm N(\mathfrak D)$. By Lemma A,
 $$
 \overline{\log\Omega_\tau}=\frac1{[M:\mathbb Q]}\sum_\rho\log\frac{A_\rho}\pi-\frac1{[E:\mathbb Q]}\log\mathrm N(\mathfrak D)
 =\frac1{[M:\mathbb Q]}\sum_\rho\log\frac{A_\rho}\pi-\log\frac{\mathrm{rd}_E}{\sqrt d}. \tag{III.207}
 $$
  The first term does not depend on $M$. Indeed, let $M_0\subseteq M$ be a field that contains the coefficients $g_2,g_3$ of the curve. The number $A_\rho$ depends only on the restriction of $\rho$ to $M_0$, and every embedding of $M_0$ extends to exactly $[M:M_0]$ embeddings of $M$. So the mean over the embeddings of $M$ is the mean over the embeddings of $M_0$, and two fields $M$ are compared through their compositum. This proves the first assertion. By (I2) and (I3) of §III.4 the mean of $\log A_\rho$ is $\log\pi+\gamma+\log(2\pi/\sqrt d)-c_d$. Subtracting, $\overline{\log\Omega_\tau}=\gamma+\log(2\pi/\mathrm{rd}_E)-c_d$, which is $\log\Omega_E$ by its definition in §I.7. 
