---
type: proposition
title: "Projection and the proportion spanned"
status: draft
source:
  kind: "original"
  location: "sections/spanning.tex, lines 261-457 (running text of the manuscript)"
depends_on: ["text_archimedean_trace_matching", "text_local_comparisons", "text_the_conjugacy_average_at_the_level_primes", "text_the_finite_and_real_factors_in_the_energy", "text_the_two_energy_estimates"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups", "def_modulus_prime_and_quadratic_character", "def_principal_level_k_g", "def_tame_exponent_m_omega"]
tags: ["grh-manuscript", "sec-spanning"]
---

The assertions established in this passage of the running text (`sections/spanning.tex, lines 261-457 (running text of the manuscript)`, under the heading “Projection and the proportion spanned”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Write \(D=\dim W\), let \(Y\subset W\), and put
\(\phi=\dim Y/D\). The dimension estimate for the actual space
\(W\) is
\begin{equation}\label{eq:target-dimension}
D\le|\GG|d_\infty M_r .
\end{equation}
Its trace comparison is discussed below. For now take
\(U_s=(R\rho(s)P)^{-1}Y\). On \(U_s\), the squared norm of
\(\rho(s)P\) is the sum of the squares of its projections to \(Y\)
and \(W^\perp\). Summing over an orthonormal basis of \(U_s\) gives
\[
\dim U_s\le\tr(\operatorname{pr}_Y\rho(s)PP^*\rho(s)^*)+
5b^{-4}d_c .
\]
Indeed, the \(W^\perp\) trace is bounded by
\eqref{eq:lost-trace}, and the correction in replacing \(P^*P\)
by the identity is bounded by \eqref{eq:near-isometry}: for the
projection \(P_{U_s}\) each summand
\(\langle P_{U_s}u_a,(P^*P-I)u_a\rangle\) has modulus at most
\(\|(P^*P-I)u_a\|\).

## Proof

*Transcribed verbatim: sections/spanning.tex, lines 261-457 (running text of the manuscript).*

\subsection{Projection and the proportion spanned}

For \(j=0,1\), let \(e^{(j)}\) be the sum of the tensor idempotents
of the good tuples over \(g_j\). The projectors in this construction
satisfy
\begin{equation}\label{eq:small-share}
(1-e^{(j)})(1)\le \tfrac12 b^{-8}.
\end{equation}
The coefficient of the identity is taken in the group algebra.
The full good projector is \(e_0=e^{(0)}e^{(1)}\).
Write \(R=\rho(e_0)\) for the orthogonal projection onto \(W\)
and put \(P=Q/\sqrt{\vol(K(g))\nu}\).

To verify \eqref{eq:small-share}, consider a residue field
of size \(Q=g_j\). If a square-free label \(c\) has distinct
irreducible factors of degrees \(d_1,\ldots,d_s\), its
representation has degree
\(\prod_{i=1}^r(Q^i-1)/\prod_k(Q^{d_k}-1)\), by
Green's degree formula \cite[Theorem~14]{Green}.
Its share of the regular representation is the squared
degree divided by \(|\mathrm{GL}_r(\F_Q)|\). It is at least
\[
Q^{-r}\prod_{i=1}^r(1-Q^{-i})\ge Q^{-r}(1-r/Q).
\]
Among the \(Q^r\) monic degree-\(r\) polynomials, at
most \((1+M_\omega)Q^{r-1}\) have a forbidden linear
factor, including the factor \(X\). At most \(rQ^{r-1}\)
have a repeated factor: for each degree \(d'\ge1\),
the number divisible by the square of some monic
degree-\(d'\) polynomial is at most \(Q^{d'}Q^{r-2d'}\).
The share failing the local label condition is therefore
at most \((1+M_\omega+2r)/Q\).

There are \(\varphi(Q^r-1)/r\) primitive labels, by
counting the generators of \(\F_{Q^r}^\times\) in their
Frobenius orbits. For an integer \(a_1>1\),
\(a_1/\varphi(a_1)\le1+2\log a_1\): if there are \(u\)
distinct prime divisors, the Euler product is bounded by
\(\prod_{i=1}^u(1+1/i)=u+1\), and \(2^u\le a_1\).
For the parameters here,
\((1-r/Q)(Q^r-1)\ge Q^r/2\), so the primitive labels
have share at least \(1/(2r(1+2r\log Q))\).
The regular shares on the \(f\) residue factors are
independent. The chance of some failed local condition
is at most \(f(1+M_\omega+2r)/Q\); the chance of no
primitive label is at most \(\exp(-f/(2r(1+2r\log Q)))\).
The first bound is at most \(b^{-9}\) eventually, since
\(Q\ge b^{10}\) while \(f(1+M_\omega+2r)\) grows at most
polynomially in \(x\) for fixed \(q_0,d\).
For the second, \(f\ge 2^s=m^{22}\ge x^{11}\),
\(r\le3x^5\), and \(\log Q\le11\log b\) show that
\(f/(2r(1+2r\log Q))\ge9\log b\) eventually.
Thus the total bad share is at most \(2b^{-9}\le
b^{-8}/2\).

Two properties of the Bessel-subgroup contribution are useful. First,
\(A_{\mathsf S}(1)=\nu I\). In fact, projecting to \(H_0\) in a
term over \(1\) gives equality of the two column classes and the
trivial class automorphism. Thus the terms are precisely the
elements of the class unipotent lattice. Summing the second cutoff
leaves \(\nu\) times the orthonormality integral on the unipotent
quotient. Second, for each \(s\in\overline{\mathsf S}\) and \(c\)
there is a rational \(\sigma_c\in\mathsf S\) over
\((c,s,p_s(c))\). To construct it, factor \(h_c\) times an integral
lift of \(s\) into unipotent and \(H_0\) parts. The \(H_0\) part
selects \(p_s(c)\) by the double-coset decomposition, and additive
approximation in the unipotent coordinates takes the remaining
finite part into \(K(g)\). Composing two such terms with the same
right class, one inverted, gives a term over the identity, so
\(c\mapsto p_s(c)\) is a permutation. Changing variable by
\(\sigma_c\) in the amplitude implements this permutation by unitary
maps on the Bessel coordinates. The unipotent character contributes
a scalar of modulus one. Transformed cutoffs give the same integrals,
since the two-sided class-lattice action preserves the kernel and
both products of cutoffs sum to one on its orbits.

Let \(x\) be a self-adjoint central idempotent in \(\C[\GG_j]\) and
set \(F_x=x*(A_{\mathsf T}/\nu)\), using left convolution.
By \(x(s^{-1})=\overline{x(s)}\) and \eqref{eq:unfold},
\(F_x(1)\) is the entrywise conjugate of the \(\mathsf T\)
contribution \(\sum_s x(s)\overline{A_{\mathsf T}(s)}/\nu\)
to \(P^*\rho(x)P\). The preceding change of variable and
invariance of \(x\) under conjugation by the \(j\)-th component give
\(\|F_x(s)\|_{\rm HS}=\|F_x(1)\|_{\rm HS}\) for
\(s\in\overline{\mathsf S}\). On the space of matrix-valued functions
on \(\Omega_{1-j}\), convolution by \(x\) is an orthogonal
projection. In particular, \eqref{eq:off-energy} gives
\[
|\overline{\mathsf S}|\,\|F_x(1)\|_{\rm HS}^2
\le\sum_{s\in\Omega_{1-j}}\|F_x(s)\|_{\rm HS}^2
\le b^{-12}|\overline{\mathsf S}|d_c .
\]
Cauchy--Schwarz bounds the sum of the norms of the columns of
\(F_x(1)\) by \(b^{-6}d_c\), which is at most \(b^{-4}d_c\).
Taking \(x=1\) proves
\begin{equation}\label{eq:near-isometry}
\sum_a\|(P^*P-I)u_a\|\le b^{-4}d_c
\end{equation}
for the column basis \((u_a)\).

For \(x=1-e^{(j)}\), its coefficient norm is
\(\sum_t|x(t)|^2=x(1)\). To compute the \(\mathsf S\) trace, take
the finite Haar probability integral on the integral subgroup at
the marked places. In the \(t\)-coset, the integrand is the phase of
the unipotent character if the coset meets the unipotent subgroup,
and zero otherwise. This formula follows by factoring any contributing
rational term through \(\mathsf U H_0\). Its \(H_0\) component has
trivial reduction above the other level prime and hence is trivial
by freeness at that layer. Averaging over integral conjugations does
not change the sum weighted by \(x(t)\). With
\(\phi_t\) denoting these phases in the conjugated cosets, the
finite-phase bound is \(\sum_{t\in\GG_j}|\phi_t|^2\le2\).
It follows from the conjugacy-averaged phase estimate
in Appendix~\ref{app:local}, with disjoint level cosets.
Thus the absolute value of the
\(\mathsf S\) trace is at most \(d_c\sqrt{2x(1)}\le b^{-4}d_c\).
The trace from the complement is at most \(b^{-4}d_c\) by the
column bound already proved. The two good projectors commute, so
\(1-R\le\rho(1-e^{(0)})+\rho(1-e^{(1)})\) as positive operators.
Consequently
\begin{equation}\label{eq:lost-trace}
\tr(P^*(1-R)P)\le4b^{-4}d_c.
\end{equation}
In particular, \(\tr(P^*RP)\ge(1-5b^{-4})d_c>0\).

Write \(D=\dim W\), let \(Y\subset W\), and put
\(\phi=\dim Y/D\). The dimension estimate for the actual space
\(W\) is
\begin{equation}\label{eq:target-dimension}
D\le|\GG|d_\infty M_r .
\end{equation}
Its trace comparison is discussed below. For now take
\(U_s=(R\rho(s)P)^{-1}Y\). On \(U_s\), the squared norm of
\(\rho(s)P\) is the sum of the squares of its projections to \(Y\)
and \(W^\perp\). Summing over an orthonormal basis of \(U_s\) gives
\[
\dim U_s\le\tr(\operatorname{pr}_Y\rho(s)PP^*\rho(s)^*)+
5b^{-4}d_c .
\]
Indeed, the \(W^\perp\) trace is bounded by
\eqref{eq:lost-trace}, and the correction in replacing \(P^*P\)
by the identity is bounded by \eqref{eq:near-isometry}: for the
projection \(P_{U_s}\) each summand
\(\langle P_{U_s}u_a,(P^*P-I)u_a\rangle\) has modulus at most
\(\|(P^*P-I)u_a\|\).

For \(T=\sum_s\rho(s)PP^*\rho(s)^*\), expanding the
Hilbert--Schmidt square and grouping pairs by \(s^{-1}t\) gives
\[
\|T\|_{\rm HS}^2=|\GG|\sum_s\|P^*\rho(s)P\|_{\rm HS}^2 .
\]
Cauchy--Schwarz, \eqref{eq:total-energy}, and
\eqref{eq:target-dimension} bound the average of
\(\tr(\operatorname{pr}_Y\rho(s)PP^*\rho(s)^*)\) by
\[
d_c\sqrt{\phi(1+9b^{-4})}\le\tfrac12d_c(1+\phi+9b^{-4}).
\]
Hence some \(s\) has \(\dim U_s\le
(1+\phi+19b^{-4})d_c/2\).

The ramification operator on the columns is the product of
\(1-z_w\) over the \(f\) chosen places above \(N\). Here \(z_w\)
is translation by a generator of the residue scalar subgroup
at \(w\). The fixed space of \(z_w\) has dimension at most
\(d_c/(N-1)\): passing to the subgroup containing this scalar
action has index a multiple of \(N-1\) over the original column
level, by reduction at \(w\). Both levels still impose the
congruence at the marked primes, so their class stabilizers are
trivial. The number of column classes divides by the index,
and the coefficient dimension is the same at both levels. For any linear
map \(A\) and subspace \(Y\),
\(\dim(A(1-z_w))^{-1}Y\le\dim A^{-1}Y+\dim\ker(1-z_w)\).
Applying this in succession, the preimage bound for the ramified
map becomes
\[
\dim(\operatorname{pr}_W\rho(s)P R_N)^{-1}Y
\le d_c\left(\frac{1+\phi}{2}+\frac{19}{2b^4}+
\frac f{N-1}\right),
\]
where \(R_N=\prod_{w\mid N}(1-z_w)\). The construction has
\(N-1\ge b^9\), \(f\le b\), and \(b\ge1000\), so the last two
terms together are at most \(\eta=b^{-2}\).

Starting from \(Y=0\), adjoin this image whenever the defect
\(t=1-\dim(Y)/D\) is greater than \(4\eta\). The defect drops by
at least \(\Delta=(t/2-\eta)d_c/D\). If the actual drop is
\(\Delta'\ge\Delta\), the decrease in
\(5D\log(1+t/\eta)\) is at least
\[
\frac{5D\Delta'}{t+\eta}\ge d_c .
\]
Indeed, \(\log(1+u)\ge u/(1+u)\) for \(u\ge0\), and
\(5(t/2-\eta)\ge t+\eta\) when \(t\ge4\eta\).
The positive initial value of this potential is
\(5D\log(1+b^2)\). Thus the construction gives
the rank and cost asserted in Section~\ref{sec:assembly}.
