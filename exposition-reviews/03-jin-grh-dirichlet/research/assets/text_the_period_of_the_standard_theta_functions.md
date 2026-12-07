---
type: proposition
title: "The period of the standard theta functions"
status: draft
source:
  kind: "original"
  location: "sections/theta-products.tex, lines 1-92 (running text of the manuscript)"
depends_on: ["cm_theta_integral_algebra", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_the_normalized_cm_theta_function", "text_the_normalized_cm_theta_function_3", "text_weights_and_measures"]
uses_definitions: ["def_angular_character_upsilon", "def_modulus_prime_and_quadratic_character"]
tags: ["grh-manuscript", "sec-theta-products"]
---

The assertions established in this passage of the running text (`sections/theta-products.tex, lines 1-92 (running text of the manuscript)`, under the heading “The period of the standard theta functions”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:theta-period`.

There is a scalar \(u\) which is a unit at every finite
embedding and satisfies
\begin{equation}\label{eq:cm-period}
|\sigma u|^2\operatorname{area}(\Lambda^\sigma)
=\frac{2\pi^2}{\sqrt d}
\exp\!\left(\gamma-\frac{L'(1,\chi_d)}{L(1,\chi_d)}\right).
\end{equation}
The class group of \(K\) has odd order. A class equal to its conjugate has a conjugation
invariant representative, by Hilbert's Theorem 90 applied to
the scalar relating an ideal to its conjugate. Each such
ideal is principal. Split factors occur in conjugate pairs,
inert factors are rational, and the sole ramified prime
is \((\sqrt{-d})\). Thus the squares \(I_c^2\) of ideals
\(I_c\) representing the classes represent all classes, and
\(\prod_c I_c^2=(a_0)\) is principal. Put
\(\Lambda_c=u_c I_c^2\Lambda\) in the same normalized cubic
form, and denote its discriminant by \(\Delta_c\).
Both \(u_c I_c^2\) and \(u_c^{-1}I_c^{-2}\) consist of
isogeny differentials between these two curves, in the
respective directions. Such differentials are integral
on the good models of Lemma~\ref{lem:cm-integral-algebra}.
It follows at each finite embedding that \(v_p(u_c)\)
is the negative of the value of \(I_c^2\). Thus
\(a_0\prod_c u_c\) and every \(\Delta_c\) are units at every
finite embedding.

## Proof

*Transcribed verbatim: sections/theta-products.tex, lines 1-92 (running text of the manuscript).*

\subsection{The period of the standard theta functions}
\label{sec:theta-period}

Write \(\Lambda=\Omega_0\OO_K\) for the normalized lattice of
Section~\ref{sec:cm-theta}. For an automorphism \(\sigma\) fixing
\(K\), let \(\Lambda^\sigma\) denote the lattice of the conjugate
cubic, with the conjugate invariant differential and marked
two-torsion. Its \(\OO_K\)-action is the conjugate action. The
differential of each endomorphism \(a\in\OO_K\) is still \(a\),
so this lattice is a homothety of a fractional \(\OO_K\)-ideal.

There is a scalar \(u\) which is a unit at every finite
embedding and satisfies
\begin{equation}\label{eq:cm-period}
|\sigma u|^2\operatorname{area}(\Lambda^\sigma)
=\frac{2\pi^2}{\sqrt d}
\exp\!\left(\gamma-\frac{L'(1,\chi_d)}{L(1,\chi_d)}\right).
\end{equation}
The class group of \(K\) has odd order. A class equal to its conjugate has a conjugation
invariant representative, by Hilbert's Theorem 90 applied to
the scalar relating an ideal to its conjugate. Each such
ideal is principal. Split factors occur in conjugate pairs,
inert factors are rational, and the sole ramified prime
is \((\sqrt{-d})\). Thus the squares \(I_c^2\) of ideals
\(I_c\) representing the classes represent all classes, and
\(\prod_c I_c^2=(a_0)\) is principal. Put
\(\Lambda_c=u_c I_c^2\Lambda\) in the same normalized cubic
form, and denote its discriminant by \(\Delta_c\).
Both \(u_c I_c^2\) and \(u_c^{-1}I_c^{-2}\) consist of
isogeny differentials between these two curves, in the
respective directions. Such differentials are integral
on the good models of Lemma~\ref{lem:cm-integral-algebra}.
It follows at each finite embedding that \(v_p(u_c)\)
is the negative of the value of \(I_c^2\). Thus
\(a_0\prod_c u_c\) and every \(\Delta_c\) are units at every
finite embedding.

Let \(h_K\) be the number of ideal classes. Choose \(u\) by
\[
u^{12h_K}=(a_0\textstyle\prod_c u_c)^{12}\prod_c\Delta_c.
\]
Conjugating the isogenies in both directions gives
\(\Lambda_c^\sigma=\sigma(u_c)I_c^2\Lambda^\sigma\).
Writing \(A_c=\operatorname{area}(\Lambda_c^\sigma)\),
multiplication of these areas gives
\[
(|\sigma u|^2\operatorname{area}(\Lambda^\sigma))^{6h_K}
= \prod_c A_c^6|\sigma\Delta_c|.
\]
To evaluate the product, sum the lattice zeta functions
\(\sum_{z\in\Lambda_c^\sigma\setminus\{0\}}(A_c/|z|^2)^s\).
By matching nonzero elements of an ideal with the integral
ideals in its inverse class, the sum is
\(2(\sqrt d/2)^s\zeta(s)L(s,\chi_d)\). The factor \(2\)
counts the units of \(K\).
For a lattice of area \(A_c\) the residue at \(s=1\) is
\(\pi\) and the constant term is
\(\pi(2\gamma-\log(A_c/\pi^2)-\tfrac16\log|\sigma\Delta_c|)\).
This is Kronecker's limit formula
\cite[Proposition~1]{ChamizoLimit}, with quadratic form
\(|z|^2/A_c\) and discriminant \(4\).
Equating residues gives \(\sqrt d L(1,\chi_d)=\pi h_K\).
Equating constant terms gives \eqref{eq:cm-period}.

Write \(\chi_f(z)=\upsilon(z)|z|_{\A_f}^{-1/2}\) on the finite
ideles, using the character of Section~\ref{sec:hermitian-spaces}.
An \(h\)-th power of a finite idele \(z\) has the valuations
of a principal idele \(a\) for some \(h\ge1\). Since
\(\upsilon\) is unramified at the finite places and trivial
on principal ideles,
\[
\chi_f(z)^h=\prod_{v\in\Phi}v(\bar a).
\]
Consequently \(|\sigma(\chi_f(z))|^2=|z|_{\A_f}^{-1}\)
for \(\sigma\) fixing \(K\), and its \(p\)-adic size is the
product of the sizes of the components of \(z\) at the
embeddings \(\iota\circ\bar v\).
Let \(s_0\) be the principal \(f\)-th root of
\(\chi_f(\alpha)^{-1}\). Set \(s_1=s_0/u\) and put
\[
A_*=(2\pi/\sqrt d)^{1/2},\qquad
c_{\rm jet}=s_1 A_*/\Omega_0 .
\]
The components of \(\alpha\bar\alpha\) generate the inverse
relative different, so
\(|\sigma(s_0)|^2=\operatorname{rd}_E/\sqrt d\).
The \(p\)-adic size of \(s_1\) is the inverse of that of
\(\alpha\) at any \(\iota\circ\bar v\). These sizes of
\(\alpha\) are independent of \(v\), since \(\alpha\)
is \(1\) or has the valuation of the inverse cyclotomic
different on the entire half above the induced \(K\)-place.
