---
type: definition
title: "Assumption (Galois condition 2: the columns)"
status: draft
definition_kind: assumption
source:
  kind: "original"
  location: "sections/fit-twists.tex, lines 154-202"
depends_on: ["assumption_galois_rows", "def_auxiliary_pairs_and_cuts", "def_denominator_constants", "def_split_tests"]
tags: ["grh-manuscript"]
---

*Transcribed verbatim from sections/fit-twists.tex, lines 154-202.*

\item For each fixed allowed tuple of labels \(c_0\), take the
space of smooth receiver forms with the old level conditions and
the \(c_0\)-projection. Impose the original compact level away
from the added places and the auxiliary principal congruence
level at the added places. The same label and ambient space of
smooth forms are used for every finite auxiliary set.
At the original level it contains the image of \(\mathcal P_{c_0}\).
The group order divides \(M_g\), so \(M_g\mathcal P_{c_0}\)
is integral by the character formula for the central projector.
Its coefficients are integral sums of finite character values,
and the degree of each finite representation is an integer.
The determinant characters in the translations have unit values.

In these spaces use the normalized column \(U_x\) for each
receiving eigensystem \(x\). It is continuous, with nondegenerate
trace pairing on its image algebra and the same conjugate trace
law with rank difference \(t_{\rm in}\).
For a lift of the fixed eigensystem \(i\) and character \(\xi\)
its trace is
\begin{equation}\label{eq:fit-row-string}
\tr U_x(\gamma)=\psi(\gamma)\tr R_i(\gamma)
+\sum_{b=0}^{t_{\rm in}-1}\epsilon(\gamma)^{-b},
\qquad \psi=\text{the \(\ell\)-adic avatar of \(\xi^{-1}\)} .
\end{equation}
These are the same \(R_i\) for every \(\xi\). The good source
eigensystems at each \(j\) occur on \(\mathcal W_m\), and the
lift intertwines the finite label projectors. These facts specify
the rows for a spanning set of \(Z\).

The jumps of the columns are fixed by the receiver weight
before any auxiliary places are added. For a row participating
in the lift they are its jumps together with \(0,\ldots,t_{\rm in}-1\).
The columns are unramified off \(\ell g\), the twist places and the added
split places, in each case allowing conjugate places. They are
crystalline at \(v\mid\ell\) off \(g\). At \(v\mid\ell\) over
a marked prime they are potentially crystalline. On their
periods at each coefficient embedding the labeled annihilators
use the scaled label with \(t_{\rm in}\) roots \(1\) adjoined.
At the marked places off \(\ell\) the columns have finite
inertia image, and these polynomials annihilate the matrices.
Finite inertia makes each such matrix semisimple, so the
set of roots determines the annihilator even with repeated
label roots. At the twist places the
inertia action is annihilated at \(\gamma\) by
\((X-\psi(\gamma))(X-1)\). The annihilators at the marked
places and their conjugates are for the inertia element and
its conjugate inverse, respectively, as in
Appendix~\ref{app:crystalline-defect}.
