---
type: lemma
title: "Short bases at a free level"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.1, \"Short bases at a free level\", eq. (9.2), p. 18"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_aloc_weyl_model, main_height, b0_short_form]
tags: [part2_determinant, section9_short_forms]
---
We use the short-basis theorem for forms at a free level, that is, a level with trivial stabilizer at every double coset. In rank $k$ over the CM field $E$, let $D_0$ be a positive integer in the different, and let $J$ be at least $kf$ plus the number of boxes in columns of height below $k$. Then integral forms with pointwise squared norm bounded by $[6D_0(fk)^2]^{6J}$ at all conjugates span the level space. At the initial level $D_0=q_1d$ is admissible, the columns of height below $k$ have at most $fa$ boxes, and the scale estimate reads

$$
4^f[6q_1d(fk)^2]^{6(kf+fa)}\le e^U. \tag{9.2}
$$
Consequently there is a spanning set $\mathcal V_0\subset X$ of $(e^U/4^f)$-short forms.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The source cites Banaszczyk's transference theorem [banaszczyk, Theorem 2.2]. Source argument:

Here is the lattice argument underlying this input. Choose representatives $c$ for the double cosets. At a free level, evaluating a form at the $c$ identifies the space with a direct sum of copies of the coefficient representation. A vector at $c$ extends to a form supported on its coset. Its integral gauge is bounded by the seed gauge, and its squared norm by the seed norm times the square of the stabilizer order, which here equals one.

At $c$ one needs $k$ independent columns in the moved lattice

$$
L_c=\{y\in E^k:(c^{-1}y)_f\in\widehat{\mathcal O}_E^{\,k}\}.
$$
The short-basis estimate gives a matrix $Y_c\in\mathrm{GL}_k(E)$ with columns in $L_c$ and every conjugate of every entry bounded by $6D_0(fk)^2$. For the transference argument, use $\frac12\operatorname{Tr}_{E/\mathbb Q}\langle\ ,\ \rangle_E$ in the Minkowski space of real dimension $h=2fk$. Locally $c$ is unitary and the standard integral lattice is hermitian self-dual, with conjugate places paired. Thus $L_c$ is hermitian self-dual globally. If $\mathfrak D$ is the different, the Euclidean dual lattice of $L_c$ is $2\mathfrak D^{-1} L_c$: the trace condition for all integral multiples of a vector in $L_c$ is precisely membership of its hermitian pairings in $2\mathfrak D^{-1}$. It follows that the dual of $(2/D_0)L_c$ is $D_0\mathfrak D^{-1} L_c\subset L_c$. The squared Euclidean length of a nonzero $y\in L_c$ is the trace to $\mathbb Q$ from the totally real field of the totally positive algebraic integer $\langle y,y\rangle_E$. It is a positive integer. Thus the dual minimum is at least one.

For a full Euclidean lattice $\Lambda$ of dimension $h$, Banaszczyk's transference theorem [banaszczyk, Theorem 2.2] bounds $\mu(\Lambda)\lambda_1(\Lambda^*)$ by $h$, which in particular gives the coarse $h^2$ used here. Apply it to $(2/D_0)L_c$. When a lattice has covering radius at most $r$, its vectors of length at most $3r$ span the real space. Otherwise a point of length $2r$ perpendicular to their span would have a lattice point within $r$, necessarily short and outside the span. Rescaling gives real-spanning vectors in $L_c$ of length at most $3D_0 h^2/2=6D_0(fk)^2$. Their $E$-span has full rank, since an $E$-subspace of smaller rank has real Minkowski dimension less than $2fk$. Select $k$ independent columns and use the same argument for each determinant shift $c^{e_\tau}$.

Weyl evaluation vectors on arrays of roots of unity span the coefficient space by polynomial identity. Acting by $Y_c$ and the determinant factors at the shifted weights preserves their span. The integrality of the translated matrices and the integral coefficients of the Weyl polynomials give local gauge at most one. Put $R_0=6D_0(fk)^2\ge k$. Each entry after moving a root-of-unity array is at most $kR_0$ in modulus and its squared Hilbert--Schmidt norm is at most $k^4R_0^2\le R_0^6$. Thus the polynomial part costs at most $R_0^6$ per box in the squared norm. With the short representatives for the determinant ideals, the determinant factors cost at most $R_0^{6k}$ per place. This gives the squared bound $[6D_0(fk)^2]^{6J}$. Extension by the coset forms and (9.2) then give $\mathcal V_0$. For the polynomial norm estimate, the Schur operator in singular-value coordinates multiplies the squared norm by at most the product of squared singular values raised to the row lengths. This follows by realizing the polynomial representation inside tensor products of exterior powers. Equivalently one may bound by the squared operator norm to the power of the number of boxes; this also gives $R_0^{6J}$ here.
