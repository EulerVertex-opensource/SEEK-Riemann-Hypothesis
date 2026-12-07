---
type: proposition
title: "Input (S4) follows from the mean-period proposition and (P1)–(P3)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §4, 'What the Proposition proves, and what it does not', p. 129"
depends_on: [mean_period_proposition, different_is_norm_of_ideal]
uses_definitions: [size_input_s4, period_identification_p1_p3, reference_mean_square_inputs_i1_i5]
tags: [part-iii, size, periods, conditional]
---

# Input (S4) follows from the mean-period proposition and (P1)–(P3)

Under (I2), (I3), (P1), (P2), (P3), the input (S4) holds: $\langle\log\Omega_\tau\rangle=\log\Omega_E$ for every weight place $\tau$.

## Proof

Transcribed from the source (the passage that gives the argument):

*What the Proposition proves, and what it does not.* It proves that the number (III.204), which is defined by the ideal $\mathfrak a_0$ and the areas $A_\rho$, equals $\log\Omega_E$, under (I2), (I3) and the fact about $E$. Input (S4) is a different statement. It concerns the numbers $\Omega_\tau(v)$ of (S1), averaged over the archimedean places $v$ of $K$. To deduce (S4) from the Proposition one needs three further statements. (P1) and (P3) are assumed, from the source, and not proved here. (P2) was proved above:

1.  the period that occurs in the block estimate of §III.4 for the kernel conjugated by $\rho$, at the weight place $\tau$, is $A_\rho/(\pi|\rho(z_\tau)|^2)$ for a generator $z_\tau$ of $\mathfrak l_\tau$ (Lean: `logOmAt`, `ExtraTie.om_eq`). Generators need not exist over a given $M$. An example: $M=E$, $q=3$, $d=23$, $N=4$, $8$ or $16$ (the class number of $E$ is $3$, $6$, $60$). There the ideal $\tau(\bar{\mathfrak b})\mathcal O_E$ of Lemma B is not principal for any of the choices of $\mathfrak b$ coprime to $\bar{\mathfrak b}$. This was computed with Sage 10.9, with class groups computed in its mode `proof=False`; so the example is correct under GRH and was not checked without it. Nothing in this section depends on the example. It depends on the choice of $\mathfrak b$: for $N=8$ two of the eight integral $\mathfrak b$, which are not coprime to their conjugates, give a principal line. The existence of generators over a suitable larger field is the hypothesis `IsDgen` of `mean_logMet_eq`;

2.  every prime of $E$ that divides $\mathfrak D$ lies over $2$ or over $q$ (Lean: `diffSupport`). This is the first step of the fact about $E$ above; it is proved there for the field $E$ of the paper. With it the ideal $\mathfrak b$ exists;

3.  the mean over the embeddings $\rho$ of $M$ can be replaced by the mean over the places $v$ of $K$: the source takes $M\supseteq K$ and for $\log\Omega_\tau(v)$ an average, with weights of sum $1$, of the numbers $\log\big(A_\rho/(\pi|\rho(z_\tau)|^2)\big)$, the weights having the same total for every $\rho$ (Lean: `kerSide_of_meansS`, `exists_weights`).
