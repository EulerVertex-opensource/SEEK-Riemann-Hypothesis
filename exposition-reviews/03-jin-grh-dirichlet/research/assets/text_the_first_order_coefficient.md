---
type: proposition
title: "The first-order coefficient"
status: draft
source:
  kind: "original"
  location: "sections/first-order-return.tex, lines 630-1041 (running text of the manuscript)"
depends_on: ["text_crystalline_cocycles_on_the_row_lattices", "text_integral_local_period_estimates", "text_jump_windows_and_frobenius_on_the_residue_field", "text_loss_at_the_original_row_3", "text_the_local_loss_bound", "text_the_sum_of_the_losses", "twist_for_strict_selmer_conditions"]
uses_definitions: ["assumption_galois_columns", "assumption_galois_rows", "assumption_galois_spherical_places", "conv_coefficient_place_normalization", "conv_ell_adic_normalization", "def_denominator_constants", "def_finite_ideles_a_f_and_u_j", "def_finite_level_lift_data", "def_hermitian_spaces_x_j_y_j", "def_modulus_prime_and_quadratic_character", "def_pairs_and_rank_one_cuts", "def_self_dual_lattices_on_y_j", "def_split_tests", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-first-order-return"]
---

The assertions established in this passage of the running text (`sections/first-order-return.tex, lines 630-1041 (running text of the manuscript)`, under the heading “The first-order coefficient”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Choose the separating element \(a_0\) and the integer \(h\le v_\ell(c)\)
in the ordered-prime construction. Set \(C=\ell^{h_2h}\).
For each \(e\) the product of all \(\xi_e(a_0)-\xi_b(a_0)\),
\(b\ne e\), divides \(C\). Write \(S_0\) for the finite set
detecting the unramified Tate-twist cocycles and set
\(S=S_0\cup\{\tau_j,\tau_j':j\in J\}\). The construction gives
\((|J|+|S_0|)v(C)\le h_2^{22}h\). In the normalizer use the exponent
\(m_0+h_2h\) with \(m_0=\lfloor rB_\ell\rfloor+1\). More explicitly,
if \(\gamma_0\) acts on the row at \(\pi\) by \(y_0\) with
\(y_0-1\) a unit and acts trivially on the characters, let \(b_x\)
be the determinant at \(x\) of
\begin{equation}\label{eq:fo-normalizer}
U_x(\gamma_0a_0)-1-y_0(U_x(a_0)-1)
+\ell^{m_0}C\sum_g\theta_g(U_x(g)-1) .
\end{equation}
Here the integers \(\theta_g\) have finite support. Every such
determinant is zero on the cut because the trivial character is
a block. To choose the coefficients generically, at a system
where \(U_x(g)-1\) is invertible vary the coefficient of this
matrix. Its determinant as a polynomial in that coefficient
has a nonzero leading term. A finite induction on the systems,
avoiding finitely many integer roots at each stage, gives the
simultaneous support condition used below.

## Proof

*Transcribed verbatim: sections/first-order-return.tex, lines 630-1041 (running text of the manuscript).*

\subsection{The first-order coefficient}
\label{subsec:fo-first-order-coefficient}

Use a finite coefficient ring \(O\subset\mathcal O\) containing
the coefficients and stable lattices of the finitely many
representations. To see that such a ring suffices, the finite
subextensions of \(\overline{\Q}_\ell\) are countable by Krasner's
lemma, by approximating a primitive element with one algebraic
over \(\Q\). The matrix groups over these fields are closed.
Baire's theorem on a compact image gives an open subgroup in
one of them. Adjoining the entries of finitely many coset
representatives gives a field of definition for the entire image.
The span of the translates of an \(O\)-basis lies between the
initial lattice and a bounded multiple of it, and is invariant.
Enlarge \(O\) for the finitely many separation coefficients and
polynomials. Write \(v(\ell)=1\) and normalize lengths as in
Section~\ref{sec:fit-galois}. Let
\(\Lambda=O[X_j:j\in J]\) and \(\mathcal A=\Lambda[\operatorname{Gal}(\overline E/E)]\),
with group elements denoted by \([g]\). Write \(\chi_x\) for the
representation of \(\mathcal A\) obtained from the integral column
representation. On the cut, choose its lattice to be the direct sum
of the twisted row and the character lattices
\(\xi_e=\epsilon^{-e}\), \(0\le e<t\). This choice is possible by
the character equality for a lift and trace nondegeneracy. Denote
the evaluations on the row and on the character \(\xi_e\) by
\(\psi_x\) and \(\eta_e\). Let \(x=\pi\) be the selected lift.

We use the ordered auxiliary places with types \(e\), with the
primes of each type consecutive. Put \(J_e=\{j:\text{the type of }j
\text{ is }e\}\) and \(X_I=\prod_{j\in I}X_j\). There is no prime
of type zero. At the two conjugate places of each pair use
\(\tau_j,\tau_j'=(\tau_j^c)^{-1}\) and
\(\phi_j,\phi_j'=(\phi_j^c)^{-1}\), with one variable for the pair.
The trace generators at both places belong to the same trace ideal.
Indeed conjugate self-duality expresses traces at the inverse
conjugate as traces at the original place with the group test
\(g\) replaced by \((g^c)^{-1}\), times its cyclotomic scalar.
On the tame generator that scalar contributes a factor one. On
each power of the Frobenius it is one modulo \(m_\nu\). Expanding
\((X-1)e_j(X)\) gives only \(m_\nu\)-multiples of traces in the
difference. The tame character values of the two Frobenii are also
one modulo \(m_\nu\), so \(e_j(\xi_e(\phi_j))\) and
\(e_j(\xi_e(\phi'_j))\) are both one modulo \(m_\nu\).

Choose the separating element \(a_0\) and the integer \(h\le v_\ell(c)\)
in the ordered-prime construction. Set \(C=\ell^{h_2h}\).
For each \(e\) the product of all \(\xi_e(a_0)-\xi_b(a_0)\),
\(b\ne e\), divides \(C\). Write \(S_0\) for the finite set
detecting the unramified Tate-twist cocycles and set
\(S=S_0\cup\{\tau_j,\tau_j':j\in J\}\). The construction gives
\((|J|+|S_0|)v(C)\le h_2^{22}h\). In the normalizer use the exponent
\(m_0+h_2h\) with \(m_0=\lfloor rB_\ell\rfloor+1\). More explicitly,
if \(\gamma_0\) acts on the row at \(\pi\) by \(y_0\) with
\(y_0-1\) a unit and acts trivially on the characters, let \(b_x\)
be the determinant at \(x\) of
\begin{equation}\label{eq:fo-normalizer}
U_x(\gamma_0a_0)-1-y_0(U_x(a_0)-1)
+\ell^{m_0}C\sum_g\theta_g(U_x(g)-1) .
\end{equation}
Here the integers \(\theta_g\) have finite support. Every such
determinant is zero on the cut because the trivial character is
a block. To choose the coefficients generically, at a system
where \(U_x(g)-1\) is invertible vary the coefficient of this
matrix. Its determinant as a polynomial in that coefficient
has a nonzero leading term. A finite induction on the systems,
avoiding finitely many integer roots at each stage, gives the
simultaneous support condition used below.

We record the relations and their determinant. Let \(\delta_v\)
be the tame generators at the twist and original-level places
outside \(\ell\), including both inverse-conjugate copies. Choose
polynomials \(o_v\in O[X]\) with \((X-1)o_v(X)\) annihilating
\(U_x(\delta_v)\) for every system. At twist places use
\(o_v=\psi(\delta_v)-X\) up to a unit, where \(\psi\) is the
twisting avatar. At original-level places use
\(o_v=1+X+\cdots+X^{c-1}\), since the tame eigenvalue orders
divide \(c\). The column tame condition gives the polynomial
annihilation, and the cyclotomic characters all take value one
at \(\delta_v\). Denote by \(S_1\) a finite list generating the
\(O\)-span of the tuples \((U_x(g)-1)_x\), and let the coordinate
list be the disjoint union of the \(\delta_v\), \(S_1\), and \(S\).
For each group element \(g\), choose a constant vector \(z_g\) on
this list representing the tuple. Let \(V\) be the left
\(\mathcal A\)-linear map sending its \(i\)-th basis vector to
\([g_i]-1\). Use the coefficients of \eqref{eq:fo-normalizer} on
the vectors \(z_g\) to define \(\omega\), so that \(V(\omega)\)
evaluates to the matrix in that formula at every system.

Let \(L_{\rm tr}\) be the left ideal of elements \(A\in\mathcal A\)
whose trace products with every \([g]\) are in \(\mathcal J_\nu\).
Cyclicity of trace and linearity in the group algebra give the
left ideal property. Use the relation module
\[
\mathcal N=V^{-1}(L_{\rm tr}+(\ker\eta_0)V(\omega)).
\]
It contains \(m_\nu\) times every vector, the relations recovering
\(z_{g_i}\) from the basis vectors, the cocycle relations
\(z_{gg'}-z_g-[g]z_{g'}\), and the constant linear relations among
the column tuples. It also contains the two tie relations at each
prime and all \(([g]-1)\omega\). Finally its relations supported
on each \(\delta_v\)-coordinate include the single entry
\(o_v([\delta_v])\).

On the selected row at \(X_j=0\), let \(\mathcal Z_{\rm row}\)
consist of the cocycles \(g\mapsto z_g\cdot w\) coming from
column tuples \(w=(w_i)_i\) annihilated by the evaluated
relations, with \(w_i\in T_\pi/\ell^{m_0}T_\pi\) for the
twisted row lattice \(T_\pi\). The relations among the \(z_g\)
give the cocycle identity and recover \(w_i\) as the value at
the \(i\)-th coordinate \(g_i\) of \(V\), so the assignment is
injective. The ties give zero tame values at both primes of
each pair. By the cocycle identity and the scalar action of
\(\gamma_0\), evaluation on \(\omega\) gives the value at
\(\gamma_0\). The relation \(([\gamma_0]-1)\omega\) kills this
value because \(y_0-1\) is a unit.

Let \(\mathcal Z_{\rm row}^f\) be the submodule satisfying all
finite local conditions above \(\ell\) at this modulus, and put
\[
\lambda_{\rm row}=\operatorname{len}_\ell
(\mathcal Z_{\rm row}/\mathcal Z_{\rm row}^f),
\qquad
b_0=(10f r_{\rm in}+1)c_\ell+\lambda_{\rm row}.
\]
Section~\ref{sec:denominators} bounds the normalized length of
\(\mathcal Z_{\rm row}^f\) by \((10f r_{\rm in}+1)c_\ell\), and
Appendix~\ref{app:crystalline-defect} gives
\(\lambda_{\rm row}\le 2fr_{\rm in}L_\ell\). Thus
\(\operatorname{len}_\ell\mathcal Z_{\rm row}\le b_0
\le r_{\rm in}B_\ell<m_0\).

The evaluated relations are stable under left matrix units
because the row matrices span the full matrix algebra over \(O\).
The units extract and reassemble ordinary rows, so the evaluated
relations consist of all block rows with \(r_{\rm in}\) ordinary
rows in a common lattice \(M_\pi\). The column tuples above are
its annihilator modulo \(\ell^{m_0}\). For the normalized Smith
lengths \(u_i\), with \(+\infty\) assigned to a missing pivot,
\(\sum_i\min(u_i,m_0)\le b_0<m_0\). Hence every pivot exists and
\(\sum_i u_i\le b_0\). Group a basis of \(M_\pi\) into blocks of
\(r_{\rm in}\) rows and lift each block to \(\mathcal N\) to obtain
a square block matrix \(B_0\) with
\begin{equation}\label{eq:fo-row-bound}
v(\det\psi_\pi(B_0)(0))\le b_0 ,
\end{equation}
where the determinant is taken after flattening the blocks.

For the character \(\xi_e\), apply \(\eta_e\) to the relations
and keep the coordinates indexed by \(S_1\) and \(S\). Linear forms with values
in \(O/m_\nu\) on the remaining constant vectors, annihilating
the evaluated relations, give cocycles in \(O(\xi_e)/m_\nu\) by
evaluation at \(z_g\). They vanish at the \(\delta_v\).
For \(e>0\), a coboundary \((\xi_e(g)-1)b'\) evaluates on
\(\omega\) to a unit times \((\xi_e(a_0)-1)b'\). Indeed,
\(\xi_e(\gamma_0)=1\) and \(\xi_e(a_0)-1\mid C\), so after
factoring this difference in \eqref{eq:fo-normalizer} the
remaining factor is \(1-y_0\) modulo \(\ell^{m_0}\).
The relations on \(\omega\) then show that \(\xi_e(a_0)-1\)
kills the coboundary. For \(e=0\) every coboundary vanishes.
Vanishing on \(S\) removes auxiliary ramification through the
tame values. Vanishing on \(S_0\) then forces the cocycle to be zero.
The same argument applies after adjoining relations.

At character \(e\), the constant relations project onto the
\(S_1\)-coordinates. The annihilator consists of cocycles
also zero on \(S\), so it vanishes, and the projection
contains the \(m_\nu\)-multiples.

For each standard \(S_1\)-row, choose a lift in \(\mathcal N\)
at each character. Make these lifts simultaneous by induction.
If \(w\) has the desired values at the preceding characters,
subtract its \(S_1\)-coordinates from the desired standard
coordinates in \(\mathcal A\). Use the differences as
coefficients of the standard-row lifts at the current character.
They vanish at the preceding characters, so the correction
preserves those evaluations. Write \(\nu_i\) for the resulting
simultaneous lifts.

After applying \(\eta_e\), discard the \(\delta_v\)-coordinates
and use the \(\nu_i\)-rows to eliminate the \(S_1\)-coordinates.
Write \(K_e\subset\Lambda^S\) for the resulting image of
the relations and \(\Phi_e\) for the composite on constant rows.
The preimage \(\Phi_e^{-1}(K_e)\) contains the \(m_\nu\)-multiples.
Since \(e_j(\xi_e(\phi))\equiv1\pmod{m_\nu}\), the tie rows give
\(\Phi_e(z_\tau)-X_j\Phi_e(z_\phi)\in K_e\) for each copy
\((\tau,\phi)\) of \(j\).

To estimate the Fitting ideal of \(K_e\), put
\(\mathfrak q=(X_j^2:j\in J)\) and temporarily replace \(K_e\) by
\(K_e'=K_e+(\mathfrak q:X_{\cup_{b<e}J_b})\Lambda^S\).
Variables of earlier types act by zero in this quotient. For a
relation module \(K\subset\Lambda^S\), let \(\operatorname{Fitt}(K)\)
be the ideal generated by determinants of \(|S|\) rows in \(K\).
If \(r w\in K\), adjoining the row \(w\) costs a factor \(r\)
in the sense that \(r\operatorname{Fitt}(K+\Lambda w)\subset
\operatorname{Fitt}(K)\). This follows by expanding determinants
with the new row. Also
\(\operatorname{Fitt}(K+\mathfrak a\Lambda^S)\subset
\operatorname{Fitt}(K)+\mathfrak a\) for any ideal \(\mathfrak a\),
by reduction of every determinant modulo \(\mathfrak a\).

Let \(\mathcal Z_e\) consist of the cocycles \(g\mapsto\Psi(z_g)\)
from \(O\)-linear maps on the constant rows into \(O/m_\nu\)
annihilating \(\Phi_e^{-1}(K_e')\).
Take \(L_e\) to be the union over \(v\mid\ell\) of the inertia
groups for \(e=0\) and of the cyclotomic kernels in the
decomposition groups for \(e>0\). With restriction as the map, put
\[
\lambda_e=\operatorname{len}_\ell
\operatorname{im}(\mathcal Z_e\longrightarrow
(O/m_\nu)^{L_e}),
\qquad b_e=\lambda_e+v_\ell(X_{\rm odd}),
\]
Finite-condition cocycles vanish on \(L_e\). For the trivial
character they are unramified. For a negative Tate twist the
finite local dimension formula gives zero for the rational
finite class, and a rational coboundary vanishes on the
cyclotomic kernel.
Thus \eqref{eq:local-loss} bounds \(\lambda_e\) by the sum of
the local losses on this character block modulo \(m_\nu\).

For a cocycle \(c\) vanishing on \(L_e\), agreement of the earlier
tame pairs and of the earlier Frobenius pairs of its type
implies \(C(c(\tau_j)-c(\tau'_j))=0\) for \(j\in J_e\).
Indeed, \(\xi_e=1\) modulo \(m_\nu\) at the chosen earlier
generators, so \(c+c\circ\mathrm{conj}\) takes the corresponding
differences under the inverse-conjugate convention. Ordered
reciprocity applies to this even cocycle.

Once all tame values vanish and the Frobenius pairs of this
type agree, the quotient by \(C\)-torsion has normalized
length at most \(v_\ell(X_{\rm odd})\).
For \(e>0\) the map \(c\mapsto c^c-c\) takes it to the odd
cocycle module of Section~\ref{sec:fit-odd-cocycles}.
On the kernel the even coboundary relation gives
\[
4(\xi_e(a_0)-1)c(g)=4(\xi_e(g)-1)c(a_0).
\]
The left-hand cocycle is a coboundary in the same module,
so the normalization kills it by a further factor
\(\xi_e(a_0)-1\). Since \(4(\xi_e(a_0)-1)^2\mid C\), the
kernel is \(C\)-torsion. For \(e=0\), the cocycle is unramified
everywhere and the class-group bound applies directly.
Together the two losses in \eqref{eq:fo-character-bound}
are at most \(b_e\).

Imposing a condition on the dual forms costs at most the
length of their image modulo that condition. Adjoin its missing
relation rows one at a time with \(\varpi_O\) times the new
row already in the relation lattice. Here \(\varpi_O\) is a
uniformizer of \(O\). Each step costs the factor \(\varpi_O\)
in the determinantal ideal and lowers the normalized length
of the image by at least \(v_\ell(\varpi_O)\). Indeed double
annihilation applies to the preimage of the current relations
under \(\Phi_e\), since it contains the \(m_\nu\)-multiples.
The new row pairs nontrivially with some remaining dual form,
and all forms satisfying the imposed condition vanish on it.
Evaluation at the \(z_g\) determines every dual form.
Iteration gives the claimed cost.

First force vanishing on \(L_e\) by this rule. Go through \(J_e\)
in order, adjoining the difference of the Frobenius rows at each
prime. Before adjoining it, the ordered tame relation and double
annihilation show that \(C\) times the tame difference is already
a relation. The tie identifies that difference with \(X_j\) times
the Frobenius difference. The cost of the new row is therefore
\(CX_j\). The earlier pairs agree by this construction, and an
earlier variable of a different type is zero in \(K'_e\). Now
let \(K\) be the resulting relations before specialization.
Modulo the variables all tame values vanish in the dual
problem. Force the remaining dual forms to be \(C\)-torsion,
paying a scalar factor \(c_4\) by the second length bound.
Now each \(C\) times a standard row is a relation. Thus the
specialized ideal of minors before the last enlargement contains
\(c_4C^{|S|}\). Formation of this ideal commutes with reduction
modulo the variables, so the ideal of minors of \(K\) contains
a polynomial with constant coefficient \(c_4C^{|S|}\).
Multiplying the costs of the first scalar conditions and of
the ordered Frobenius rows gives a polynomial
\(\Gamma_e\) with
\begin{equation}\label{eq:fo-character-bound}
X_{J_e}\Gamma_e\in\operatorname{Fitt}(K'_e),\qquad
v(\Gamma_e(0))\le b_e+(|J_e|+|S|)v(C).
\end{equation}

Write \(X_{J_e}\Gamma_e=d_e+\zeta_e\), where
\(d_e\in\operatorname{Fitt}(K_e)\) and
\(\zeta_e\in(\mathfrak q:X_{\cup_{b<e}J_b})\). Expand \(d_e\) as a
finite sum of determinants of relation matrices with polynomial
weights. The ordered product expansion gives
\begin{equation}\label{eq:fo-squarefree-product}
\prod_e d_e\equiv X_J\prod_e\Gamma_e
\pmod{\mathfrak q}.
\end{equation}
Replace \(d_e\) by \(X_{J_e}\Gamma_e\) in increasing order.
At index \(e\), the earlier factors supply \(X_{\cup_{b<e}J_b}\),
whose product with \(\zeta_e\) belongs to \(\mathfrak q\).

The characteristic coefficients of a flattened matrix over
\(\mathcal A\) lie in the integral Hecke algebra with polynomial
coefficients. Use the determinant formula of Amitsur in its
cyclic-word form \cite[Theorem and equation~(6)]{ReutenauerSchutzenberger}.
Expand the matrix into letters each supported in one block and
given there by a scalar times a group element. A product either
vanishes, is supported in an off-diagonal block (so its determinant
factor is \(1\)), or is supported on a diagonal block and has the
characteristic coefficients of a scalar times one group element.
Thus every word factor has integral Hecke coefficients. By
Cayley--Hamilton the adjugate of the original flattened matrix
has a representative over the group algebra with those coefficients.

For a square relation matrix \(M\) with entries in \(\mathcal A\),
write \(M\alpha=L+A V(\omega)\), where \(\alpha\) is the column of
basis values of \(V\), \(L\) is a column in \(L_{\rm tr}\), and \(A\)
is a column in \(\ker\eta_0\). In each representation, let \(D_M\)
and \(U_M\) be the determinant and adjugate after flattening \(M\).
Write the group-algebra row \(\omega\) in the same basis, so
\(V(\omega)=\omega\alpha\). Multiplying by the adjugate gives
\[
(D_M-\omega U_M A)V(\omega)=\omega U_M L .
\]
All products in this display are read in the representations.
Multiply on the right by the adjugate of \(V(\omega)\), and take
the trace after multiplication by any group-algebra element
\(h'\). This yields a Hecke polynomial \(f_{M,h'}\) with
\(b f_{M,h'}\in\mathcal J_\nu\). If \(\chi_x(A_i h')=0\) for all
entries of \(A\), then \(f_{M,h'}(x)=D_M(x)\tr\chi_x(h')\).

Choose \(k_1\in\mathcal A\) with \(\psi_x(k_1)=0\) on the cut
and \(\eta_e(k_1)=1\) for all \(e\). The product over the cut of
\((y_x-1)^{-1}(y_x-[\gamma_x])\) does this. The Lagrange polynomial
at \([a_0]\), multiplied by the integral quotient of \(C\) by
the appropriate difference product, gives \(q_e\in\mathcal A\)
with \(\eta_b(q_e)=C\) for \(b=e\) and zero otherwise.
For each choice of summand in every \(d_e\), construct a matrix
with first rows the diagonal \(o_v([\delta_v])\), next rows the
\(\nu_i\), and last rows the sums of \(q_e\) times lifts of the
chosen rows in \(K_e\). On the character \(e\), eliminate the
\(S_1\)-coordinates by the identity block. Its determinant is
the chosen determinant at \(e\) times
\(a_* = C^{|S|}\prod_v o_v(1)\). Replace the entire matrix by
\(B_0+k_1(M-B_0)\), preserving all the character determinants and
giving the row part \(\psi_x(B_0)\) on the cut. Use
\(h'=k_1q_0\) times the product of the polynomial weights in the
chosen summands. Its represented product with every element of
\(\ker\eta_0\) is zero on the cut. Summing the resulting
\(f_{M,h'}\) produces a Hecke polynomial \(f\) with
\(bf\in\mathcal J_\nu\) and
\[
f(x)\equiv\det\psi_x(B_0)\, C a_*^t X_J\prod_e\Gamma_e
\pmod{\mathfrak q}\quad(x\in\mathcal X).
\]
Modulo \(\mathfrak q\), the square-free monomials form a
basis and \(X_J\) kills every nonconstant basis monomial.
Hence all proper square-free coefficients vanish on the
cut, and at the selected system
\[
d_\pi=C a_*^t\det\psi_\pi(B_0)(0)\prod_e\Gamma_e(0).
\]
Together with \eqref{eq:fo-row-bound} and
\eqref{eq:fo-character-bound}, this gives
\begin{equation}\label{eq:fo-raw-coefficient}
v_\ell(d_\pi)\le b_0+\sum_e b_e
+t\biggl(\sum_v v(o_v(1))+2|S|v(C)\biggr)
+( |J|+1 )v(C).
\end{equation}
All scalar bounds here are in the same normalized valuation.

Apply \eqref{eq:crys-defect-one-place} modulo \(\ell^{m_0}\)
on the row and modulo \(m_\nu\) on each character. The bound
is uniform in the modulus, so summing over blocks and using
\(\sum_{v\mid\ell}D_v=2f\), with \(D_v=[E_v:\Q_\ell]\), gives
\[
\lambda_{\rm row}+\sum_e\lambda_e
\le \sum_{v\mid\ell}D_v
\bigl(r_{\rm in}+t/t_{\max}\bigr)L_\ell
\le 4r_{\rm in}fL_\ell.
\]
The last inequality uses \(t\le t_{\max}\) and
\(r_{\rm in}\ge1\), so it includes the rank-one cuts.
Hence \(b_0+\sum_e b_e\) in \eqref{eq:fo-raw-coefficient} is at most
\((10f r_{\rm in}+1)c_\ell+t\,v_\ell(X_{\rm odd})
+4r_{\rm in}fL_\ell\).

By Lemma~\ref{lem:fit-strict-selmer}, the two inverse-conjugate
copies of the tame generators at the twisting primes contribute
at most \(2c_\ell\) to \(\sum_v v(o_v(1))\).
There are at most \(4f\) places over the two original marked
primes, with \(o_v(1)=c\) at each. The two copies together
contribute at most \(8f c_\ell\).
Use \(|S|\le |S_0|+2|J|\) and
\((|J|+|S_0|)v(C)\le h_2^{22}c_\ell\). With
\(10r_{\rm in}+8t\le 10t_{\max}\) and
\(3v_\ell(c)\le3c_\ell\), \eqref{eq:fo-raw-coefficient}
gives
\[
\begin{split}
v_\ell(c^3d_\pi)\le{}&
\bigl(4+t_{\max}(2+10f+6h_2^{22})+h_2^{22}+h_2\bigr)c_\ell\\
&+t_{\max}v_\ell(X_{\rm odd})+4r_{\rm in}fL_\ell .
\end{split}
\]
Here \(t\le t_{\max}\) and
\(1\le r_{\rm in}\le r\). Since \(t_{\max},f\le h_2\) and
\(h_2\ge2\), the bracket and \(t_{\max}\) are at most \(h_2^{27}\).
Consequently
\[
v_\ell(c^3d_\pi)\le r_{\rm in}B_\ell .
\]
In particular the coefficient estimate uses the source rank
also for a rank-one cut.
