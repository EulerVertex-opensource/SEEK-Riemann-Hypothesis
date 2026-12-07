---
type: definition
definition_kind: assumption
title: "Assumption (the inner-product formula for theta lifts, (III.211))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §5, (S3), (III.211), pp. 130–131"
depends_on: [cm_field_e, lift_eigenvalue_hypotheses_e1_e7, hypothesis_o19_maps_of_chain]
tags: [part-iii, size, assumption, quoted]
---

# Assumption (the inner-product formula for theta lifts, (III.211))

Assumed in the source (Lean: the hypothesis `InnerProductFormulaC` of `term_eval_lowC`). For theta lifts $\theta(\phi_i,\mathfrak f_i)$, to the definite group, of forms $\mathfrak f_i$ on the group $\mathsf G$ lifted from,
$$
\big\langle\theta(\phi_1,\mathfrak f_1),\theta(\phi_2,\mathfrak f_2)\big\rangle=\mathrm{vol}(\mathcal F)\int_{\mathsf G(\mathbb A)}\langle\omega(g)\phi_1,\phi_2\rangle\ \overline{\langle g\cdot\mathfrak f_1,\mathfrak f_2\rangle}\ dg,
$$
the integral being written as a sum over finitely many cosets at the finite places and an integral over the real points, absolutely convergent. Here $\mathrm{vol}(\mathcal F)$ is the volume of a fundamental set for the level subgroup of the definite group and $\omega$ is the Weil representation. This is the inner-product formula in the convergent range, as an integral of matrix coefficients; it is not the form with a special value of an $L$-function, and no Siegel–Weil formula appears in the statement. In the source it is derived (`innerProductFormula_of_hypotheses`) from `Published.CuspRapidDecay`, `WeilSiegelFormulaUnitary`, `SiegelEisensteinContinuation` and the existence of a parameter choice.

*Setting and precision.* The groups are those of one step of the chain of theta lifts (O19; (E1)–(E7) of §III.4): $\mathsf G$ is the unitary group lifted from and the definite group is the one lifted to, both over the CM field $E$; $\phi_i$ are the test functions of the step and $\omega$ the Weil representation; $\langle\ ,\ \rangle$ are the Petersson inner products. The source does not state the normalisation of the Haar measure $dg$ or the precise convergence condition beyond "the convergent range"; the statement is recorded at the precision of the source, and this is flagged as a gap of the source.
