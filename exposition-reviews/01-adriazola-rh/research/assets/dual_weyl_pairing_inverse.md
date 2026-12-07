---
type: proposition
title: "Integral inverse and isometry for the dual Weyl pairing"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix H.2, pp. 110-111"
depends_on: []
uses_definitions: [admissible_datum, hypothesis_c_aux_auxiliary_path]
tags: [appendix, appendix_h_rank_one]
---
For a finite ordered collection of column heights with complementary shape, let $G$ be the restricted tensor Gram matrix in the dual basis, $H_{ij}=p_i(\partial)p_j(0)$, $f(X)=K(I,X)$ and $h=f(\partial)f(0)$. Then $H$ is a symmetric integral matrix, $HG=hI$, $h$ is a positive integer, and for $A=GJ$ the integral matrix $C=J^{-1}H$ satisfies $CA=hI$; the functional $u\mapsto u^tAv$ has norm $\|v\|$. Moreover $h\le(D!)^3$ for $D$ boxes. If $D\le br^4$, $r\le3x^5$ and $L=\log b\le x^{1/100}$, then $\log h\le3br^4\log(br^4)\le x^{22}b$ for all sufficiently large $x$; hence any period denominator with $\log N\le x^{99}b^2$ satisfies $hN\exp(x^{200}b^2)\le\exp(x^{201}b^2)$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

We give the two assertions about the dual Weyl pairing used to recover an integral form from its period pairings in §11.5. These assertions include primes dividing the hook number.

Fix a finite ordered collection of column heights $0<s<n$ at each of the infinite places; regard determinant powers separately. Over $\mathbb Z$ take the tensor product $T$ of the exterior powers $\bigwedge^s\mathbb Z^n$, with the tensor wedge basis orthonormal. For a tuple of square matrices $X$, write $e(X)$ for the tensor whose factor for a column of height $s$ is the wedge of the first $s$ columns at that place. The coordinates of $e(X)$ are products of flag minors. Let $P$ be the integral span of these polynomials, and give $W=P^\vee$ its evaluation realization in $T$. More explicitly, the coordinate map $T^\vee\twoheadrightarrow P$ sends a linear functional $a$ to $a(e(X))$. The group $P$ is free of finite rank as a subgroup of the homogeneous polynomials. Hence the dual inclusion $W\hookrightarrow T$ is split over $\mathbb Z$. In particular $W=T\cap W_{\mathbb Q}$. Over $\mathbb C$, the evaluations span $W_{\mathbb C}$, since a polynomial vanishing on all square matrices is zero. Invertible matrices suffice by density. The Weyl metric here is precisely the restriction of the tensor metric; its kernel on real frames is

$$
K(Y,X)=e(Y)^t e(X)=\prod_{\tau,s}\det((Y_\tau^t X_\tau)_{[1,s],[1,s]}),
$$
with a factor for each column. This identity follows by Cauchy--Binet.

Replace each height $s$ by $n-s$ to obtain $T',W'$. Apply the oriented complementary-wedge map in each factor, and reorder tensor factors. The resulting signed permutation of the tensor bases preserves their integral lattices and their metrics. It maps $W_{\mathbb Q}$ onto $W'_{\mathbb Q}$: for any invertible $g$ at a place, the image of its first $s$ columns wedged together is $\det(g)$ times the wedge of the last $n-s$ columns of $g^{-t}$, up to the fixed ordering sign. This is Jacobi's complementary-minor identity, obtained by wedging a basis minor with its complementary wedge and evaluating the resulting top form. Reversal of the column order of the frame makes these the first columns of a new frame. The inverse complementary map gives the reverse inclusion. Saturation now gives an integral isometric isomorphism $J:W\to W'$. Its sign is fixed by sending the highest unit frame to the prescribed opposite unit frame. At each place with $c$ columns the determinant multiplier is $\det(g)^c$; for dual highest weights the two determinant exponents sum to $-c$. Thus the determinant powers cancel in the invariant pairing. This construction applies place by place to their tensor product.

Choose an integral polynomial basis $p=(p_i)$ of the complementary shape and the dual basis of $W'$. Let $G$ be the restricted tensor Gram matrix in that dual basis. Thus $K(Y,X)=p(Y)^tG p(X)$ for the complementary shape. Put

$$
H_{ij}=p_i(\partial)p_j(0),\qquad
f(X)=K(I,X),\qquad h=f(\partial)f(0).
$$
Then $H$ is a symmetric integral matrix. We claim that $HG=hI$. To see this, give the complex polynomial space the Fischer Hermitian form in which monomials $X^\alpha$ are orthogonal with squared norm $\alpha!=\prod_i\alpha_i!$. This form is invariant under unitary row substitutions: multiplication by a linear variable is adjoint to its conjugate differential operator, and unitary substitution preserves those adjunctions and the norm of $1$. In consequence the metric on $P_{\mathbb C}$ with matrix $H$ and the dual of the restricted tensor metric with matrix $G^{-1}$ are both invariant. The span of the frame tensors is irreducible: the tensor of highest wedges has the sum of the factor highest weights, and that weight space is one-dimensional. Complete reducibility and highest-weight theory therefore place the generating highest tensor in a single irreducible summand. Its orbit spans the frame tensors. This argument also applies to the product over places. Schur's lemma gives $H=cG^{-1}$. At the unit frame $v=p(I)$, the tensor $e(I)$ has squared norm $v^tGv=1$. The coefficient vector of $f$ is $Gv$, so

$$
h=(Gv)^t H(Gv)=c.
$$
In particular $h$ is a positive integer. For the endpoint pairing take $A=GJ$. The integral matrix $C=J^{-1}H$ satisfies $CA=hI$. For $v\in W_{\mathbb C}$ the functional $u\mapsto u^tAv$ equals the Hermitian pairing with $\overline{Jv}$ in $W'$, which has norm $\|v\|$. This proves both the inverse and the isometry in the specified normalization.

There is also a dimension-free bound for the integer just obtained. For $D$ boxes in the complementary shape, expanding $f$ gives at most $\prod_s s!\le D!$ signed monomials, counted with multiplicity, each of total degree $D$. Each pair contributes at most $D!$ in absolute value to its Fischer product. Consequently $h\le(D!)^3$. When $D\le br^4$, $r\le3x^5$, and $L=\log b\le x^{1/100}$, this gives $\log h\le3br^4\log(br^4)\le x^{22}b$ for all sufficiently large $x$. Hence any period denominator with $\log N\le x^{99}b^2$ satisfies $hN\exp(x^{200}b^2)\le\exp(x^{201}b^2)$.
