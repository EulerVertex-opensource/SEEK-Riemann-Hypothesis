---
type: proposition
title: "A uniform integer clearing the final path"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix H.3, pp. 111-112"
depends_on: [matrix_indicator_denominator]
uses_definitions: [admissible_datum, hypothesis_c_aux_auxiliary_path]
tags: [appendix, appendix_h_rank_one]
---
The following reduction makes the uniformity in the twist explicit. Let $Q$ be the product of its auxiliary places, $q_Q$ the product of their absolute norms, and $t$ a finite idele generating the grid modulus. At the endpoint write $u=\overline{t\alpha}/(t\alpha)$, where $t$, $q_1\alpha$, $\alpha^{-1}$, and $q_Q M^b/t$ are integral finite adeles. These four integrality conditions are the hypotheses on the grid modulus and its fixed fractional generator used below. With $A_0=M^b q_1$ one has

$$
q_QA_0u=(q_Q M^b/t)\,\overline{tq_1\alpha}\,\alpha^{-1}
\quad\text{and}\quad q_Q A_0u^{-1}=\overline{q_QA_0u}.
$$
Both right sides are integral. Away from $q_Q$, $A_0u$ and $A_0u^{-1}$ are therefore integral at every embedding. In particular, either sign of an integral determinant exponent $l$ costs at most the common denominator $A_0^{m|l|}$ at the block point $\mathrm{diag}(g,u^m)$.

Assume that, in the gauges given by the translated Weyl lattices, each one-edge kernel on the last path carries an integral vector into $d_0^{-1}$ times the integral lattice for every prime away from $q_Q$, with

$$
d_0=(M^b)^{2f(2n_m)^2}(M^b d)^{br^4}.
$$
where $d$ is the original quadratic prime; that the middle branching matrix is integral and equivariant with one-dimensional exponents $l_\tau$ satisfying $|l_\tau|\le br^4+\lceil20b\rceil$; and that the normalized path period expands into a finite sum of these branch pairings with algebraic-integer coefficients (including its class-volume normalization). Then the integer

$$
N_0=(M^bq_1)^{mf(br^4+\lceil20b\rceil)}d_0^{2m}.
$$
is independent of $Q$ and clears the period denominators away from $q_Q$ for all allowed twists on integral inputs, and $\log N_0\le x^{36}b^2$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For integral starting values, induction on the $m$ edges in each half makes each endpoint vector integral after multiplication by $d_0^m$ in its translated lattice. The middle pairing of the translated vectors is integral since its matrix is integral. Returning to the original frames costs only the determinant characters of $u^m$; the formula above clears their product. Bilinearity gives the factor $d_0^{2m}$, and summation preserves integrality. Thus this one $N_0$, independent of $Q$, clears all such periods away from $q_Q$.

On the admissible scales $m\le2\sqrt{x}$, $n_m=k+m(5r+1)\le x^6$, $r\le3x^5$, $q_1,f\le x^{12}$, $d\le\log x$ eventually for fixed parameters, and $\log M\le22L$, $L\le x^{1/100}$. Substitution gives $\log(M^bq_1),\log(M^bd)\le 24b x^{1/100}$ for sufficiently large $x$. It follows that $\log d_0\le x^{26}b^2$ and $mf(br^4+\lceil20b\rceil)\log(M^bq_1)\le x^{35}b^2$, hence $\log N_0\le x^{36}b^2$. This suffices for the $x^{99}b^2$ budget. The normalized endpoint Weyl duality above is unconditional in the indicated Weyl model. Applying the denominator formula to the arithmetic path still requires the one-edge integral estimate, the stated branching transformation and the finite integral expansion. It also leaves the construction of the surjection onto principal forms, the period identity through the turns, and the archimedean period bound to be established.
