---
type: proposition
title: "Existence of a regular family of twists"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.2, pp. 42-44"
depends_on: [uniform_odd_cocycle_integer, theorem_c_scale_checks, simultaneous_twist_specialization, rank_one_central_average, denominator_budget_closure, critical_ratio_allowance]
uses_definitions: [admissible_datum, datum_spaces_and_maps, regular_twist_family, hypothesis_c_r_arithmetic_twists, height_predicate]
tags: [part2_determinant, section11_lower_determinant]
---
Assume hypothesis R. Let $t=5r$, let $G_0$ be the product of the orders of $\mathrm{GL}_{rt}(k_w)$ over the chosen places $w$ above $p_0,p_1$, let $N_0$ be the number of $U(1)$ classes at the chosen level, and put

$$
u_\ell=(4f+3)r v_\ell(G_0)+2^{-\ell}.
$$
Let $\mathrm{clearingBound}(D,\ell)$ be the sum of the local defect, $(1+2\delta)u_\ell$, the denominator error, and $v_\ell(G_0)$. Then for every finite set $F$ of primes and each local identification $\iota$ above $\ell\in F$ there is an $m$-fold twist $\eta_\iota$ whose first $m$ powers have auxiliary modulus away from $\ell$, short divisible Selmer groups and inverse-ratio norms at most $\ell^{u_\ell}$, and which satisfies the three regularity conditions with the local budget

$$
\beta_{j,\ell}=\bigl(\mathrm{clearingBound}(D,\ell)
+v_\ell(N_0)\bigr)\log\ell ,
$$
independent of $j$; moreover $\sum_{\ell\in F}\beta_{j,\ell}\le B_0$ and $\sum_{\ell\in F}u_\ell\log\ell\le x^{999}\le x_1$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source reduction (the source states that the Selmer and Stickelberger construction and the generator-wise operators remain in R):

Here is the reduction of regularity to the local arithmetic input.
At fixed $\ell,\iota$, the good Hecke eigensystems on $W_m$ form a
finite set: their commuting normal Hecke operators simultaneously
diagonalize a finite dimensional space. For every $j$ and every such
system one takes the rank-$r$ main summand of its Galois representation;
for each main critical pair take the rank-one summand for the trivial
system. Join both finite collections. The simultaneous twisting
theorem for these collections and the ramified pairs produces $\eta$
whose first $m$ powers have auxiliary modulus away from $\ell$,
short divisible Selmer groups and inverse-ratio norms at most
$\ell^{u_\ell}$, where $G_0$ is the product of the orders of $\mathrm{GL}_{rt}(k_w)$ over the chosen places above $p_0,p_1$, with $t=5r$, and

$$
u_\ell=(4f+3)r v_\ell(G_0)+2^{-\ell}.
$$
In the source the construction starts at a chosen place away from $\ell$
using its tame inertia generator, constructing lattices in the main
summands and Stickelberger systems for the ramified ratios, and
applying the simultaneous anticyclotomic twisting theorem to all
powers with error $2^{-\ell}$. Identification of the resulting avatar
with an automorphic tame character gives the same modulus for every
power: the avatar is nontrivial at each auxiliary place for each
power. Appendix D passes from the simultaneous polynomial
datum to a single twist using one root-of-unity tuple for all powers.
The Selmer and Stickelberger construction of the datum remains in R.

The first-order congruence denominator argument on the span of
lift generators applies these Selmer lengths to both the rank-$r$
space and the rank-one line. In more detail, choose a basis $v_i$ from the lift generators.
The first-order congruence calculation gives one operator $G_i$ for
each generator, diagonal on this basis with its $i$-th diagonal
entry of valuation at most the lift-valuation bound. Each $G_i$
after projection preserves the integral module on forms orthogonal
to false lifts. As the residue field of $\overline{\mathbb Q}_\ell$
is infinite, a combination with integral scalar coefficients
can avoid cancellation in every diagonal position: normalize the
entries in each row by one of largest norm, and avoid the finitely
many proper linear hyperplanes defined by their reductions. The
resulting diagonal operator has every entry of valuation at most
the stated bound, and retains integrality by linearity. Multiplying
by $G_0$ clears all stabilizer denominators for pairings. Taking
the product of the eigenvalues gives determinant bound
$\ell^{-\dim(E)r\,\mathrm{clearingBound}(D,\ell)}$ (rank one for
the line). In the rank-one case the denominator bound and the
pairing bound therefore control the line projection itself, with
the class-number factor in the local budget accounting for the
normalization of test forms. Appendix D.3 shows that the rank-one
central average changes the pairing by exactly the class factor
$N_0$. Existence of the generator-wise operators remains in R.
Thus one may take

$$
\beta_{j,\ell}=\bigl(\mathrm{clearingBound}(D,\ell)
+v_\ell(N_0)\bigr)\log\ell ,
$$
where $N_0$ is the number of $U(1)$ classes at chosen level. This
choice is actually independent of $j$.

Since $\sum_{\ell\in F}v_\ell(G_0)\log\ell
\le\log G_0$ and
$\sum_{n\ge2}2^{-n}\log n\le\sum_{n\ge2}n2^{-n}<2$,

$$
\sum_{\ell\in F}u_\ell\log\ell
\le (4f+3)r\log G_0+2\le x^{999}\le x_1 .
$$
The clearing bound is the sum of the local defect, $(1+2\delta)u_\ell$,
the denominator error, and $v_\ell(G_0)$. Applying the defect envelope and the numerical estimates
in Appendix D gives

$$
\begin{aligned}\sum_{\ell\in F}\beta_{j,\ell}
&\le 4\cdot10^6e^{180} f(m/k)bL
+(1+2\delta)x^{999}+x^{4000}+\log G_0+x^{30}\\
&\le B_0.\end{aligned}
$$
The denominator error is a linear combination of prime valuations of
the fixed odd class bound and $G_0$; the source bounds its sum by
$x^{4000}$ and the $N_0$ term by $x^{30}$. Select one such twist for
each identification. With multiplier $1$ the local inverse-ratio
norms imply item 2 by (11.2). The remaining local arithmetic hypotheses in this reduction are
specified under R in §11.8.
