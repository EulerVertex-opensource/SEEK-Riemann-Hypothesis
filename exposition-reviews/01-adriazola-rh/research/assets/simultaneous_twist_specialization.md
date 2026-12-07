---
type: proposition
title: "Simultaneous specialization of the regular twist"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.2, p. 77"
depends_on: [specialization_for_all_powers]
uses_definitions: [admissible_datum, hypothesis_selmer_polynomial_existence, hypothesis_c_r_arithmetic_twists]
tags: [appendix, appendix_d_finite]
---
Assume the polynomial existence statement for the twisted Selmer data. For every $0<\epsilon<1$ there is an auxiliary set $Q$ and an anticyclotomic character $\psi$ of $\ell$-power order such that, for every power $1\le j\le m$, every specialized evaluation at $\psi^j$ has valuation $\le\beta_i+\epsilon<\beta_i+1$, and the inertial values of $\psi^j$ at the auxiliary places are nontrivial with total valuation of their differences from one at most $\epsilon/2$.

*The source adds that the application to lifts further requires the asserted Galois representations, local conditions and identification of the critical ratios with the Stickelberger systems.*

## Proof

To deduce the general twisting assertion, it suffices to take
$0<\epsilon<1$, decreasing the prescribed tolerance if necessary.
Choose $s_0u\le\epsilon/2$, then $h_0$ for precision
$\epsilon/2$, powers $1,\ldots,m$ and bounds $\beta_i+1$.
Only now choose $N\ge h_0$ and the corresponding $Q$ and
polynomials. Every specialized evaluation at $\psi^j$ has valuation
$\le\beta_i+\epsilon<\beta_i+1$. At $a$, all characters but
$\lambda_a$ are unramified and a generator of tame inertia has
$\lambda_a$-value prime to $\ell$, so its image under $\psi^j$
has the order of $\zeta_a^j$. The conjugate prime has the same
order by anticyclotomicity. Thus the sum of the valuations of these
inertial values minus one is at most $2|Q|u\le\epsilon/2$.
This proves the required simultaneous specialization, conditional on
the polynomial existence statement. The application to lifts further
requires the asserted Galois representations, local conditions and identification of the critical ratios with the Stickelberger systems.
