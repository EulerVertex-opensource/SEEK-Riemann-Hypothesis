---
type: lemma
title: "The local operator at a split auxiliary prime"
status: draft
source:
  kind: "original"
  location: "sections/first-order-return.tex, lines 185-200 (\\label{lem:fo-aux-local})"
depends_on: ["text_first_order_return_to_the_original_level", "text_the_local_operator_at_a_split_auxiliary_prime"]
uses_definitions: ["def_auxiliary_pairs_and_cuts", "def_finite_ideles_a_f_and_u_j"]
tags: ["grh-manuscript", "sec-first-order-return"]
manuscript_label: "lem:fo-aux-local"
---

\label{lem:fo-aux-local}
For each \(j\) there is a lattice-preserving operator \(F_j\) in
the local group algebra at \(w_j\). It commutes with \(\mathcal H\)
and with the operators constructed at the other auxiliary primes.
For each \(u\in\Delta_j\) there is \(Z_{j,u}\in\mathcal R\) such that
\begin{equation}\label{eq:fo-local-tie}
\begin{aligned}
cF_j(\rho(u)-1)&\equiv N_j Z_{j,u}\pmod{m_\nu},&
T N_J Z_{j,u}&=0,\\
\kappa F_j R_j(g)&\equiv\kappa N_j S_j(g)\pmod{m_\nu},&
N_jR_j(g)&=0 .
\end{aligned}
\end{equation}
The congruences are in the integral endomorphism ring. The two
equalities hold on the space of forms in characteristic zero.

## Proof

*Transcribed from the proof environment, sections/first-order-return.tex lines 202-338.*

