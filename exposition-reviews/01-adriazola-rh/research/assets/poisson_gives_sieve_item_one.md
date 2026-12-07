---
type: lemma
title: "The one-sided Poisson step gives the first sieve estimate"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.8, after Lemma F.7, p. 100"
depends_on: [one_sided_poisson_step, dual_frequency_majorant_sum]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_f_open_cell]
---
Taking $r_v=t_{va}$ in Lemma F.7 gives the precise factor $P_a$; with the scale parameter $\lambda_v=2\pi i/v(\omega)$ (inverse modulus $g_v/M$), local absolute Fourier domination by the dual-frequency majorant times $(\sum_pw_i(p))^2$ implies item 1 of the common-entry sieve, for an integrable nonnegative density lower semicontinuous at the sampled points.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Taking $r_v=t_{va}$ gives the precise factor $P_a$. The scale parameter of the preceding frequency estimate is $\lambda_v=2\pi i/v(\omega)$, whose inverse modulus equals $g_v/M$ in the fitted normalization. Thus local absolute Fourier domination by the preceding majorant times $(\sum_p w_i(p))^2$ implies item 1 of the sieve for an integrable nonnegative density lower semicontinuous at the sampled points.

For the application, the density representative must have the stated
lower semicontinuity at the particular lattice samples. Measurability
of the cutoff in §F.2 alone permits changing a value
at a sample without changing any Fourier coefficient.
