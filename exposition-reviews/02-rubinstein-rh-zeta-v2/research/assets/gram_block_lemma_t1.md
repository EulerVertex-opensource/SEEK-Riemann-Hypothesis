---
type: lemma
title: "Lemma T1 (traces and second moments of a family of maps)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.8 §2, Lemma T1, (III.224)–(III.227), pp. 138–139"
depends_on: [codimension_bound_from_second_moment]
uses_definitions: [word_family_record, statement_s_trace]
tags: [part-iii, rank, linear-algebra]
---

# Lemma T1 (traces and second moments of a family of maps)

Let $\mathcal H$ be a complex inner product space of dimension $D\ge1$, $\mathsf W$ finite nonempty, $B_{\mathsf w}:\mathcal C_{\mathsf w}\to\mathcal H$ linear with $\dim\mathcal C_{\mathsf w}=d_{\mathsf w}\ge1$, $K_{\mathsf w\mathsf w'}=B_{\mathsf w}^\dagger B_{\mathsf w'}$, $Q=\sum B_{\mathsf w}B_{\mathsf w}^\dagger$, $S=\sum d_{\mathsf w}$.

(a) $\operatorname{tr}Q=\sum_{\mathsf w}\operatorname{tr}K_{\mathsf w\mathsf w}$ and $\operatorname{tr}(Q^2)=\sum_{\mathsf w,\mathsf w'}\|K_{\mathsf w\mathsf w'}\|_{\rm HS}^2$.

(b) If $D_*>0$, $\eta_0\ge-1$, $e_0\ge0$ and the first two bounds of (S) hold, then $\operatorname{tr}(Q^2)\le(1+\eta_0)S^2/D_*+(1+\sqrt{e_0})^2S$, $\operatorname{tr}Q\ge(1-\sqrt{e_0})S$, $\sum\|K_{\mathsf w\mathsf w}-1\|_{\rm HS}^2\le e_0S$.

(c) If also $D\le(1+\eta_1)D_*$ and $0<\varkappa\le\frac14$ with $D_*\le\varkappa S$, $\eta_0,\eta_1,\sqrt{e_0}\le\varkappa/2$, then $\operatorname{tr}(Q^2)\le(1+5\varkappa)(\operatorname{tr}Q)^2/D$ and $e_0\le\frac1{64}$.

(d) Under (c), for subspaces $\mathcal U_{\mathsf w}\subset\mathcal C_{\mathsf w}$ with $\sum(d_{\mathsf w}-\dim\mathcal U_{\mathsf w})\le\alpha S$ and a complex subspace $\mathcal E\subset\mathcal H$ of dimension $(1-\delta_{\mathcal E})D$, $0\le\delta_{\mathcal E}<1$, with orthogonal projection $\pi_{\mathcal E}$:

$$
\dim\mathcal E-\dim\sum_{\mathsf w}\pi_{\mathcal E}B_{\mathsf w}\mathcal U_{\mathsf w}\le\frac{5\varkappa+4\alpha+4\sqrt{e_0}}{1-\delta_{\mathcal E}}\dim\mathcal E .
$$

## Proof

Transcribed from the source:

