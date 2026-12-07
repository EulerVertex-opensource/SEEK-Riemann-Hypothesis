---
type: definition
title: "Definition (filling data, moment operators and link energy for spreading)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 10, Section 10.1 and Section 10.4, pp. 31-34"
depends_on: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section10_spreading]
---
**Residue group and maps (Section 10, p. 31).** In the notation of §8, put $Q=\rho(e_0)$
for the good-type projector, so that $Y_T=QY$.
On the full source the maps associated to the residue action are

$$
G=\prod_{i=0}^1\prod_{w\mid p_i\text{ chosen}}\mathrm{GL}_r(\mathbb F_w),
\qquad B_g=|G|Q\rho(g)\Pi:X\longrightarrow Y_T.
$$

The restriction of $B_g$ to $S$, multiplied by the nonzero
scalar $c_B c_{\rm ss}^{-1}$ of Theorem 9.1, is $P_g$.

**Scaled Poincaré map (Section 10.1, p. 31).** Choose the source coordinates indexed by the pairs consisting of a
source class and a Bessel coordinate (the coordinate isomorphism
includes the central translation by the lattice scale).
In these coordinates $X$ is a nonzero Euclidean space. Define
${\Pi_{\rm sc}}=(\operatorname{vol}(K_{\rm pr})\nu)^{-1/2}\Pi$ in these coordinates,
where $K_{\rm pr}$ is the principal level and $\nu>0$ is the unipotent
covolume. Both volume and covolume are positive. We use the Hilbert--Schmidt norm
$\|C\|_{\rm HS}^2=\operatorname{tr}(C^*C)$.

**Filling data and moment scales (Section 10.4, p. 33).** Use the filling data of $D$, write $M=p_0p_1$, and let
$R\subset G=G_0\times G_1$ be the reduction of the Bessel subgroup.
Let $\delta$ be the product of the local Bessel formal degrees and
$\mu$ the mass of the genus of the standard definite rank-$r$
lattice. Put

$$
I_0=|R|d_X,\qquad I_*=d_X^2/(\delta\mu),\qquad q_g={\Pi_{\rm sc}}^*\rho(g){\Pi_{\rm sc}}.
$$

The class representatives $h_c$, cutoffs $\beta_c$ and vector
Bessel function $W$ are those in the filling data. Write
$\mathcal A(g;c,c')$ for the matrix

$$
\sum_{\gamma:\ h_c^{-1}\gamma h_{c'}\in K,\,
\operatorname{red}(h_c^{-1}\gamma h_{c'})=g}
\int \beta_c(x)\beta_{c'}(\gamma^{-1}x)
W(x)W(\gamma^{-1}x)^*\,dx .
$$

Here $K$ is the lattice stabilizer; the integral is on the
product of real unitary groups in the filling model. The sum is
over rational points. (That the blocks of $q_g$ are these amplitude blocks divided by $\nu$ is a result, `amplitude_block_identity`, resting on F1; it is not part of this definition.)

**Bessel-subgroup operator (Section 10.4, p. 34).** Denote by $r_\psi(g)$ the operator whose blocks come from the
same amplitude sum restricted to the Bessel subgroup, extended by zero off $R$ (its unitarity on $R$ is the result `bessel_intertwining`). Put $E_g=q_g-r_\psi(g)$ and $\Omega_i=RG_i$.

**Links and the link energy (Section 10.4, p. 34).** For a subset of reductions $\Omega\subseteq G$,
let $\mathcal E(\Omega)$ be the sum of squared cut-amplitude norms, taken
link by link for terms of nonzero frame discriminant. A link
is the submodule of pairs of classes of $v,\gamma^{-1}v$ in
the quotient of the orthogonal complement of the isotropic frame
span by that span, with $v$ orthogonal to the frame span and
its $\gamma$-translate. Let $\operatorname{meetNorm}(g)$
be the product of the norms of places where the frame span
meets its translate nontrivially.

**Reduced unipotent character (Section 10.4, pp. 35-36).** For $t\in G_i$, $\psi_U(t)$ denotes the reduced character of the integral Bessel unipotents, extended by zero off the image of the integral unipotents; $\psi_U^\natural$ denotes its conjugacy average over $G$. (The trace identity $\operatorname{tr}r_\psi(t)=d_X\psi_U(t)$ is derived in Section 10.4, not assumed here.)

**Frame vectors, fixers and open reductions (Section 10.4, p. 36).** Put $\beta(g)=\|q_g\|_{\rm HS}^2$. At a chosen place above $p_0$,
a frame vector is a nonzero vector in the frame span, or in its
dual at the conjugate place. For a set $T$ of such places,
let $K_T\subset G$ fix one specified frame vector at each,
and let $s_T=\sum_{g\in K_T}\beta(g)$. Define
$D_{\rm fix}=b^{6k}$, $C_T=D_{\rm fix}^{-|T|}I_*$, and $x=b^{-4}$.
Call a reduction open if at some chosen place above $p_0$ all
the relevant leading minors of the frame pairing matrix are
nonzero.

**Cutoff setup (Section 10.5, p. 37).** Write $h=\varrho+1$, $i=r^3f$
and $d_0=2hrf$. For an archimedean tuple $y$ put
$u(y)=\prod_v\max(1,\ell(y_v)/b^{6h})$, with $\ell(y_v)$ the
infimum of $1+\|s y_v\|$ over the Bessel subgroup. Fix the class
$c$, reduction $g$, and point $y$. Give a term leading to
class $c'$ the weight $\beta_{c'}(z)$, $z=\gamma^{-1}y$.

**Frame parameter (Appendix F.1, p. 85).** $\varrho$ is the frame parameter of the filling (the length of the isotropic Bessel frame): with $u=\varrho$ and $n=u+1$, the ranks satisfy $r=k+2u+1$, where $k=r+1-m$ is the rank of the [admissible datum](./admissible_datum.md). In Appendix B, $h_F=\varrho+1$.

**Local symbols.** In this definition $x=b^{-4}$ (the fixer exponent) is not the length $x$ of the [admissible datum](./admissible_datum.md); $s$ in $\|sy_v\|$ runs over the Bessel subgroup and is not $s=22\log_2m$; $i=r^3f$ is the cutoff exponent, not a block index; and $K$ is the lattice stabilizer, not $\mathbb Q(\sqrt{-d})$. The filling data themselves (class representatives $h_c$, cutoffs $\beta_c$, vector Bessel function $W$, the filling model, the Bessel subgroup and its reduction, the isotropic frame and the chosen places above $p_0$) are fixed in the source only by reference to the fitted construction; their existence and properties are hypothesis F0.

The cut amplitudes, frame discriminant, frame pairing matrix and its relevant leading minors, used in $\mathcal E(\Omega)$ and in the notion of an open reduction, are objects of the filling data fixed by reference (hypotheses F0, F2–F6). Further local symbols: $\beta(g)$ (a squared Hilbert–Schmidt norm) is distinct from the cutoffs $\beta_c$; $h=\varrho+1$ is distinct from the class representatives $h_c$; $u(y)$ is distinct from $u=\varrho$; the set $T$ of places is unrelated to $Y_T$.
