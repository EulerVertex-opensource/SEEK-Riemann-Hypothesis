---
type: proposition
title: "The finite Fourier estimates"
status: draft
source:
  kind: "original"
  location: "sections/finite-cell.tex, lines 115-491 (running text of the manuscript)"
depends_on: ["text_finite_measures_for_the_open_cell", "text_frame_coordinates_and_local_disintegration"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_denominator_constants", "def_haar_measures_on_unitary_groups", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-finite-cell"]
---

The assertions established in this passage of the running text (`sections/finite-cell.tex, lines 115-491 (running text of the manuscript)`, under the heading “The finite Fourier estimates”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

We use the following three estimates. For the first take
\(B_x\) of size one in a second depth \(\alpha'\).
For the second assume that at every contributing pair in
the unweighted majorant some ideal \(\mathfrak a_a\) with
\(a\ge j\) has volume at most \(v^2\), \(v<1\).
For the third assume \(k\ge t+10^8n^4\) and, if \(j>0\),
\(g^{-1}\in\alpha^{-1}R\).
\begin{align}
\gamma_j\int F(x)\,dM(x)&\le
e R_Z L_\alpha^{1500000n^3+1}L_{\alpha'}^{50000n^2}
&&\text{if } F^2\le e^2\mathcal D_j ,
\label{eq:finite-cell-weighted-l2}\\
F^2&\le v^{2s_0}L_\alpha^{19998n}\mathcal D_j
&&\text{for the capped majorant},\label{eq:finite-cell-floor-cap}\\
\gamma_j\int F\,dM &\le
e^t R_Z L_\alpha^{10^9n^4}
&&\text{if }F^2\le e^{2s_0}\mathcal D_j,
\quad 0<e\le1 .
\label{eq:finite-cell-shell}
\end{align}
In \eqref{eq:finite-cell-shell}, \(F\) is also bounded
by the unweighted majorant. The bound applies without
a cap when \(e=1\).

For either calculation the nonzero majorant forces
all head determinants \(P_l=\prod_{a<l}p_a\) and
\(Q_l=\prod_{a<l}q_a\) to be integral at \(S_f\).
They are leading minors of the corresponding integral
position, as in the head column computation.
Put \(B_p=\prod_{l\le j}P_l\), \(B_q=\prod_{l\le j}Q_l\)
and \(\alpha=g B_p B_q\overline{B_p B_q}\). This
makes both heads and \(g^{-1}\) of the required depth.
The head weight is
\[
H_j(p)=\prod_{l=1}^j I(P_l)^{K_h/2}1_{R}(P_l),
\qquad K_h=n^6.
\]
In the direct Fourier estimate let \(B_0=\alpha^{200n^2}\).
At each local factor let \(\eta=\xi\) if \(\xi/B_0\)
is nonintegral there and let \(\eta=B_0\) otherwise.
Then the characters agree on \(B_0^{-1}R\), and
\(\xi/\eta\in R\). Also \(w=B_0/\eta\) and \(\xi w\)
are in \(R\). In the unequal-head case use
\(\eta=\xi\) and \(w=B_0\), since the head bound
ensures \(B_0\xi\in R\).
In both cases
\[
\min(1,I(\eta))\le \operatorname{md}(w)
\operatorname{md}(B_0^{-1}),
\qquad I(\eta)\le I(\xi).
\]
Apply \eqref{eq:finite-cell-shell} with exponent
\(t+12\) and \(t=K_*=k-n^7\). Since \(w\) clears
the denominator of \(\xi\),
\(\operatorname{md}(w)\le D(\xi)^{-1}\).
This gives \(I(\xi)^{K_*/2}/D(\xi)^6\).
The remaining depth cost is at most
\(L_\alpha^{2\cdot10^9n^4}\). For \(4E\le K_h\),
\[
L_\alpha^E
\le (2/\operatorname{md}(g))^{K_h}H_j(p)H_j(q),
\]
by the formula for \(\alpha\).
Here \(n^6\ge8\cdot10^9n^4\) and
\((2/\operatorname{md}(g))^{K_h}\le b^{fn^9}\),
since \(\operatorname{md}(g)=g^{-2f}\) and \(g\le b^{23}\).
Consequently in both cases
\begin{equation}\label{eq:finite-cell-frequency}
|\mathcal I_j|
\le R_Z\,\frac{b^{fn^9}I(\xi)^{K_*/2}}{D(\xi)^6}
H_j(p)H_j(q).
\end{equation}
The shell estimate with \(e=1\) bounds the absolute
majorants and justifies the changes of integration order.

## Proof

*Transcribed verbatim: sections/finite-cell.tex, lines 115-491 (running text of the manuscript).*

\subsection{The finite Fourier estimates}
\label{sec:finite-cell-fourier}

Use \eqref{eq:open-cell-floor-form} with \(V=W_Z\). Write
\(\gamma_j(p,q)\) for its head factor and \(k_l^\Delta\) for
\(K_l^\Delta\), where \(\Delta=w_q^{-1}w_p\).
For \(\phi=1\) or \(\phi(s)=\psi(\xi h(e_j,s e_j))\) put
\begin{equation}\label{eq:finite-cell-form}
\mathcal I_j(p,q;\phi)=\mathcal I_j^{\rm loc}(p,q;\phi).
\end{equation}
Only the first \(j\) pairs carry the diagonal change \(\Delta\).
Write \(k^\Delta(y,y')=\pa{W_Z(y)}{W_Z(\Delta y')}\).

Fix a depth \(\alpha\) with \(\alpha=\bar\alpha\in R\cap(A_f^0)^\times\).
Size \(i\) means membership in \(\alpha^{-i}R\) in every
entry, and \(L_\alpha=2/\operatorname{md}(\alpha)\).
The two heads at this depth have the inverses of all
initial products of size one. On the support of the
form, \(x\) belongs to a conjugate of \(\mathsf U\)
times \(K_1\). Write \(B_x=(x-1)/g\). For a pair
\((y,yx)\) let \(\mathfrak a_a(y,x)\) be the ideal of
\(e_a^*\)-coordinates of vectors \(u\) with earlier
dual coordinates zero such that
\[
y^{-1}u\in R^r,\qquad
y^{-1}u-(yx)^{-1}u\in gR^r .
\]
The ideals are compact open. Let \(s_0=\iota-(3n+2+m_f)\) and
\(P_l(y,x)=\prod_{a<l}\vol(\mathfrak a_a(y,x))^{s_0}\).
For either pairing \(k\) the nonnegative function
\(Z_j(k;x)\) is the sum for \(j\le l\le\varrho\) of
\[
\int P_l(y,x)|k_{l+1}(y,yx)|^2
\ d(\theta_l*\cdots*\theta_0)(y).
\]
Set
\[
\mathcal D_j(x)=
L_\alpha^{3\cdot10^6n^3}
\prod_{a<j}m_a(p_a^{-1})^2
Z_0(k^1;x)Z_j(k^\Delta;x).
\]
In an absolute-value bound for \(\mathcal I_j\) denote the
resulting integrand after the \(y,\sigma,\tau\) integrations
by \(F(x)\), so the bound is \(\gamma_j\int F\,dM\).
The unweighted majorant is obtained by placing absolute
values inside all three of these integrals.

We use the following three estimates. For the first take
\(B_x\) of size one in a second depth \(\alpha'\).
For the second assume that at every contributing pair in
the unweighted majorant some ideal \(\mathfrak a_a\) with
\(a\ge j\) has volume at most \(v^2\), \(v<1\).
For the third assume \(k\ge t+10^8n^4\) and, if \(j>0\),
\(g^{-1}\in\alpha^{-1}R\).
\begin{align}
\gamma_j\int F(x)\,dM(x)&\le
e R_Z L_\alpha^{1500000n^3+1}L_{\alpha'}^{50000n^2}
&&\text{if } F^2\le e^2\mathcal D_j ,
\label{eq:finite-cell-weighted-l2}\\
F^2&\le v^{2s_0}L_\alpha^{19998n}\mathcal D_j
&&\text{for the capped majorant},\label{eq:finite-cell-floor-cap}\\
\gamma_j\int F\,dM &\le
e^t R_Z L_\alpha^{10^9n^4}
&&\text{if }F^2\le e^{2s_0}\mathcal D_j,
\quad 0<e\le1 .
\label{eq:finite-cell-shell}
\end{align}
In \eqref{eq:finite-cell-shell}, \(F\) is also bounded
by the unweighted majorant. The bound applies without
a cap when \(e=1\).

The close-pair condition contains a saturated sublattice \(Y\)
of the orthonormal rank-\(\iota\) space of rank at least
\(\iota-3\varrho\), allowing \(\varrho\) additional equations
for earlier dual coordinates. Write \(x=h^{-1}uhk_1\)
with \(u\in\mathsf U\), \(k_1\in K_1\), and let \(B\) include
this coordinate space. At \(y_0\in K\) impose that the dual
block of \(hy_0^{-1}Bw\) and the first block of
\((u^{-1}-1)hy_0^{-1}Bw\) vanish. These are at most
\(2\varrho\) equations. The former kills the remaining
blocks of the unipotent difference, so
\((y_0x)^{-1}Bw=k_1^{-1}y_0^{-1}Bw\). Intersecting their
kernel with \(R^\iota\) gives a direct summand.

In the orthonormal coordinates \(u_0\), the ideal generated
by \(Y^*u_0\) lies in \(\mathfrak a_a\) for the inverse
weight. For the positive weight, a floor value \(c\) gives
integral pairings of \(cu_0\) with \(Y\), since
\(h(z_1,z'_1)\equiv h(z_2,z'_2)\pmod g\) for two integral
close pairs. The floor ideal's volume is bounded by the reciprocal
of the content volume. In an integral basis extending \(Y\),
a content ideal \(J\) has probability at most
\([R:J]^{-\rank Y}\) at unit scale. The integral of the
content index to power \(s_0\) at size \(i\) is at most
\[
\zeta_R(\rank Y-s_0)\operatorname{md}(\alpha)^{-i(\iota-s_0)},
\qquad \rank Y-s_0\ge m_f+5.
\]

The mass on a norm fiber above orthonormal coordinates
of size \(i\) is at most \(L_\alpha^{99n(i+6)}\) after
integrating the complementary coordinates. This is the
hyperbolic-pair density calculation of
\eqref{eq:finite-cell-haar}, after subtracting a point in
each nonempty scaled fiber. For volume measure count the
remaining coordinates. The Gram and inverse basis matrices
cost at most four in the size index. For the inverse weight
over \(\theta_a\) meeting \(\mathsf Q_{a+1}K\) the size
index is at most seven, from applying a box matrix and
inverse box matrix to the fixed vector of the step. Thus
this integral costs \(L_\alpha^{10^4n}\), unchanged under
left \(\mathsf Q_{a+1}\)-cosets.

In the column of \(u_a(v,\beta)-1\) at \(e_a^*\), the
coordinates \(v,\beta-\tau_0 h(v,v)\), \(\tau_0+\bar\tau_0=1\),
are unaffected by earlier unipotents. This is the integral
choice of origin in the skew fiber of \eqref{eq:real-heis}.
If the column divided
by \(u\) has size \(i\), set \(v=uv'\). The mass factor is
\(m_a(u)\) with skew-fiber loss at most \(L_\alpha^{i+2}\)
by subtracting two skew coordinates in a common fiber.
At a split pair the larger valuation of the two components
of \(u\) bounds the skew modulus by \(\operatorname{md}(u)^{1/2}\);
at a nonsplit place the modulus is exactly this value.
For the positive weight on a shell, the difference
\[
g^{-1}\bigl(y_0x(y_0x')^{-1}-1\bigr)
=y_0(B_x-B_{x'})(y_0x')^{-1}
\]
has size at most fourteen. The preceding rank, fiber and
skew bounds then cost \(m_a(g)L_{\alpha'}^{4600n}\) in one step.

After a Weyl change the unipotent column is scaled by
\(-1/\bar p_a\). The minor in head columns \(0,\ldots,a\)
and rows given by the first \(a\) dual rows and one more
row is \((p_0\cdots p_a)\) times the corresponding entry
of the last dual column of the frame change. The earlier
columns have triangular determinant one. In two box
representatives those minors have size at most \(9n\).
The head hypothesis then bounds the column, \(p_a\), and
\(p_a^{-1}\) by size \(10n\), using consecutive leading minors.
Integrate inverse content weights in each such scaled
unipotent column. The two boxes and skew integration cost
at most \(2\cdot99n(20n+10)+20n+2\) in the exponent
per step. Iterating over \(\eta_{<j}\) bounds the inverse
\(P_j\)-weight integral by
\(L_\alpha^{10^6n^3}\prod_{a<j}m_a(p_a^{-1})\).
The other factors are fixed by \(\mathsf Q_j\).

For the capped estimate, let \(B_l(y)\) be the sum of the
remaining weighted squares from \(l\) with first integration
against \(\theta_l\). Its two terms are the current
\(P_l|k_{l+1}|^2\) and the continuation \(B_{l+1}\).
Insert \(P_l^{1/2}P_l^{-1/2}\) before Cauchy--Schwarz.
At the first capped floor the ratio
\(P_{l+1}/P_l=\vol(\mathfrak a_l)^{s_0}\) gives \(v^{2s_0}\)
in the square. Otherwise use the continuation and integrate
the inverse weight, giving at most
\(L_\alpha^{10^4n\varrho}\) in the squared estimate.
Use ordinary floor mass for the other pairing, costing at
most \(L_\alpha^{9999n}\) before squaring. In the product
over \(M_j\), pair each \(B_j\) with the other side's inverse
\(P_j\) by Cauchy--Schwarz. The two inverse integrations
give the \(m_a(p_a^{-1})\) factors and fit, with the capped
losses, in \(L_\alpha^{3\cdot10^6 n^3}\) in \(\mathcal D_j\).
This proves \eqref{eq:finite-cell-floor-cap}.

To integrate \(Z_j\), change \(yx\) to \(y'\) in summand
\(l\) and disintegrate \(M=\eta_{<l}*\rho_l\).
The modulus of \(k_{l+1}\) is invariant under this unipotent
translation, so integrating the positive weights costs
\(\prod_{a<l}m_a(g)L_{\alpha'}^{4600n}\). The surviving square
is restricted to \(\eta_{<l}\)-cosets meeting the shell.
Use \(\rho_l=\eta_l*\rho_{l+1}\) to compare successive squares.
For \(l\ge j\) the head twist commutes with \(n_l(v,\beta)\).
Splitting off \(\theta_{l+1}\) gives
\[
k_{l+1}(y,n_l(v,\beta)y')
=\int\psi\bigl(-g^{-1}h(v,\sigma^{-1}e_{l+1})\bigr)
k_{l+2}(\sigma y,\sigma y')\,d\theta_{l+1}(\sigma).
\]
Here \(e_\varrho=z\). The amplitude descends to the orbit of
\(e_{l+1}\), since the later stabilizers fix it. Center the
\(\eta_l\)-integral at a contributing position. The relative
difference above bounds the centered column, divided by \(g\),
by size fourteen.
For a general frequency \(\xi\), scale \(u\),
orbit size \(i+6\) and relative column size \(j'\), the
Plancherel bound costs
\(m_l(u)L_{\alpha'}^{100n(i+j'+31)}I(\xi u)^\iota\).
The fiber bounds after Cauchy--Schwarz are
\(L_{\alpha'}^{99n(j'+6)}\) and \(L_{\alpha'}^{99n(i+12)}\),
and the skew bound is \(L_{\alpha'}^{j'+2}\). With \(u=g\),
\(\xi=g^{-1}\), \(i=1\), and \(j'\le14\), the cost is
\(m_l(g)L_{\alpha'}^{4600n}\). Simultaneous translation by
\(\sigma\) preserves the condition that the
\(\mathsf U_{<l+1}\)-coset meets the shell. Since \(\sigma\)
normalizes \(\mathsf U_{<l+1}\) and preserves its Haar measure, this
leaves the quotient integral in the second variable unchanged
and adds \(\theta_{l+1}\) to the first.
If \(h_1y,h_2y\in\mathsf U K\) with \(h_1,h_2\in H_0\),
then \(h_2h_1^{-1}\in H_0\cap\mathsf U K\mathsf U\).
Project to the orthogonal quotient by the isotropic frame.
There \(\mathsf U\) acts trivially and the induced lattice defines
\(H_0\cap K\), so \(H_0\cap\mathsf U K\mathsf U=H_0\cap K\).
The contributing \(h\)'s therefore lie in a coset of mass one.
Summing over at most \(n\) indices gives
\[
\int Z_j(k;x)\,dM(x)
\le L_{\alpha'}^{50000n^2}m_g
\iint |k(y,y')|^2\,d\Theta(y)\,d\Theta(y').
\]
For the twisted pairing, \(y'\mapsto\Delta y'\) costs
\(\prod_{a<j}\operatorname{md}(p_a/q_a)^{d_a+1}\)
by the Weyl density \(\operatorname{md}(c)^{d_a}\,dc\).
After taking square roots the normalization is
\[
\gamma_j(p,q)\prod_{a<j}m_a(p_a^{-1})
\prod_{a<j}\operatorname{md}(p_a/q_a)^{(d_a+1)/2}
=\operatorname{md}\biggl(\prod_{a<j}q_a\biggr)^{-1/2}
\le L_\alpha.
\]
Cauchy--Schwarz in the two square integrals, together
with \eqref{eq:finite-cell-pairing-norm}, now proves
\eqref{eq:finite-cell-weighted-l2}.

To sum the shells, let \(J=cR\) be the ideal of
denominators of the entries of \((1,B_x)\). Its
modulus is \(\operatorname{md}(c)=[R:J]^{-1}\).
Use \(\alpha'=c\bar c\), so
\(L_{\alpha'}=2\operatorname{md}(c)^{-2}\).
If \(d_a\) generates a floor ideal for a nonzero pair
at floor \(a\ge j\), put \(D_0=\prod_{a\ge j}d_a\).
The close-pair conditions and the two heads give
\[
(\alpha^{10n+1}D_0\bar D_0)^{99n} B_x
\in M_r(R).                 \tag{*}
\]
For \((*)\), a common nonzero coordinate of \(W_Z\) gives integral
\(A=uy,\ B=vyx\) with \(A\equiv B\pmod g\). Put \(u_{21}=vu^{-1}\).
For \(a<j\), take \(w_a=u e_a^*\). The head estimates for
\(u e_a^*,v e_a^*\) and the depth of \(g^{-1}\) bound \(w_a\),
\(u_{21}w_a\), and \((u_{21}-1)w_a/g\) at depth \(\alpha^{10n+1}\).
For a later dual column take \(w_a=u z_a/d_a\), with \(a\)-th
dual coordinate \(d_a\) in \(z_a\) and earlier ones zero.
Before division the columns are \(Az'_a,Bz''_a\), with
\(z'_a=y^{-1}z_a\equiv (yx)^{-1}z_a=z''_a\pmod g\).
Both columns are integral, the first contains the entry \(d_a\),
and their difference lies in \(gR^r\). Thus \(w_a,u_{21}w_a\),
and their difference divided by \(g\), have size at most six
in depth \(\alpha^{10n+1}D_0\bar D_0\).
On nondual columns, the middle and dual block rows of
\(u_{21}-1\) and \(u_{21}^{-1}-1\) vanish. Back substitution on the
two triangular frames recovers those rows. The adjoint gives
the remaining nondual columns, and one more substitution gives
the first block row on the dual columns. Thus \((u_{21}^{-1}-1)/g\)
has size at most
\(6+4+(2\cdot6+8)\varrho\). Now
\(B_x=A^{-1}\bigl((u_{21}^{-1}-1)B/g+(B-A)/g\bigr)\)
has size at most \(99n\), as required.

Take \(v^{400n^2}=\operatorname{md}(c)
L_\alpha^{(10n+1)99n}\). If \(v<1\), equation \((*)\)
forces some floor volume to be at most \(v^2\).
Otherwise
\(\prod_{a\ge j}\operatorname{md}(d_a)^{198n}
>v^{396n^2}\ge v^{400n^2}\), incompatible with the
minimal denominator ideal. Thus \eqref{eq:finite-cell-floor-cap}
applies on this shell with the stated \(v\).
Combining it with the assumed cap replaces \(e\) in
\eqref{eq:finite-cell-weighted-l2} by at most
\(L_\alpha^{9999n}\min(1,e,v)^{s_0}\).
Since \(s_0\ge t+400n^2\cdot200000n^2\), this is at most
\[
e^t L_\alpha^{9999n+(10n+1)99n\cdot200000n^2}
\operatorname{md}(c)^{200000n^2}.
\]
After the cost \(L_{\alpha'}^{50000n^2}\), the remaining
power of \(\operatorname{md}(c)\) is \(100000n^2\).
The ideal sum is at most two, and all powers of
\(L_\alpha\), including the factor two, are bounded
by \(10^9n^4\). This proves \eqref{eq:finite-cell-shell}.

The Fourier loss arises on the same orthonormal
coordinate space. For the additive factor in
\eqref{eq:finite-cell-form} its phase is the pairing of
\(\sigma^{-1}e_j\) and \(\tau^{-1}e_j\).
Choose a common representative in \(G^{(j)}\) for the
two comparisons with the box. The preceding head
column calculation and triangular substitution give
sizes at most \(60n^2\) and \(99n^2\) for the two
box representatives. The orbit vectors have at most
six more in their sizes, so their pairing has size
at most \(200n^2\). Fix the complementary coordinates
and apply Plancherel in the orthonormal coordinates of
the second vector. Integrating the complementary
coordinates by Cauchy--Schwarz gives a square factor
\(I(\eta)^\iota\) if \(\psi(\eta z)=\psi(\xi z)\) for
all \(z\) of size \(200n^2\). The fiber costs in the
two boxes are bounded by
\(L_\alpha^{99n(60n^2+12)+99n(99n^2+12)}\), and the
rest is the same two inverse-weight integrations
that give \(\mathcal D_j\). Thus the absolute integrand
satisfies \(F^2\le I(\eta)^\iota\mathcal D_j\).

If the two heads differ in their last entry,
\(j=a+1\), the unweighted form has the same assertion
with
\[
\xi=g^{-1}(p_a^{-1}-q_a^{-1}).
\]
Indeed \(\Delta=w_q^{-1}w_p\) scales the simple-root
entry at that step by \(p_a/q_a\), and the difference
of the two phase coefficients on this root is
\(-\xi p_a\). The earlier head factors fix the root
group of the step. Rescaling the Heisenberg vector by \(p_a^{-1}\)
contributes \(\bar p_a^{-1}\) in the phase, whose frequency has
additive modulus \(\operatorname{md}(\xi p_a/\bar p_a)=\operatorname{md}(\xi)\).
The column estimate gives the same fiber bound for the unweighted
integral, with the factor \(m_a(p_a^{-1})\) in \(\mathcal D_j\).
In both Fourier
calculations, when \(e=\min(1,\sqrt{I(\eta)})<1\)
one has \(F^2\le e^{2s_0}\mathcal D_j\) since
\(s_0\le\iota\).

For either calculation the nonzero majorant forces
all head determinants \(P_l=\prod_{a<l}p_a\) and
\(Q_l=\prod_{a<l}q_a\) to be integral at \(S_f\).
They are leading minors of the corresponding integral
position, as in the head column computation.
Put \(B_p=\prod_{l\le j}P_l\), \(B_q=\prod_{l\le j}Q_l\)
and \(\alpha=g B_p B_q\overline{B_p B_q}\). This
makes both heads and \(g^{-1}\) of the required depth.
The head weight is
\[
H_j(p)=\prod_{l=1}^j I(P_l)^{K_h/2}1_{R}(P_l),
\qquad K_h=n^6.
\]
In the direct Fourier estimate let \(B_0=\alpha^{200n^2}\).
At each local factor let \(\eta=\xi\) if \(\xi/B_0\)
is nonintegral there and let \(\eta=B_0\) otherwise.
Then the characters agree on \(B_0^{-1}R\), and
\(\xi/\eta\in R\). Also \(w=B_0/\eta\) and \(\xi w\)
are in \(R\). In the unequal-head case use
\(\eta=\xi\) and \(w=B_0\), since the head bound
ensures \(B_0\xi\in R\).
In both cases
\[
\min(1,I(\eta))\le \operatorname{md}(w)
\operatorname{md}(B_0^{-1}),
\qquad I(\eta)\le I(\xi).
\]
Apply \eqref{eq:finite-cell-shell} with exponent
\(t+12\) and \(t=K_*=k-n^7\). Since \(w\) clears
the denominator of \(\xi\),
\(\operatorname{md}(w)\le D(\xi)^{-1}\).
This gives \(I(\xi)^{K_*/2}/D(\xi)^6\).
The remaining depth cost is at most
\(L_\alpha^{2\cdot10^9n^4}\). For \(4E\le K_h\),
\[
L_\alpha^E
\le (2/\operatorname{md}(g))^{K_h}H_j(p)H_j(q),
\]
by the formula for \(\alpha\).
Here \(n^6\ge8\cdot10^9n^4\) and
\((2/\operatorname{md}(g))^{K_h}\le b^{fn^9}\),
since \(\operatorname{md}(g)=g^{-2f}\) and \(g\le b^{23}\).
Consequently in both cases
\begin{equation}\label{eq:finite-cell-frequency}
|\mathcal I_j|
\le R_Z\,\frac{b^{fn^9}I(\xi)^{K_*/2}}{D(\xi)^6}
H_j(p)H_j(q).
\end{equation}
The shell estimate with \(e=1\) bounds the absolute
majorants and justifies the changes of integration order.
