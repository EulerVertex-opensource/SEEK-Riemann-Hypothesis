---
type: proposition
title: "Gram determinant of the chain as a product over single lifts"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.4, eq. (11.11), pp. 48-50"
depends_on: [single_lift_compression_identity, trace_comparison_consequences]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_c_k_rallis_exchanges, hypothesis_c_i_target_multiplicity]
tags: [part2_determinant, section11_lower_determinant]
---
Under input K (Rallis inner product formula, square commutation and adjoint laws, parabolic index and twist factors) and the trace transfer of Appendix C, there are $C>0$, $e\in\mathbb Z$ independent of $\eta$ with

$$
\Theta_\eta^*\Theta_\eta
=c_\eta c_Q^m\prod_{j=1}^m\mathcal R_j(\eta),\qquad
|c_\eta|=C N_\eta^{e/2}\prod_{1\le i<j\le m}Q_{ij}(\eta),
$$
and

$$
\frac{Z(1)}{Z(\eta)}=
\left(N_\eta^{e/2}\prod_{i<j}Q_{ij}(\eta)\right)^{-d_T}
\prod_{j=1}^{m}\frac{Z_j(1)}{Z_j(\eta)} . \tag{11.11}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (the source cites [gqt] for the general inner product formula):

Put $Z(\eta)=\det(\Theta_\eta^*\Theta_\eta)>0$.
One cannot simply multiply the norms of the single lifts, since
they have different sources; the triangle-of-lifts norm identity
and the equality of Hecke multiplicities are needed. In the source
the $j$-th single-lift Gram operator is a constant $a_j\ne0$
times the common local twist factor $c_Q$ times the Rallis operator
$\mathcal R_j(\eta)$ on its good space. For the unnormalized coset sum write $R$ for the operator with
matrix coefficients $\sum_\gamma K_\eta(\gamma)
\langle x,\gamma y\rangle$; $K_\eta$ is the unramified vacuum
coefficient. For the sharp finite block datum of mass $M_{\rm blk}$
the asserted Petersson Rallis formula of input K (cf. [gqt] for the general inner product formula) gives the
same sum times $C_jM_{\rm blk}$ with $C_j$ depending only on
the archimedean datum. The latter is fixed under tame weight-zero
twists. Converting to algebraic forms multiplies by the index
of the level and the Weyl dimension. The finite mass relation is
$[K_0:J]M_{\rm blk}=\operatorname{gramFactor}/M_Q$;
the quotient is the chosen-place factor times $c_Q$.
Thus the scalar multiplying $R$ is $a_j c_Q$, where $a_j$
is nonzero and independent of the twist. The paired-series
argument of Appendix C realizes the two $R$'s
on $W_j$ and $Y_0$ by one Hecke operator and identifies its
two determinants.
For specificity, write $w_n$ for the order of the general linear
group in the $n$-th step of the lower triangle and $M_Q$ for the
number of $Y_1\times\mathrm{RowIndex}$ matrices over the residue
ring of the chosen and twist modulus. The first-arrow Gram formula
in row $i$ is $w_0^{-1}C_i M_Q^{-1}\mathcal R_{i+1}$, transported
to the common starting space, with $C_i$ independent of twist.
Here the Gram pairings are sesquilinear.
The weighted triangular computation works by induction on the row
length $n=m-i$. In the zero row the weighted chain is the identity.
Moving the adjoint of the first step past the $n-1$ subsequent
steps multiplies its scalar by the product of the commutation
constants in those squares. Their moduli, up to a fixed norm
power, are $Q_{i+1,j}$, $i+1<j\le m$; the adjoint law contributes
only scalar factors of modulus one in this sense. Replacing the
paired first-step ascent and descent by its first-arrow Gram
formula inserts $C_i M_Q^{-1}\mathcal R_{i+1}$.
The weights telescope from $w_0w_1^{n-1}/w_{n-1}$
to $w_0w_1^n/w_n$. More explicitly the weighted row transfer
gives the factor $w_0 w_1 w_{n-1}/w_n$ and the first-arrow
pairing contributes $1/w_0$.
Thus at row zero the weighted chain $u_\eta$ has Gram pairing

$$
\langle u_\eta v,u_\eta v'\rangle
=\kappa_\eta\frac{w_0w_1^m}{w_m M_Q^m}
\langle v,\prod_{j=1}^m\mathcal R_j(\eta)v'\rangle,
$$
where the modulus of $\kappa_\eta$ contains exactly one factor
$Q_{ij}$ for each $1\le i<j\le m$. The induction uses the square
commutation and adjoint identities; their arithmetic derivation
is part of input K, not an identity of arbitrary theta lifts.

Conversion from the weighted Petersson model to the final
algebraic model multiplies this Gram form by the Weyl dimension
$h_Y$ and the index of the final level. The precise index
computation is

$$
\mathrm{ind}(J_\eta)=C_1 N_\eta^u
\mathrm{gramFactor}(\eta)^m\frac{w_m}{w_0w_1^m}.
$$
The integer $u$ and constant $C_1$ are independent of $\eta$:
at the chosen places all group orders are fixed, and at twist
places the block upper-triangular parabolic has order equal to the
product of the general linear orders of diagonal blocks times
$q_w^{\sum_{a<b}h_a h_b}$ for block sizes $h_a$.
This is obtained by independently choosing each upper off-diagonal
matrix block. Also

$$
\frac{\mathrm{gramFactor}(\eta)}{M_Q}
= \mathrm{chosenFactor}\,c_Q,\qquad
c_Q=N_\eta^{r\delta}\prod_{w\in Q(\eta)}
\prod_{s=\delta+1}^{\delta+r}(1-q_w^{-s}).
$$
The product of $1-q_w^{-s}$ is the proportion of rank-$r$
matrices among $(r+\delta)\times r$ matrices: choose successive
independent columns in $q_w^{r+\delta}-q_w^i$ ways for $0\le i<r$.
The precise matching of the parabolic levels and of these factors
is input K. Multiplying the displayed formulas cancels every
$w_n$ and $M_Q^m$, leaving $h_Y C_1 N_\eta^u
\kappa_\eta\mathrm{chosenFactor}^m$ as the scalar multiplying
$c_Q^m$. The resulting operator identity is

$$
\Theta_\eta^*\Theta_\eta
 =c_\eta c_Q^m\prod_{j=1}^m\mathcal R_j(\eta),\qquad
 |c_\eta|=C N_\eta^{e/2}\prod_{1\le i<j\le m}Q_{ij}(\eta),
$$
where $C>0,e\in\mathbb Z$ are independent of $\eta$. Here
$Q_{ij}$ is the product at $1\le s\le\delta$ of critical ratios
for the character $\nu_j/\nu_i$ at twist $\eta^{j-i}$,
where $\nu_j$ denotes the untwisted character at stage $j$.
This character is a power of the common ratio between consecutive
lift characters and is ramified at the chosen places.
The local triangle identities and the analytic Rallis formula
enter through K. The trace transfer uses the separate hypotheses
of Appendix C. Once they hold, take
determinants on $W$:

$$
Z(\eta)=
\left(c_\eta/\prod_j a_j\right)^{d_T}\prod_j Z_j(\eta).
$$
The common $c_Q^m$ and all Rallis determinants cancel. Since the
Gram determinants are positive, take absolute values, and divide by
the trivial-twist identity (all $Q_{ij}(1)=1$): *[the display that follows in the source is the one stated above]*
