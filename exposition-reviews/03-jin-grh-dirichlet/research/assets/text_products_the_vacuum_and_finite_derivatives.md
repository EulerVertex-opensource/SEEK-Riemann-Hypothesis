---
type: proposition
title: "Products, the vacuum, and finite derivatives"
status: draft
source:
  kind: "original"
  location: "sections/theta-products.tex, lines 93-277 (running text of the manuscript)"
depends_on: ["cm_theta_integral_algebra", "coupling_of_the_places"]
uses_definitions: ["conv_ell_adic_normalization", "def_cyclotomic_field_and_place_sets", "def_finite_ideles_a_f_and_u_j", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-theta-products"]
---

The assertions established in this passage of the running text (`sections/theta-products.tex, lines 93-277 (running text of the manuscript)`, under the heading “Products, the vacuum, and finite derivatives”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:standard-theta-products`.

## Proof

*Transcribed verbatim: sections/theta-products.tex, lines 93-277 (running text of the manuscript).*

\subsection{Products, the vacuum, and finite derivatives}
\label{sec:standard-theta-products}

Let \(I=E\cap\alpha\widehat{\OO}_E\).
The absolute trace pairing on \(I\), with alternating factor
\(1/\sqrt{-d}\), is perfect because
\(I\bar I=\mathfrak D_{E/K}^{-1}\).
We use finite families \(w_a\in I\) satisfying
\[
\sum_a v(w_a)\overline{v'(w_a)}=M^2\mathbf 1_{v=v'} .
\]
Such a family exists with \(p\nmid M\) at any given prime.
If \(p\nmid N_1\), take the powers of \(\zeta\), each
repeated \(N_1\) times, so \(M=N_1\). For the other
primes the following modification removes the factor
of \(p\) in the squared frame size.

Put \(L_0=N_1\), \(n_0=(d+1)/4\), and take
\(0\le z<L_0\) with \(n_0z^2+z+1=0\bmod L_0\).
Indeed, \(z\mapsto n_0z^2+z\) is a permutation modulo
\(L_0\), since \(n_0\) is divisible by every prime
dividing \(L_0\). Set \(t_0'=1-C_0+n_0z\),
so \(t_0'\bar t_0'=n_0(1+z+n_0z^2)\).
For \(\ell^e\Vert L_0\), write \(m_\ell=L_0/\ell^e\),
\(r_\ell=L_0/\ell\), \(\eta_\ell=\zeta^{r_\ell}\),
and \(\tau_\ell=t_0'/\ell^e\). Use the vectors
\[
\zeta^j
\bigl(\mathbf 1_{k=0}\eta_\ell^i+
\tau_\ell(\eta_\ell^i-\eta_\ell^k)\bigr),
\quad 0\le j<r_\ell,\quad 0\le k,i<\ell .
\]
They belong to \(I\). At the primes over \(\ell\)
where \(C_0\) is a unit, \(v_\ell(t_0')\ge e\)
by the displayed norm of \(t_0'\). Over the other
prime of \(K\), multiplication of
\((\eta_\ell^i-\eta_\ell^k)/\ell^e\) by the relative
different makes it integral. The valuations used
here are \(v_\ell(\eta_\ell-1)=1/(\ell-1)\) and
\(v_\ell(\Phi'_{L_0}(\zeta))=e-1/(\ell-1)\).
The latter follows by taking the derivative for
\(\ell^e\)-th roots in the totally ramified extension,
with the prime-to-\(\ell\) roots in an unramified extension.

For two embeddings the sum over \(i,k\) vanishes unless
their images of \(\eta_\ell\) coincide. In the latter
case the sum is
\(\ell(1+\tau_\ell+\bar\tau_\ell+2\ell\tau_\ell\bar\tau_\ell)\),
by summing the powers of \(\eta_\ell\).
The sum over \(j\) now vanishes unless the embeddings
coincide. The contribution for each embedding on the
diagonal is the positive integer
\[
C_\ell=L_0+m_\ell\bigl(1+2n_0(z+\ell m_\ell D_0)\bigr),
\qquad D_0=(1+z+n_0z^2)/L_0 .
\]
For \(p\mid L_0\), take just this family for \(\ell=p\).
Its diagonal weight \(C_p\) is prime to \(p\), since
\(C_p\equiv m_p\bmod p\). Repeating it \(C_p\) times
gives squared weight \(M^2\) with \(M=C_p\).

For a standard positive space of rank \(h'\), use the
real coordinates \(z_{vc}\), \(v\in\Phi\), \(1\le c\le h'\),
with Hermitian form \(\sum|z_{vc}|^2\).
For a finite vector \(F\) in the oscillator with real
Gaussian, let \(\Theta_F(z)\) be its theta evaluation at
the real vector \(z\), divided by \(e^{-\|z\|^2/2}\).
This is entire by the Gaussian reproducing integral.
The map is injective by the adelic translation law and
density of the rational finite coordinates.
For \(\gamma\in E^{h'}\), let \(x_\gamma=\alpha^{-1}\gamma\)
in the finite coordinates. Translation \(\rho_f(x_\gamma)\)
corresponds under this map to the normalized theta shift
by \(-A_* (v(\gamma_c))_{vc}\).
In fact the real and finite Heisenberg translations by the
two parts of a rational point cancel on theta evaluation.
The finite lattice uses the semicharacter
\(\psi_0(C_0 x^*x/2)\) for the self-dual additive pairing
\(\psi_0\); in real coordinates the product formula
identifies its inverse with the canonical multiplier
at the same shift. Equivalently the lattice character
is the exponential of \(\pi i E(\overline{C_0}\lambda,\lambda)\)
with \(E\) the integral alternating form. This follows by
pairing \(\lambda\) with \(\overline{C_0}\lambda\), using
\(C_0+\overline{C_0}=1\). Scalar phase factors in translations
are roots of unity.

For the family of size parameter \(M\) put
\[
S(z)=\prod_{a,c}
\theta\!\left(\frac{\Omega_0}{M A_*}
\sum_v\overline{v(w_a)}z_{vc}\right).
\]
Its Hermitian multipliers multiply to those of the
given real Hermitian form by the frame identity.
For \(\gamma\in I^{h'}\), the shift by
\(MA_*(v(\gamma_c))_{vc}\) in each theta argument is in
\(\Lambda\), since \(\operatorname{Tr}_{E/K}(\gamma_c\bar w_a)
\in\OO_K\). The sign multiplier also multiplies correctly
because the pullbacks commute with \(\overline{C_0}\).
Thus \(S\) belongs to the space of theta functions of the
finite lattice level \(M\), with the multiplier of the
standard vacuum at that level. The real lattice is \(M\)
times the original lattice, and its dual is \(M^{-1}\)
times the original lattice. The quotient of dual by
lattice has order \(M^{4fh'}\).
The finite theta group acts irreducibly on these theta
functions by the translation and multiplication
representations for two dual maximal isotropic subgroups
\cite[Section~1, Theorems~1 and~2]{MumfordTheta}.
In particular the translates of the standard vacuum
span the space, so \(S=\Theta_F\) for a finite
oscillator vector \(F\). Its value at zero is one.
For any rational translation the translated function is
the same product with the factors \(U_{y_{ac}}\theta\),
where \(y_{ac}=-\Omega_0\operatorname{Tr}_{E/K}(\gamma_c\bar w_a)/M\).

Write \(T_c(F)\) for the Taylor series of
\(\Theta_F(cz)\). If \(\delta x\) is integral above \(p\)
for a finite shift \(x\) and \(\delta\in\OO_K\setminus\{0\}\),
the Taylor series of the translate by \(x\) of \(F\)
can be evaluated at \(x=x_\gamma\) by density and local
constancy. The approximation may be made with
\(\delta\gamma\in I\) locally above \(p\).
Thus the corresponding torsion points are annihilated
modulo \(\Lambda\) by \(n\delta\) with \(p\nmid n\):
clear the other denominators and include the factor
\(M\) in \(n\). Terms from a shift by the further
finite theta-group indices, with denominators dividing
\(M\), have the same property. At scale \(c\,c_{\rm jet}\)
the linear coefficients in this product are
\(c s_1\overline{v(w_a)}/M\).

For completeness the passage from \(F\) to the vacuum
uses a finite orthogonality identity. Let \(A\) run over
the \(M^{4fh'}\) dual-lattice translation classes, and
write \(D=M^{2fh'}\). For any linear functional \(\lambda\)
on this finite space,
\[
D\sum_{a\in A}\lambda(\rho_f(a)\phi^0)\rho_f(-a)F
= |A|\lambda(F)\phi^0 .
\]
Average the rank-one operator \(u\mapsto\lambda(u)F\) over
conjugation by the translations. Translating the indices cancels
the opposite phases, so the sum of conjugates is scalar by
irreducibility. Its trace is \(|A|\lambda(F)\). Evaluating on
\(\phi^0\) gives the displayed identity. Choose first the
power-of-\(\zeta\) frame at rank one. There is a translate
of \(\phi^0\) with nonzero inner product with \(F\), since
those translates span. Use its matrix coefficient as
\(\lambda\); the coefficients \(\lambda(\rho_f(a)\phi^0)\)
are zero or roots of unity. Then
\(\kappa_0=|A|\lambda(F)/D\) is nonzero and
\(\kappa_0\phi^0\) has integral theta values on finite
vectors at every embedding. To see integrality, evaluate
the right and left sides at those vectors. Every such
value of \(F\) is a product of \((U_y\theta)(0)\) at
torsion \(y\), by the rational translation formula and
local constancy. Its integrality follows from the estimate
\(R_{1,y}\le1\) in Lemma~\ref{lem:cm-integral-algebra}.
In rank \(h'\) use \(\kappa_0^{h'}\phi^0\) by taking
products. Now for any prime \(p\) use a frame with
\(p\nmid M\) in the same orthogonality identity, with
\(\lambda(F)=\Theta_F(0)=1\). The resulting expression
of the scaled vacuum as translated copies of \(F\)
has integral coefficients at \(p\).

This proves two consequences for the translated
vacuum jets in Section~\ref{sec:short-integral-columns}.
First at scale \(\bar\delta d\,c_{\rm jet}\), the jets
of every finite linear combination of the indicated
translated scaled vacua with integral coefficients
are integral. In each product the ordinary integral
jet calculation applies, because \(s_1\overline{v(w_a)}\)
is integral and \(M,n\) are units. Second at a nonsplit
prime, with shifts integral above \(p\), scale by
\(c\,c_{\rm jet}\) for a \(p\)-adic unit \(c\).
The common residue linear coefficients of each
product are as in Lemma~\ref{lem:coupling}, with a
unit multiplier \(\beta=c s_1N_p/M\).
Here \(p\nmid N_1\) and the torsion annihilator is
prime to \(p\). The exact hypotheses for the
conditional substitutions in that lemma therefore
hold for these actual jets.
