---
type: definition
title: "Definition (weights w_j, lambda_v and the Harish-Chandra parameters)"
status: draft
source:
  kind: "original"
  location: "sections/spaces.tex, lines 128-153"
depends_on: ["def_comparison_scales", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_hermitian_spaces_x_j_y_j", "def_main_term_and_error_allowance", "def_nominal_order_and_labels"]
tags: ["grh-manuscript"]
---

*Transcribed verbatim from sections/spaces.tex, lines 128-153.*

Put \(h_2=r^8\), \(h=2h_2\), and \(w_j(v)=w_0(v)+jh\).
At each \(v\in\Phi\) start with \(r\) coordinates, numbered
\(0,\ldots,r-1\), and put
\[
\lambda_v(i)=
\begin{cases}
k/2-1-i,&i+1<k,\\
h_2-w_{i+2-k}(v),&i+1\ge k .
\end{cases}
\]
In the real frame of \(Y_j\), the negative coordinates in
this first block are those for which \(i-k-j\) is nonnegative
and even. There are \(\lfloor(m-j)/2\rfloor\) of them, the
negative index of the displayed rational form. The other
coordinates, in \(j\) blocks of size \(t\), are positive.
The doubled Harish-Chandra parameter has entries \(2\lambda_v(i)\)
in the first block and \(t-1-2w_a(v)-2u\) in position
\(0\le u<t\) of block \(1\le a\le j\), with \(1\) subtracted
from every entry when \(j\) is odd. These are the assigned
orderings of the real frames; the rational lattices above
do not use this ordering. In \(Y_0\), entries of opposite
sign coordinates in the undoubled parameter differ by at
least \(h\). Among the entries \(h_2-w_a(v)\) the distance
is at least \(h\), and their distance from the first
\(k-1\) entries is greater than \(h\), since \(a/x_1\)
grows faster than any fixed power of \(r\).
