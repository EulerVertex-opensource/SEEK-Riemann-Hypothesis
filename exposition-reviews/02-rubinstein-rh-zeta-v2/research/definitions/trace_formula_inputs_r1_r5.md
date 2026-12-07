---
type: definition
definition_kind: assumption
title: "Assumption (the statements (R1)–(R5) behind (S), (I) and (P) in the source)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.8 §4, (R1)–(R5), (III.247)–(III.249), pp. 146–148; notation §III.8 §1, p. 128"
depends_on: [word_family_record]
tags: [part-iii, rank, trace-formula, assumption, quoted]
---

# Assumption (the statements (R1)–(R5) behind (S), (I) and (P) in the source)

Assumed in the paper (quoted from the Lean development; the descriptions of the objects are the paper's reading of the names, and its references to the literature are from memory).

*Notation* (as in §III.8 §1, after §III.4–III.5). The words $\mathsf w$, blocks $K_{\mathsf w\mathsf w'}$, dimensions $d_{\mathsf w}$, $D$, $D_*$, $D_{\rm r}$, $\delta_{\rm p}$ (with $D_{\rm r}=(1-\delta_{\rm p})D$), the space $\mathcal H$ and the constant $\mathsf G$ are those of the word-family record. $k$ is the initial rank, $m$ the number of lifts, $f=2n$ the number of weight places, $r=k+m-1$; $g_0,g_1$ are the two level primes (Part II, §6.7); $q,d$ the auxiliary primes; $b=\exp(x^\varepsilon)$ with $0<\varepsilon<\frac1{52}$; $\mathrm{rd}_E$ is the root discriminant of $E$. $c>0$ and $C$ denote constants that the paper does not specify; $\varepsilon_C=\exp(-c\,rf\log r)$. $\varepsilon_z=\varepsilon/J_z$, where $J_z\ge1$ is a constant of the family ((III.222)). $\|A\|_{\rm HS}^2=\operatorname{tr}(A^\dagger A)$.

- (R1) *Expansion of a block and its four parts* (`ClKppOff`, `ClKppDiag`, `ClOff`, `ClDiag`). Each block is an absolutely convergent sum $K_{\mathsf w\mathsf w'}=\sum_\tau K^{(\tau)}_{\mathsf w\mathsf w'}$ over a set of terms $\tau$; a term has an invariant in the totally real field and may be the identity term, or generic. Let $K''_{\mathsf w\mathsf w'}$ be the sum of the terms with invariant $0$ other than the identity term. Then: $K''_{\mathsf w\mathsf w'}=0$ for $\mathsf w\ne\mathsf w'$; $\|K''_{\mathsf w\mathsf w}\|_{\rm HS}^2\le d_{\mathsf w}\exp(-kf\log k)$; and (III.247):
$$
\|K_{\mathsf w\mathsf w'}-K''_{\mathsf w\mathsf w'}\|_{\rm HS}^2\le(1+b^{-6})\frac{d_{\mathsf w}d_{\mathsf w'}}{D_*}\ \ (\mathsf w\ne\mathsf w'),\qquad \|K_{\mathsf w\mathsf w}-K''_{\mathsf w\mathsf w}-1\|_{\rm HS}^2\le\mathsf G\,\frac{d_{\mathsf w}^2}{D_*}.
$$
(A relative trace formula of Petersson/Jacquet type for Bessel periods.)
- (R2) *The Siegel–Weil formula in the convergent range* (`SiegelWeilUnitaryConvergent`). Let $E/E^+$ be a CM extension, $J$ a nondegenerate Hermitian matrix of size $M$ over $E$, and $\nu$ an integer with $2\nu<M$. The quotient of the adelic points of the unitary group of $J$ by its rational points has finite volume, and for every nondegenerate Hermitian $Z$ of size $\nu$ and every factorisable Schwartz function $\Phi=\Phi_\infty\otimes\bigotimes_v\Phi_v$, the mean over this quotient of $\sum_X\Phi(gX)$, the sum over the $\nu$-tuples $X$ of rational vectors with Gram matrix $Z$, equals $\varrho_\infty(Z)\prod_v\varrho_v(Z)$, where $\varrho_v$ is the density at $Z$ of the image of the measure $\Phi_v\,dX$ under the Gram map.
- (R3) *The count of $\mathcal H$* (`CountAllPointsClass`). $|D-D_*|\le\exp(-c\,rf\log r)\,D_*$, where $D$ is the multiplicity of a discrete series representation, at a fixed level, in the automorphic spectrum of the unitary group in $r$ variables, and $D_*$ is the product of its formal degree, the volume of the quotient and the value at $1$ of the idempotent defining the level; provided the Harish-Chandra parameter has all gaps at least $Cr^{19}f^5\log(b\,\mathrm{rd}_E)$, and under two conditions on the sizes of $f$ and $b$ that the paper does not state. Mass formula `siegel_mass_ratio`: the quotient of the masses in ranks $M$ and $M-1$ is $((M-1)!\,(v/\pi)^M)^f(2v)^{-f/2}$ times a further factor.
- (R4) *The count behind (I)* (`delp_of_allRows`, `closed_linkIRR_of_join_count`). $\mathcal H$ has a basis each of whose $D$ elements carries, at each place above $g_0$ and above $g_1$, a label: a monic polynomial of degree $r$ over $\mathbb F_{g_\iota}$ ($\iota=0,1$) with nonzero constant term. A tuple of labels at the places above one $g_\iota$ is good if the polynomials are squarefree, their roots satisfy two conditions of non-coincidence, for every $j$ with $1\le j\le r/2$ some place has a label with no factor of degree $j$, and some place has a label with an irreducible factor of prime degree $j'$ with $r/2<j'\le r-3$ (`IsGood`); $D_{\rm r}$ is the number of basis elements whose tuples are good at both primes. With
$$
\mathrm{Wg}(g)=\frac{3f}g+\frac{23f\log g}{\sqrt g}+2fm\Big(\frac1{4\min(q,d)}+\frac{1+\log r}{g-1}\Big)+\frac r2\Big(\frac78\Big)^f+\exp\Big(-\frac f{5\log r}\Big)\qquad\text{(III.249)},
$$
the statement assumed is: *if $\frac{1+\varepsilon_C}{1-\varepsilon_C}\big(\mathrm{Wg}(g_0)+\mathrm{Wg}(g_1)\big)\le E_7$, then $0\le\delta_{\rm p}\le\exp(-x^{\varepsilon_z/7})$*, where $E_7$ is a number of the source (`E7`) The bound (III.248), $\delta_{\rm p}\le\frac{1+\varepsilon_C}{1-\varepsilon_C}(\mathrm{Wg}(g_0)+\mathrm{Wg}(g_1))$, is a step in the proof of `delp_of_allRows`, not a statement of the source. That proof uses (R3) and the hypothesis `Green` (Green's parametrisation of the irreducible characters of $\mathrm{GL}_r(\mathbb F_g)$: the cuspidal characters of $\mathrm{GL}_j(\mathbb F_g)$ correspond to the monic irreducible polynomials of degree $j$ with nonzero constant term and have degree $\prod_{i=1}^{j-1}(g^i-1)$).
- (R5) *Uniqueness of Bessel models, and decay* (`besselMapUniqGap`, `wuDecayOfGap`, `adm13_of_kernel_join`). For a discrete series representation of a real unitary group in $r$ variables whose Harish-Chandra parameter has all gaps at least $120r^3$, a representation of the unitary group in $k$ variables of a given type, and a generic character, any two Bessel maps on the smooth vectors are proportional. The decay statement (`WuDecay`) is an integrability statement for a function attached to a word, under $r\ge1801$ and consecutive weights $\theta_j$ differing by at least $16r^{19}$ (`GapHyp`). Statement (P2) is proved by `adm13_of_kernel_join` from hypotheses the paper did not read.
