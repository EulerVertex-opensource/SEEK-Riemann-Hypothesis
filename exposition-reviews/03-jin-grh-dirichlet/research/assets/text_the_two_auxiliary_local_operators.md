---
type: proposition
title: "The two auxiliary local operators"
status: draft
source:
  kind: "original"
  location: "sections/galois-rows.tex, lines 489-585 (running text of the manuscript)"
depends_on: []
uses_definitions: ["assumption_galois_columns", "assumption_galois_rows", "assumption_galois_spherical_places"]
tags: ["grh-manuscript", "sec-galois-rows"]
---

The assertions established in this passage of the running text (`sections/galois-rows.tex, lines 489-585 (running text of the manuscript)`, under the heading “The two auxiliary local operators”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/galois-rows.tex, lines 489-585 (running text of the manuscript).*

\subsection{The two auxiliary local operators}

Let \(w\nmid\ell\) be an added split place. In the line case write
\(P\) for the parabolic of block sizes \((1,N-1)\), and \(J\)
for the inverse image of \(P(k_w)\) in \(\mathrm{GL}_N(\OO_w)\).
The type is the residue character \(\chi\) of the first entry,
trivial on the other block. The condition on \(\zeta\) in
Section~\ref{sec:fit-galois} makes \(\chi\) nontrivial. As in
the finite-type calculation, the local parameter has zero
monodromy and precisely one ramified line. Its Weil character
on that line is a tamely ramified character, written \(\chi_0\)
under geometric reciprocity. The rest of the parameter is
unramified. There is a unique spherical representation \(\pi'\)
of \(\mathrm{GL}_{N-1}(E_w)\) with that unramified parameter
when using the local correspondence before the common rank-\(N\)
norm twist. The original local representation is the normalized
induction of \(\chi_0\boxtimes\pi'\) from \(P\). Indeed, the
ramified line and the unramified cuspidal support are on distinct
cuspidal lines, so their segments cannot link. The segment
classification gives the irreducible parabolic product with
this local parameter~\cite[\S\S4, 6 and 9]{ZelevinskySegments}.

Taking \(K(1)\)-invariants in this induction, by Iwasawa
decomposition and finite averaging, gives the induction of
\(\chi\boxtimes (\pi')^{K_{N-1}(1)}\) from \(P(k_w)\).
The finite parabolic product of \(\chi\) and the trivial
representation of \(\mathrm{GL}_{N-1}(k_w)\) is irreducible.
The finite summands of \((\pi')^{K_{N-1}(1)}\) all have unramified
cuspidal support, as is seen by putting the spherical \(\pi'\)
in an unramified principal series and taking \(K_{N-1}(1)\)-invariants.
The factorization over distinct cuspidal supports in the finite
character ring therefore identifies the multiplicity of the line
type with \(\dim (\pi')^{\mathrm{GL}_{N-1}(\OO_w)}=1\).
A generator in the induction model is the function supported on
\(P(E_w)J\) whose value at \(1\) is a nonzero spherical vector.
The transformation law on \(P(E_w)\cap J\) agrees with the
prescribed character of \(J\), so this specifies a function.

An embedding of \(\pi'\) in a normalized unramified principal
series is obtained by dualizing a standard quotient presentation
of its contragredient. Write \(\chi_1,\ldots,\chi_{N-1}\) for the
inducing characters in that presentation of the embedding.
Induction in stages now embeds the local representation in the
normalized principal series with characters
\(\chi_0,\chi_1,\ldots,\chi_{N-1}\). Let \(L_0\) be evaluation
at \(1\) and let \(L\) be \(L_0\) after averaging over the
pro-unipotent Iwahori \(I_1\). On the parahoric line the
average acts as the identity. Its spherical vector in the
second factor gives a nonzero function constant on the
maximal compact group there, whose value at \(1\) is nonzero.
For a dominant diagonal \(h'=\diag(t_0,\ldots,t_{N-1})\),
write an element of \(I_1\) as an upper triangular factor
and a lower unipotent factor. The upper factor has trivial
inducing character. Moving the lower factor through \(h'\)
keeps it in \(I_1\), since \(|t_i|\le |t_j|\) for \(i\le j\).
Thus on each \(I_1\)-fixed vector \(L\) transforms under
\(h'\) by \(\delta_B^{1/2}(h')\prod_i\chi_i(t_i)\), with
\(\delta_B\) the Borel modulus. This is the exponent relation,
with exponent characters \(\chi_i|\cdot|^{(1-N)/2}\).
A nonzero vector
in a simultaneous Hecke space has a nonzero projection to at
least one automorphic summand carrying the type. Applying the
functional to that projection gives the desired functional on
the vector. This construction is valid even with repeated
unramified Satake roots.

Put \(\theta_i=\chi_i(\varpi_w)q_w^{(N-1)/2}\) for
\(0\le i<N\). The pro-unipotent Iwahori double coset for
\(h=\diag(\varpi_w,1,\ldots,1)\) has \(q_w^{N-1}\) one-sided
cosets, represented by translations of \(h\) by the elements
of the upper right row modulo \(w\). These representatives
also work for \(J/(J\cap hJh^{-1})\), since intersection
with \(hJh^{-1}\) makes the upper right row zero modulo \(w\).
The type character and its conjugate by \(h\) agree on this
intersection. So the sum of these cosets maps the type space
to itself. The upper unipotent translations fix \(L_0\).
On \(h\) this evaluation transforms by
\(\chi_0(\varpi_w)q_w^{-(N-1)/2}\), the latter power being
the square root of the Borel modulus. Thus for the line Hecke
operator \(U\) given by the sum of the cosets,
\(L(Uy)=\theta_0 L(y)\). By local compatibility the attached
representation before multiplication by \(\alpha_\ell\) has
tame eigenvalues \(\zeta,1,\ldots,1\), where
\(\zeta=\iota(\chi(\bar u))\) for the chosen local unit \(u\).
Frobenius commutes with this inertia action, since these tame
characters have order dividing \(q_w-1\). On the ramified line
the geometric Frobenius eigenvalue is \(\iota(\theta_0)\), and
on the remaining block its characteristic roots are
\(\iota(\theta_i)\) for \(i>0\). For every integer \(d\)
the roots for \(\phi\tau^d\) are therefore
\(\iota(\theta_0)\zeta^d\) and \(\iota(\theta_i)\), \(i>0\).
Cayley--Hamilton gives the required annihilator on the actual
operator. For the full determinant type, twisting by its inverse makes the local
representation spherical. Undoing the twist gives the stated
scalar on tame inertia. The normalization by \(\alpha_\ell\)
is unramified at \(w\), so its value on inertia is one.
