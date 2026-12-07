---
type: proposition
title: "The local operator at a split auxiliary prime"
status: draft
source:
  kind: "original"
  location: "sections/first-order-return.tex, lines 41-184 (running text of the manuscript)"
depends_on: ["spherical_roots_hecke_string"]
uses_definitions: ["assumption_galois_columns", "assumption_galois_rows", "assumption_galois_spherical_places", "def_finite_ideles_a_f_and_u_j"]
tags: ["grh-manuscript", "sec-first-order-return"]
---

The assertions established in this passage of the running text (`sections/first-order-return.tex, lines 41-184 (running text of the manuscript)`, under the heading “The local operator at a split auxiliary prime”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Let \(T\in\mathcal H\). For this local construction assume that on
each original-level system \(x\) where \(T(x)\ne0\), its monic
spherical Hecke polynomial \(P_{j,x}\) satisfies
\begin{equation}\label{eq:fo-root-string}
P_{j,x}(\iota^{-1}(a(\phi_j))^{-1}X)
= \prod_{i=0}^{t-1}(X-Q_j^i)\,C_{j,x}(X),
\qquad C_{j,x}\mid \iota^{-1}(e_j)(X) .
\end{equation}
The quotient \(C_{j,x}\) includes the leading scalar resulting from
the change of variable. Put \(N_j=\sum_{g\in\Delta_j}\rho(g)\),
\(N_J=\prod_{j\in J}N_j\), and \(\kappa=2n'!\).

## Proof

*Transcribed verbatim: sections/first-order-return.tex, lines 41-184 (running text of the manuscript).*

\subsection{The local operator at a split auxiliary prime}
\label{subsec:fo-local-operator}

Write \(Q_j=\#\F_{w_j}\) and choose the generators \(\tau_j,\phi_j\)
of tame inertia and geometric Frobenius in the indicated local
group. Thus \(Q_j\equiv1\pmod{m_\nu}\). Let \(U_x\) be the normalized
Galois representation of eigensystem \(x\), obtained from its
attached representation by the unit-valued character \(a\). At
these primes \(a(\tau_j)=1\). For \(g\) in the Galois group let
\begin{align*}
R_j(g)(x)&=\tr\bigl((U_x(\tau_j)-1)U_x(g)\bigr),\\
S_j(g)(x)&=\tr\bigl((U_x(\phi_j)-1)e_j(U_x(\phi_j))U_x(g)\bigr).
\end{align*}
Here \(e_j\in\mathcal O[X]\) has \(e_j(1)=1\).
The characteristic coefficients at \(g\) are limits of the
normalized spherical Hecke coefficients, by the Frobenius
approximation of Section~\ref{sec:fit-galois} and continuity.
The normalizing factors are units at the primes used.
Preservation of the class-value lattice is a closed condition
on the finitely many diagonal eigenvalues, so these limits
belong to \(\mathcal H\). In particular \(R_j(g)\) and \(S_j(g)\)
belong to it by expansion into traces of group elements.

Let \(T\in\mathcal H\). For this local construction assume that on
each original-level system \(x\) where \(T(x)\ne0\), its monic
spherical Hecke polynomial \(P_{j,x}\) satisfies
\begin{equation}\label{eq:fo-root-string}
P_{j,x}(\iota^{-1}(a(\phi_j))^{-1}X)
= \prod_{i=0}^{t-1}(X-Q_j^i)\,C_{j,x}(X),
\qquad C_{j,x}\mid \iota^{-1}(e_j)(X) .
\end{equation}
The quotient \(C_{j,x}\) includes the leading scalar resulting from
the change of variable. Put \(N_j=\sum_{g\in\Delta_j}\rho(g)\),
\(N_J=\prod_{j\in J}N_j\), and \(\kappa=2n'!\).

For use below, consider the systems whose normalized column matrices
always have eigenvalue one and are coefficientwise congruent to the
normalized column at \(\pi\) modulo the maximal ideal. At a split spherical prime \(w\nmid\ell\),
Lemma~\ref{lem:denominator-hecke-string} gives the full
monic Hecke string, beginning at the inverse of the
normalizing character at geometric Frobenius.

Choose the auxiliary Frobenii where the normalized row at \(\pi\)
has characteristic polynomial with unit value at one. This condition
is open. Near any Galois element, a residue class with this property
can be reached by multiplication on the left by \(\delta^{m_\nu}\)
for some \(\delta\) of trivial cyclotomic character. Indeed, use powers
of the scalar inertia element on the selected row. The residue of
its scalar has order greater than the row rank, and taking the
\(m_\nu\)-th power preserves this order. The polynomial
\(\det(1-ZU_{\rm row}(g))\) has at most its degree many roots among
these distinct residual scalars. The same Frobenius restrictions
can include spherical local compatibility and avoidance of the
old places. At the selected prime, divide the normalized monic polynomial of each such
system by \(\prod_{i<t}(X-Q_w^i)\). The exact divisibility
comes from the root string. The approximation with \(\eta<1\)
and the row-plus-string trace identity give congruence of the
normalized polynomials to the characteristic polynomial on
the selected lift. The cyclotomic strings agree, because
\(\epsilon(\phi_w)^{-1}=Q_w\) for geometric Frobenius.
Monic division therefore gives congruence of the remaining
factor to the selected row polynomial. Its value at one is
a unit. Divide each remaining factor by its value at one and take
their product for \(e_j\). This verifies \eqref{eq:fo-root-string}
on all such systems with \(e_j(1)=1\).

\paragraph{Orthogonality for the line operator.}
Let \(q\) be the local residue cardinality and put \(N=n'\),
\(n=N-1\). Let \(\varphi\) be a spherical eigenvector with
Hecke eigenvalues \(t_i\), where the \(i\)-th operator sums over
lattices of index \(q^i\) between \(\varpi\OO_w^N\) and
\(\OO_w^N\). Write \(v_i\) for the sum of the translates of
\(\varphi\) over the same lattices containing the first basis
vector. Thus \(v_0=\varphi\) and \(v_N=0\). On pro-\(p\) Iwahori
invariants, \(U\) is \(q^n\) times the compact mean of the action
of \(\beta=\diag(\varpi,1,\ldots,1)\). In fact the cosets of its
double coset are represented by the \(q^n\) upper unipotents
with free residue entries in the first row. Write \(U^*\)
for its adjoint, given by the same compact mean with
\(\beta^{-1}\).

Multiplication by \(\beta\), followed by the first-row translations,
gives lattices whose residue subspace omits the first vector.
The fiber over an index-\(q^{i+1}\) lattice is the set of
functionals vanishing on its residue subspace and taking value
one on the first vector. It has size \(q^i\). Duality gives the
adjoint count, with the conventions recorded below.
\begin{equation}\label{eq:fo-line-recurrences}
\begin{aligned}
Uv_i &=q^i(t_{i+1}\varphi-v_{i+1}) &&(0\le i\le n),\\
U^*v_i&=q^{-i}t_i U^*\varphi-q^{n-i}v_{i-1} &&(1\le i\le n),\\
U^*\varphi&=(q^n/t_N)v_n .
\end{aligned}
\end{equation}
Indeed \(D=\diag(1,\varpi^{-1},\ldots,\varpi^{-1})\) takes
an index-\(q^{n-i}\) lattice containing the first vector to
the dual of an index-\(q^i\) such lattice. Dual full spherical
sums have eigenvalues \(t_{N-i}/t_N\) by the scalar
\(\varpi^{-1}1\). Under conjugation by \(D^{-1}\), the transposed
first-row unipotents acquire a factor \(\varpi\) below the
diagonal and disappear in the pro-\(p\) Iwahori mean. This
gives the second identity since \(D^{-1}=\varpi\beta^{-1}\).
The last uses \(v_n=\rho(D^{-1})\varphi\), a single translate,
and \(t_N\ne0\).

Write \(a_i=(-1)^iq^{i(i-1)/2}\), \(P_0=1\), and let
\(P_{i+1}(X)=XP_i(X)+a_{i+1}t_{i+1}\). The monic Hecke
polynomial is \(P_N\). The first recurrence gives
\(P_i(U)\varphi=a_i v_i\) and \(P_N(U)\varphi=0\).
The cyclic \(U\)-space of \(\varphi\) is stable under \(U^*\)
by the other two recurrences. For any root \(\alpha\ne0\)
of \(P_N\), put \(D_\alpha=P_N/(X-\alpha)\). The identity
\(D_\alpha=\sum_{i=0}^{N-1}\alpha^{N-1-i}P_i\), followed by
\eqref{eq:fo-line-recurrences}, yields
\[
\alpha U^*D_\alpha(U)\varphi
=q^{-N}P_N(q\alpha)U^*\varphi
+q^{n-1}D_\alpha(U)\varphi .
\]
Suppose \(q\alpha\) is also a root and put \(z=D_\alpha(U)\varphi\).
If \(z\ne0\), then \(Uz=\alpha z\) and
\(U^*z=q^{n-1}z/\alpha\). The inner product of these identities
with \(z\) gives \(|\alpha|^2=q^{n-1}\), hence \(U^*z=\bar\alpha z\).
Pairing \(U^*\varphi\) with \(z\) gives
\[
\alpha\langle\varphi,z\rangle
=\overline{\frac{q^nP_n(\alpha)}{t_N a_n}}\,
\langle\varphi,z\rangle
=\frac{q^{2n}}{\bar\alpha}\,\langle\varphi,z\rangle ,
\]
using \(P_N(\alpha)=0\). The two scalars differ, so \(z\) is
orthogonal to \(\varphi\). Since it is a \(U^*\)-eigenvector,
it is orthogonal to the entire cyclic \(U\)-space, contradicting
its membership there. Thus \(D_\alpha(U)\varphi=0\).
For a string of length \(t\), apply this cancellation to every
nonterminal root. The greatest common divisor of the polynomials
obtained is the Hecke polynomial with one copy of every
nonterminal root removed. It annihilates the cyclic space.
Since the orthogonal complement of that space is \(U\)-stable,
this proves orthogonality of \(\varphi\) to
\(((dU-q^{t-1})C(dU))y\) whenever
\(P_N(d^{-1}X)=\prod_{i<t}(X-q^i)C(X)\) and \(y\) is
pro-\(p\) Iwahori fixed. For \(t=1\), use \(P_N(U)\varphi=0\).
