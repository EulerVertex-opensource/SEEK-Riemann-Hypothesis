---
type: lemma
title: "A twist for the strict Selmer conditions"
status: draft
source:
  kind: "original"
  location: "sections/fit-twists.tex, lines 266-291 (\\label{lem:fit-strict-selmer})"
depends_on: ["auxiliary_lift_at_original_level", "determinant_matching", "text_residue_measures_in_the_comparison_of_theta_kernels", "text_the_constant_term_for_one_plane", "text_use_of_the_ordered_auxiliary_places"]
uses_definitions: ["assumption_galois_rows", "conv_coefficient_place_normalization", "conv_ell_adic_normalization", "conv_measures_and_lift_normalization", "def_angular_character_upsilon", "def_automorphic_data", "def_auxiliary_pairs_and_cuts", "def_class_sum_products_and_integral_lattice", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_finite_ideles_a_f_and_u_j", "def_haar_measures_on_unitary_groups", "def_level_primes_g0_g1_and_pi_g", "def_modulus_prime_and_quadratic_character", "def_pairs_and_rank_one_cuts", "def_residue_characters_and_lift_characters", "def_self_dual_lattices_on_y_j", "def_split_tests", "def_tame_exponent_m_omega", "def_value_ratio_r_p"]
tags: ["grh-manuscript", "sec-fit-twists"]
manuscript_label: "lem:fit-strict-selmer"
---

\label{lem:fit-strict-selmer}
Under the first Galois hypothesis, one can take a single
\(\vartheta=\vartheta_\iota\) with the support properties of
Proposition~\ref{prop:fit-twists}. For each \(1\le j\le m\) put
\(\psi_j\) equal to the avatar of \(\vartheta^{-j}\).
It is trivial on the decomposition groups at \(v\mid\ell\).
For a choice of tame generators \(\tau_v\) at \(v\in Q_\iota\),
\(\sum_{v\in Q_\iota}v_\ell(\psi_j(\tau_v)-1)\le c_\ell\).

For each \(i\), there exist a cyclotomically trivial
\(\gamma_i\in G_E\) and a scalar \(s_i\in\overline{\Q}_\ell\).
Over any sufficiently large finite coefficient ring \(O\), there
is a lattice \(T_i\) in \(R_i\) on which each
\(\psi_j(\gamma_i)R_i(\gamma_i)\) acts by \(s_i\), with
\(s_i-1\in O^\times\).
Write \(Z^1_{\rm strict}\) for the cocycles on the twisted
\(T_i/\ell^M T_i\) that are unramified off
\(\ell g Q_\iota\overline{Q_\iota}\), obey the crystalline
relations at \(v\mid\ell\), and vanish at \(\gamma_i\). Then
\begin{equation}\label{eq:fit-strict-selmer}
\operatorname{len}_\ell Z^1_{\rm strict}
\le (10f n_i+1)c_\ell .
\end{equation}
The same specialization gives the value bounds of
Proposition~\ref{prop:fit-twists}.

## Proof

*Transcribed from the manuscript text that proves this result (sections/fit-twists.tex lines 293-1419); the manuscript has no proof environment for it.*

\subsection{Local conditions and auxiliary primes}
\label{sec:fit-pencils}

Put \(S=\{v:v\mid\ell g\}\) and \(S_0=\{v:v\mid\ell gN\}\).
Auxiliary sets consist of prime-norm places \(P\) with
\(P,\bar P\notin S_0\), with only one member of each
conjugate pair chosen. Choose a marked \(w\nmid\ell\) and
a tame inertia generator \(z\) over \(w\). For a Galois
element \(g\), write \(g^{-c}=(cgc^{-1})^{-1}\), with
\(c\) complex conjugation on \(E\).

For a row of rank \(n_i\) we use an
integral matrix lattice \(\rho_i\) over a sufficiently
large \(O\), a scalar inertia element \(\gamma_i\) over
\(g\) off \(\ell\), and a length allowance \(\beta_i\).
The lattice spans the full matrix algebra, is unramified
off \(S\), and its reduction modulo \(\ell^M\) has finite
image. Its residue field has more than \(4n_i+2\) elements.
The element \(\gamma_i\) is cyclotomically trivial.
Both \(\gamma_i\) and \(\gamma_i^{-c}\) act by one scalar
\(s_i\), with \(s_i-1\) and \(s_i+1\) units. Let \(L_i\)
be the linear relations defined by the crystalline
cocycles above \(\ell\). Coboundaries satisfy \(L_i\).
For \(a\mid\ell^M\), let \(C_{i,v}(O/a)\) be the local
cocycle module at \(v\in S\) with these conditions,
taking a choice of decomposition group of least length.
For the scalar Frobenius power \(\gamma_i'\) chosen below,
write \(\rho_i(\gamma_i')=\alpha_i1\) and
\(\rho_i((\gamma_i')^{-c})=\alpha_i'1\), and put
\(d_i=\alpha_i-\epsilon((\gamma_i')^c)\alpha_i'\).
Then for every \(a\mid\ell^M\),
\[
\sum_{v\in S}\length_O C_{i,v}(O/a)
+n_i\operatorname{ord}_O(d_i)
\le (|S|+f)n_i\length_O(O/a)+\beta_i .
\]
Here \(\operatorname{ord}_O\) is the valuation giving a
uniformizer value one. The extra determinant costs at the
chosen \(z\) satisfy
\begin{equation}\label{eq:fit-local-length}
\frac{\beta_i+
\operatorname{ord}_O\det(\rho_i(z)-1)+
\operatorname{ord}_O\det(\rho_i(z^{-c})-1)}
{e(O/\Z_\ell)}
\le 10 f n_i c_\ell .
\end{equation}
We verify the balance from the local conditions of the fixed
rows. A stable lattice exists because the row is continuous and
its image is compact. Its reduction modulo \(\ell^M\) is finite.
Enlarge \(O\) to contain the eigenvalues of the tame generator
at a primitive label over \(q=g_a\ne\ell\). First take \(n_i=r\).
The eigenvalues are the Frobenius orbit of a primitive
\((q^r-1)\)-st root, multiplied by a root of order dividing
\(M_\omega\). They are still primitive. For each prime dividing
the order of the multiplying root, its primary order is strictly
smaller than the corresponding primary part of \(q^r-1\),
because \(M_\omega^2\mid q-1\).

These eigenvalues remain distinct in the residue field of
\(O\). For \(0<a<r\), we have
\(\gcd(q^r-1,q^a-1)=q^{\gcd(r,a)}-1\), a divisor of
\(q^{r/3}-1\) since \(r\) is a power of \(3\). The quotient
\[
\frac{q^r-1}{q^{r/3}-1}=q^{2r/3}+q^{r/3}+1
\]
has \(3\)-valuation one, and is greater than \(3\).
Its common divisors with \(q^{r/3}-1\) divide \(3\).
It consequently has a prime divisor other than \(3\), which
does not divide \(q^{r/3}-1\). If \(\ell\ne3\), the \(3\)-part
of \(q^r-1\) exceeds that of \(q^{\gcd(r,a)}-1\).
If \(\ell=3\), the other prime gives the same strict divisibility
for the prime-to-\(\ell\) parts. Reduction is injective on roots
of order prime to \(\ell\), so the eigenvalues have distinct reductions.

The Lagrange projectors of the tame generator are integral
because their denominators are differences of these eigenvalues.
Thus the lattice splits into rank-one eigenspaces cyclically
permuted by arithmetic Frobenius. The projectors followed by
powers of Frobenius give maps between every pair of eigenlines
with unit coefficient. The span contains all matrix units.
The \(r\)-th power of Frobenius is scalar since it preserves each
line and commutes with the cycle transporting their bases.
Its cyclotomic value is \(q^r\). The \((q^r-1)/(q-1)\)-st power
of tame inertia is scalar of order \(q-1\).
For \(n_i=1\), Frobenius has cyclotomic value \(q\)
and the tame scalar has order \(M_\omega/\gcd(M_\omega,j)\),
from \(\omega^j\) and the label \(X-1\). In both cases choose
\(p\in\{2,5\}\) with \(p\ne\ell\). The \(p\)-part of the order
of the scalar is at least \(p^{s+6}/m\), since
\(M_\omega=(q_0d)^{s+6}\). Its residual order exceeds \(4n_i+2\),
so the scalar minus or plus one is a unit. The cyclotomic
character is trivial on this inertia group.

At every marked place off \(\ell\), an eigenvalue \(\lambda\)
of the tame generator has order dividing \(q^a-1\) for some
\(1\le a\le r\), by its orbit in the finite label.
The normalized label excludes \(1\). The same holds at the
conjugate place by the conjugate-dual inertia relation.
Thus \(v_\ell(\lambda-1)\le v_\ell(q^a-1)\le v_\ell(M_g)\).
For the first inequality expand
\(((1+X)^{q^a-1}-1)/X\) at \(X=\lambda-1\).
Its value is zero and its constant coefficient is \(q^a-1\).
Taking the product of the differences gives
\(v_\ell\det(\rho_i(\gamma)-1)\le n_i v_\ell(M_g)\).

For the cocycle length at such a place, use the evaluations at
tame inertia and Frobenius. A cocycle modulo \(a\) that vanishes
at the tame generator vanishes on inertia. Its affine action
has trivial wild part because the row does and the translation
group has \(\ell\)-power order. The tame inertia image is
generated by the tame generator. For a cocycle zero on inertia,
compare its evaluations at \(\varphi\gamma\) and
\((\varphi\gamma\varphi^{-1})\varphi\). Its value at \(\varphi\)
is fixed by inertia and determines the cocycle. The image of
tame evaluation has length at most \(n_i\length_O(O/a)\).
Its kernel has length at most
\(\operatorname{ord}_O\det(\rho_i(\gamma)-1)\) by Smith form.
At a place above \(\ell\), the space of rational finite cocycles
has dimension \(n_i\) plus the number of negative Hodge--Tate
jumps over the embeddings at that place. The dimension of the
finite condition on cohomology is
\(\dim(D_{\mathrm{dR}}/F^0)+\dim H^0\), and the dimension of
coboundaries is \(n_i-\dim H^0\)
\cite[Corollary~3.8.4]{BlochKato}.
The integral finite-cocycle lattice is saturated, as in
Section~\ref{sec:denominators}, so its image modulo \(a\) has
length bounded by this rank times \(\length_O(O/a)\).
Each pair of conjugate embeddings contributes at most \(n_i\)
negative jumps, giving the \(fn_i\) allowance.

For the scalar correction, apply the trace identity for
conjugate self-duality to \(g\gamma\), with
\(\rho_i(g)=\alpha I\). The matrices \(\rho_i(\gamma^{-c})\)
span the matrix algebra, so the trace pairing gives
\(\rho_i(g^{-c})=\epsilon(g)^{t_i-1}\alpha I\).
At the scalar Frobenius power the difference is
\(\alpha(1-q^{n_i t_i})\). Its valuation is at most
\(v_\ell(M_g)\) since \(n_i t_i\le rt\), and \(\alpha\)
is a unit. At scalar inertia the trace identity gives
\(\rho_i(\gamma_i^{-c})=\rho_i(\gamma_i)\).
There are at most \(4f\) places over the rational marked primes.
Their excess lengths, the scalar correction, and the two chosen
determinants have total normalized length at most
\((4f+3)n_i v_\ell(M_g)\le10fn_i c_\ell\), as required in
\eqref{eq:fit-local-length}.

For an auxiliary set \(J\), a pencil at exponent \(N'\)
has an element \(P_0\in J\) and homomorphisms
\(h_P\colon G_E\to\Z/\ell^{N'}\Z\) from the norm-one idele
class group, unramified off \(P,\bar P\) and trivial on
decomposition groups over \(\ell\). Write \(\tau_P\) for
a tame generator and \(\varphi_P\) for arithmetic
Frobenius at an extension of \(P\). The homomorphisms
have \(h_P(\tau_P)=1\), are anticyclotomic, and satisfy
\[
N P\equiv1\pmod{\ell^{N'}},\qquad
h_R(\varphi_P)=\mathbf 1_{R=P_0}\ (P\ne P_0).
\]
Here \(N P=\#\F_P\). The Frobenius \(\varphi_{P_0}\) at the initial
prime lies in a prescribed neighborhood of \(z\).
The slope \(u_{P,i}\in O\) gives the two relations
\begin{equation}\label{eq:fit-ties}
c(\tau_P)=u_{P,i}c(\varphi_P),\qquad
c(\tau_P^{-c})=u_{P,i}c(\varphi_P^{-c}).
\end{equation}
A nonzero slope requires both Frobenius actions to be
trivial on \(\rho_i\bmod\ell^M\).
Let \(X_i(J,a)\) be the continuous cocycles modulo \(a\)
unramified off \(S\cup J\cup\bar J\), satisfying \(L_i\),
the ties, and \(c(\gamma_i)=0\).

A pencil with \(J=\{P_0\}\) and zero slopes is obtained by
class field theory and Chebotarev. Choose a
finite conjugation-invariant set \(S'\) containing the
places over \(\ell\) so that the \(S'\)-ideal class group
is trivial, keeping \(w,\bar w\) outside \(S'\).
Representatives of all ideal classes can be taken prime
to that pair by approximation. Adjoin
\(\ell^{N'}\)-th roots of unity and \(\ell^{N'}\)-th
roots of a finite generating set of \(S'\)-units.
This Kummer extension is unramified at \(w\), since the
generators are units there and \(\ell\) is prime to the
residue characteristic. The inertia element \(z\)
therefore fixes this extension. Chebotarev gives a
prime-norm \(P_0\) outside the forbidden finite sets
with Frobenius as close to \(z\) as prescribed and
trivial on the Kummer extension. In applying
Chebotarev one can require the prime to be unramified
in a finite Galois quotient specifying the
neighborhood of \(z\), and choose the extension of
\(P_0\) to match the specified conjugacy representative.

In particular \(\ell^{N'}\mid NP_0-1\) and the
\(S'\)-units reduce to \(\ell^{N'}\)-th powers at
\(P_0\). The quotient character on \(\F_{P_0}^{\times}\)
sending the residue tame generator to \(1\) extends to
\(E_{P_0}^{\times}\) by giving a uniformizer value zero.
It is trivial on the \(S'\)-units. Every finite idele is
a principal idele times an idele integral outside
\(S'\). The local character thus defines a finite idele
class character \(\eta\), trivial on the full local
groups at \(S'\). Through Artin reciprocity
\(x\mapsto\eta(x/\bar x)\) gives \(h_{P_0}\).
The places \(P_0,\bar P_0\) are distinct since \(P_0\)
has prime norm in the Galois CM field. Therefore
\(h_{P_0}\) sends the chosen tame generator to \(1\),
and its restriction to every decomposition group
over \(\ell\) is trivial. Modifying the Frobenius
representative by a power of the tame generator
sets \(h_{P_0}(\varphi_{P_0})=0\) if desired,
with the same image in the finite quotient.

The mirror bound has the following
form. Suppose \(X_i(J,a)\) contains a cocycle with a unit
coordinate. For each \(P\notin J\) that extends the pencil
for all slopes on row \(i\) alone, let \(Y\) allow ramification
also at \(P,\bar P\) with the old relations kept. Write
\(T\) and \(F\) for the paired evaluations at
\((\tau_P,\tau_P^{-c})\) and
\((\varphi_P,\varphi_P^{-c})\). If
\(F X_i(J,a)\subset TY\) at every such extension, then
\(\length_O X_i(J,a)\le\beta_i\). The mirror estimate uses
the conjugate pair of Frobenius tests in the global
reciprocity pairing and the scalar difference in the
balance inequality.

The algebraic count in the mirror bound is as follows.
Write \(A=(O/a)^{n_i}\), \(\rho=\rho_i\), and let \(U\)
be the intersection of the kernel of \(\rho\bmod\ell^M\)
and the kernel of the cyclotomic character modulo
\(m=\ell^{M+1}\). Let \(H_0\) be the intersection of
\(U\) with the commutator of \(G_E\) and the normal
closure of \(\gamma_i,\gamma_i^{-c}\). Set
\(H=H_0\cap cH_0c^{-1}\). It is a normal subgroup
of \(G_E\), contained in \(U\), stable under \(c\), and
contains each \([g,\gamma_i]\). This last inclusion
holds on both conjugate sides since the two actions
of \(\gamma_i,\gamma_i^{-c}\) are scalar.
Let \(z_0=\tau_{P_0}\); both \(z_0,z_0^c\) lie in
\(U\). For a cocycle \(y\) of
the strict module with a unit coordinate, consider
additive homomorphisms \(x\colon U\to\operatorname{Hom}(A,\Q/\Z)\)
satisfying
\[
x(gug^{-1})(v)
=x(u)(\epsilon(g)\rho(g)^{-1}v).
\]
The symmetry to be supplied by the two reciprocity
tests is, for every \(h\in H\) and \(t\in O\),
\begin{equation}\label{eq:fit-isotropic-coset}
x(z_0h)(t y(z_0h))=x((z_0h)^c)(t y((z_0h)^c)).
\end{equation}
Given this symmetry, the number of possible restrictions
\(x|_U\) is at most \(|A[d_i]|\), with the scalar
difference \(d_i\) of the local length estimate.

Indeed choose \(g_0\) so that one coordinate of \(y(g_0)\)
is a unit and set \(\tau=[g_0,\gamma_i]\).
Since \(y(\gamma_i)=0\), the cocycle identity gives
\(y(\tau)=(1-s_i)y(g_0)\), with a unit coordinate.
Both \(x\) and \(y\) are additive on \(U\).
Take the second difference of
\eqref{eq:fit-isotropic-coset} in \(b,k\in H\).
The resulting cross terms, for \(k=g\tau g^{-1}\), give
\[
\begin{aligned}
&x(b)(t\rho(g)y(\tau))
+x(\tau)(t\epsilon(g)\rho(g)^{-1}y(b))\\
&\qquad=x(b^c)(t\rho(g^c)y(\tau^c))
+x(\tau^c)(t\epsilon(g^c)\rho(g^c)^{-1}y(b^c)).
\end{aligned}
\]
Replace \(g\) by \(\gamma_i g\). Then the first and last
terms have \(t\) multiplied by \(s_i\), and the other
two by \(s_i^{-1}\). Subtract the original equation
at \(s_i^{-1}t\). As \(s_i-s_i^{-1}\) is a unit, this gives
\begin{equation}\label{eq:fit-isotropic-cross}
x(b)(t\rho(g)y(\tau))
=x(\tau^c)(t\epsilon(g^c)\rho(g^c)^{-1}y(b^c)).
\end{equation}
The vectors \(\rho(g)y(\tau)\) span \(A\) over \(O\)
by the matrix-span property and the unit coordinate.
It follows that two homomorphisms with the same
\(x(\tau^c)\) agree on \(H\). They agree on all of \(U\)
because, for \(u\in U\),
\(x([u,\gamma_i])(v)=x(u)((1-s_i^{-1})v)\).

Take \(b=\tau^c\) in \eqref{eq:fit-isotropic-cross}.
Replacing \(g\) by \(g\gamma_i'\) multiplies the argument
on the left by \(\alpha_i\) and on the right by
\(\epsilon((\gamma_i')^c)\alpha_i'\).
Subtracting the original identity with that latter scalar
inserted into \(t\) shows that \(x(\tau^c)\) vanishes on
\(d_i A\). Its choices are bounded by
\(\lvert\operatorname{Hom}(A/d_i A,\Q/\Z)\rvert
=\lvert A[d_i]\rvert\).
This proves the count under the stated symmetry.

\paragraph{Split tests.}
Put \(B=S\cup J\cup\bar J\), and let \(C_v\) be
the full module of allowed local cocycles, before
imposing the global normalization at \(\gamma_i\).
At \(v\in S\) use \(C_{i,v}\) on the decomposition
group of least length. At \(B\setminus S\) impose
the old ties on the chosen inertia and Frobenius
generators or their conjugates. These local modules
contain the coboundaries: on an old auxiliary pair
the coefficient action is unramified, and a nonzero
slope requires trivial Frobenius action. The Frobenius value
determines the tame value by the tie, and wild inertia
has zero value. Hence \(|C_v|\le |A|\) at these
latter places.

Take \(K\) to be the fixed field of \(U\). Choose
a finite set \(T\) of places of \(E\) containing \(B\),
the ramification of \(K\) and the primes dividing
\(m\), so that the class group of \(K\) becomes
trivial upon localization at all the places above
\(T\). The \(m\)-th roots of these localized units
of \(K\) generate a finite Galois extension of \(E\).
For each possible action of \(U\) on these roots,
choose a distinct test prime outside \(T\), split in
\(K/E\), and orient its tame generator by a fixed
primitive \(m\)-th root.
Let \(D\) be the set of \(d\) test primes. Let \(Y_D\)
be the cocycles with the \(C_v\) conditions, unramified
outside \(B\cup D\), and let \(Y_\varnothing\) impose
unramifiedness also at \(D\).
Write \(\pi(g)\) for the test index for \(g\in U\).
The power-residue and corestriction argument of
Section~\ref{subsec:fo-ordered-places} applies to
the \(U\)-trivial module \(A\). Drop the condition
\(y(\gamma_i)=0\) when forming the evaluation
annihilator. Local coboundaries satisfy the other old
relations by unramifiedness and the scalar-action
conditions on the slopes. An annihilator \(w=(w_j)\)
of the old tame evaluations thus gives
\(x(g)=w_{\pi(g)}\) with the equivariance above.
This restriction determines \(w\), since each index
is attained. For any cocycle \(y'\) with ramification
added at distinct new split places and with the old
local conditions, the sum of \(x(\varphi)(y'(\delta))\)
there is zero. Here each \(\varphi\in U\) and \(\delta\)
has the fixed tame orientation.

\paragraph{The prescribed conjugate pair.}
Fix \(h\in H\) and \(t\in O\). At \(z_0h\) take a
neighborhood on which the functions
\[
g\longmapsto x(g)(t y(g)),\qquad
g\longmapsto x(g^c)(t y(g^c))
\]
are constant, with \(g,g^c\in U\) and all old
character values constant. Each old character \(h_R\)
vanishes on \(H\), and takes the value
\(\mathbf 1_{R=P_0}\) on \(z_0\). To find a new place
in this neighborhood, repeat the one-prime construction
with the additional requirement that the new character
vanish on the full decomposition groups at all earlier
places other than \(P_0\). Include these places,
their conjugates and those above \(\ell\) in the set
used to kill the class group, and choose the remaining
class-group representatives away from the excluded
primes. The localized units are ordinary local units
at \(P_0\) and at the inertia places of
\(\gamma_i,\gamma_i^{-c}\). Thus \(z_0h\) fixes the
unit-root extension, because it belongs to the normal
closure of these inertia groups. Chebotarev gives a
prime-norm \(P\) outside the old places, \(S_0\), the
exceptional set for the pairing, and their conjugates,
with Frobenius \(\varphi\) in the chosen neighborhood
and trivial on the unit-root extension. Avoid
ramification in a finite quotient defining the
neighborhood so that all lifts of its Frobenius
belong to the neighborhood. The resulting
anticyclotomic residue character has the prescribed
trivial restrictions. Its tame generator \(\tau_P\)
has value one, so we may choose the lift \(\varphi\)
with character value zero. These data extend the
pencil for every slope on row \(i\).

By the assumed inclusion of paired evaluations there
is one relaxed cocycle \(y'\) with
\[
y'(\tau_P)=y(\varphi),\qquad
y'(\tau_P^{-c})=y(\varphi^{-c}).
\]
Take an \(m\)-oriented tame generator \(\delta\) at
\(P\). Then \(\delta^{-c}\) has the same orientation
at \(\bar P\), since complex conjugation inverts the
fixed \(m\)-th root and the inverse compensates.
As \(\rho\) is unramified there and \(mA=0\), the
pair of inertia maps factors through the cyclic tame
quotient of order \(m\). There is a common integer
\(k\) such that the paired evaluations on
\((\tau_P,\tau_P^{-c})\) equal \(k\) times those on
\((\delta,\delta^{-c})\). Apply the two-place sum to
\(tk y'\) and to the arithmetic Frobenii
\((\varphi,\varphi^c)\). This gives
\[
0=x(\varphi)(t y(\varphi))
+x(\varphi^c)(t y(\varphi^{-c})).
\]
Since \(\varphi^c\in U\), the last value of \(y\) is
\(-y(\varphi^c)\). The choice of neighborhood now
gives \eqref{eq:fit-isotropic-coset}.

\paragraph{From the annihilator to the length.}
Write \(A^*=\operatorname{Hom}(A,\mu_m)\) with its
dual Galois action. The Selmer conditions for \(Y_D\)
in cohomology are the images of \(C_v\) at \(v\in B\),
the full \(H^1\) at the test primes, and the unramified
conditions elsewhere. At a finite place outside \(B\cup D\)
the unramified subgroups annihilate one another, since their
cup factors through the residue-field Galois group of
cohomological dimension one. Each has the order of its
invariant group by the kernel and cokernel of Frobenius minus
one. The local Euler characteristic and Tate duality then
make them exact annihilators. A class for the dual conditions
is unramified away from \(B\) and vanishes locally at
the test primes. Its restriction to \(K\) has Kummer
coordinates of orders dividing \(m\). Those coordinates
are represented by units in the chosen localization:
valuations elsewhere are multiples of the corresponding
orders, and the localized class group is trivial.
All the actions on the roots of these units are tested
by \(D\), including those of the \(r\)-th roots for
\(r\mid m\), since they are powers of the \(m\)-th roots.
Since the original class vanishes locally there, its
restriction to \(K\) is zero. It is therefore
inflated from \(G_E/U\). The image of \(\gamma_i\)
is central in this quotient and acts on \(A^*\) as
\(s_i^{-1}\). For a cocycle \(b\) of the quotient the
cocycle rule gives
\[
(s_i^{-1}-1)b(g)=(g-1)b(\gamma_i).
\]
Since \(s_i^{-1}-1\) is invertible, \(b\) is a
coboundary. The dual Selmer group and the global
invariants of \(A^*\) are both zero.

Apply the Greenberg--Wiles formula
\cite[Lemma~3.2 of the preprint]{IyengarKhareManningUrban}
over \(E\) to the finite \(\Z_\ell\)-module \(A\).
Its Tate dual is \(A^*\), since \(m\) kills \(A\).
Use the places in \(B\), the test places, and the complex places
of \(E\), and pass back from cohomology classes to cocycles.
A finite place \(v\in B\)
contributes \(|C_v|/|A|\) after accounting for the
local coboundaries. Each split test contributes
\(|A|\), since the local action is trivial, \(m\)
divides the residue cardinality minus one, and local
reciprocity gives \(|A|^2\) for the full \(H^1\).
Each complex place contributes \(|A|^{-1}\).
The quotient of global invariants and the number of
global coboundaries combine to give \(|A|\).
Thus, with \(f\) the number of complex places,
\[
|Y_D|\ |A|^{|B|+f}=|A|^{d+1}\prod_{v\in B}|C_v|.
\]
The kernel of the joint tame evaluation on \(Y_D\)
is \(Y_\varnothing\), and its image has order
\(|A|^d/|W|\), where \(W\) is its annihilator.
Evaluation of the global coboundaries at \(\gamma_i\)
is onto \(A\), so imposing \(y(\gamma_i)=0\) on
\(Y_\varnothing\) divides the order by \(|A|\).
The strict module \(X_i(J,a)\) is contained in this
kernel.
The preceding count gives \(|W|\le |A[d_i]|\).
Consequently
\[
|X_i(J,a)|\ |A|^{|S|+f}
\le |A[d_i]|\prod_{v\in S}|C_{i,v}|.
\]
Taking \(O\)-lengths gives \(\length_O X_i(J,a)\le
\beta_i\), by the local balance inequality and
\(\length_O A[d_i]\le n_i\operatorname{ord}_O(d_i)\).

These assertions give a bound \(J_0\), independent of \(N'\),
for the size of a pencil with
\begin{equation}\label{eq:fit-tied-length}
\length_O X_i(J,\ell^M)\le\beta_i
\quad\text{for every }i .
\end{equation}
Indeed, induct on the length of \(O/a\), starting with the
unit ideal and the one-prime pencil. Write the next divisor as
\(\varpi a\), with \(\varpi\) a uniformizer of \(O\).
Restrict to pencils with the bounds at \(a\) and with
\(|J|+\sum_i\length_O X_i(J,\varpi a)\) below a uniform
integer. Such pencils exist because an old pencil
qualifies. For it, imposing zero at both tame generators
of every new pair injects the remaining module into
cocycles unramified off \(S\). The evaluation loss is at
most \(2|J|\sum_i n_i\length_O(O/\varpi a)\). Both bounds
are independent of \(N'\). Choose a pencil in this class
minimizing the sum of lengths at \(\varpi a\).

If a row exceeds \(\beta_i\) there, some cocycle has a unit
coordinate. Otherwise division by \(\varpi\) embeds the
whole row module into the one modulo \(a\). By the mirror
bound there is an extension \(P\) for which
\(X_i(J,\varpi a)\cap F^{-1}(TY)\) is proper.
The exact kernel of \(T\) on the relaxed module \(Y\) is
the old strict module, by tame inertia detection at the
two places. A generic slope makes the kernel of \(T-uF\)
have length bounded by that of
\(\ker T\cap F^{-1}(TY)\). The same slope works at \(a\)
and \(\varpi a\), since each quotient excludes at most
\(2n_i\) residues of the inverse slope. Indeed, let
\(K=\sum_{s\in O}\ker(sT-F)\), so \(F(K)\subset T(K)\).
Present \(T(K)\) as a quotient of a free \(O\)-module of rank
at most \(2n_i\). Lift the images of a basis to \(K\), then
lift their \(F\)-values back to the free module to define an
endomorphism. If the residue of \(s\) avoids its characteristic
roots, subtracting the endomorphism from \(sI\) gives an
invertible map, so \(sT-F\) maps \(K\) onto \(T(K)\).
Its kernel on \(Y\) lies in \(K\) and hence has the same length
as \(\ker(T|_K)\subset\ker T\cap F^{-1}(TY)\).
The residue field is large enough to avoid the excluded residues
and zero.
On all other rows give the added prime zero slope. The
sum of lengths at \(\varpi a\) decreases by at least one,
and none of the bounds at \(a\) increases. This
contradicts minimality. The uniform constraint on
\(|J|\) from the induction proves \eqref{eq:fit-tied-length}.

\subsection{Polynomial specialization}
\label{sec:fit-specialization}

Fix finitely many bounds \(B_k'\), a positive \(\delta_0\),
and bounds \(q,L,a,m\). For all sufficiently large \(N'\)
and then sufficiently large \(O\), consider integral
polynomials \(F_{k,d}\) in at most \(q\) variables,
\(1\le d\le m\), with points \(y_{k,d}\) satisfying
\(v_\ell(F_{k,d}(y_{k,d}))\le B_k'\) and
\(\ell\mid (y_{k,d,j}-1)^a\) in every coordinate. For
monic integral one-variable polynomials \(D_e\) of total
degree at most \(L\), there is one tuple of
\(\ell^{N'}\)-th roots of unity \(\zeta_j\) for which
\begin{equation}\label{eq:fit-specialization}
v_\ell(F_{k,d}((\zeta_j^d)_j))\le B_k'+\delta_0,
\qquad v_\ell(D_e(\zeta_j))\le\delta_0 .
\end{equation}

For the one-variable step take \(0<u<1\) with
\(|\ell|_\ell<u^{\ell-1}\). Suppose integral polynomials
\(G_k\) have Gauss norm of radius \(u\) at least \(y_k>0\).
If every \(\ell^{N'}\)-th root \(\eta\) fails some test
\(|G_k(\eta-1)|_\ell\ge u y_k\), set \(P=\prod_kG_k\),
\(a_j=A(j+1)\) with \(u^A<|\ell|_\ell\), and
\[
f_j(X)=(1+X)^{\ell^{j+1}}-1,\qquad u_j=u^{1/\ell^j}.
\]
For \(0\le j<N'\), index the roots of \(f_j\) by
\(\eta-1\), let \(k(\eta)\) be a failed test, put
\(b_\eta=G_{k(\eta)}(\eta-1)\), and
\(Q_\eta=P/G_{k(\eta)}\). The polynomial
\[
f_j' P^{a_j}
-\sum_{\eta^{\ell^{j+1}}=1}
\frac{f_j}{X-(\eta-1)}(Q_\eta b_\eta)^{a_j}
\]
is divisible by \(f_j\), by evaluation at its simple
roots. At radius \(u_s\) with \(s\ge j\) every root has
absolute value less than \(u_s\), by the valuation of a
primitive \(\ell\)-power root minus one. The norm of the
error sum is strictly less than
\(|\ell|_\ell^{j+1}\|P\|_{u_s}^{a_j}\), since
\(|b_\eta|_\ell<u\|G_{k(\eta)}\|_{u_s}\).
Hence the norm of the quotient by \(f_j\) at this
radius is
\[
|\ell|_\ell^{j+1}u_s^{-\ell^{j+1}}\|P\|_{u_s}^{a_j}.
\]
Monotonicity of the quotient's Gauss norm from \(u_j\)
to \(u_{j+1}\) yields
\[
\log\|P\|_{u_{j+1}}-\log\|P\|_{u_j}
\ge\frac{(\ell-1)(-\log u)}{A(j+1)} .
\]
The left side telescopes to at most
\(-\sum_k\log y_k\), by integrality. The harmonic sum of
the lower bounds gives a contradiction for large \(N'\).
All thresholds are independent of the degrees of the
\(G_k\).

For the multivariate statement take \(u\) so close to one
that \(u^{q+L+\ell+ma+1}>\max(|\ell|_\ell,\ell^{-\delta_0})\).
Fix the coordinates one at a time. For a test in power
\(d\), read the next coordinate as \((1+X)^d\). Some
\(d\)-th root \(\eta\) of its old coordinate \(y\) has
\(|\eta-1|_\ell\le u\), since the product of these absolute
values is \(|y-1|_\ell\le|\ell|_\ell^{1/a}<u^d\).
Thus the radius-\(u\) Gauss norm is at least the old
evaluation bound for this test. The one-variable result
keeps every bound with a factor \(u\) loss. Also include
\(\prod_e D_e(1+X)\), whose Gauss norm is at least \(u^L\)
by monicity. Each of its factors at the chosen unit
root has norm at most one. The resulting product lower
bound \(u^{L+1}\) gives the individual bounds for \(D_e\).
There are at most \(q\) coordinate steps, so \(u^q\)
absorbs all their losses within \(\delta_0\).

There is a polynomial bound for the normalized length
of each of the twisted cocycle modules modulo \(\ell^M\).
For the twist parameters \(Y_P\) use the formal action
\(\prod_P Y_P^{h_P(g)}\rho_i(g)\), with representatives of
the exponents in \([0,\ell^{N'})\). At a point with
\(Y_P^{\ell^{N'}}=1\bmod\ell^M\) this is an action
modulo \(\ell^M\). The action factors through a fixed
finite quotient outside \(S\cup J\cup\bar J\).
On the open normal kernel of that quotient a cocycle
is an additive homomorphism of exponent dividing
\(\ell^M\). Its maximal abelian quotient of this
exponent unramified outside the induced finite set is
finite by class field theory. Thus the cocycles can be
read on one finite set of group coordinates at all
specializations. The cocycle identities and the
additional relations are polynomial linear equations
on these coordinates. Include \(\ell^M\) times each
coordinate relation. At a prescribed point, choose a
basis of the specialized row module over \(O\) and lift
that basis to rows of polynomial equations. The
determinant of the lifted rows has valuation equal to
the normalized length there by Smith normal form. At
any other point the full relation module contains these
rows, so its cocycle length is at most that valuation.
The inequalities hold over enlarged coefficient rings
as well.

\subsection{Value families and the Euler factors}
\label{sec:fit-euler-insertion}

Fix a ramified pair \(P=(\nu,z)\). At a selected modulus
\(I\), allow the residue character to be trivial at a place
of \(I\). Write \(q_I=\prod_{w\in I}Nw\). We use a function
\(F_I(\xi)\) of tame characters at this modulus satisfying
\begin{equation}\label{eq:fit-group-ring}
F_I(\xi)=\sum_{a\in A_I} c_a\,\xi(u_a),
\qquad u_a\in U(1)(\A_f),
\qquad |\iota(c_a)|_\ell\le1\quad(\ell\nmid q_I)
\end{equation}
for all embeddings \(\iota\) at the specified primes.
The sets and coefficients in this expansion are fixed
at \(I\). The function at the empty modulus is nonzero
at the trivial character. Put
\[
K_z=\begin{cases}\{0\},&z\ge2,\\ \{0,1\},&z=1.\end{cases}
\]
At a new split place \(w\) of norm \(q\) let \(\xi\)
remain the same character, unramified at \(w,\bar w\),
and set \(u=(\nu\xi)^{\rm bc}(\varpi_w)\). The formula at
the enlarged modulus is
\begin{equation}\label{eq:fit-euler-law}
F_{I\cup\{w\}}(\xi)
= F_I(\xi)
\prod_{k\in K_z}\prod_{\delta\in\{1,-1\}}
(1-u^\delta q^{k-z}).
\end{equation}

For \(z\ge2\), let \(\widetilde\Xi_{P,\xi}\) be
\(\Xi_{P,\xi}\) scaled by
\(\kappa_0^{2z}(\bar\pi_g c_{\rm jet})^{b_P}\), where
\(b_P=\sum_v(c(v)-z)\). Use
\[
F_I(\xi)=\frac{M_gD_P^2}{q_I^{\,2z-1}}
\|\widetilde\Xi_{P,\xi}\|^2,\qquad
D_P=g^{4fz}(gd)^{b_P}.
\]
The kernel for this lift uses the indicator of the first
basis vector modulo the chosen places and of first
coordinate \(1\) modulo \(I\). The class sum on \(I_1\)
expands over classes at the fixed marked level and
over \(A\in\prod_{w\in I}\F_w^\times\), using a lift
of \(A\) at the places in \(I\). This follows by
expanding the indicator of the nonzero first
coordinate into its \(A\)-indexed translates of
the indicator of \(1\). The residue-character factors
are absorbed into the kernel at the translated
source point. The resulting source set, say \(S_I\),
is independent of the character. Its source
stabilizers at the fixed marked level are trivial.
Replacing \(\nu\) by \(\nu\xi\) multiplies the point
kernel at \(g\in S_I\) by \(\xi(\det g)^{-1}\), since
the receiver multiplier is independent of \(\xi\).
Thus the square of the norm is a sum of pairings
of the kernels at \(g,g'\), times the character
on the corresponding determinant quotients.

Apply the integral jet estimate to the point datum at
each source point. For the Fourier denominator the
integer is \(g\), since \(q_Ig\) belongs to the
rank-one modulus. The Fourier estimate in rank \(2z\)
gives \(g^{4fz}\), and the degree-\(b_P\) jet estimate
gives \((gd)^{b_P}\). At a prime outside \(q_I\)
the scaled kernels with factor \(D_P\) are therefore
integral in the receiver lattice at every embedding.
The receiver class pairing is a sum of their local
pairings divided by the class stabilizer orders. In
the conjugate kernel use the embedding composed with
complex conjugation. The factor \(M_g\) clears the
stabilizer orders, and \(q_I^{2z-1}\) is a unit. This
gives the integrality in \eqref{eq:fit-group-ring}.

\paragraph{The normalized rank-one value.}
Put \(n=2z\), \(d_v=c(v)-z\) and \(S_I=\mathcal M\cup I\).
Use the pair \((I_1,I_n)\) with splitting characters
\(1\) and \(\nu\xi\upsilon_1^z\), and write \(\Xi_{P,\xi}\)
for its unscaled class-sum lift, also for those \(P\) used
only in the value estimates. At a place of \(\mathcal M\)
the finite vector is the indicator of the prescribed
column \(e_1\). At a place of \(I\), expansion over
\(A\in\F_w^\times\) in the lift of the constant makes its
finite vector \((q-1)1_{\{Y_1=1\}}\), with \(q=Nw\). Indeed
the \(A\)-summands are right translates in the source of
the test \(Y_1=1\). Each gives its lift by invariance of
the quotient measure and the constant source form. The
source class sum uses the principal level only at
\(\mathcal M\), so this averaging leaves its source
class-volume factor unchanged.

Apply the graph integral in \eqref{eq:rallis-comparison-doubling}
to the lift of \(1\) with these finite data and highest
polynomial \(\prod_v X_{v,1}^{d_v}\). The doubled group has
a maximal isotropic space of rank one, the receiver is
definite and \(n>2\). Thus the convergent Siegel--Weil
identity with probability receiver measure applies
\cite[Theorem~2.1(1)]{LiuArithmeticTheta}. The rational
Lagrangians in the doubled source are graphs because
\(I_1\) is anisotropic. Their unfolding gives the integral
of the oscillator matrix coefficient against the constant
source pairing. Returning to the manuscript quotient measure
contributes \(\vol[U(I_n)]\), and the source pairing of
\(1\) with each translate is \(\vol[U(I_1)]\).
At infinity the polynomial character on the source cancels
the weight of the splitting character. Its matrix coefficient
there is the constant \(\prod_v d_v!\), since the Gaussian
has norm one in the Fischer pairing. Conversion from the
scalar receiver Petersson norm to the Weyl class-sum norm
multiplies by \(d_c[K_{0,n}:K_{\rm rec}]\), where
\(d_c=\prod_v\binom{n+d_v-1}{d_v}\). Conversion on the
source multiplies the squared norm by
\([K_{0,1}:K_{\mathcal M,1}]^2=\prod_{w\in\mathcal M}(Nw-1)^2\).

The finite linear functional on the first row of the
named data has value one on their support. Thus at a
selected split place the coefficient vanishes unless the
source scalar is a unit congruent to one. It is the
squared norm of the finite vector on that subgroup.
Each residue column has mass \(q^{-n}\), and the source
subgroup has multiplicative mass \((q-1)^{-1}\).
The receiver indices at \(\mathcal M\) and \(I\) are
\(q^n-1\) and \((q^n-1)/(q-1)\), by counting nonzero
vectors and lines, respectively. The resulting factors are
\[
\begin{array}{ll}
w\in\mathcal M:
&(q-1)^2 (q^n-1)q^{-n}/(q-1)
=(q-1)(1-q^{-n}),\\[2pt]
w\in I:
&\dfrac{q^n-1}{q-1}(q-1)^2q^{n-1}q^{-n}/(q-1)
=q^{n-1}(1-q^{-n}).
\end{array}
\]
Here the square at \(\mathcal M\) comes from the source
class sum. The square at \(I\) comes from the averaged
test vector on \(q^{n-1}\) columns.

At an unmarked split pair take the finite vacuum
\(1_{\OO_w^n}\). Write \(u=(\nu\xi)^{\rm bc}(\varpi_w)\).
For source valuation \(a\in\mathbb Z\), the oscillator
half-density times the mass of the intersection of the
two integral boxes is \(q^{-|a|n/2}\). In fact the integral
of \(1_{\OO_w^n}(Y)1_{\OO_w^n}(\varpi_w^aY)\) is
\(q^{n\min(a,0)}\), and the half-density is \(q^{-an/2}\).
The unitary factor is \(u^{-a}\), because the splitting
power \(\upsilon_1^z\) cancels the Weil multiplier
\(\upsilon^{-n}\) on base change. With volume one on the
source unit subgroup, summing the valuations gives
\[
\sum_{a\in\mathbb Z}u^{-a}q^{-|a|z}
=\frac{1-q^{-2z}}{(1-uq^{-z})(1-u^{-1}q^{-z})}.
\]
At a nonsplit place the source is compact, fixes the
vacuum, and gives a factor one. The local base change
is trivial on a uniformizer from \(E^+\), and \(Nw=q^2\)
if the residue size below is \(q\). The ratio of the
local \(L\)-factor to the local factor of
\(\zeta_{E^+}(2z)\) is therefore one there as well.
All these products are absolutely convergent for \(z\ge2\).
The unscaled norm consequently is
\begin{equation}\label{eq:fit-rank-one-exact-norm}
\begin{aligned}
\|\Xi_{P,\xi}\|^2
&=\frac{\vol[U(I_n)]\,\vol[U(I_1)]}{\zeta_{E^+}(2z)}
\prod_{w\in\mathcal M}(Nw-1)\\
&\quad{}\times
\left(\prod_v d_v!\right)d_c\,
q_I^{n-1}L^{S_I}(z,(\nu\xi)^{-1}).
\end{aligned}
\end{equation}
The \(L\)-value here is positive by the displayed
conjugate-pair products and the nonsplit factors.
The scaling from \(\Xi_{P,\xi}\) to \(\widetilde
\Xi_{P,\xi}\) is independent of \(I,\xi\). It follows
from \eqref{eq:fit-rank-one-exact-norm} that \(F_I(\xi)\)
is a fixed positive constant times \(L^{S_I}(z,(\nu\xi)^{-1})\).
This holds for every tame character at the selected modulus.
Enlarging \(I\) while keeping the character fixed erases
exactly the two unramified Euler factors at the new split
pair. This proves \eqref{eq:fit-euler-law} for \(z\ge2\).

At \(z=1\), put \(c'(v)=c(v)-1\) and
\(\alpha_\xi=\nu\xi\upsilon_1\) of weight \(-c'\).
Use the class sum \(\Lambda_I(\xi)\) on the definite
group of rank two at full integral level, with source point
\(1\), of the theta kernel for
\((I_2,I_2,\alpha_\xi,\alpha_\xi)\). Its archimedean
polynomial is \(\prod_v\det^{c'(v)}\). Its residue
function is \((\omega_{\nu,w}\xi_w)(\det X)\) at
each place of \(\mathcal M\cup I\), extended by
zero on singular \(X\). It is the standard vacuum
away from that set and its conjugate. Expand the
residue function over \(\operatorname{GL}_2(\OO_E/\mathfrak m)\),
where \(\mathfrak m\) is this selected modulus.
Covariance of the determinant kernel on the right
absorbs the coefficient of each residue matrix into
the translated kernel of the indicator of the identity.
The only dependence of each resulting summand on
\(\xi\) is its value on the determinant of the
translated receiver point. The class orders divide
\(M_g\), and the integral Fourier and jet estimates
give one nonzero factor \(D'_P\) independent of
\(I,\xi\). In the Fourier estimate use \(g^2\),
with \(q_Ig^2\) in the rank-two modulus. Thus
\(M_gD'_P\Lambda_I(\xi)\) has an expansion as in
\eqref{eq:fit-group-ring}. Its square modulus does
also. If a linear sum has coefficients \(d_a\) and
points \(v_a\), the coefficients and points for its
square modulus are \(d_a\overline{d_b}\) and
\(v_av_b^{-1}\). Set
\[
F_I(\xi)=|M_gD'_P\Lambda_I(\xi)|^2.
\]
\paragraph{The endpoint and its change of modulus.}
Suppose first that the tame part of \(\xi\) is nontrivial
at every place of \(I\). This condition is vacuous for
\(I=\varnothing\). The tame part \(\chi\) of
\(\alpha_\xi=\nu\xi\upsilon_1\) is then nontrivial precisely
on \(S_I\). Take \(W=V=I_2\), \(U=I_0\) and \(d=1\)
in Proposition~\ref{thm:comparison-theta-exchange}.
Use \(d_v=c(v)-1\) stacked determinants, with no prescribed
upper rows, and take the second splitting character to be
\(\alpha_\xi\). The comparison character is
\(\alpha_\xi^{-1}\upsilon_1=(\nu\xi)^{-1}\), of weight
\(c(v)\ge1\). The partner of the determinant function
\(\Phi(X)=\chi(\det X)\) is the unit datum on the empty
matrix, since \(x(k)=k^{-1}\) at these ranks.
The real polynomial on the rank-zero pair is one.
Its vacuum evaluates to one, and its quotient has
measure one, by the counting convention and the full
stabilizer normalization. Both real and finite full
compact groups on the definite rank-two side have volume
one, so the left-hand side is the very class sum
\(\Lambda_I(\xi)\).

The normalizing scalar \(\gamma_{I,\xi}\) consequently
satisfies \(\gamma_{I,\xi}\Lambda_I(\xi)=1\).
By the determinant matching formula,
\[
|\gamma_{I,\xi}|^2=
\frac{C_P}{\Pi_{S_I}((\nu\xi)^{-1},1)} .
\]
Here \(C_P>0\), since the rank-zero value is one, and
\(C_P\) depends on the fixed field, frames and polynomial.
The endpoint constant in this specialization is the
one of Section~\ref{sec:exchange-one-plane}. In its
equal-rank calibration the two applications to \(I_2\)
end at \(e=1\) and \(e=-1\), with
\(e=\dim V-\dim W/2\). The critical one-plane terms at
\(e=0,-1\) have Mellin arguments \(1+\sigma,1-\sigma\)
after the two Poisson polarizations. Taking their
\(s=2\) integrable sides gives absolute bounds on
\(\sigma=-2,1\) for \(e=0\) and on \(\sigma=-1,2\) for
\(e=-1\). The periodized sums are the same in both
polarizations and the endpoints dominate \(\sigma=0\).
Thus their \(s=1\) value is the limit of the entire
finite Tate factor on \(s>1\), as in
\eqref{eq:exchange-line-mellin}. In the stated Haar
measure the finite Gauss norm supplies \(\prod_{w\in
S_I}(Nw)^{-1}\), and the uniformizer shift in the
Mellin variable supplies \(\prod_{w\in S_I}(Nw)^2\)
at \(s=1\). The remaining cone and Haar factors are fixed.
Hence \(\Pi_{S_I}((\nu\xi)^{-1},1)\) has the normalization
of \eqref{eq:exchange-normalized-values}. When the tame support of
\(\xi\) is \(I\), this gives
\begin{equation}\label{eq:fit-euler-endpoint}
|\Lambda_I(\xi)|^2
= C_P^{-1}\left(\prod_{w\in\mathcal M}Nw\right)
q_I\,|L^{S_I}(1,(\nu\xi)^{-1})|^2 .
\end{equation}
In particular \(F_\varnothing(1)\ne0\).

For a change of selected modulus with the character fixed,
let \(w,\bar w\notin S_I\cup\bar S_I\) and keep the
notation \(q,u\) of \eqref{eq:fit-euler-law}.
The normalized rank-two Frobenius scalar is \(a_w=qu\).
Indeed \(\alpha_\xi^{\rm bc}\upsilon^{-2}=(\nu\xi)^{\rm bc}\).
For a subspace \(U\subset\F_w^2\) of dimension \(j\), let
\(B_U\) have elementary divisors \(1,\varpi_w\) with
multiplicities \(2-j,j\) and satisfy
\(\ker\bar B_U=U\). The finite Weil action of the
receiver coset \(B_U^{\mathsf t}\) on \(1_{\OO_w^{2\times2}}\)
tests \((B_U^{\mathsf t})^{-1}Y\) for integrality, with
multiplier \(a_w^j\). This is equivalent to \(Y\) integral
and \(U\subset\ker(\bar Y^{\mathsf t})\). Thus on this test
the Hecke polynomial at \(X\) acts by the multiplier
\[
\sum_{U\subset\ker(\bar Y^{\mathsf t})}
(-Xa_w)^{\dim U}q^{\dim U(\dim U-1)/2}
=\prod_{j=0}^{1-\operatorname{rank}\bar Y}(1-q^jXa_w).
\]
The finite formula is the subspace count in dimensions
zero, one and two. At \(X=a_w^{-1}\) it is the indicator
of invertible reduction, the correct inserted test for
the trivial residue character at \(w\). Integration
of every right translate at full level gives the
original period, in the same quotient measure at both
moduli. Counting all cosets therefore gives
\[
\Lambda_{I\cup\{w\}}(\xi)
=(1-q^{-1}u^{-1})(1-u^{-1})\Lambda_I(\xi).
\]
Taking the squared complex modulus and using
\(\bar u=u^{-1}\) gives the factors \(1-u^\delta q^{k-1}\),
\(k\in\{0,1\}\), \(\delta=\pm1\).
This proves \eqref{eq:fit-euler-law} for every permitted
insertion into the selected modulus.

For a twist \(\xi\) with exact tame support \(I\),
the same is true of \(\xi^s\) for \(s=\pm1\).
Equations \eqref{eq:fit-rank-one-exact-norm} and
\eqref{eq:fit-euler-endpoint} give
\begin{equation}\label{eq:fit-measure-ratio}
\frac{F_I(\xi^s)}{F_\varnothing(1)}
=q_I^{a_z}\mathcal R_P(\xi,s)^{a_z+1},
\qquad
a_z=\begin{cases}0,&z\ge2,\\1,&z=1.\end{cases}
\end{equation}
For the group-ring expansion choose \(y_a\) with
\(u_a=y_a/\bar y_a\) and let \(\gamma_a\) be an
Artin representative of \(y_a\). If \(\chi_\ell\) is
the inverse avatar of \(\xi\), set
\[
V_{P,s}(I,\chi_\ell)
=\sum_{a\in A_I}\iota(c_a)\chi_\ell(\gamma_a)^{-s}
=\iota(F_I(\xi^s)).
\]
The equality uses local reciprocity for the inverse avatar.
The polynomial and its coefficients work also when the
character is allowed at \(I\) with smaller support.
In particular \(V_{P,s}(\varnothing,1)\ne0\).
The coefficients at \(I\) are \(\ell\)-integral when
\(I\) is auxiliary. The auxiliary Galois characters
take unit values, since their continuous images are compact.

Use the auxiliary characters \(\nu_{P,k,\delta}\) from
the algebraic Hecke characters
\((\nu^{\rm bc})^{-\delta}|\cdot|_{\A_E}^{\,k-z}\),
where \(k\in K_z\) and \(\delta=\pm1\).
With uniformizers corresponding to inverse arithmetic
Frobenius, the Euler factor at an allowed new place \(w\)
for \(\xi^s\) is
\[
1-\nu_{P,k,\delta}(\varphi_w)\chi_\ell(\varphi_w)^{s\delta},
\qquad
\nu_{P,k,\delta}(\varphi_w)
=\iota\bigl(\nu^{\rm bc}(\varpi_w)^\delta q^{k-z}\bigr).
\]
If all factors of the form
\(1-\nu_{P,k,\delta}(\varphi_w)\chi_\ell(\varphi_w)^{\pm1}\)
have valuation at most \(c'\), the increase of valuation
of \(V_{P,s}\) on insertion is at most \(8c'\), a common
bound for the two ranks and signs. At the marked tame
generator \(z\) of Section~\ref{sec:fit-pencils}, the norm
shift is trivial and each \(\nu_{P,k,\delta}(z)\) is a
nontrivial root of unity of order dividing \(Nw-1\).
The identity
\[
(1-\eta)\sum_{j=0}^{n-1}(1+\eta+\cdots+\eta^{j-1})=n
\qquad(\eta^n=1,\ \eta\ne1)
\]
bounds its difference from one by
\(v_\ell(Nw-1)\le c_\ell\). This supplies the marked
value-family bound used to select \(P_0\).
Since \(q_I\) is an \(\ell\)-adic unit, for exact support
\(I\) a bound
\[
v_\ell V_{P,s}(I,\chi_\ell)
\le v_\ell V_{P,s}(\varnothing,1)+c',
\qquad c'\ge0
\]
implies \(v_\ell\iota(\mathcal R_P(\xi,s))\le c'\)
by \eqref{eq:fit-measure-ratio}.

\subsection{One character for all rows and all powers}
\label{sec:fit-one-character}

Take all the finitely many rows and the families
\(V_k=V_{P,s}\) for every ramified pair and both signs.
Let \(B_i'\) be the normalized length allowance in
\eqref{eq:fit-local-length}, so \(B_i'\le10f n_i c_\ell\).
Choose \(\delta_0>0\) with \((8J_0+2)\delta_0<c_\ell\).
Take the Frobenius at \(P_0\) close enough to the marked
generator that its two row matrices agree modulo \(\ell^M\)
with those at the marked pair. By continuity, all the
finitely many auxiliary characters satisfy the same
difference-from-one bound \(c_\ell\) at \(P_0\).

On the line for row \(i\), put \(Y_{P_0}=U\) and
\(Y_P=1+u_{P,i}(U-1)\) at the other primes. On each
value line put \(Y_{P_0}=U\) and \(Y_P=1\) elsewhere.
At \(U=1\) the tied row polynomial with the \(P_0\)-tie
omitted has valuation at most \(B_i'\) by
\eqref{eq:fit-tied-length} and the determinant bound
for dropping that tie. For a value polynomial use
initially only the modulus at \(P_0\). The insertion
estimate at \(U=1\) bounds its valuation by
\(v_\ell V_k(\varnothing,1)+8c_\ell\).

Use the one-variable specialization with the monic
characteristic polynomials of the two inverse row
matrices at each prime other than \(P_0\) and the monic linear
polynomials whose roots are the auxiliary Frobenius
values and their inverses. Their total degrees are
uniformly bounded because \(|J|\le J_0\). Thus one may
choose the line exponent \(a\) and then the pencil
exponent \(N'\ge a+2M\) in the order justified in
Section~\ref{sec:fit-specialization}. Take the resulting
\(U\) with \(U^{\ell^a}=1\). The line coordinates satisfy
\((Y_P-1)^{\ell^a}\in\ell O\) and
\(Y_P^{\ell^{N'}}=1\bmod\ell^M\), by the binomial
identity used in the specialization.

At a prime other than \(P_0\) the row loss comes from the relation
\[
(U\rho_i(\varphi_P)-1)c(\tau_P)
=(Y_P-1)c(\varphi_P).
\]
The two affine actions commute modulo \(\ell^M\):
the affine inertia action has order dividing
\(\ell^{a+2M}\) and \(N P\equiv1\bmod\ell^{N'}\).
The tie discrepancy lies in the kernel of
\(U\rho_i(\varphi_P)-1\). If the slope is nonzero then
\(\rho_i(\varphi_P)=1\bmod\ell^M\), and at zero slope
\(Y_P=1\). The same argument at the conjugate-inverse
elements gives the other determinant. Smith normal form
bounds their normalized contributions by their valuations.
The monic tests therefore give a total row loss of at
most \(2J_0\delta_0\). On a value line the character
takes value \(U\) at each Frobenius away from \(P_0\) in the
pencil. The linear
tests bound the cost of inserting the other primes by
\(8J_0\delta_0\). At the resulting line points the bounds
for the untied rows and for the values at the full modulus
are, respectively,
\[
B_i'+(2J_0+1)\delta_0,\qquad
v_\ell V_k(\varnothing,1)+8c_\ell+(8J_0+1)\delta_0.
\]

For each row choose a sharp determinant polynomial for
its untied module at its line point. For each value
test use the integral group-ring polynomial at \(J\).
Repeat each polynomial and its witness point for
\(d=1,\ldots,m\) in \eqref{eq:fit-specialization}.
Include the monic tests \(X^d-1\) in each coordinate.
The binomial divisibility gives the witness-coordinate
hypothesis there. The result is one tuple
\((\zeta_P)_{P\in J}\) of \(\ell^{N'}\)-th roots of
unity. Put
\[
\psi(g)=\prod_{P\in J}\zeta_P^{h_P(g)} .
\]
Then \(\psi^d(\tau_P)=\zeta_P^d\), with
\(v_\ell(\zeta_P^d-1)\le\delta_0\) for every \(d,P\).
Consequently all the powers have support exactly \(J\).
Their total tame valuation is at most \(J_0\delta_0<c_\ell\).
Every \(h_P\) is anticyclotomic and trivial on the
decomposition groups above \(\ell\). The norm-one idele
description of these characters gives a single tame
\(\vartheta_\iota\) with inverse avatar \(\psi\), and the
inverse avatar of \(\vartheta_\iota^d\) is \(\psi^d\).
Indeed, for every Galois element \(g\),
\[
\prod_{P\in J}(\zeta_P^d)^{h_P(g)}
=\left(\prod_{P\in J}\zeta_P^{h_P(g)}\right)^d
=\psi(g)^d .
\]
Thus the polynomial specialized at \((\zeta_P^d)_{P\in J}\)
is evaluated at the inverse avatar of \(\vartheta_\iota^d\).
Here \(Q_\iota=J\) avoids \(\ell gN\) and its conjugate.

The final specialization adds at most \(\delta_0\) to
each bound on the lines. This gives the length bound in
\eqref{eq:fit-strict-selmer} and, at the same tuple,
\[
v_\ell V_k(Q_\iota,\psi^d)
\le v_\ell V_k(\varnothing,1)+8c_\ell+(8J_0+2)\delta_0
< v_\ell V_k(\varnothing,1)+9c_\ell .
\]
The scalar at \(\gamma_i\) is unchanged because
\(\gamma_i\) lies in marked inertia and \(\psi\) is
unramified there. Over any larger coefficient ring
use the base-changed lattice. Expansion in an integral
basis of the new ring over the old one takes the
cocycle relations, the crystalline conditions and the
condition at \(\gamma_i\) to the corresponding
conditions on each coordinate. For the crystalline
condition this follows from the triviality of the
twist above \(\ell\) and tensoring with \(B_{\rm cris}\).
Dividing the resulting length by the ramification
index gives the same normalized bound. This argument
applies to the rank-\(r\) rows and the rank-one rows of
the actual untwisted source spaces, using
\(M=\lfloor rB_\ell\rfloor+1\).
