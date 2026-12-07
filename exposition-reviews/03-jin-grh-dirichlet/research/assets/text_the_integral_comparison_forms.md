---
type: proposition
title: "The integral comparison forms"
status: draft
source:
  kind: "original"
  location: "sections/comparison-forms.tex, lines 1-489 (running text of the manuscript)"
depends_on: ["compressed_gram_determinant", "determinant_matching", "family_of_short_lifts", "text_characters_of_the_norm_one_torus", "text_conjugating_the_theta_derivatives", "text_hermitian_spaces_and_levels", "text_integral_comparisons_on_the_definite_spaces", "text_integral_comparisons_on_the_definite_spaces_3", "text_products_the_vacuum_and_finite_derivatives", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["def_angular_character_upsilon", "def_auxiliary_pairs_and_cuts", "def_class_sum_products_and_integral_lattice", "def_comparison_scales", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_finite_ideles_a_f_and_u_j", "def_nominal_order_and_labels", "def_residue_characters_and_lift_characters", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-comparison-forms"]
---

The assertions established in this passage of the running text (`sections/comparison-forms.tex, lines 1-489 (running text of the manuscript)`, under the heading “The integral comparison forms”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Let \(K_{\eta,i}(g')\) be the \(J_{\eta,i}\)-class sum of
\(\mathcal K^{W_j,V''}_{a_j,b_\eta''}\) with
polynomial of the positive Weyl vector \(Y_{\eta,i}(h)\).
Its residue function on \(T\) is
\begin{equation}\label{eq:comparison-column-datum}
1_{\{w_i\overline T=w_iJ\}}\,
\chi_\eta\bigl(\det(T|_{J\times\{1,\ldots,r\}})\bigr).
\end{equation}
The bar again means reduction to \(R\), and the character
is extended by zero on nonunits.

## Proof

*Transcribed verbatim: sections/comparison-forms.tex, lines 1-489 (running text of the manuscript).*

\subsection{The integral comparison forms}
\label{sec:comparison-forms}

Fix \(j\). An allowable twist \(\eta\) has weight zero, with
nontrivial tame residue character throughout its support \(Q\). The support is disjoint from its conjugate and
\(\operatorname{N}Q\) is prime to \(gN\). The trivial twist has
empty support. Write
\(\mathfrak m=\prod_{w\in S_g}\mathfrak p_w\),
\(R=\OO_E/\mathfrak m^2\) and
\(\mathfrak M_\eta=\mathfrak m^2\prod_{w\in Q}\mathfrak p_w\).
All kernels below use the measures of
Section~\ref{sec:hermitian-spaces}. In
\(\mathcal K^{X,Y}_{a,b}[\Psi,P]\), the finite vector names
\(\Psi\) on integral matrices modulo the indicated modulus and is
the vacuum elsewhere. Its real vector is the Fock vector of
\(P\). This is the vacuum in the defining kernel of the descent,
before multiplication by the CM period scalars below. The class
sum at level \(K\) is the quotient integral divided by \(\vol K\),
as in Section~\ref{sec:hermitian-spaces}.

Split the receiver \(I_{r+t}\) as \(V''\oplus V^\circ\), of
ranks \(n''=r+9m+1\) and \(n^\circ=t-9m-1\). The coordinates
of \(V''\) are the row coordinates, the \(3m\) padding
coordinates, and \(I^\flat=I_{6m+1}\). In this order the padding
is \(I_j^-\oplus I_{3m-j}\) when read in the signed space.
Write \(J\) for the coordinate embedding of the \(r\) rows in
\(V''\), and \(Z\) for their coordinate embedding in \(V^\circ\).
The receiver's original inclusion is \((0,Z)^{\mathsf t}\).
Let \(p_j=k+j-1\), \(h'=h_2-\lfloor(t+1)/2\rfloor\), and put
\[
L^+=I_{3m-j}\oplus I^\flat\oplus I_{3m},\qquad
C=I_{3m},\qquad C^\pm=I_{2m}\oplus I_m^-.
\]
Thus \(C^\pm\) has signature \((2m,m)\).

An index \(i\) consists of \(s_i\in\operatorname{Mat}_{3m,n''}(R)\),
a class \(c_i^\flat\) of \(U(I^\flat)\) at principal level
\(\mathfrak m^2\), and, at each \(v\in\Phi\), \(h'\) ordered
lists of \(2m\) row indices of \(I^\flat\). At \(c_i^\flat\)
choose a short rational basis of its lattice and put its basis
vectors in the rows of a matrix \(D_i^\flat\). There is one
table entry \(\zeta_{i,c}\) for each \(i\) and each class \(c\)
of \(U(V^\circ)\) at principal level \(\mathfrak m^2\). Its value
space is the negative Weyl representation of shape \(k^-\) on \(V^\circ\).
Give the table space \(\mathcal T_j\) the sum of the Weyl
products with one summand per entry. Its hook integer \(h_j\)
is the Fischer product of the highest minor polynomial of that
shape with itself, with the product over \(v\in\Phi\).

Let \(Q_{i,\lambda}\) be the following coordinate polynomials
in the \(L^+\)-variables. At \(v\) take \(k_a^+(v)\) determinants
for each \(a<p_j\). Each is formed by stacking the \(2m\)
vectors above the variable rows. For \(0\le b<2m\) use the
positive row vector numbered \(a+b\) if \(a+b<p_j\), and the
positive padding vector numbered \(b\) otherwise. Take an additional
determinant for each of the \(h'\) ordered lists, using the
specified \(2m\) rows of \(D_i^\flat\) above the variable rows.
In both cases the columns are ordered by the fixed matching of
the \(2m\) carrier coordinates and the \(n''\) variable
coordinates with the \(p_j\) positive row coordinates and the
coordinates of \(L^+\). Multiply these determinants over all
places and lists. Separate the first \(p_j\) variable columns,
and expand this polynomial in the positive Weyl coordinates
\(\lambda\) of \(V''\), using \(x\mapsto P_x\) with Gram
matrix as in Section~\ref{sec:denominators}. The coefficients
of that expansion are \(Q_{i,\lambda}\). This defines them
also for a list with repeated indices.

Write \(\chi_\eta^{\rm glob}=\chi_g^j\eta\) temporarily for the weight-zero
character used in the carrier, and put
\[
a_j=\upsilon_1^{r_-},\qquad
b_\eta''=\mu_j^0\eta\,\upsilon_1^{\,j+(t+k-1)/2},
\qquad b^\circ=\upsilon_1^{m/2-j}.
\]
Here \(r_-\) is the number of negative signs of \(W_j\).
The two receiver splitting characters multiply to
\(b_\eta''b^\circ=\mu_j^0\eta\,\upsilon_1^{(r+t)/2}\).
Let \(\chi_\eta\) be the product of the tame residue characters
of \(\chi_\eta^{\rm glob}\), reduced from \(\mathfrak M_\eta\) to the
square-free modulus. The primitive character on \(R\) used in
the kernels is denoted \(\mathbf e_R\), and
\(f_i(v)=\mathbf e_R(\operatorname{tr}(s_i v))\).
On a matrix \(z\) from \(L^+\) to \(V''\) modulo
\(\mathfrak M_\eta\), use the function
\[
\Psi_i^+(z)
=1_{\{z_{\mathrm{off}\ C}\text{ is the prescribed inclusion}\}}
\sum_{A\in\mathrm{GL}_{3m}(R)}
f_i(\overline{z_C}A).
\]
The prescribed inclusion places \(I_{3m-j}\) and \(I^\flat\)
in their own blocks, and the bar in \(\overline{z_C}\) denotes
reduction to \(R\). For \(c'\in U(C)(\A_f)\), let
\(\Xi_\eta(c')\) be the maximal-level class sum on \(U(I_m)\)
of \(\mathcal K^{I_m,C}_{\chi_\eta^{\rm glob},1}[1,1]\) at \(c'\), with
modulus one. The coordinates of the line multiplier are
\begin{align}\label{eq:comparison-line-def}
Y_{\eta,i,\lambda}(h)
={}& \mathcal K^{I_j^-,V''}_{\upsilon_1^j,b_\eta''}
[1_{\mathrm{inc}},1](1,h) \notag\\[-2pt]
&{}\times
\sum_{[c']}\frac{\Xi_\eta(c')}{|\operatorname{Aut}(c')|}
\mathcal K^{L^+,V''}_{b_\eta'',b_\eta''}
[\Psi_i^+,Q_{i,\lambda}]\big((1,c_i^\flat,c'),h\big) .
\end{align}
The two displayed kernels have modulus \(\mathfrak M_\eta\).
The class sum over \(c'\) is at maximal level. In the first
kernel the prescribed columns are the \(I_j^-\) padding.

Put \(w_i=(s_i,\pi_{\mathfrak m}1_{n''})^{\mathsf t}\), where
the notation means the vertical stack, and let \(J_{\eta,i}\)
be the inverse image in the standard compact subgroup of the
matrices fixing the columns outside \(J\) modulo
\(\mathfrak M_\eta\) with \(w_i\overline D=w_i\) over \(R\).
The congruence on the lower rows implies \(D\equiv1\pmod{\mathfrak
m}\). Write \(\gamma_i\) for the divided lattice constructed
below, independently of \(\eta\).

For \(h\) of level \(J_{\eta,i}\), a small class \(c\) and
a Weyl vector \(v\), let \(\delta_{h,c,i}(v)\) be the point form
characterized by
\[
\langle \delta_{h,c,i}(v),H\rangle
=\langle v,H(\diag(h,c)\gamma_i A)\rangle_{\rm Weyl}
\]
for all receiving forms \(H\). Both products are linear in the
second variable, and the product on forms is the class-sum product.
Here \(A\) is the finite compact translation whose columns at
\(S_g\) give the original inclusion \((0,Z)^{\mathsf t}\)
and whose transpose at \(Q\) carries \(J\) to the original
inclusion. Take a permutation at \(Q\) and the identity elsewhere.
By the split oscillator formula for this translation, its residue
function at \(Q\) is
\(\prod_{w\in Q}\chi_{\eta,w}(\det(T_w|_J))\), where \(T_w|_J\)
is the \(r\)-by-\(r\) block of the designated rows of \(T_w\).
This defines the point form with the original tame level
character and the prescribed class weights. Take the Cartan
product of
\(\overline{\beta Y_{\eta,i}(h)}\) and \(\zeta_{i,c}\) for its
value, with the highest minor polynomial sent to the product
of the two highest minor polynomials. The nonzero scalar
\(\beta\) is common to all twists. Sum these point forms over
\((i,c)\) and over \(h\) at level \(J_{\eta,i}\), multiplying the
result by \(g^\Lambda\). This is \(B_\eta\zeta\), with
\begin{equation}\label{eq:cartan-scale}
\Lambda=\sum_{v\in\Phi}\left(
3m\sum_{a<r+9m+1} k^+_a(v) +
(t-9m-1)\sum_{a<t-9m-1} k^-_a(v) \right).
\end{equation}
The point forms include the residue determinant character.
Its values on the relevant unit determinants are roots of unity.

We construct the divided lattice and verify its residue condition.
The calculation is local at a chosen split place. Write \(\pi\)
for the local generator of \(\mathfrak m\), and write \(J\) and
\(Z\) for the fixed coordinate embeddings of the rows in the two
summands. In these coordinates the original ray condition uses
the embedding \((0,Z)^{\mathsf T}\), written as a block column.
Lift \(s_i\) to the valuation ring, and let the rows of \(D_0\)
be a basis of the row lattice generated by \(s_i\) and \(\pi I\).
Then \(U_0=\pi D_0^{-1}\) is integral. On the second summand put
\(A_0=ZZ^{\mathsf T}+\pi(I-ZZ^{\mathsf T})\) and
\(A_1=\pi ZZ^{\mathsf T}+I-ZZ^{\mathsf T}\).
The two integral matrices
\[
C_0=\begin{pmatrix}U_0&JZ^{\mathsf T}\\0&A_0\end{pmatrix},
\qquad
G_0=\begin{pmatrix}D_0&-D_0JZ^{\mathsf T}\\0&A_1\end{pmatrix}
\]
have product \(\pi I\). Take the component of \(\gamma_i\) at the
chosen place to be \(C_0\), at its conjugate place the conjugate
inverse transpose, and elsewhere the identity. This is unitary
and \(\pi\gamma_i^{-1}\) at the chosen place reduces to \(G_0\).

Let \(X=(X_+,X_-)^{\mathsf T}\) be a block column of residue matrices
modulo \(\pi^2\). If \(G_0X=\pi(0,Z)^{\mathsf T}\), the lower
equation gives \(X_-=ZT\) with \(T=Z^{\mathsf T}X_-\equiv I\pmod\pi\).
The upper equation is \(D_0(X_+-JT)=0\). For \(Y=T^{-1}\),
this is equivalent to
\[
X_-Y=Z,\qquad
\begin{pmatrix}s_i\\\pi I\end{pmatrix}X_+Y
=\begin{pmatrix}s_i\\\pi I\end{pmatrix}J .
\]
Indeed the stacked rows and \(D_0\) generate the same row lattice,
and the lower equation forces this unique \(Y\). Conversely any
\(Y\equiv I\pmod\pi\) satisfying the two block conditions gives
\(G_0X=\pi(0,Z)^{\mathsf T}\) on multiplying by \(Y^{-1}\).
This proves the indicator identity. Also \(\pi D_0\bmod\pi^2\)
has row space, after division by \(\pi\), contained in that of
\(s_i\bmod\pi\). Thus its rank is at most \(3m\). Choose a basis
of columns adapted to its kernel, and lift the basis change
to the valuation ring. At most \(3m\) columns of \(\pi G_0\)
from the first summand can survive in the resulting coordinates.

\paragraph{The scale of the line multiplier.}
Let \(s_v=\sum_{a<n''}k_a^+(v)\), the number of stacked
determinants at \(v\). The adjacent differences of the row
parameters telescope to
\[
s_v+j+(t+k-1)/2=w_j(v),\qquad
s_v\le b_1+b_2+(m+1)h .
\]
Only the last rows of the unit-gap block and the rows after
it contribute, so \(n''+2m-a\le31m\) whenever the shape has
a column of height \(a\). Set
\[
D_+=\sum_v\sum_{a<n''}(n''-a) k_a^+(v).
\]
The \(Q_{i,\lambda}\) are homogeneous of degree \(D_+\).
There is a positive integer \(H_+\le D_+^{3D_+}\) for
which all \(H_+Q_{i,\lambda}\) have coefficients in the
ring generated by the entries of the short basis matrices.
To see this, use the integral change of coordinates that
replaces a minor of height \(a\) by the complementary minor
of height \(n''-a\) in the reversed order. Jacobi's minor
identity gives both this map and its integral inverse after
extracting the determinant factor, and identifies the two
Gram matrices by congruence. The inverse Gram matrix of the
complementary Weyl representation is its integral Fischer matrix
divided by its hook integer, as in the proof of
Corollary~\ref{cor:original-level-gram}. Take \(H_+\) to be that
integer. The Fischer norm of a product of minors of total
degree \(D_+\) is bounded by \(\sqrt{D_+!}\), by symmetrizing
the tensors of the exterior powers. This gives the stated
bound for \(H_+\) and shows that it works for all the choices.

If the entries of the short bases and the \(L^+\)-variables
have modulus at most \(g^4\), the specialized coordinate
vector satisfies, at every complex embedding,
\begin{equation}\label{eq:comparison-line-poly-bound}
\|Q_i(z)\|_{\rm Weyl}^2\le
g^{279m\sum_v s_v}.
\end{equation}
For a factor of height \(a\) remove the prescribed upper
rows in the positive block by column operations. The
determinant in the remaining variables takes the form
\(\det[X,Z]\), with \(a\) variable columns, and with the
fixed columns of \(Z\) coming from the \(L^+\)-variables
and the specified rows of the short basis. If \(Z\) has
dependent columns, the determinant is zero. Otherwise
project \(X\) orthogonally to their complement. The
determinant becomes a single Weyl evaluation of height
\(a\) whose squared norm is \(\det(Z^*Z)\). There are at
most \(n''+2m-a\le31m\) fixed columns in these determinants
using the actual column heights and \(n''=k+10m\).
Hadamard's inequality bounds that norm by
\(((n''+2m)g^8)^{31m}\le g^{279m}\). The Cartan product
has norm at most the product of its input norms, since the
highest-vector normalization is the orthogonal projection
onto the highest-weight summand. Multiplication gives
\eqref{eq:comparison-line-poly-bound}. The bound \(g^4\)
on the conjugates of the short basis entries follows from
the short-basis estimate for the definite lattices.

For a kernel of two definite spaces of ranks \(a,b'\)
and a homogeneous polynomial of degree \(D'\), use
the scalar
\[
s(a,b',D')=(g^2)^{2fab'}\,\kappa_0^{ab'}
(g^2 d\,c_{\rm jet})^{D'} .
\]
It applies when \(qg^2\) belongs to the modulus, the residue
values are integral away from \(q\), and the adelic arguments
and the coefficients of the polynomial are integral above
\(\ell\nmid q\) and at the specified embedding. Indeed,
finite additive orthogonality writes the named vector as a
combination of shifts of the vacuum. Multiplication by
\((g^2)^{2fab'}\) makes the coefficients integral at \(\ell\)
since the residue ring has size dividing \((qg^2)^{2f}\).
At \(\ell\) the shifts lie in \((g^2)^{-1}\widehat{\OO}_E\).
Integral isometries preserve these shifts and their finite
Weil multipliers are units. The normalized vacuum
\(\kappa_0^{ab'}\) and the integral jet estimate at scale
\(g^2 d\,c_{\rm jet}\) of Section~\ref{sec:standard-theta-products}
give the result, including the factor to the degree \(D'\).

When \(q=1\), both ranks are at most \(40k\), \(D'\le g\),
all conjugates of the residue values have modulus at most
\(M\), and \(|\sigma P(z)|\le B\) for \(|\sigma z_i|\le
g^4\), the conjugates of the scaled kernel have modulus at
most \(e^{x_1} M B\). For the bound, the naming formula has
sum of coefficient moduli at most the residue ring size
to the power \(ab'\), times \(M\). Apply
\eqref{eq:conjugate-vacuum-bound} to its translates and
integrate the real polynomial in the Gaussian. At conjugate
scale \(g^2 d\,c_{\rm jet}\) the squared radius for the
Gaussian estimate with degree \(D'\) is
\[
(g^4 d^2/\Omega)(2D'+2)R_0,\qquad R_0\ge0 .
\]
It is at most \(g^8 e^{2R_0}\). Homogeneity therefore
bounds the polynomial there by \(B e^{D'R_0}\).
The remaining Gaussian integral contributes
\((2D'+2)^{fab'}\). Together with the naming and vacuum
factors and \((g^2)^{2fab'}\), its logarithm is bounded by
\[
O_d\bigl((N_1ab'+1)^2+fab'\log(g(2D'+2))\bigr)<x_1 .
\]
This argument applies to every linear functional of the
coordinate polynomial. Using the unit ball of the Weyl
dual in \eqref{eq:comparison-line-poly-bound} gives the
same bound in the Weyl norm.

The negative-padding kernel in \eqref{eq:comparison-line-def}
is converted to a definite one by conjugation. For the
standard spaces of ranks \(j,n''\), let \(\xi_-\) be the
fixed phase in this conversion. The definite kernel has
characters \(1,(b_\eta'')^{-1}\upsilon_1^{n''}\), and its
indicator is the conjugate indicator with the matrix
multiplied by the residue of a fixed finite integral idele
\(v_-\) with \(v_-\overline{v_-}=-1\).
Choose it once by surjectivity of the norm on units at the
unramified nonsplit places and by using \((-1,1)\) at split
pairs. With this convention the conjugate of the definite
kernel is \(\xi_-\) times the negative-padding kernel.
Changing the sign of the source Hermitian form conjugates
the real Fock model. Multiplying the finite coordinates by
\(v_-\) gives the same change in the finite Heisenberg
pairing since its norm is \(-1\). The resulting phase is
independent of both characters and the level.
Take
\begin{equation}\label{eq:comparison-beta}
\beta=M_g^2 H_+\,s(3m-j+6m+1+3m,n'',D_+)\,
s(m,3m,0)\,\overline{s(j,n'',0)}\,\xi_- .
\end{equation}
The two factors \(M_g\) clear the stabilizers in the two
maximal-level sums in \eqref{eq:comparison-line-def}.

To check the line gauge, use embedding \(\phi\circ\mathrm{conj}\)
for the unconjugated kernels, where \(\mathrm{conj}\) denotes
complex conjugation. Each finite argument admits a rational unitary
left transport into the integral chart at every place
over \(\ell\). The character factors at the first two
scalar kernels have exponent zero on the transported
arguments. In the last kernel let \(\delta_h\) be the
transport on \(V''\) and \(\delta_L\) the block transport
on \(L^+\). It acts on the determinant polynomials by
\(X\mapsto\delta_h^{-\mathsf t}X\delta_L^{\mathsf t}\).
Transport the short rows by
\(D_i^\flat\mapsto D_i^\flat\delta_\flat^{\mathsf t}\).
These rows are integral in the chart because the original
rows belong to the lattice represented by \(c_i^\flat\).
The stacked matrix is square of size \(2m+n''=p_j+\dim L^+\).
In the prescribed column order the transports at \(v\) are left multiplication
by \(\operatorname{diag}(I_{2m},\delta_{h,v}^{-\mathsf t})\) and right
multiplication by \(\operatorname{diag}(I_{p_j},\delta_{L,v}^{\mathsf t})\).
The \(s_v\) determinants contribute
\[
\prod_v
\bigl[\det(\delta_{h,v}^{-1})\det(\delta_{L,v})\bigr]^{s_v}.
\]
Since \(b_\eta''\) has weight \(-s_v\), the finite change of arguments
contributes the reciprocal factor. Expansion in the first columns
leaves the Schur action at \(\delta_h^{-1}\), whose conjugate is the
transport in the Weyl gauge. Each coordinate is a sum of products of
the three scaled integral kernels with the stabilizer denominators
cleared. Thus
\begin{equation}\label{eq:comparison-line-integrality}
\big\|\overline{\beta Y_{\eta,i}(h)}\big\|_{\phi,h}\le1
\quad(\ell\nmid \operatorname{N}Q),
\end{equation}
where \(\|\cdot\|_{\phi,h}\) is the maximum norm of the Weyl
coordinates in the integral chart at \(h\).

At \(\eta=1\) all the pertinent ranks are at most \(40k\).
The phase in \(\beta\) cancels under the conversion of the
negative-padding kernel, before any embedding is applied.
The logarithmic cost of the finite character sum in
\(\Psi_i^+\), of the two class counts and of \(M_g^2\) is
bounded by a polynomial in \(x\), in addition to the
three kernel bounds \(e^{x_1}\). Indeed the sum in
\(\Psi_i^+\) has at most \(|R|^{9m^2}\) terms, including
under conjugation, and both class counts are bounded by
\(\exp(x^{29}(1+\log g^2))\) by counting short bases and
then their reductions. The scalar \(H_+\) and the bound
\eqref{eq:comparison-line-poly-bound} have logarithmic
cost \(O(fmb\log b)\). Since
\[
fmb\log b+x_1+x^{O(1)}=o(rB_0),
\]
the squared Weyl norm of every conjugate of the line value
in \eqref{eq:comparison-line-integrality} is at most
\(\exp(rB_0)\).

\paragraph{The integral table map.}
Lift the basis change for the positive columns of \(G_0\)
to an integral invertible matrix. Off the exceptional
\(3m\) columns, those columns of \(G_0\) are divisible by
\(\pi\). Thus \(\gamma_i^{-1}\) on the first block has
integral columns there, and multiplying the remaining
ones by \(g\) makes them integral as well. Each minor in
the positive Weyl lattice uses at most \(3m\) corrected
columns. On the second block use the inverse transpose
in the contragredient weight. That operation conjugates
the finite embedding, and multiplying its \(n^\circ\)
columns by \(g\) clears its inverse denominators. In
Schur coordinates this gives
\begin{equation}\label{eq:comparison-cartan-gauge}
\|\operatorname{Cartan}(y,\zeta)\|_{\phi,\diag(h,c)\gamma_i}
\le |g|_\ell^{-\Lambda}
\|y\|_{\phi,h}\,\|\overline\zeta\|_{\phi\circ\mathrm{conj},c}.
\end{equation} The two exponents in
\eqref{eq:cartan-scale} count the maximum number of
corrected columns in all the minors. The determinant
exponent of the mixed weight is the one used in
contragredient duality, so gives no further denominator.
The compact translation in the point form preserves the
gauge, and its tame scalar has absolute value one at
\(\phi\). Finally \(J_{\eta,i}\) is contained in the
principal marked level. Its class stabilizers are trivial
by reduction at the marked places and the trace argument
of Section~\ref{sec:hermitian-spaces}. Combining
\eqref{eq:comparison-line-integrality} and
\eqref{eq:comparison-cartan-gauge} proves the integral
property for every table satisfying the conjugate
integrality test of Corollary~\ref{cor:original-level-gram}.

At \(\eta=1\) the squared conjugate Weyl norms of the scaled
line values are bounded by \(\exp(rB_0)\). The Cartan product
has operator norm at most one with the highest-vector
normalization. The remaining factors in the squared norm of
the sum are bounded by the squares of the numbers of terms,
the class count in the receiving group, \(g^{2\Lambda}\), and
the hook integer. To bound these, all the levels contain
principal level dividing \(\mathfrak m^2\) at the chosen
places. The class count is bounded as in
Section~\ref{sec:short-comparison} by counting the short bases
of the integral lattices and their reductions modulo \(\mathfrak m^2\).
The table indices add choices of integral frames and matrices over
\(\OO_E/\mathfrak m^2\), so their logarithmic count is bounded
by a fixed power of \(x\). The negative weights are bounded by
\(h\), which also makes the logarithm of the hook integer
polynomial in \(x\). The positive shape contributes at most
\(O(fmb)\) to \(\Lambda\), up to a fixed power of \(x\): its
only potentially larger difference of row parameters is at
the change from the long block of \(k-1\) rows to the remaining
\(m\) rows, and this difference is \(O(b)\).
Thus the logarithmic cost beyond the line values is
\(O(fmb\log g)+O(x^C)\) for a fixed \(C\).
It is at most \(rB_0\), since \(r/k\) tends to one,
\(a\ge xb\), \(m^2\le4x\), and \(\log g=O(\log b)\).
This gives \eqref{eq:comparison-arch-table}.

\paragraph{The finite matching.}
Put \(U'=W_j\oplus I_j^-\oplus I_{3m-j}\oplus I^\flat\)
with its signed form and let
\[
b_{\rm car}=\mu^\flat
\upsilon_1^{\,m+j+(t+k-1)/2-jh}.
\]
On \(U(C^\pm)\) take the lift of \(1\) from \(U(I_m^-)\)
at modulus one with characters \(\upsilon_1^m,1\) and
polynomial \(\prod_v\det(X_{--,v})^{2m}\) on the two
negative blocks. Denote this fixed form by \(\mathcal F\).
Define
\begin{equation}\label{eq:comparison-natural-def}
F_i^\natural(g')=
\int_{[U(C^\pm)]}\mathcal F(x)\,
\mathcal K^{C^\pm,U'}_{\upsilon_1^m,b_{\rm car}}
[f_i,P_i^\natural]\bigl(x,(g',1,c_i^\flat)\bigr)\,dx .
\end{equation}
The modulus is \(\mathfrak m^2\). In \(P_i^\natural\)
the negative determinant uses the \(j\) negative padding
rows first, then the \(m-j\) negative rows of \(W_j\) in
increasing index order, and the negative \(m\) columns of
\(C^\pm\). Its exponent at
\(v\) is \(s_v+n''+m\). Use one positive determinant
\(\det(E'X_+)\) per stacked determinant, where \(E'\)
is its matrix of \(2m\) prescribed rows and \(X_+\)
is the positive-positive variable block. The factors
from the ordered lists use the rows of \(D_i^\flat\)
in its own block. This is the polynomial on the right
of the determinant matching in
Proposition~\ref{thm:comparison-theta-exchange}, with the
\(I_{3m}\) rows omitted.

Let \(K_{\eta,i}(g')\) be the \(J_{\eta,i}\)-class sum of
\(\mathcal K^{W_j,V''}_{a_j,b_\eta''}\) with
polynomial of the positive Weyl vector \(Y_{\eta,i}(h)\).
Its residue function on \(T\) is
\begin{equation}\label{eq:comparison-column-datum}
1_{\{w_i\overline T=w_iJ\}}\,
\chi_\eta\bigl(\det(T|_{J\times\{1,\ldots,r\}})\bigr).
\end{equation}
The bar again means reduction to \(R\), and the character
is extended by zero on nonunits.
