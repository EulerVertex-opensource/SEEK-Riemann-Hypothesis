---
type: lemma
title: "Simultaneous local clearing"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma 9.5, p. 25"
depends_on: [collision_jet_estimate, spherical_transfer_denominator, residue_dimension_estimate, middle_edge_pairing_congruence, exceptional_orbit_size_conditions]
uses_definitions: [hypothesis_aloc_small_and_marked_primes, hypothesis_aloc_level_prime, m_fold_twist_and_integrality, clearing_index_divisibility]
tags: [part2_determinant]
---
Under the finite-place inputs of $\mathsf A_{\rm loc}$, the following holds.
There exist $j\in\mathbb N$ and a module $S_\iota$ with

$$
[M_\iota:S_\iota]\mid p^j,\qquad j\le d_X \epsilon_p.
$$
For every $v\in S_\iota\cap S$, every twist with $p\nmid Q_\vartheta$, and every chain datum $\Psi$ for that twist,

$$
v_\iota(B_{\vartheta,\Psi}v)\ge\gamma_p-\epsilon_p.
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

There are four cases. Away from $N$, expand the glued datum into weak chain data. Coefficients are integral at $p\nmid Q_\vartheta$. One may bound each translated chain and then take the maximum of the gauges. A stage bound propagates by multiplication, and restriction to $Y_m$ preserves the bound away from $N$.

Outside $\mathcal P\cup\{N\}$. Here $p\ne d$ and $\gamma_p=0$. The standard datum at each stage has gauge multiplier bounded by a power of $|\overline\pi_M|_p/|\overline\pi_M d|_p=1$. Take $S_\iota=M_\iota$, $j=0$.

Small nonsplit, nonexceptional. Put $r=\lceil\log_p m\rceil$ and let $o$ be the order of the class of $-p$ at the base cyclotomic modulus. Exceptionality requires inertness, $p\not\equiv\pm1\pmod m$, and odd $o\le r$. Without erasure, summing (9.13) gives valuation at least $\gamma_p-h_p-m C_p(\varnothing)$. Always $C_p(\varnothing)\le 2fa/p$ by the geometric series. For $p\equiv\pm1\pmod m$ this already gives $mC_p(\varnothing)\le h_p$. At the ramified prime there is no collision. At any other inert, nonexceptional prime outside those classes, a collision requires an odd multiple of $o$. If one occurs its exponent is at least $r+1$. The geometric tail is at most $2fa/p^{r+1}$ and $p^r\ge m$. Thus $m C_p(\varnothing)\le h_p$ in every case here. Again the entire module works. Also, for every small nonsplit $p$, multiplication by $p^{j_p}$ with $j_p=\lceil 2mfa/p\rceil$ pays the crude collision cost on all of $M_\iota$.

Exceptional. With $\iota$ fixed choose a full mark $\Lambda$ above $p$. Its primes are induced by long places, it is disjoint from its conjugate, and every long place induces a prime in $\Lambda$ or its conjugate. Let $E_\Lambda$ consist of the archimedean places inducing primes of $\Lambda$. Along a colliding odd Frobenius step the two induced primes are conjugates. Hence $C_p(E_\Lambda)=0$. Write

$$
A_w=a\#\{\tau\in\Phi_a:\tau\text{ induces }w\},\qquad
Y=\prod_{w\in\Lambda}p^{A_w}T_{r,w},\qquad
S_\iota=Y^mM_\iota+p^{j_p}M_\iota .
$$
Here $T_{r,w}$ is the rank-$r$ local Hecke operator from the transfer identity. In each stage move one copy of the product from the input to the data. The local transfer expands into integral combinations of neighbouring data after a denominator of exponent $t_p=rf(n_m+r)$ per marked prime. The diagonal neighbour contributes at most $r$ negative valuation units per low column at a marked place. The factors $p^{A_w}$ pay for the long columns there. The log gauge in base $p$ of this stage increases by at most

$$
|\Lambda|t_p+r\sum_{\tau\in E_\Lambda}c_\tau-D_{p,i}(E_\Lambda).
$$
In this case $v_p=1$. For a marked place $\tau$ the local weight is $a/x_1$ up to the prescribed integer rounding. If $p\le m$, the low-column bound and the admissible scales give $r c_\tau\le a/(mp)+\mathbf1_{\Phi_a}(\tau)a/x_1$. If $p\ge m$, then $r=1$, exceptionality forces $o=1$, and all places inducing a marked prime lie on its long-place orbit. The same bound follows. Summing and absorbing $|\Lambda|rf(n_m+r)$ in the remaining $L^2$ allowance shows that the first two terms together are at most $h_p/m+|\Phi_a\cap E_\Lambda|a/x_1$ by the low-column transfer estimate. Inserting (9.13) bounds the increase by $(2h_p-\gamma_p)/m$. After $m$ stages this proves the valuation claim on the first summand of $S_\iota$. The crude collision estimate proves it on the second. The ultrametric inequality proves it on their sum.

For the transfer denominator, let $q_w=z^2$ be the residual cardinality, $t_0$ the rank increment minus one, and $T_{e,i}$ the spherical operator at rank $n_e$ with $i$ uniformizers on the diagonal. The local input for one lift $F_e$ is the polynomial identity

