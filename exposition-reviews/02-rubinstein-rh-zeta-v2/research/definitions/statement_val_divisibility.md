---
type: definition
definition_kind: assumption
title: "Assumption (Val): divisibility of the period pairing"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §2, statement (Val), (III.109), p. 100"
depends_on: [glued_lattice_data]
tags: [part-iii, lattices, divisibility, assumption, quoted]
---

# Assumption (Val): divisibility of the period pairing

For every member $\alpha$ and every place $w$ there is a set $\mathrm{Gen}_w\subset U'$ generating $\mathcal R_w$ over $\mathfrak o_w$ with

$$
\langle y,y'\rangle_\alpha=0\quad\text{or}\quad v_w(\langle y,y'\rangle_\alpha)\ge\lfloor e_w\mathrm{sg}_\alpha(w)\rfloor\qquad(y\in\Lambda^{\rm div}_\alpha,\ y'\in\mathrm{Gen}_w).
$$

Taken from the source; not proved. In the Lean it is obtained from `LocalQuadraticParts.adm2`, the hypotheses `Tied`, `CutUp` of `val2AllAtRF`, and the field `l1b`; `adm2` rests on `Conclusion1` (`WeilJacquetShalikaLaw.lean`), which rests on Theorem J and hypothesis (B). Whether `Tied`, `CutUp`, `l1b` are discharged on the route of the final theorem was not determined by the authors.
