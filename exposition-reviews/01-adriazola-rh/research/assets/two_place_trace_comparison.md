---
type: proposition
title: "Trace comparison with two local conditions"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix C.2, pp. 72-73"
depends_on: [conjugation_invariant_distribution_on_fibre, cuspidal_component_from_label]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_trace_pretrace_expansion, hypothesis_trace_elliptic_orbital]
tags: [appendix, appendix_c_trace]
---
Under trace inputs (i) and (iii) (and (ii), proved for the split test just constructed in Appendix C.5, Lemma C.1), if the finite test is cuspidal at $w$ and its support at an auxiliary place consists of integral matrices having zero as a simple root of the reduced characteristic polynomial, then $I_s(R)=I_{s'}(R)$ for every characteristic polynomial $R$, and the traces on the two signatures agree. The data of the datum satisfy the required quantitative conditions ($\mu_{5040}\subset E$, $f$ even, $r\ge2$, at every infinite place the $l_i$ are distinct and $\equiv r-1\pmod 2$, and for indices $i,j$ of opposite sign $|l_i-l_j|\ge2(500r^3+10r^5)$ for both signatures; the order $10r^5$ used in (i) is at least $13r^3$).

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Suppose the finite test is cuspidal at $w$ and its support at an auxiliary
place consists of integral matrices having zero as a simple root of the
reduced characteristic polynomial. The latter condition excludes a proper
power $R=Q^h$, $h>1$: a monic $Q$ with $Q^h$ integral has integral
coefficients by integral closedness, and its reduction would give zero
with multiplicity divisible by $h$. Each remaining reducible $R$ in the
support has two coprime nonconstant factors over $E$ obtained by
partitioning its primary factors. They stay coprime over the completion.
The functional on the test defined by $I_s(R)$ is conjugation invariant
by change of variables and supported on this fibre. Hence (ii) kills it.

For irreducible $R$, fix a root $z$ with $|z|\ne1$ at one infinite
place, if there is one. Diagonalize a rational representative $\gamma$
there, take its left eigenrow $v$ for $z$, and put
$h(x)=\log\|vx\|$. Then $h(\gamma x)=h(x)+\ell$ with
$\ell=\log|z|$. The centralizer scales this eigenrow, so differences
of $h$ descend under its action. Write $p$ for the convolution
idempotent kernel at infinity. In the unfolded triple integral for the
orbital integral of $p*p*p$ the three successive increments of $h$ from
$x$ to $\gamma x$ sum to $\ell$. Their integrals agree by cyclic
rotation. The integral of the sum of the first two equals that of the
first alone by collapsing the first two kernels using $p*p=p$.
The second integral is therefore zero. Assumption (i) justifies these
integrations and shows that $\ell I_s(R)=0$ after summing the classes.

In the elliptic case, sum (iii) over all orders of the roots at each
infinite place. For fixed signature the eigenline signs of a given
class occur $|S_{n_+}\times S_{n_-}|$ times at each place.
These multiplicities cancel the same factors in the real orbital formula.
The field has an even number $f$ of infinite places, so the total sign
$(-1)^{fn_+n_-}$ is $1$. Every rearrangement of the signature at all
places has total sign product $1$ for the same reason. Matching with
the all-positive signature in (iii) leaves one common finite sum
$C(R)$, and

$$
I_s(R)=C(R)\prod_{v\mid\infty}\overline{\chi_{l_v,\mathrm{cpt}}(z_v)}
=I_{s'}(R).
$$
Summing over $R$ and cancelling the positive common volume proves the
two-place trace comparison.

The hypotheses on the data here are quantitative. The field contains
$\mu_{5040}$ because $5040\mid18480\cdot3\mid q_1$ in its cyclotomic
construction. The tower exponent is positive, which gives the parity of
$f$. The admissible ranks give $r\ge2$. At every infinite place the
entries $l_i$ are distinct and congruent to $r-1\pmod2$. For indices of
opposite sign one has
$|l_i-l_j|\ge2(500r^3+10r^5)$ for both signatures. This follows from
the gap in the admissible rows: at $Y_0$ use the initial grid gap; at
$W_j$ the two groups of undoubled parameters lie on opposite sides of
the cut $-\mathrm{liftWeight}_j$ with the prescribed half-gap on each
side. The order $10r^5$ used in (i) is at least $13r^3$. The finite
frames, principal level, and parameter are the same in both applications.
