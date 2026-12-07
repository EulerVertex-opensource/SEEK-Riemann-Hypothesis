---
type: proposition
title: "Jump windows and Frobenius on the residue field"
status: draft
source:
  kind: "original"
  location: "sections/crystalline-defect.tex, lines 77-236 (running text of the manuscript)"
depends_on: ["existence_of_comparison_data", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["conv_asymptotic_regime", "conv_ell_adic_normalization", "def_choice_of_m_r_s_c", "def_comparison_scales", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_modulus_prime_and_quadratic_character", "def_nominal_order_and_labels", "def_place_set_b", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-crystalline-defect"]
---

The assertions established in this passage of the running text (`sections/crystalline-defect.tex, lines 77-236 (running text of the manuscript)`, under the heading “Jump windows and Frobenius on the residue field”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/crystalline-defect.tex, lines 77-236 (running text of the manuscript).*

\subsection{Jump windows and Frobenius on the residue field}

Use \(t_{\max}=5r\) as in Section~\ref{sec:denominators},
and let \(t\le t_{\max}\) be the length of the actual
string. Put
\[
Q_*=kt_{\max},\qquad \eta=h_2^2+1,\qquad
W=4t_{\max},\qquad
\delta_j=(2j+1)h_2-2t_{\max}.
\]
Write \(b_2\) for the least multiple of \(N_1\) at least
\(a/x_1\). At step \(1\le j\le m\) the two centers
are \(B_j=b_1+\delta_j\) and \(G_j=b_2+\delta_j\).
Let \(\varepsilon(\sigma)=1\) on the chosen CM type
and \(-1\) on its conjugate. If \(\tau\) is the place
of \(\sigma\), write \(b_\tau=B_j\) for \(\tau\in B\)
and \(b_\tau=G_j\) otherwise. Then the jump sets of the
test class and the dual block are contained, respectively, in
\begin{equation}\label{eq:crys-defect-windows}
[-\eta,\eta]\ \cup\ (-\varepsilon(\sigma))[b_\tau,b_\tau+W],
\qquad
[-\eta,\eta]\ \cup\ \varepsilon(\sigma)[b_\tau,b_\tau+W].
\end{equation}

For the rank-\(r\) row the jumps, with multiplicity, are
\[
u_q(\sigma)=\lfloor t_{\max}/2\rfloor
-\varepsilon(\sigma)(\varsigma_q(\tau)+w_j(\tau)),
\qquad 0\le q<r,
\]
where \(\varsigma_q(\tau)=k/2-1-q\) for \(q<k-1\) and
\(h_2-w_{q+2-k}(\tau)\) otherwise. These are the row
parameters of Section~\ref{sec:hermitian-spaces} after the
shift to the block occurring in the receiving representation.
For \(q<k-1\) they differ from
\(-\varepsilon(\sigma)w_j(\tau)\) by at most \(t_{\max}\).
For \(q\ge k-1\), the quantity \(\varsigma_q+w_j\)
is an odd multiple of \(h_2\) with absolute value at most
\((2m-1)h_2\). There are \(m\) such entries, and their
shifted absolute values lie in \([h_2/2,h_2^2]\).
The two entries at \(\sigma,\bar\sigma\) have sum
\(2\lfloor t_{\max}/2\rfloor\), so together they give
at most one negative jump per index. On a rank-one
comparison line the row instead has jump
\(z-1-\varepsilon(\sigma)c(\tau)\), where \(2z\) is
the receiving rank and
\(c(\tau)\le w_j(\tau)\le c(\tau)+t_{\max}-r\),
with \(z\le r\). It satisfies the same large-jump
inequality and has no small jump. This row is the
rank-one member of the row family. A string block has
jump \(c\in\{0,\ldots,t-1\}\), and its dual has
jump \(-c-1\).

The large-jump inequality gives the interval
\([w_j-t_{\max},w_j+t_{\max}]\) for the signed
absolute positions. The lower endpoint in
\eqref{eq:crys-defect-windows} is \(w_j-2t_{\max}\),
so this interval and its shifts by one both fit.
The low jumps and their shifts fit in \([-\eta,\eta]\).
For the test class and the dual of a row block, every
negative jump is
at most \(-h_2/2\). The number of jumps of the dual row
in the low window, counted with multiplicity at each
embedding, is at most \(\lfloor n_bm/k\rfloor\).
The string case uses the stronger condition that all
its dual jumps lie in \([-\eta,0]\). These weight
assertions use the row weight formulas and the common
jump prescription of the labelled columns.

The Kummer chart at \(F_v\) has unramified ring
\(W(\F_{\ell^{f_v}})\), ramification parameter \(e_v\),
and exponent \(d_v=0\) if \(e_v=1\), or
\(d_v=v_\ell(e_v)+1\) otherwise. It can be taken
unramified when \(F_v/\Q_\ell\) is unramified.
Choose a primitive root \(\zeta\in O\) of order
\(\ell^{f_v}-1\). The labels for the chart are all
Teichmüller units of the unramified field. At a label
\(z_0\), take the union of the jump sets over coefficient
embeddings sending \(\zeta\) to \(z_0\), and adjoin
zero for the trivial quotient of each cocycle extension.
The chart Frobenius on these labels is
\(z_0\mapsto z_0^\ell\).

To read the labels, fix the embedding \(E\hookrightarrow
\overline{\Q}_\ell\) at \(v\). A Galois element
\(\gamma\) acting on the coefficient ring reads the
embedding of \(E\) obtained by applying \(\gamma^{-1}\)
to this embedding and then transporting back to
\(\C\). Every coefficient embedding has such a lift.
If \(\ell\nmid N_1d\), the field \(F_v\) is
unramified and generated by \(\zeta\). Two lifts with
the same value on \(\zeta\) read the same embedding
of \(E\). Thus the center and sign on a nonempty
label are single-valued. If \(\ell\mid N_1d\), all
thick embeddings at \(v\) have the same sign. For
\(\ell\mid N_1\) this follows because \(K\) splits at
\(\ell\), so the two restrictions to \(K\) lie over
different local places. For \(\ell=d\), the action on
the prime-to-\(d\) cyclotomic roots is a power of
\(d\)-Frobenius. Opposite signs at two thick places,
which both are \(-1\) modulo \(q_0\), would require
a power of \(d\) to be \(-1\) modulo \(q_0\).
Here \(d^2\equiv1\pmod{q_0}\) and neither \(1\) nor
\(d\) is \(-1\).

The ramified primes divide \(N_1d\) and hence are at most
\(Q_*\) for large \(x\), since their possible prime
divisors are the fixed divisors of \(q_0d\).
For \(\ell\le Q_*\), mark a label thick if it reads
at least one place of \(B\), use its thick sign when
there is one, and enlarge the low window to
\([-2b_2,2b_2]\). This absorbs all thin jumps at a
label with any sign. In the ramified case one can use
the constant thick sign on every label, or either
constant sign if there is no thick label. At
\(\ell>Q_*\) the chart is unramified, \(\ell\ge7\),
and the original low window suffices.

For \(\ell\le Q_*\) put \(J=\lfloor\log_\ell h_2^3\rfloor\).
The spacing condition excludes three thick labels at
Frobenius positions \(0,d_1,d_1+d_2\) with
\(1\le d_1,d_2\le J\).
For this, the prime-to-\(\ell\) part of \(\zeta_{N_1}\)
lies in the unramified part of \(F_v\). Thus the ratio
of the place classes read by two such lifts, on the
prime-to-\(\ell\) cyclotomic factors, is the appropriate
power of \(\ell\) times the product of their two CM
signs. More precisely, if \(\gamma'\gamma^{-1}\)
acts by the power \(\ell^a\) on these roots, then the
ratio \(\tau_\gamma/\tau_{\gamma'}\) has class
\(\varepsilon(\sigma_\gamma)\varepsilon(\sigma_{\gamma'})
\ell^a\) on the same factors. Indeed
\(\sigma_\gamma\) and \(\sigma_{\gamma'}\) act by the
inverse Galois elements, and taking the CM representative
of either embedding inverts its cyclotomic action when its
sign is negative.
Take the last thick place as the reference. If
\(\ell\) is odd, the ratios for the middle and first
places, after squaring, are \(\ell^{2d_2}\) and
\(\ell^{2(d_1+d_2)}\) modulo \(2^s\).
By \eqref{eq:three-place} with indices \(2d_2\) and
\(2(d_1+d_2)\), the middle ratio is the identity modulo
\(2^s\). Here \(J\le12s\) for large \(x\), since
\(h_2=r^8\) and \(s=22\log_2 m\).
But for odd \(\ell\),
\[
2^{v_2(\ell^{2d_2}-1)}
=2^{v_2(\ell-1)+v_2(\ell+1)+v_2(d_2)}
\le 2(\ell+1)d_2<2^s .
\]
The last bound follows from \(\ell\le kt_{\max}=O(x^{10})\),
\(d_2\le J=O(\log x)\), and
\(2^s\ge x^{11}\). If \(\ell=2\), the middle
and last places alone give \(4^{d_2}\equiv1\pmod{3^c}\)
because both are \(-1\) modulo \(3^c\).
The order of \(4\) modulo \(3^c\) is
\(3^{c-1}>27s\), as follows by taking the
\(3\)-adic valuation of \(4^{3^u}-1\).
This contradicts \(1\le d_2\le J\).
