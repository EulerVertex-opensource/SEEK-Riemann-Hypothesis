---
type: definition
definition_kind: assumption
title: "Assumption ((P1) and (P3): identification of the block periods with the integral-line periods)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §4, end, items (P1)–(P3), p. 129"
depends_on: [size_bound_setup, size_input_s1, cm_field_e]
tags: [part-iii, size, periods, assumption, quoted]
---

# Assumption ((P1) and (P3): identification of the block periods with the integral-line periods)

*Notation* (§III.7 §4 of the source). $k_d=\mathbb Q(\sqrt{-d})$; $\mathfrak D$ is the different of $E/k_d$ and $\mathfrak b$ an integral ideal of $E$ with $\mathfrak D=\mathfrak b\bar{\mathfrak b}$, $\mathfrak a_0=\mathfrak b^{-1}$. $M\subset\mathbb C$ is a number field containing every $\tau(E)$ ($\tau$ a weight place) and a field of definition of the CM elliptic curve of §III.4 (lattice normalised by $g_2^3-27g_3^2=1$); for an embedding $\rho$ of $M$, $A_\rho$ is the area of the period lattice of the conjugate curve. $\mathcal M\subset M^f$ is the $\mathcal O_M$-module spanned by the vectors $(\tau(\alpha))_\tau$, $\alpha\in\mathfrak a_0$, and $\mathfrak l_\tau=\{z\in M:z\mathbf e_\tau\in\mathcal M\}$ is the integral line at $\tau$; $z_\tau$ denotes a generator of $\mathfrak l_\tau$ (when one exists). $\Omega_\tau(v)>0$ are the local squared periods of input (S1), for the archimedean places $v$ of $K$.

Taken from the source, not proved ((P2) is proved in the paper):

- (P1) The period in the block estimate of §III.4 for the kernel conjugated by $\rho$, at the weight place $\tau$, is $A_\rho/(\pi|\rho(z_\tau)|^2)$ for a generator $z_\tau$ of $\mathfrak l_\tau$; that is, for the kernel conjugated by $\rho$ the period entering the block estimate at $\tau$ has logarithm $\log A_\rho-\log\pi-\log|\rho(z_\tau)|^2$ (Lean `logOmAt`, `ExtraTie.om_eq`; the existence of generators over a suitable larger field is the hypothesis `IsDgen`). The source gives an example (computed under GRH with Sage) where no generator exists over $M=E$.
- (P3) The mean over the embeddings $\rho$ of $M$ can be replaced by the mean over the places $v$ of $K$: $M\supseteq K$ and $\log\Omega_\tau(v)$ is an average, with weights of sum $1$, of the numbers $\log(A_\rho/(\pi|\rho(z_\tau)|^2))$ with weights of the same total for every $\rho$ (Lean `kerSide_of_meansS`, `exists_weights`).
