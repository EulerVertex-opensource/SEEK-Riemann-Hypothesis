---
type: proposition
title: "The evaluation of the scalar in (S3) (the statement scalar_bound_lowC)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §5, (S3), (III.209)–(III.210), p. 130"
depends_on: [roots_of_unity_bound_w_e, lift_eigenvalue_lower_bound]
uses_definitions: [size_input_s3, lift_eigenvalue_hypotheses_e1_e7, cm_field_e]
tags: [part-iii, size, quoted]
---

# The evaluation of the scalar in (S3) (the statement scalar_bound_lowC)

Quoted from the source (Lean: `scalar_bound_lowC`; among the declarations the final theorem depends on), not proved in the paper. Let
$$
\lambda=D_0\cdot\mathrm{vol}(\mathcal F)\cdot\prod_\tau H(A_\tau^+)H(A_\tau^-)\cdot\frac{\|\phi\|^2}{D_{S^c}}\cdot\prod_\tau J_\tau\cdot|E_0|,
$$
(III.209), where $D_0\ge1$ is a product of dimensions of representations; $\mathrm{vol}(\mathcal F)$ is the volume of a fundamental set for the level subgroup of the definite group; $\|\phi\|^2$ is the squared $L^2$-norm of the finite test function for a measure in which the rational lattice has covolume one; $J_\tau$ is the integral, over the real unitary group at $\tau$, of the squared absolute value of a matrix coefficient of a unit vector of the lowest type for the maximal compact subgroup; $E_0$ is an Euler product over the prime ideals $\mathfrak P$ of $E$ outside a finite set, with parameters of absolute value at most $(\mathrm N\mathfrak P)^{(r-1)/2-(1+t_0)/2}$, as in (E5); and $D_{S^c}$ is the normalising factor outside that set. Assume the level-index identity (the index of the level subgroup times $\|\phi\|^2$ equals $1/D_S$), the lower bound $\big(w_E^{\,\varrho}\,\varrho!\big)^{-1}$ for the mass, with $w_E$ the number of roots of unity of $E$, and the bound $-\log J_\tau\le2+r^2\log\big(2\sqrt2\,r^2\varrho(d_\tau+2)\big)$. Then $\lambda>0$ and
$$
\log\lambda\ \ge\ \sum_\tau\big(\log H(A_\tau^+)+\log H(A_\tau^-)\big)-8f\,\varrho^2\,L,\qquad L=\log\big(b\,\mathrm{rd}_E\,g_0g_1\,\varrho\big)
$$
(III.210). This is the deduction of §III.4 ("The eigenvalues of a lift"), except that the mass bound there is $\big((8f^2)^{\varrho}\varrho!\big)^{-1}$; the present one implies it because $w_E\le8f^2$.

## Proof

Transcribed from the source (the passage that gives the argument):

