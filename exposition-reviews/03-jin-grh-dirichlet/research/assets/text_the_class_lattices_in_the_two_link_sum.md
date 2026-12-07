---
type: proposition
title: "The class lattices in the two-link sum"
status: draft
source:
  kind: "original"
  location: "sections/sieve.tex, lines 710-1002 (running text of the manuscript)"
depends_on: ["text_archimedean_trace_matching", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_local_comparisons", "text_spanning_at_the_principal_level", "text_subspace_and_congruence_counts", "text_the_lifts_at_finite_level", "text_the_two_energy_estimates", "text_weights_and_measures"]
uses_definitions: ["def_automorphic_data", "def_hermitian_spaces_x_j_y_j", "def_level_prime_n", "def_self_dual_lattices_on_y_j", "def_split_prime_pi_n"]
tags: ["grh-manuscript", "sec-sieve"]
---

The assertions established in this passage of the running text (`sections/sieve.tex, lines 710-1002 (running text of the manuscript)`, under the heading “The class lattices in the two-link sum”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:link-count`.

## Proof

*Transcribed verbatim: sections/sieve.tex, lines 710-1002 (running text of the manuscript).*

\subsection{The class lattices in the two-link sum}
\label{sec:link-count}

The positive lattice used for the pair weights of
Appendix~\ref{app:local} is the intersection with the
Eichler lattice on the middle space, so its discriminants
need not be those of the self-dual class lattices alone.
Let \(K_X\) be the full stabilizer on \(X_0\),
\(K_\pi\subset K_X\) the last-row stabilizer modulo
\(\pi_N\), and \(K_g\) its intersection with the
marked level. The basis \(e'\) of
Section~\ref{sec:hermitian-spaces} shows that before
transport the positive part of the middle lattice is
\[
\{x\in\widehat{\OO}_E^{\,k}:x_k\in
\pi_N\widehat{\OO}_E\}.
\]
At a coarse class represented by \(u\) of level \(K_X\),
the fine class represented by \(ua\), \(a\in K_X\), has
the transport of this lattice by \(ua\). For a subspace
\(T\subset X_0\), its fine discriminant is the coarse
\(d(T)\) times the cardinality of the image of
\(e_k^{\mathsf t}a^{-1}u^{-1}\) on the saturated
coarse lattice in \(T\), modulo \(\pi_N\).
This is because passing to the kernel of that row
map multiplies the real covolume by the image order.

The rows \(e_k^{\mathsf t}a^{-1}\bmod\pi_N\) identify
the cosets \(aK_\pi\) injectively. They run through all
tuples of nonzero rows over the \(f\) residue fields at
\(\pi_N\), since reduction is onto at these split places.
In particular \([K_X:K_\pi]=(N^k-1)^f\).
In \eqref{eq:matrix-count} take one row, the primitive
lattice basis of \(T\) in the coarse lattice, \(s\)
complementary directions for \(\operatorname{codim}T=s\),
and \(K=\pi_N O\). The row count gives an upper bound
\(N^{f(s+1)}d(T)^{-k-1}\) for the sum of the inverse
powers of the fine discriminants over \(K_X/K_\pi\).
The rational stabilizer of the coarse class acts freely
on \(K_X/K_g\) by the marked-level freeness. The
discriminant sum over its fine classes is therefore
\([K_\pi:K_g]\) times the row sum divided by the order
of the stabilizer. In reindexing \(T\) one uses the
rational isometry identifying the chosen representatives
within a coarse class. Counting all fine classes in
this way and applying \eqref{eq:subspace-sum} gives
\begin{align*}
\sum_c\sum_{\operatorname{codim}T=s} d_c(T)^{-k-1}
&\le \frac{\#\{c\}}{(N^k-1)^f}
N^{f(s+1)}(200fk\operatorname{rd}_E)^{fs(k+1)}
\\
&\le \#\{c\}N^{-kf}\tau^{s+1}.
\end{align*}
For the last inequality, \(\tau=b^{kf/4}\),
\(\log N\le30m\log b\), and
\(\log(200fk\operatorname{rd}_E)=O(\log x)\).
The factor \((1-N^{-k})^{-f}\) is absorbed in
\(\tau^{s+1}\) since its logarithm is \(O(f/N^k)\).

The two matrix indices in the pair sum are related
as follows. Let \(X\) be the span of the isotropic
frame \(F_X\), write \(F=(F_X,z)\), and
\(F_\gamma=\gamma F\). Work in the common class
lattice \(\Lambda_c\) in the full space, and keep
its intersection with \(X_0\) for \(d_c(T)\).
The lattice \(R_\gamma=F_\gamma^*J F_X O^\varrho\)
of frame-pairing values has rank \(\min(j,\varrho)\)
at level \(j\). If \(M=F_\gamma^*J(T\cap\Lambda_c)\)
in finite coordinates, then
\[
[M:M\cap gR_\gamma]\ \mid\
[M:M\cap R_\gamma]\,g^{2f\min(j,\varrho)}.
\]
Indeed \((M\cap R_\gamma)/(M\cap gR_\gamma)\)
injects into \(R_\gamma/gR_\gamma\).

For a second term \(\gamma'\) with the same residue
data let \(T\) be the positive projection of their
common link, as in Appendix~\ref{app:local}, and
\(T_0=\{x\in T:F_\gamma^*Jx=0\}\).
This has codimension at most \(s+n\), where \(n=\varrho+1\).
A link pair with both entries in \(X_0\) has equal
Hermitian lengths, by the defining isometry of the two
middle quotients. In particular the right coordinate of
such a pair is unique given its left coordinate.
For \(x\in T_0\) this right coordinate is the middle
projection of \(\gamma^{-1}x\): the conditions
\(F_\gamma^*Jx=0\) give zero \(z\)-coordinate and
orthogonality to \(X\) after applying \(\gamma^{-1}\).
Its occurrence for \(\gamma'\) means
\(\delta=\gamma'\gamma^{-1}x-x\in X+\gamma'X\).
Indeed there are \(a,a'\in X\) such that
\((\gamma')^{-1}(x+a)\) is the right coordinate plus
\(a'\), while \(\gamma^{-1}x\) differs from the same
coordinate by a vector of \(X\).
For \(x\in\Lambda_c\), congruence at level \(g\) gives
\(\delta/g\in\Lambda_c\). Also
\(F_{\gamma'}^*J\gamma'\gamma^{-1}x=0\), so
\[
F_{\gamma'}^*Jx=-g F_{\gamma'}^*J(\delta/g).
\]
On the integral span of the two isotropic frames
\(F_X,\gamma'F_X\) the pairing on the right takes
values in \(gR_{\gamma'}\), since
\(F_{\gamma'}^*J\gamma'F_X=F^*JF_X=0\).
Consequently the index of the image of
\(F_{\gamma'}^*J(T_0\cap\Lambda_c)\) modulo
\(gR_{\gamma'}\) divides the saturation index
\(s_{\gamma'}\) of the integral span.


For the single sum, fix \(c\), the reduced Bessel-subgroup
component, and a subspace \(U\) of codimension at most \(l\).
The following count is over the near representatives
modulo the subgroups of the two class unipotents that fix
the frame pointwise. Put \(Z=F^*J\gamma F\). Its entries
are integral, as is seen from the integral term matrix
in the two class frames and the fact that the frame
columns are integral in those frames. Write \(P\) for the
first \(\varrho\) rows of \(Z\), and let \(Y\) consist of
its first \(j\) rows followed by the remaining rows
of \(1_n\). In a term of level \(j\), \(D'=\det Y\ne0\)
and \(\gamma F Y^{-1}e_b\) lies in the span of \(F\)
for \(b\ge j\). For \(j=n\) there is no shared-column
condition. Fix \(Z\) and put
\[
M'=g_0^{n^4},\qquad d'=M'gD'\overline{D'}.
\]

We count the adjoints of the middle-coordinate matrices
of \(\gamma F\) in the original middle lattice of the
left class. For \eqref{eq:matrix-count}, the output rank
is \(n\), and the primitive columns are a basis of the
intersection of \(U\) with that lattice. The number
of remaining columns is at most \(l+1\), including
the middle negative direction. Take the congruence
submodule \(g(P^*O^\varrho+Y^*O^n)\), which contains
\(d'O^n\) by the adjugate identity.
The image index for this congruence divides the
frame-value index at \(gR_\gamma\).

To bound a fiber of the middle congruence, fix one representative. For any
other representative, equality of the adjoints modulo
this submodule says that the difference of their middle
matrices, divided by \(g\), can be written as \(B'P+C'Y\)
with \(B',C'\) integral in the middle lattice.
The \(z\)-coordinates are already equal since \(Z\)
is fixed. Its intersection with \(X_0\) is saturated,
so local integral projections to this intersection allow
\(B',C'\) to be taken in the positive lattice. Approximate
\(B'\) by a rational matrix \(B''\), keeping \(B''\) and
\(L'=(\Delta_{X_0}/g-B''P)Y^{-1}\) in the positive
lattice at all finite places. This is possible by
additive approximation in the open finite-adelic
integrality conditions. For \(b\ge j\),
\(PY^{-1}e_b=0\) and the two shared columns have zero
positive part. Hence \(L'e_b=0\).
The only other column of \(L'\) outside the first
\(\varrho\) could occur at \(b=\varrho<j=n\).
For this column \(ZY^{-1}e_\varrho=e_\varrho\),
so the vector \(\gamma FY^{-1}e_\varrho\) has no
opposite-isotropic part and has \(z\)-coordinate
\(-1/N\). Its Hermitian square equals that of
\(FY^{-1}e_\varrho\), which is nonpositive. The
squared length of its positive part is at most
\(1/N\) at each real place. The same holds for the
other term. Thus \(L'e_\varrho\), the difference
of their positive parts divided by \(g\), has a
totally real integral Hermitian square bounded
above by \(4/(Ng^2)<1\) at each real place. It
vanishes by the product formula. We conclude
that \(\Delta_{X_0}=gU'P\) with \(U'\) in the original
positive lattice. In fact \(L'Y\) is a combination of
the first \(\min(j,\varrho)\) rows of \(Z\).

An integral Eichler transformation removes this
difference. Write \(F_X\) for the isotropic columns
and \(S'=(U')^*JU'\), and choose an integral
\(\eta\) with \(\eta+\bar\eta=1\). The transformation
with matrix
\[
1+g(F_X(U')^*J-U'F_X^*J)-g^2\eta F_XS'F_X^*J
\]
preserves \(J\), by expansion and the orthogonality
of \(F_X\) to \(U'\) and itself. It fixes \(F\),
is the identity modulo \(g\) on the class lattice,
and subtracts \(gU'P\) from the positive part of
the transported frame without changing its \(z\)
or opposite-isotropic coordinates. Apply such a
transformation so that all middle parts in the fiber
agree. These transformations lie in the left class
unipotent fixing \(F\).

The remaining top blocks are integral. Give them
colors by their residues modulo \(d'\). For two blocks
of the same color their difference is \(d'B\).
Equality of the frame Gram matrices implies
\(B^*P=-P^*B\). To show that there is one term per
color, first consider the original near frames at a
real place. Write \(\Lambda=\diag(\kappa_v^{\varrho-a}/\sqrt N)_a\)
and use the real scaled basis of Section~\ref{sec:spanning}.
The near condition gives \(y,y'=\gamma_v^{-1}y\)
whose inverse frame columns have lengths at most
\(b^{2n^2}\). As \(y\) is in the cut, choose real
unipotent \(u\) with \(\|uy\|\le b^{6n+2}\).
For \(x=y,y'\), the \(n\)-row matrix
\(\Lambda F^{\mathsf t}uy x^{-1}F\Lambda^{-1}\)
has entries bounded by \(b^{5n^2}\): the scaling
ratio is at most \(b^{23\varrho}\). The matrix for
\(x=y\) is unitriangular. If
\(\gamma FY^{-1}e_b=Fw\), \(b\ge j\), then these two
matrices send \(w\) and \(Y^{-1}e_b\) to the same
vector, in the respective \(y,y'\) coordinates.
Cramer's rule in the resulting system of \(2n\)
equations bounds every entry of \(D'w\) by
\((\sqrt{2n}b^{5n^2})^{2n}\). Twice this quantity
is less than \(g_0^{n^4}\) for large \(x\). The
left transformations above fix \(Fw\), so the
bound still applies after them. For \(b\ge j\) the
corresponding column of the difference times
\(\operatorname{adj}Y\), divided by \(M'\), has integral
entries, because \(d'/M'=gD'\overline{D'}\).
All its real conjugates have absolute value less than
one, so it is zero. Hence \(B\operatorname{adj}Y\)
has zero columns from \(j\) onwards.

Let \(\alpha'\) be the first \(\varrho\) columns of
\(\operatorname{adj}Y\) and put \(Q'=B\alpha'\).
The matrix
\[
S''=M'\bigl(\overline{D'}Q'-D'(Q')^*
-(P\alpha')^*Q'\bigr)
\]
is integral and skew-Hermitian by \(B^*P=-P^*B\).
Also \(gS''P=d'B\). If \(j\le\varrho\),
then \(Q'P=D'B\) by the zero columns just proved.
If \(j=n\), then \(P\alpha'=D'1_\varrho\).
In either case substitution gives the equality.
The unipotent with skew block \(gS''\) aligns
the top blocks, still in the principal level.
The two adjusted terms now have the same frame.
Their ratio on the right is in the pointwise
stabilizer of \(F\), which is contained in the
Bessel subgroup. Their reductions differ by
right multiplication by the reduction of this
subgroup, and equality of the chosen subgroup
component in the fixed coset decomposition
forces the reductions to coincide. At principal
level the definite component of their ratio is
trivial by the marked-level stabilizer argument,
and their right classes agree. The ratio thus
belongs to the right class unipotent fixing \(F\).
The chosen double-coset representatives are equal.

It follows that the fiber has at most
\(|N_{E/\Q}(d')|^{\varrho n}\) elements, one for
each top-block color. Equation~\eqref{eq:matrix-count}
adds at most the factor \(|N_{E/\Q}(d')|^{n(n+l+1)}\).
The entries of \(Z\) have absolute value at most
\(N b^{4n^2}\le b^{5n^2}\) at each real place, by
pairing the two inverse frame columns and undoing
the positive scales. Thus the number of possible
integral \(Z\)'s is at most \(b^{12fn^4}\) by ball
packing. Hadamard's bound gives
\(|v(D')|^2\le b^{11n^3}\). Together with
\(g_0\le b^{11}\) and \(g\le b^{23}\), this gives
\[
|N_{E/\Q}(d')|\le b^{2f(11n^4+23+11n^3)} .
\]
The logarithm to base \(b\) of the total bound is
at most
\(12fn^4+2f(11n^4+23+11n^3)n(2n+l)\),
which is at most \(2000n^6(l+1)f\).

These divisibilities specify which moduli to use in the
two separate sums over \(\gamma\) and \(\gamma'\).
For a fixed \(c\) and component in \(\overline{\mathsf S}\),
the estimate needed for a single sum on a subspace of
codimension at most \(l\) is \(b^{2000 n^6(l+1)f}\),
with the weight the inverse \(k\)-th power of any
multiple of the corresponding frame-value index at
\(gR_\gamma\). Applying it first at \(l=s\) and then
at \(l=s+n\) costs at most \(\tau^{s+1}\), since
\(2000n^6(2s+n+2)\le k(s+1)/4\) for large \(x\).
The class discriminant sum supplies the second
\(\tau^{s+1}\); the \(\#\{c\}N^{-kf}\) and the
cardinality of \(\overline{\mathsf S}\) cancel the
normalization \(M_0\) of the pair weights. Thus with
the single-sum bound, the pair sum at codimension
\(s\) is at most \(2^{-s}\tau^2\), giving the bound
\(2\tau^2\) used in Appendix~\ref{app:local}.
