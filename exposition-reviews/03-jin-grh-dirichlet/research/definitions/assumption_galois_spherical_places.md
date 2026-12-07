---
type: definition
title: "Assumption (Galois condition 3: spherical and added split places)"
status: draft
definition_kind: assumption
source:
  kind: "original"
  location: "sections/fit-twists.tex, lines 203-237"
depends_on: ["assumption_galois_columns", "def_split_tests"]
tags: ["grh-manuscript"]
---

*Transcribed verbatim from sections/fit-twists.tex, lines 203-237.*

\item For a split spherical place \(w\) off the levels and \(\ell\),
write \(P_{w,x}\) for the monic spherical Hecke polynomial of
\(x\), put \(N_x=r_{\rm in}+t_{\rm in}\), and set
\[
Q_{w,x}(X)=a_w^{-N_x} P_{w,x}(a_w X).
\]
Let \(\phi_w\) denote geometric Frobenius. The polynomial
\(\iota(Q_{w,x})\) annihilates \(U_x(\phi_w)\).
The normalizing avatar takes value \(\iota(a_w)^{-1}\) at \(\phi_w\).
In addition, for each \(\eta>0\) the coefficients of
\(\det(X-U_x(\phi_w))-\iota(Q_{w,x})\) have norm at most \(\eta\)
on a set of prime-norm split Frobenii. Such comparisons can be imposed
for any finite collection of systems in each open Frobenius
condition used below. This is the approximation used to pass
from Hecke eigenvalues to characteristic coefficients on \(G_E\).
At an added split place take \(\phi,\tau\) lifting the local
Artin images of the uniformizer and the unit generator used
for the finite parahoric character. Use the following conditions
on the representation before the normalizing twist. In the line
parahoric case let \(\zeta\) be the \(\iota\)-image of the
character on the first diagonal generator, and suppose
\(\zeta^{N_x!}\ne1\). The tame matrix is killed by \((X-1)(X-\zeta)\)
and commutes with the Frobenius matrix. For each nonzero
vector in that eigenspace there is an exponent functional
nonzero on the vector, with exponent values
\(\theta_0,\ldots,\theta_{N_x-1}\) at the uniformizer. On
this type the functional intertwines the line Hecke operator
with \(\theta_0\). The matrix of \(\phi\tau^d\) is killed by the
polynomial with roots \(\iota(\theta_0)\zeta^d\) and
\(\iota(\theta_i)\), \(1\le i<N_x\), for every integer \(d\).
On a determinant type of the full residue group the tame
matrix is the scalar given by that character on the generator.
These conditions concern the finite types used in
Appendix~\ref{app:first-order-return}.
\end{enumerate}
