---
type: proposition
title: "Polynomial existence for twisted Selmer data, given allowable primes and the terminal estimate"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.1, p. 104"
depends_on: [simultaneous_selmer_descent, releasing_local_conditions, group_ring_stickelberger_witness, terminal_selmer_length_bound, allowable_prime_existence]
uses_definitions: [hypothesis_selmer_polynomial_existence, terminal_selmer_datum]
tags: [appendix, appendix_g_selmer]
---
Suppose the Selmer data satisfy the hypotheses of a [terminal Selmer datum](../definitions/terminal_selmer_datum.md) (rank bound for the local modules $Z_v$, $\rho(G)$ spanning $M_n(O)$, a scalar inertia element with $\xi^2-1$ a unit), the local specifications of [Releasing the local conditions along a line](releasing_local_conditions.md) (norms $\equiv1\bmod\ell^N$, $\rho(\phi_w)$ and $\rho(\phi_w^{-c})$ trivial modulo $\ell^M$ at nonzero slopes), and that the Stickelberger data satisfy the hypotheses of [The group-ring polynomial of a Stickelberger system](group_ring_stickelberger_witness.md) (one-prime norm relation with Euler factors, integral coefficients, $\vartheta$ integral and unit valued with $\vartheta(g_0)\ne1$, $\beta'<\infty$, $v(\vartheta(\phi_{w_0})-\vartheta(g_0))\ge M'$). Given moreover allowable prime data for every $N$ and the [terminal Selmer length estimate](./terminal_selmer_length_bound.md), one constant $s_0\ge2|J|\max(1,\max_in_i,\max r)$ controls the number of variables and all witness losses, uniformly in $N$; under these local hypotheses this yields the polynomial existence statement of Appendix D.2 for the abstract Selmer and Stickelberger data. (The source does not claim the full Appendix D.2 statement for the actual critical pairs.)

*The source: the construction of the Galois representations and the identification of the actual critical-value ratios with group-ring elements satisfying the norm relation remain separate arithmetic obligations.*

## Proof

Thus, given allowable prime data and the [terminal Selmer length estimate](./terminal_selmer_length_bound.md),
one constant $s_0\geq2|J|\max(1,\max_i n_i,\max r)$ controls the number
of variables and all witness losses. Proposition G.2
makes its choice uniform in $N$ when those prime data exist for every $N$.
One may enlarge $N$ after fixing $u$ to satisfy both torsion thresholds.
The individual witnesses may differ. The common roots-of-unity specialization
in the preceding argument applies to the polynomials so obtained.
The construction of the Galois representations and the identification of the
actual critical-value ratios with group-ring elements satisfying the displayed
norm relation remain separate arithmetic obligations.
