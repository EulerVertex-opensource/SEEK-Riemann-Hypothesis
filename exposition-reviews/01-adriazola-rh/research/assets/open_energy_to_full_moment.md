---
type: proposition
title: "From open-cell energy to the full moment"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.7, pp. 96-97"
depends_on: [global_second_moment, precision_for_completing_family]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_f_open_cell]
---
$P=(\operatorname{vol}(J)\nu)^{-1/2}P_{\mathrm{raw}}$ in the
orthonormal fitted source coordinates, where $J$ is the principal
level and $\nu$ the unipotent covolume. For the unitary residue-group
action $\rho$ set

$$
\beta(s)=\|P^*\rho(s)P\|_{\mathrm{HS}}^2,\qquad
I_*=d_X^2/(\deg_{\mathrm{Bess}}\,m_r).
$$
Here $m_r$ is the definite genus mass. The period-to-series
identification for this $P$ says that its translated Gram blocks are
the full amplitude sums divided by $\nu$, up to the chosen convention
for complex conjugation. In particular all the sums below refer to this
single $P$. For a set $T$ of chosen places above the first level prime
and one nonzero frame vector at each place in $T$, let $K_T$ be their
simultaneous fixer and put $A_T=b^{-6k|T|}I_*$. Write
$M_T=\sum_{s\in K_T}\beta(s)$. The vector choices are included when
maximizing over $T$. Positivity of type follows from

$$
\beta(s^{-1}t)=\langle \rho(s)PP^*\rho(s)^*,\rho(t)PP^*\rho(t)^*
\rangle_{\mathrm{HS}},
$$
by cyclicity of the trace.

Assume:

- (i) at every fixer, the square root of the full open mass is at most the square root of the nonzero-discriminant link energy divided by $\nu$, plus $b^{-15}\sqrt{I_0}$, where $I_0=|R|d_X\le A_T$ is the identity-moment scale;
- (ii) at the fixer with all places selected, $M_T\le A_T$;
- (iii) at a maximizer of $b^{6k|T|}M_T$ with a place still free, the nonopen mass is at most $b^{-4}M_T$;
- (iv) for some $\delta\ge0$, the open link energy is at most $(1+\delta)\nu^2A_T$ at every fixer.

Then

$$
\sum_s\beta(s)\le
\frac{(\sqrt{1+\delta}+b^{-15})^2}{1-b^{-4}} I_*.
$$
On the constructed scales $\delta\le e/2$ ($e=(32bx^{202})^{-1}$), in particular a uniform open-link error $O(b^{-1-\epsilon})$, suffices for the second normalized inequality of Proposition 12.3.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Retain the cutoff and unequal-link error, the identity-moment bound,
the full-fixer bound and the nonopen estimate used in the original
moment argument. More precisely, at every fixer suppose the
square root of the full open mass is at most the square root of the
nonzero-discriminant link energy divided by $\nu$, plus
$b^{-15}\sqrt{I_0}$, where $I_0=|R|d_X\le A_T$ is the identity-moment scale. At the fixer with all places selected suppose $M_T\le A_T$.
At a maximizer of $b^{6k|T|}M_T$ with a place still free, assume the
nonopen mass is at most $b^{-4}M_T$. The manuscript proves the nonopen estimate by its finite-field minor
inequality, since maximality makes the mass of each additional vector
stabilizer at most $b^{-6k}M_T$. Its all-place bound uses the separate
scalar-coset and near-pair estimates. Suppose the open link energy is bounded, at every
fixer, by $(1+\delta)\nu^2 A_T$ for some $\delta\ge0$. Then

$$
\sum_s\beta(s)\le
    \frac{(\sqrt{1+\delta}+b^{-15})^2}{1-b^{-4}} I_*.
$$
Indeed, if the maximizing fixer contains all places, comparison
with the empty fixer proves the claim directly. Otherwise the open
mass is at most $(\sqrt{1+\delta}+b^{-15})^2 A_T$ by the square-root
estimate, and $M_T$ is bounded by this plus $b^{-4}M_T$.
Divide by $1-b^{-4}$ and compare with the empty fixer.

At the constructed scales $e=(32 b x^{202})^{-1}$ satisfies
$b^{-4}=o(e)$, since $\log x=o(\log b)$. Thus
$\delta\le e/2$ suffices eventually: subtracting 1 from the displayed
factor gives $(\delta+2b^{-15}\sqrt{1+\delta}+b^{-30}+b^{-4})/
(1-b^{-4})$. In particular a uniform open-link error
$O(b^{-1-\epsilon})$ for any fixed $\epsilon>0$ suffices, provided
the other inputs just specified hold. Finally
$d_T\le |G|\deg_{\mathrm{Bess}} m_r$ converts this into
the second of the two normalized inequalities of Proposition 12.3.
This propagates the relaxed target one level upstream and preserves
the required $b^{-6k|T|}$ saving at every fixer. It does not estimate
the open energy or the projected moment.
