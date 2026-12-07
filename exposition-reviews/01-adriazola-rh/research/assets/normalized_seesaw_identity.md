---
type: proposition
title: "Normalized seesaw identity"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.2, eq. (9.4), pp. 19-20"
depends_on: [ramified_source_generators]
uses_definitions: [admissible_datum, datum_spaces_and_maps, m_fold_twist_and_integrality, hypothesis_aloc_seesaw_kernels]
tags: [part2_determinant, section9_short_forms]
---
Fix one generator $\phi=R\psi$ from Lemma 9.2. Write $I_\vartheta$ for the lower chain on principal forms and $B_{\vartheta,\Psi}$ for the composite upper lift with chain datum $\Psi$. A twist $\vartheta$ is a weight-zero automorphic character of $U(1)$ with tame part nontrivial precisely on a finite set of places disjoint from its conjugate and of product norm prime to $MN$. In an $m$-fold twist each of its first $m$ positive powers is nontrivial at every place of that set. The lower chain uses the stage characters $\mu_j^0\vartheta^j$. On good target forms and for an $m$-fold twist we write $\Theta_\vartheta$ for this chain at its prescribed terminal level. We use the seesaw identity with the following quantifiers.

$$
\exists c_{\rm ss}\in\mathbb C^\times\quad\forall\vartheta\quad\exists\Psi_\vartheta
\quad\forall v\in S,\qquad I_\vartheta(\Pi v)=c_{\rm ss} B_{\vartheta,\Psi_\vartheta}(v).
$$
The datum consists of finitely many translated vacuum tensors with coefficients and level invariance prescribed by the twist. The seesaw theorem unfolds the lower chain against the Poincar\'e series and realizes the resulting tensor as such a combination. We use its identity for the entire source at a fixed twist. Linearity gives, for $z_v=c_{\rm ss}^{-1}\Pi v$,

$$
I_1(z_v)=B_{1,\Psi_1}(v)\qquad(v\in S). \tag{9.4}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument. The source states that the orbit identity, its absolute majorant and the growth bounds are inputs (part of $\mathsf A_{\rm loc}$).

Pair the lower chain with any terminal test form. Transposition moves the last lift onto that form. Unfolding the Bessel period then replaces one level integral by a sum over its finite quotient, weighted by the factors from the quotient measures, and an archimedean integral. Repeating this operation leaves a definite pairing at the top. The archimedean integral contributes a common scalar $c_0$ independent of the tame twist. The finite sum gives a tensor $K_\vartheta$ of evaluated upper-chain data. Linearity of both the pairing and the upper lift pulls this sum inside the lift. Equality against every test form identifies the lower chain with $c_0$ times the upper chain for $K_\vartheta$.

For the one-stage integral one can isolate the analytic assumption. Let $R_j$ be the Bessel group of the current grading and let $W_j$ be the equivariant function produced by the preceding stage. If $K_j(r,h)$ denotes the translated theta kernel, the orbit expansion of its Bessel period reads

$$
\int_{[R_j]}W_j(r)K_j(r,h)\,dr
=\sum_{\gamma\in R_{j+1}(F)\backslash U(Y_{j+1})(F)}
W_{j+1}(\gamma h).
$$
Here $W_{j+1}$ is the period of the kernel's constant term on the specified string orbit. The orbit identity and its absolute majorant are inputs for the prescribed grading. To apply it to a rapidly decreasing automorphic test form $z$, reduce $h$ by a rational element. The sum of the absolute kernel terms is bounded by a constant times the norm of its Weil operator at that reduced point. This norm is $O(\operatorname{ht}(h)^{B_*})$ for some fixed exponent $B_*$, while $|z(h)|\operatorname{ht}(h)^{B_*}$ is bounded. The Bessel quotient and the automorphic quotient have finite mass. The product is integrable, so Fubini permits passage through the two integrals and the series. Rational automorphy of $z$ turns the sum over cosets into one integral of $W_{j+1}z$ over $R_{j+1}(F)\backslash U(Y_{j+1})(\mathbb A)$. The transpose of the level-normalized lift contributes the index of its level in the standard level on both sides. This proves the one-stage passage used in the iteration; its growth and orbit assumptions are part of $\mathsf A_{\rm loc}$.

More precisely, put $B=M^{fn_m^2}$. The finite coset expansion writes $K_\vartheta=\sum_x r_x C_0 V_x$ for glued translated vacua $V_x$, with a common scalar $C_0$. The coefficients $B^{2m}r_x$ are integral away from the twist level, and $\sum_x|\sigma r_x|\le B^m$ at the trivial twist. When $c_0 C_0\ne0$ set $u=B^{2m}/(c_0C_0)$. Otherwise take $u=1$ and the zero tensor. In either case $u c_0K_\vartheta$ has integral-away-from-level coefficients, trivial-twist coefficient sum at most $B^{3m}$, and the level invariance inherited from the coset sum. Replace each translate by a supported representative with the same vacuum. This produces the required datum and the common unit $c_{\rm ss}=u^{-1}$. The expansion into ordinary single lifts below is a second expansion, applied to this already normalized glued tensor.

The scalar cancels before we take a norm. (Source note: Seesaw identity.) Expansion of the composite tensor supplies a weak datum $\Psi'$ such that the right side is the restriction to $Y_m$ of a sum of chains of $m$ single lifts from $X_0$ to $X_m$. The expansion is uniform in $v$. At the trivial twist its conjugated coefficients have $\ell^1$ norm at most $e^{x^{60}}$.

For $s\in G$ let $Q_s z=|G|e_0(sz)$, where $e_0$ is the chosen central idempotent. The normalized map of this section is

$$
P_s v=c_BQ_s z_v,\qquad c_B\in\mathbb Q_{>0}.
$$
Here $c_B$ depends on the finite-place divisibility. The factor $c_{\rm ss}$ has already disappeared in (9.4).
