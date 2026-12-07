---
type: proposition
title: "Conjugating the theta derivatives"
status: draft
source:
  kind: "original"
  location: "sections/theta-products.tex, lines 278-425 (running text of the manuscript)"
depends_on: ["text_the_normalized_cm_theta_function", "text_the_period_of_the_standard_theta_functions"]
uses_definitions: ["def_cyclotomic_field_and_place_sets", "def_finite_ideles_a_f_and_u_j"]
tags: ["grh-manuscript", "sec-theta-products"]
---

The assertions established in this passage of the running text (`sections/theta-products.tex, lines 278-425 (running text of the manuscript)`, under the heading “Conjugating the theta derivatives”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:arch-theta-conjugates`.

These identities give a bound uniform in the
finite translates and the isometry \(g_f\):
\begin{equation}\label{eq:conjugate-vacuum-bound}
\bigl|(L_\sigma\rho_f(x)\omega(g_f)
(\kappa_0^{h'}\phi^0))(y)\bigr|
\le \exp\!\bigl(C_d(N_1h'+1)^2\bigr).
\end{equation}
To prove it, the absolute value
\(e^{-\pi|z'|^2/(2\operatorname{area}(\Lambda^\sigma))}
|\theta_{\Lambda^\sigma}(z')|\) is bounded on the
compact CM torus by a constant depending only on \(d\).
The finitely many possibilities for the conjugate
normalized curve make this constant uniform.
The same bound holds for every shift of the section.
The product frame and the Gaussian give this constant
to the power \(N_1^2h'\) for \(F^\sigma\), at all adelic
points. The orthogonality sum defining the scaled
vacuum uses at most \(N_1^{4fh'}\) terms of unit
absolute coefficient, so the Hilbert norm of
\(L_\sigma(\kappa_0^{h'}\phi^0)\) is bounded by
\(\exp(O_d((N_1h'+1)^2))\).
This bounds its scalar on the unit translated vacuum.
For a moved vacuum its absolute evaluation is bounded
by the Gaussian sum on the rational points in the
translated finite lattice. Distinct points there
have real distance at least \(c_d/N_1\). Indeed their
differences lie in a lattice with
\(N_1\) times the Hermitian square integral, by
unitarity of the finite frame. A nonzero integral
Hermitian square has some real conjugate of absolute
value at least one. Packing disjoint balls of radius
\(c_d/(2N_1)\) in real dimension \(2fh'\) and summing
the Gaussian on integer shells bounds the sum by
\((C_d N_1(2fh'+1))^{C(2fh'+1)}\).
This is \(\exp(O_d((N_1h'+1)^2))\), proving
\eqref{eq:conjugate-vacuum-bound}.

## Proof

*Transcribed verbatim: sections/theta-products.tex, lines 278-425 (running text of the manuscript).*

\subsection{Conjugating the theta derivatives}
\label{sec:arch-theta-conjugates}

We first track torsion translates of the CM theta
function. The formal coordinates \(\xi,\phi\) in
\eqref{eq:cm-cubic} conjugate coefficientwise to the
coordinates at the conjugate marked point, by their
differential equations. The function
\(\theta(az)/\theta(z)^{a\bar a}\), \(a\in\OO_K\setminus\{0\}\),
is a rational function on the elliptic curve. Its
divisor is prescribed by the isogeny \([a]\) and \(t_0\),
and its value at zero is one. Those two conditions
identify its conjugate on \(\Lambda^\sigma\).
If the ratio of \(\sigma\theta\) to the theta series on
\(\Lambda^\sigma\) had a first nonconstant term in
degree \(h\), this identity would give
\(a^h=a\bar a\) for every \(a\in\OO_K\).
The value \(a=2\) forces \(h=2\) and \(a=C_0\) excludes
that degree. Thus the two theta series agree.

For a finite subset of \(K\), take \(n\) clearing its
denominators, and choose \(v_\sigma\in\Lambda^\sigma\)
representing the image of the torsion point
\(\Omega_0/(2n^2)\) as \(v_\sigma/(2n^2)\).
For \(y=x\Omega_0\) in the subset of translates and
\(y'=xv_\sigma\), the elliptic function
\((U_y\theta)(nz)/\theta(nz)\) has divisor
\([n]^*([t_0-y]-[t_0])\).
Its conjugate has the same divisor as the corresponding
quotient for \(y'\). The constants agree by evaluating
at \(-y/(2n)\) and its conjugate torsion point. Both
values are one, using the evenness of \(\theta\) and
the translation exponent. If \(y/2=t_0\bmod\Lambda\),
the two translated evaluations at zero are \(-1\)
by the sign character, so the quotients still agree.
It follows that the translated theta series conjugate
exactly. Since the class group has odd order, write
\(\Lambda^\sigma=\Omega_\sigma J^2/\operatorname{N}J\)
for a fractional ideal \(J\), so that its area is
\(|\Omega_\sigma|^2\sqrt d/2\). The scalars
\(v_\sigma/\Omega_\sigma\) for the varying finite subsets
lie in a fixed fractional ideal. Order the finite subsets by
inclusion and take a convergent subnet in its compact adelic closure,
with limit \(b_\sigma\). Every fixed finite subset is contained in
the indices of the subnet from some point onward.

Use the power-of-\(\zeta\) frame \(M=N_1\) on \(\Lambda\).
On \(\Lambda^\sigma\) the same product with
\(\Omega_\sigma\) in place of \(\Omega_0\) is associated
to a finite vector \(F^\sigma\). Indeed, multiply \(M\)
and the lattice element \(\Omega_\sigma\) by an integer
that puts the latter in \(\Lambda^\sigma\) and apply
the same theta-group construction.
For each finite shift, the translated series of \(F\)
under \(\sigma\) are the translated series of \(F^\sigma\)
with shift multiplied by \(b_\sigma\). For rational
shifts this follows from the equality on the finite set
of trace values in the products, taking the cluster
point in the locally constant translate of \(F^\sigma\).
Density then gives the identity for all shifts.
The variables are permuted by the action of \(\sigma\)
on \(\Phi\), and the scale on \(F^\sigma\) in the series
conjugate to \(T_{c_{\rm jet}}(F)\) is
\[
t_\sigma=\sigma(s_1)A_*/\Omega_\sigma,\qquad
|t_\sigma|^2=1/\Omega .
\]
The last identity is \eqref{eq:cm-period} and
\(|\sigma(s_0)|^2=\operatorname{rd}_E/\sqrt d\).

Finite Heisenberg translates of a nonzero finite vector
span the finite oscillator. The identities on translates
therefore define a \(\sigma\)-semilinear map \(L_\sigma\)
with \(T_{t_\sigma}(L_\sigma F)\) equal to the permuted
conjugate of \(T_{c_{\rm jet}}(F)\).
The injectivity of the Taylor series ensures that
relations between translates are respected.
Taking commutators of the translations shows that the
central additive character is conjugated by multiplication
of its argument by \(b_\sigma\bar b_\sigma\).
It follows from its conductor that this norm is a unit
at every place. Write \(b_\sigma=zu\) with
\(z\bar z=1\), \(u\in\widehat{\OO}_E^\times\), using
the surjectivity of the norm on local units.
Then \(L_\sigma\phi^0=c_\sigma\omega(z)\phi^0\) for a
scalar \(c_\sigma\), by the one-dimensional vacuum
line for the integral Heisenberg lattice.

If \(\Delta(g_f)\) is the finite Weil multiplier of
an isometry \(g_f\), the intertwining relation is
\[
L_\sigma\omega(g_f)=
\frac{\sigma(\Delta(g_f))}{\Delta(g_f)}\omega(g_f)L_\sigma .
\]
Both sides before the scalar intertwine the same translations.
To determine the scalar, use the vacuum matrix coefficient
\(\langle\phi^0,\omega(g_f)\phi^0\rangle
=1/\overline{\Delta(g_f)}\). The pairing with the
translated vacuum is conjugated by \(\sigma\) on the
roots of unity in the integral lattice, and is zero
off that lattice. The scalar \(z\) commutes with \(g_f\).
This proves the ratio, since \(|\Delta(g_f)|^2\) is rational.
In detail \(\Delta(g_f)=\chi_f(\det U)\), where \(U\)
is a basis matrix of \(\widehat{\OO}_E^{h'}\cap
g_f^{-1}\widehat{\OO}_E^{h'}\) in \(\A_f^{h'}\).
Projection onto the vacuum line gives the reciprocal
matrix coefficient, and the squared size of \(\Delta\)
is its lattice index. The principal-power description
of \(\chi_f\) above shows
\(|\sigma(\Delta(g_f))/\Delta(g_f)|=1\).

These identities give a bound uniform in the
finite translates and the isometry \(g_f\):
\begin{equation}\label{eq:conjugate-vacuum-bound}
\bigl|(L_\sigma\rho_f(x)\omega(g_f)
(\kappa_0^{h'}\phi^0))(y)\bigr|
\le \exp\!\bigl(C_d(N_1h'+1)^2\bigr).
\end{equation}
To prove it, the absolute value
\(e^{-\pi|z'|^2/(2\operatorname{area}(\Lambda^\sigma))}
|\theta_{\Lambda^\sigma}(z')|\) is bounded on the
compact CM torus by a constant depending only on \(d\).
The finitely many possibilities for the conjugate
normalized curve make this constant uniform.
The same bound holds for every shift of the section.
The product frame and the Gaussian give this constant
to the power \(N_1^2h'\) for \(F^\sigma\), at all adelic
points. The orthogonality sum defining the scaled
vacuum uses at most \(N_1^{4fh'}\) terms of unit
absolute coefficient, so the Hilbert norm of
\(L_\sigma(\kappa_0^{h'}\phi^0)\) is bounded by
\(\exp(O_d((N_1h'+1)^2))\).
This bounds its scalar on the unit translated vacuum.
For a moved vacuum its absolute evaluation is bounded
by the Gaussian sum on the rational points in the
translated finite lattice. Distinct points there
have real distance at least \(c_d/N_1\). Indeed their
differences lie in a lattice with
\(N_1\) times the Hermitian square integral, by
unitarity of the finite frame. A nonzero integral
Hermitian square has some real conjugate of absolute
value at least one. Packing disjoint balls of radius
\(c_d/(2N_1)\) in real dimension \(2fh'\) and summing
the Gaussian on integer shells bounds the sum by
\((C_d N_1(2fh'+1))^{C(2fh'+1)}\).
This is \(\exp(O_d((N_1h'+1)^2))\), proving
\eqref{eq:conjugate-vacuum-bound}.
