---
type: lemma
title: "The graph of the relations"
status: draft
source:
  kind: "original"
  location: "sections/denominators.tex, lines 82-88 (\\label{lem:graph})"
depends_on: ["text_loss_at_the_original_row"]
uses_definitions: ["def_hermitian_spaces_x_j_y_j"]
tags: ["grh-manuscript", "sec-denominators"]
manuscript_label: "lem:graph"
---

\label{lem:graph}
Let \(U\) be the direct sum of the column matrix lattices with
Galois acting by left multiplication on each. A row cocycle
obeying the displayed relations is the image of a crystalline
cocycle in a Galois-stable lattice \(Y\subset U\) under an
equivariant map \(Y\to T/aT\).

## Proof

*Transcribed from the proof environment, sections/denominators.tex lines 90-102.*

The \(O\)-span \(Y_0\) of \(D(\gamma)=(u_x(\gamma)-1)_x\)
is stable, since
\(\delta D(\gamma)=D(\delta\gamma)-D(\delta)\).
The relations define a map \(D(\gamma)\mapsto c(\gamma)\) on
\(Y_0\). The cocycle identity gives its equivariance. By
Artin--Rees, \(Y_0\cap a^k U\subset aY_0\) for some \(k\).
We can therefore extend the map to \(Y=Y_0+a^k U\) by taking it
zero on \(a^k U\). The cocycle \(D\) on \(Y\) is the
coboundary of the tuple of identity matrices in \(Y\otimes_O
\operatorname{Frac}(O)\). Thus every local restriction belongs
to \(Z_f(Y)\), and its image is \(c\).
