---
type: definition
title: "Definition (weights in the definite calculation)"
status: draft
source:
  kind: "original"
  location: "sections/spaces.tex, lines 353-377"
depends_on: ["def_automorphic_data", "def_denominator_constants", "def_hermitian_spaces_x_j_y_j", "def_nominal_order_and_labels", "def_split_prime_pi_n", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript"]
---

*Transcribed verbatim from sections/spaces.tex, lines 353-377.*

For the weights in the definite calculation put
\(a_{v,1}=a\) on \(A\) and \(a_{v,1}=0\) elsewhere.
The number of columns of height \(k\) is
\(a_{v,k}=w_1(v)-(k+t+1)/2\). At heights
\(k<d'\equiv k\pmod{t+1}\) use
\(a_{v,d'}=h-(t+1)\); all other multiplicities
are zero. On \(X_j\) use the columns of height
strictly less than \(n_j\), and multiply the
polynomial weight by the determinant power
\(e_j(v)=n_{j-1}/2-w_j(v)\) if \(j\ge1\), with
\(e_0(v)=0\). In particular the \(X_0\) weight is
the one-row weight of the short columns.

For the restriction to \(Y_m\), set \(c(d')=h_2-(t+1)/2\)
when \(d'\ge k\) and \(d'\equiv k\pmod{t+1}\), and \(c(d')=0\)
otherwise. At each source height \(1\le d'<n_m\), retain \(c(d')\)
columns and shorten the rest by one box. The multiplicity at height
\(d'\) is \(c(d')+a_{v,d'+1}-c(d'+1)\) for \(1\le d'<\dim Y_m=n_m-1\).
The source has no columns of height \(n_m-1\), so the full-height
multiplicity on \(Y_m\) is zero. The determinant exponent remains
\(e_m(v)\), and the restriction uses the factor
\(\prod_v v(\overline{\pi_N})^{-q_v}\), where
\(q_v=e_m(v)+\sum_{1\le d'<n_m}(a_{v,d'}-c(d'))\)
is computed from the source columns. These weights specify the
final Weyl lattice at each finite embedding.