**(S3), the eigenvalues.** This is the paragraph "The eigenvalues of a lift" of §III.4, with its hypotheses (E1)--(E7). The source's evaluation of the scalar is the following statement (Lean: `scalar_bound_lowC`; among the declarations the final theorem depends on). Let
$$
\lambda=D_0\cdot\mathrm{vol}(\mathcal F)\cdot
\prod_\tau H(A_\tau^+)H(A_\tau^-)\cdot\frac{\|\phi\|^2}{D_{S^c}}\cdot\prod_\tau J_\tau\cdot|E_0|, \tag{III.209}
$$
 where $D_0\ge1$ is a product of dimensions of representations; $\mathrm{vol}(\mathcal F)$ is the volume of a fundamental set for the level subgroup of the definite group; $\|\phi\|^2$ is the squared $L^2$-norm of the finite test function for a measure in which the rational lattice has covolume one; $J_\tau$ is the integral, over the real unitary group at $\tau$, of the squared absolute value of a matrix coefficient of a unit vector of the lowest type for the maximal compact subgroup; $E_0$ is an Euler product over the prime ideals $\mathfrak P$ of $E$ outside a finite set, with parameters of absolute value at most $(\mathrm N\mathfrak P)^{(r-1)/2-(1+t_0)/2}$, as in (E5); and $D_{S^c}$ is the normalising factor outside that set. Assume the level-index identity (the index of the level subgroup times $\|\phi\|^2$ equals $1/D_S$), the lower bound $\big(w_E^{\,\varrho}\,\varrho!\big)^{-1}$ for the mass, with $w_E$ the number of roots of unity of $E$, and the bound $-\log J_\tau\le2+r^2\log\big(2\sqrt2\,r^2\varrho(d_\tau+2)\big)$. Then $\lambda>0$ and
 $$
 \log\lambda\ \ge\ \sum_\tau\big(\log H(A_\tau^+)+\log H(A_\tau^-)\big)-8f\,\varrho^2\,L,\qquad
 L=\log\big(b\,\mathrm{rd}_E\,g_0g_1\,\varrho\big). \tag{III.210}
 $$
  This is the deduction written in §III.4, with one difference. The mass bound in (III.64) is $\big((8f^2)^{\varrho}\varrho!\big)^{-1}$; here and in the Lean it is $\big(w_E^{\,\varrho}\varrho!\big)^{-1}$. The second implies the first, because $w_E\le8f^2$. The reason: write $\mathrm{eul}(u)$ for Euler's function of an integer $u\ge1$. The field $E$ contains $\mathbb Q(\zeta_{w_E})$, which has degree $\mathrm{eul}(w_E)$ over $\mathbb Q$. So $\mathrm{eul}(w_E)$ divides $[E:\mathbb Q]=2f$, and $\mathrm{eul}(w_E)\le2f$. Next, $u\le2\,\mathrm{eul}(u)^2$ for every $u\ge1$: the quotient $\mathrm{eul}(u)^2/u$ is the product of the numbers $p^{e-2}(p-1)^2$ over the prime powers $p^e$ that divide $u$ exactly, and such a number is at least $\frac43$ for $p\ge3$ and at least $\frac12$ for $p=2$. Hence $w_E\le2(2f)^2=8f^2$. The Lean has this inequality as a theorem, for the field $E$ of its record `Host`: `host_torsionOrder_le`, which states `Units.torsionOrder H.E` $\le8f^2$. The inner-product formula itself is used in the following form (Lean: the hypothesis `InnerProductFormulaC` of `term_eval_lowC`): for theta lifts $\theta(\phi_i,\mathfrak f_i)$, to the definite group, of forms $\mathfrak f_i$ on the group $\mathsf G$ lifted from,
 $$
 \big\langle\theta(\phi_1,\mathfrak f_1),\theta(\phi_2,\mathfrak f_2)\big\rangle
 =\mathrm{vol}(\mathcal F)\int_{\mathsf G(\mathbb A)}
 \langle\omega(g)\phi_1,\phi_2\rangle\ \overline{\langle g\cdot\mathfrak f_1,\mathfrak f_2\rangle}\ dg , \tag{III.211}
 $$
  the integral being written as a sum over finitely many cosets at the finite places and an integral over the real points, absolutely convergent. This is the inner-product formula in the convergent range, as an integral of matrix coefficients; it is not the form with a special value of an $L$-function, and no Siegel--Weil formula appears in the statement. For the classical statements see S. Rallis, *$L$-functions and the oscillator representation*, Lecture Notes in Math. 1245 (1987) \[Ral87\] and *Injectivity properties of liftings associated to Weil representations*, Compositio Math. 52 (1984); J.-S. Li, *Non-vanishing theorems for the cohomology of certain arithmetic quotients*, J. reine angew. Math. 428 (1992) (the formula as an integral of matrix coefficients, in the stable range); W. T. Gan, Y. Qiu, S. Takeda, *The regularized Siegel--Weil formula (the second term identity) and the Rallis inner product formula*, Invent. Math. 198 (2014); S. Yamana, *$L$-functions and theta correspondence for classical groups*, Invent. Math. 196 (2014). All from memory; none was consulted. A proof of (S3) needs: this formula for the actual test functions; the unramified computation of the local integrals (the factors of $E_0$); the mass formula for definite unitary groups (for instance [GHY01]; its formula is for maximal lattices, and local comparisons would be needed for the levels used here); the formal degree of the discrete series at the real places (Harish-Chandra); the transport to the other embeddings (E7); and the description of the target by Hecke components (E6). The source has a theorem that derives the inner-product formula (`innerProductFormula_of_hypotheses`) from four hypotheses. Three are statements named `Published.CuspRapidDecay`, `WeilSiegelFormulaUnitary` and `SiegelEisensteinContinuation`. The fourth is the existence of a choice of parameters (Lean: a `ParameterChoice’` exists for some `SizeData`$_2$). Each of the three named statements has a closed theorem in the source. Their proofs were not read. The dependency computation shows that the final theorem depends on `innerProductFormula_of_hypotheses`; the three named statements were not put to it.