*Proof.* (a) The first identity is $\operatorname{tr}(BB^\dagger)=\operatorname{tr}(B^\dagger B)$. For the second, $K_{\mathsf w\mathsf w'}^\dagger=K_{\mathsf w'\mathsf w}$, so
$$
\operatorname{tr}\big(B_{\mathsf w}B_{\mathsf w}^\dagger B_{\mathsf w'}B_{\mathsf w'}^\dagger\big)
=\operatorname{tr}\big(B_{\mathsf w'}^\dagger B_{\mathsf w}\,B_{\mathsf w}^\dagger B_{\mathsf w'}\big)
=\operatorname{tr}\big(K_{\mathsf w\mathsf w'}^\dagger K_{\mathsf w\mathsf w'}\big)
=\|K_{\mathsf w\mathsf w'}\|_{\rm HS}^2 , \tag{III.228}
$$
 and $\operatorname{tr}(Q^2)$ is the sum of these over all pairs.

(b) Let $K$ be an operator on a space of dimension $\nu$. By the Cauchy--Schwarz inequality for the Hilbert--Schmidt inner product, $|\operatorname{tr}(K-1)|\le\sqrt\nu\,\|K-1\|_{\rm HS}$, so $\operatorname{Re}\operatorname{tr}K\ge\nu-\sqrt\nu\,\|K-1\|_{\rm HS}$; and $\|K\|_{\rm HS}\le\sqrt\nu+\|K-1\|_{\rm HS}$. With (III.220) this gives $\operatorname{tr}K_{\mathsf w\mathsf w}\ge(1-\sqrt{e_0})d_{\mathsf w}$ (the trace is real) and $\|K_{\mathsf w\mathsf w}\|_{\rm HS}^2\le(1+\sqrt{e_0})^2d_{\mathsf w}$. Sum over $\mathsf w$ and use (a). For the pairs $\mathsf w\ne\mathsf w'$ use (III.219) and $\sum_{\mathsf w\ne\mathsf w'}d_{\mathsf w}d_{\mathsf w'}\le S^2$; here $1+\eta_0\ge0$ is used.

(c) By (III.221), $1+\eta_1\ge D/D_*>0$ and $1/D\ge1/((1+\varkappa/2)D_*)$. By (b) and (III.225), $\operatorname{tr}Q\ge(1-\varkappa/2)S\ge0$, and, since $S\le\varkappa S^2/D_*$,
$$
\begin{aligned}
\operatorname{tr}(Q^2)&\le\Big((1+\tfrac\varkappa2)+(1+\tfrac\varkappa2)^2\varkappa\Big)\frac{S^2}{D_*},\\
(1+5\varkappa)\frac{(\operatorname{tr}Q)^2}{D}&\ge\frac{(1+5\varkappa)(1-\frac\varkappa2)^2}{1+\frac\varkappa2}\cdot\frac{S^2}{D_*}.
\end{aligned}
$$
 *(equations (III.229))* So it suffices that $(1+\frac\varkappa2)^2+(1+\frac\varkappa2)^3\varkappa\le(1+5\varkappa)(1-\frac\varkappa2)^2$. Expanding both sides, the difference of the right side and the left side is
$$
\varkappa\big(2-\tfrac{13}2\varkappa+\tfrac12\varkappa^2-\tfrac18\varkappa^3\big), \tag{III.231}
$$
 which is positive for $0<\varkappa\le\frac14$, since then the bracket is at least $2-\frac{13}8-\frac1{512}>0$. Finally $e_0\le\varkappa^2/4\le1/64$.

(d) By (b) and (c) the hypotheses of the lemma of Part II, §6.9 hold for the maps $B_{\mathsf w}$, with all weights $c_i$ equal to $1$, with $e=e_0\le\frac14$, $\eta=5\varkappa$, and the given $\alpha$. So, by the form of that lemma with $\eta$ which its proof gives, the orthogonal complement $\mathcal Z$ of $\mathcal X=\sum_{\mathsf w}B_{\mathsf w}\mathcal U_{\mathsf w}$ in $\mathcal H$ has dimension at most $(5\varkappa+4\alpha+4\sqrt{e_0})D$. Now $\pi_{\mathcal E}(\mathcal X)=(\mathcal X+\mathcal E^\perp)\cap\mathcal E$, and the codimension of this space in $\mathcal E$ equals the codimension of $\mathcal X+\mathcal E^\perp$ in $\mathcal H$, because $\mathcal X+\mathcal E^\perp=\pi_{\mathcal E}(\mathcal X)\oplus\mathcal E^\perp$ and $\mathcal H=\mathcal E\oplus\mathcal E^\perp$. This codimension is at most that of $\mathcal X$, which is $\dim\mathcal Z$. Finally $D=\dim\mathcal E/(1-\delta_{\mathcal E})$. 