Fix \(j\), abbreviate \(\Delta_j\) by \(D\) and \(N_j\) by \(N\),
and let \(H\le D\) stabilize the first coordinate line. The first
diagonal entry on \(H\) gives a character \(b_H\colon H\to\Z/m_\nu\)
by taking discrete logarithms with respect to the residue generator
whose Artin image is \(\tau_j\). Both \(b_H\) and its transfer
\(b_D\colon D\to\Z/m_\nu\) vanish on the upper unitriangular group.
For the transfer this follows because it factors through the
determinant. Indeed, transvections generate the special linear
group and have order prime to \(\ell\). Let \(\gamma\) be the
diagonal matrix with the residue generator in the first entry
and ones elsewhere. The matrices \(\gamma^{n'}\) and the scalar
matrix of that generator have the same determinant. For the scalar
matrix the transfer is the sum of \([D:H]\) copies of the value
\(1\). This index is \(1+Q_j+\cdots+Q_j^{n'-1}\equiv n'\pmod{m_\nu}\).
It follows that
\begin{equation}\label{eq:fo-transfer-scale}
n'!\,b_D(\gamma)=n'!\quad\text{in }\Z/m_\nu .
\end{equation}

For an integer-valued function \(f\) on \(\Z/m_\nu\), write
\[
W_H(f)=\sum_{h\in H}f(b_H(h))\rho(h),
\]
and define \(W_D(f)\) using \(b_D\). Let \(U\) be the unnormalized
pro-\(p\) Iwahori operator attached to the diagonal matrix
with first entry \(\varpi_j\) and all other entries one.
It sums over the right cosets of the double coset. Here \(p\)
is the residue characteristic of \(w_j\). Put
\[
E_j(X)=(X-Q_j^{t-1})e_j(X),\qquad
B(f)=\iota^{-1}(E_j)(\iota^{-1}(a(\phi_j))U) W_H(f).
\]
The image of \(W_H(f)\) is fixed by the pro-\(p\) Iwahori, since
its residue subgroup has \(b_H=0\). The polynomial in \(U\) acts
there and is an integral sum of local translations. The resulting
values are again pro-\(p\) Iwahori fixed and hence belong to the
principal-level space. In addition, \(U\) preserves the subspaces
on which the line parahoric acts by a character of its first
diagonal entry. One sees this by clearing the first row off the
diagonal using a pro-\(p\) Iwahori element before conjugating by
\(\diag(\varpi_j,1,\ldots,1)^{-1}\). This conjugation preserves the
parahoric and the first diagonal character on the cleared matrices.
The compact mean over the pro-\(p\) Iwahori gives the asserted
equivariance. In particular \(\rho(h)B(1)=B(1)\) for \(h\in H\),
and a reindexing gives \(B(f)\rho(h)=B(f(\cdot-b_H(h)))\).

On the original-level systems where \(T\ne0\), the root string
\eqref{eq:fo-root-string} and the line-operator calculation above
give orthogonality to the image of \(E_j\) in the scaled operator.
Indeed the remaining factor \(C_{j,x}\) divides \(e_j\) and all
polynomials in \(U\) preserve the pro-\(p\) Iwahori invariants.
As \(N_J\) is self-adjoint with image in the original level,
this gives \(T N_J B(1)=0\).

Choose left coset representatives \(x_i\) for \(D/H\), writing
\(u x_i=x_{ui}h_{u,i}\), with \(h_{u,i}\in H\). Let
\(C_+=\sum_i\rho(x_i)\), \(C_-=\sum_i\rho(x_i^{-1})\), and choose
an integer lift \(v\colon \Z/m_\nu\to\Z\) of the identity. Define
\begin{equation}\label{eq:fo-explicit-F}
F_j=C_+ B(-v) C_- .
\end{equation}
For \(u\in D\), right multiplication by \(\rho(u)\) in the sum
defining \(C_-\) replaces \(B(-v)\) at index \(i\) by
\(B(-v(\cdot-b_H(h_{u,i})))\). The difference of its weights is
congruent to the constant \(v(b_H(h_{u,i}))\). By
\eqref{eq:fo-higman} for \(H\) and left invariance of \(B(1)\) under
\(H\), \(N\Psi_H B(1)=cC_+B(1)\). Thus one can take
\[
Z_{j,u}=\Psi_H B(1)\sum_i v(b_H(h_{u,i}))\rho(x_i^{-1}).
\]
Multiply the identity for \(N\Psi_H B(1)\) on the left by \(T N_J\).
The right side vanishes, giving \(|D|T N_J\Psi_H B(1)=0\).
Cancel \(|D|\) in characteristic zero to obtain the exact
annihilation.

For the trace identity, use
\begin{align*}
R'_j(g)(x)&=\tr\bigl((U_x(\tau_j)-1)E_j(U_x(\phi_j))U_x(g)\bigr),\\
S'_j(g)(x)&=\tr\bigl(E_j(U_x(\phi_j))U_x(g)\bigr).
\end{align*}
We explain the two character evaluations. Consider a line-parahoric
type with character \(\chi\circ b_H\) and \(\chi(n'!)\ne1\).
Use the attached representation before twisting and write \(M\)
for its tame matrix minus \(1\), \(P_\phi\) for its Frobenius
matrix, and \(\zeta=\iota(\chi(1))\). For every nonzero vector of
this type the parahoric compatibility gives an exponent functional
\(\Lambda\) nonzero on that vector. Its first value \(\theta_0\) at
\(\varpi_j\) is characterized by \(\Lambda(Uz)=\theta_0\Lambda(z)\).
The polynomial \((X-1)(X-\zeta)\) kills the tame matrix, which
commutes with \(P_\phi\). The annihilating polynomial of
\(\phi_j\tau_j^d\) has roots \(\iota(\theta_0)\zeta^d\) and
\(\iota(\theta_i)\) for \(i>0\). Consequently, if
\(Q(X)=\prod_{i>0}(X-\iota(\theta_i))\), then
\[
\bigl(P_\phi-\iota(\theta_0)\bigr)
Q(\zeta^d P_\phi)M=0 .
\]
Take \(d=0,\ldots,n'-1\). The powers of \(\zeta\) are distinct
since \(\chi(n'!)\ne1\). Comparing coefficients by Vandermonde and
using \(Q(0)\ne0\) gives \(P_\phi M=\iota(\theta_0)M\).
To obtain the degree-one operator identity, apply this argument to
the difference between \(R_j(g)\,a(\phi_j)Uz\) and
\(\tr(U_x(\phi_j)M U_x(g))z\), with scalars transported to the
space of forms. If that difference is nonzero, the functional
obtained for it is nonzero there, but the relation for \(P_\phi M\)
and \(\Lambda(Uz)=\theta_0\Lambda(z)\) give zero. Since \(U\)
preserves the type, iteration proves the polynomial identity.
On a determinant type \(\chi\circ b_D\) of the full residue group,
all diagonal entries give the same parahoric character. The tame
matrix therefore acts by the scalar \(\iota(\chi(b_D(\gamma)))\).

Let \(k_0=n'!\). A shift by \(k_0\) minus the identity on the
weights leaves only the line characters with \(\chi(k_0)\ne1\).
The first evaluation, followed by the determinant-type evaluation,
gives the equalities
\[
\begin{split}
B(f(\cdot-k_0)-f)R_j(g)&=W_H(f(\cdot-k_0)-f)R'_j(g),\\
W_D(f)R'_j(g)&=(\rho(\gamma)-1)W_D(f)S'_j(g).
\end{split}
\]
For the second equality with the polynomial \(1\) and constant
weight, the right side is zero. This gives \(NR_j(g)=0\).
In \(C_+W_H(v)C_-\) the coefficient at \(u\) is
\(\sum_i v(b_H(h_{u,i}))\). By the coset formula for the transfer
this is congruent modulo \(m_\nu\) to \(v(b_D(u))\).
Take \(f(x)=-v(x)(v(x)+k_0)\). The shifted difference is
\(2k_0 v(x)\) modulo \(m_\nu\), so \(\kappa F_jR_j(g)\) is
congruent to \(-\kappa(\rho(\gamma)-1)W_D(v)S'_j(g)\).
Translating \(W_D(v)\) by \(\gamma\) changes every weight by
\(-b_D(\gamma)\). Equation \eqref{eq:fo-transfer-scale} therefore
gives \(\kappa N S'_j(g)\). Finally \(E_j(X)\equiv(X-1)e_j(X)\)
modulo \(m_\nu\), giving the desired congruence. All local factors
are supported at the designated split pair, so disjoint supports
give their commutation at different primes.