$$
H_{e+1}(Z)F_e=R(Z)F_e H_e(z^{t_0+1}Z),\quad
H_e(Z)=\sum_{i=0}^{n_e}(-1)^iq_w^{\binom i2}T_{e,i}Z^i ,
$$
with $R(0)=1$, $R$ integral and independent of the translated vacuum on the support. This is an identity on the spherical source at $w$. Invert $R$ in the integral power series ring and read the coefficient of $Z^i$. It expresses $z^{(t_0+1)i}q_w^{\binom i2}F_eT_{e,i}$ as an integral combination of $T_{e+1,i'}F_e$ for $i'\le i$. For $i\le r$, the $p$-valuation of the prefactor is at most $frt_0$ since $z=p^h$ for $2h\le f$ and $h((t_0+1)i+i(i-1))=h(t_0i+i^2)\le2hrt_0$ for $i\le r\le t_0$. At each subsequent stage no larger index occurs, so after $j$ stages $p^{jfrt_0}$ suffices. Increasing the exponent to $rf(n_m+r)$ incurs an integral scalar since $jt_0\le n_m$. This proves the uniform transfer used above from the displayed spherical polynomial identity.

It remains to bound the index of that sum. For one marked prime the long places inducing $w$ or $\bar w$ form a cycle of length $\nu$ alternating between the ends, with Frobenius power $P_0=p^o$, residue cardinality $q=P_0^\nu$, and $A_w=a\nu/2$. Use the edge elementary-divisor estimate with degree $a$, rank $k$, block size $r$, and exceptional proportion $\theta=1/(m^2f)$. Its size conditions are $0<r\le k/2$, $0<\theta\le1$, $q\ge a^4$ and $a\ge(\nu k\log q/\theta)^5P_0^{3r}$, as verified for the exceptional orbit. In edge coordinates one restricts to the edges at each end and pairs the restrictions. The two end determinant losses together cost at most $c_{\rm div}d_X$. The middle pairing admits an approximate inverse up to at most $\theta d_X$ further generators, at cost $2c_{\rm div}d_X$. Adding $p^{j_p}M_\iota$ pays at most $j_p$ on each further generator. Here

$$
c_{\rm div}=\nu a\{P_0^{-2r}+r^2/(kP_0)\},\qquad
3c_{\rm div}\le 12 A_w/(mp).
$$
Thus the exponent per dimension of one scaled operator modulo $p^{j_p}$ is at most $12A_w/(mp)+\theta j_p$. These costs add under products. Indeed, modulo $p^{j_p}M_\iota$, clear first into the image of one operator, lift the coefficients, and clear again before applying that operator. Summing $m$ copies and using $\sum_w A_w\le fa$ and $|\Lambda|\le f$ gives

$$
m\sum_{w\in\Lambda}\{12A_w/(mp)+\theta j_p\}
\le 14fa/p+1/m\le h_p.
$$
This proves the asserted colength. For the displayed estimate on $c_{\rm div}$ use $P_0\ge p$, $P_0^{2r}\ge mp$ and $mr^2\le k$. Both terms in braces are at most $1/(mp)$. To identify the input about the middle pairing more precisely, take $w_0^2=p$, let $c_0'$ be the multinomial exponent for rank $k$, and work to precision $w_0^{5\nu c_0'}$. The edge averaging operator acts in the pairing as $p^{\nu c_0'}$ modulo that precision. The space of possible residue defects has dimension times the number of parahoric cosets at most $(1+\theta)$ times the number of monomials. The origin basis accounts for the first copy of that number. At most a proportion $\theta$ of additional generators remains. Section 9.7 gives the low-defect count and the averaging argument. It identifies the lattice-point and local representation estimates still needed for the edge factorization.

The level prime $N$. Here $\gamma_N=0$. Write $\delta_0$ for the shifted diagonal source lattice and $U_N$ for the sum of translates called the up operator. Use as $S_\iota$ the source forms whose image under $U_N^{m/2}$ is integral at $\delta_0$. If $d_*$ is the summed degree of the last coordinate over the coefficient basis and classes, symmetry of the coordinates gives $k d_*\le d_X fa$. Changing from the dual shifted lattice to the shifted lattice costs at most $d_*$. Indeed, diagonal rescaling multiplies each monomial by its last-coordinate power of $N$, so the determinant exponent is the sum of those degrees. The up operator sends shifted-integral forms into the dual shifted lattice. Pull back the change-of-lattice bound successively. The initial change and the $m/2$ copies cost at most $(1+m/2)d_*\le mfb d_X$. On ramified inputs, gluing the chain in pairs replaces the original input by $U_N^{m/2}v$ on the shifted lattice and contributes a scalar of gauge at most $N^{mfb}$. Each direct lift increases the shifted gauge by at most $N^{fb}$. Final restriction takes that terminal shifted bound to the ordinary target gauge. The total loss is at most $2mfb$, as required.
In more detail each pair of direct stages arises from expansion of the glued kernel into primitive last-column data. The diagonal shifts at the shared odd rank occur with opposite exponents and cancel. The remaining sum over primitive vectors gives their integer cardinality. Moving the resulting up operator to the input gives the product of the commutation scalars at the preceding stages. For pair $i$ the scalar is therefore a product of the gluing scalar, a nonnegative integer, and commutation factors from stages $0,\ldots,2i+1$. The pair's gluing scalar has gauge at most $N^{2fb}$ and all commutation factors have gauge at most one. Multiplication over the $m/2$ pairs gives $N^{mfb}$ on the scalar and $U_N^{m/2}$ on the input. The source ramification is required in the primitive-column identity. The one-pair local Weil action and its scalar estimates are the inputs to this iteration.
