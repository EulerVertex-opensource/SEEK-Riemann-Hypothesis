---
type: proposition
title: "The marked and twist types"
status: draft
source:
  kind: "original"
  location: "sections/galois-rows.tex, lines 168-273 (running text of the manuscript)"
depends_on: ["text_attachment_at_the_definite_member"]
uses_definitions: ["def_residue_characters_and_lift_characters"]
tags: ["grh-manuscript", "sec-galois-rows"]
---

The assertions established in this passage of the running text (`sections/galois-rows.tex, lines 168-273 (running text of the manuscript)`, under the heading “The marked and twist types”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/galois-rows.tex, lines 168-273 (running text of the manuscript).*

\subsection{The marked and twist types}

Let \(w\) be split, with residue field \(k_w\). Write \(K(1)\)
for the kernel of reduction of \(\mathrm{GL}_N(\OO_w)\).
A square-free monic label \(c\) with nonzero constant coefficient
is a product of distinct irreducible factors. An irreducible factor
of degree \(d\) specifies the Green cuspidal representation of
\(\mathrm{GL}_d(k_w)\) associated with the corresponding regular
character of \(\F_{q_w^d}^{\times}\). The character is specified by
the root and the faithful character of the residue field. The
finite representation of the product label is the parabolic product
of these cuspidal representations. We also allow blocks of size
\(t_l\) carrying \(\chi_l\circ\det\), where the \(\chi_l\) are
distinct and their degree-one labels are disjoint from the roots
of \(c\).

The depth-zero correspondence determines the inertia of these local
representations. For each Green cuspidal of degree \(d\), the corresponding
depth-zero supercuspidal of \(\mathrm{GL}_d(E_w)\) has parameter
induced from the character of the degree-\(d\) unramified extension
specified by the same finite character. The rectifying twist is
unramified, so its inertia consists of the \(d\) Frobenius
conjugates and has zero monodromy. Use these inertial orbits and,
for each \(\chi_l\), \(t_l\) copies of its character on inertia.
Take every monodromy partition to be a partition into ones. The
Schneider--Zink compact type for this inertial parameter is the
inflation from \(\mathrm{GL}_N(k_w)\) of the finite representation
just described. In the depth-zero construction the simple
character is trivial, so the construction of the compact type
is the finite parabolic product over the distinct cuspidal supports.
For a support of multiplicity one it gives the cuspidal itself.
For \(t_l\) copies of a character of \(k_w^\times\), the partition
into ones selects the trivial representation of
\(\mathrm{GL}_{t_l}(k_w)\) twisted by \(\chi_l\circ\det\). The
trivial representation occurs in the Borel induction and has
no invariants of this type in a parabolic induction involving a
nontrivial finite Steinberg factor by Frobenius reciprocity.
Parabolic products across distinct cuspidal supports are irreducible.
The compact-type implication bounds the partitions of the local
parameter of any containing representation by those of this type,
with the same inertial support. Since each chosen partition is
minimal, the bound is equality. The resulting local parameter is
tame and has zero monodromy. This use of the characteristic-zero
compact-type theorem is independent of the global coefficient
prime. For a regular depth-zero character the rectifier
is unramified and therefore has trivial restriction to
inertia~\cite[Proposition~3.4 and Theorem~9.5]{AdrianRoeRectifiers}
\cite[Theorem~3.7\textup{(1)}, \S\S6.3, 6.9 and Corollary~6.21]{ShottonTypes}.

Let \(D_w\) be the factorial of the degree of the
square-free block, with \(D_w=1\) when that block is empty. All
nonzero roots of \(c\) belong to \(\F_{q_w^{D_w}}\), as each
irreducible factor has degree dividing \(D_w\). Use on this field
the restriction of the same faithful character \(T_w\) on the
algebraic closure that defines the Green labels. Choose \(u^{q_w^{D_w}-1}
=\varpi_w\) over the degree-\(D_w\) unramified extension. For
inertia \(s\), let \(d_s\) be the exponent of
\(T_w(\overline{s(u)/u})\) relative to
\(\exp(2\pi i/(q_w^{D_w}-1))\). For a subfield of degree \(d\mid D_w\),
raise \(u\) to \((q_w^{D_w}-1)/(q_w^d-1)\). The tame reciprocity
symbol for this root is the norm to \(\F_{q_w^d}\) of
\(\overline{s(u)/u}\), on which \(T_w\) takes the value
\(\exp(2\pi i d_s/(q_w^d-1))\). A root \(x\) with
\(T_w(x)=\exp(2\pi i a/(q_w^d-1))\) labels the character
\(T_w^a\) on that field. Its value on the symbol is
\(T_w(x)^{d_s}\). Thus the degree-\(d\) factor contributes
\(\iota(T_w(x)^{d_s})\) as \(x\) runs through its roots. A
determinant block contributes \(t_l\) copies of the same formula
with the degree-one root corresponding to \(\chi_l\).
Off \(\ell\) the zero monodromy comparison identifies this with
the polynomial of the actual finite inertia operator. Above
\(\ell\) it identifies the polynomial of the inertia operator
on the potentially crystalline periods at every labeled embedding.
Indeed Frobenius semisimplification leaves the inertia action
unchanged, and once monodromy vanishes the semistable comparison
on a finite extension is the crystalline comparison. Changing the
prolongation conjugates the decomposition group and the action on
the periods. The cyclotomic character is crystalline at places above
\(\ell\) and unramified away from \(\ell\). Equation
\eqref{eq:galois-column-duality} therefore carries the same
inertia polynomial to the conjugate inverse element at \(\bar w\).

The finite types consumed here come from the given level action.
At a marked place the parahoric preserves the first block and its
finite unipotent radical fixes the form. On the first
block its action on the label is multiplied by the inverse of the
prescribed determinant character \(\omega_w^j\). Tensoring a
Green cuspidal with a determinant character multiplies its orbit
of roots by the element of \(k_w^\times\) labeling that character.
The complementary block acts trivially. Finite Frobenius
reciprocity applied to this parahoric action gives the product type
above, namely the scaled label of degree \(n_i\) and the trivial
determinant block of size \(t_i\). At the definite source in rank
\(r\) the finite label is unscaled. The rank-one constant source
has label \(X-1\). The good-label conditions give a primitive
label above each marked rational prime in rank \(r\); the exclusion
of the forbidden degree-one factors means that the scaled labels
have no root \(1\). Thus the scaled roots and the complementary
trivial block have disjoint supports, as required for the compact
type calculation. At a twist place the two determinant blocks
carry the trivial character and the inverse twist character. Tame
reciprocity gives the eigenvalues \(1\) and \(\psi(s)\) on inertia.
These places are off \(\ell\) and the twist character is nontrivial
there. Hence \((X-1)(X-\psi(s))\) kills the matrix. The conjugate
place follows by inverse conjugation.
