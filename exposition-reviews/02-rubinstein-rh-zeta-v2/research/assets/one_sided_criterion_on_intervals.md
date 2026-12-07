---
type: lemma
title: "One-sided criterion on intervals"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §1, Lemma (the one-sided criterion on intervals), pp. 30–31; stated in §I.1, p. 6"
depends_on: [mellin_transform_of_g]
uses_definitions: [smoothed_prime_sum_g]
tags: [part-ii, analytic, zeros]
---

# One-sided criterion on intervals

Let $0<\theta<1$. If $G(x)\le x^\theta$ throughout $[Y,Y^{3/2}]$ for arbitrarily large $Y$, then $\zeta$ has no zero in $\operatorname{Re}s>\theta$.

## Proof

Transcribed from the source (the passage that gives the argument):

For $\operatorname{Re}s>1$, termwise integration gives
$$
F(s)=\int_1^\infty G(x)x^{-s-1}\,dx
=-\frac{\zeta'(s)}{s(s-1)\zeta(s)}
-\frac1{(s-1)^2}+\frac{1+\gamma}{s-1}. \tag{II.1}
$$
 Indeed, the transform of $(x/n-1)_+$ is $n^{-s}/[s(s-1)]$, where $v_+=\max(v,0)$. The Laurent expansion of $\zeta$ at $1$ cancels both terms of the principal part there. A zero $\rho$ of multiplicity $\nu$ in the critical strip gives $F$ a simple pole of residue $-\nu/[\rho(\rho-1)]$. The poles at $s=0$ and at the trivial zeros $-2,-4,\ldots$ lie outside the half-plane $\operatorname{Re}s>\theta$ used below. The poles in the critical strip are nonreal, since the alternating zeta series gives $\zeta(\sigma)<0$ for $0<\sigma<1$.

Write $u=\log x$, $g(u)=G(e^u)$ and, for each integer $j\ge0$, let $A_j(s)=(-1)^jF^{(j)}(s)/j!$ be the signed $j$th Taylor coefficient. Let $\eta=\max(0.8e^{0.2},1.2e^{-0.2})=0.9825\ldots$ and $c=0.008$, which is less than $\log((1+\eta)/(2\eta))=0.00887\ldots$; these are absolute constants. Fix $\sigma>2$ so large that $(\sigma-\theta)/(\sigma-2)\le e^{c}$. With the constants above this holds for $\sigma\ge252$ and every $\theta$ in $(0,1)$. Differentiating the Mellin integral gives
$$
A_j(\sigma+it)=\int_0^\infty g(u)e^{-itu}K_j(u)\,du,
\qquad K_j(u)=u^je^{-\sigma u}/j!. \tag{II.2}
$$
 On each interval satisfying the lemma's bound, put $U=\log Y$ and choose $j$ nearest to $\tfrac54(\sigma-2)U$. Then
 $$
 |A_j(\sigma+it)|+A_j(\sigma)
 \le 2\int_0^\infty \max(g(u),0)K_j(u)\,du
 \ll (\sigma-\theta)^{-j}, \tag{II.3}
 $$
  uniformly for real $t$. The first inequality follows from the triangle inequality and $|g|+g=2\max(g,0)$. On $[U,3U/2]$ integrate $e^{\theta u}K_j(u)$.

Outside the window, use $|g(u)|\ll e^{2u}$, since partial summation of Chebyshev's bound $\sum_{n\le x}\Lambda(n)\ll x$ gives $\sum_{n\le x}\Lambda(n)/n\ll\log x$ and hence $|G(x)|\ll x\log x$ for $x\ge2$. The density proportional to $u^je^{-(\sigma-2)u}$ is concentrated about $j/(\sigma-2)\sim5U/4$.

**Claim.** *For $U$ large and $j$ nearest to $\tfrac54(\sigma-2)U$, the part of $\int_0^\infty u^je^{-(\sigma-2)u}\,du$ outside $[U,3U/2]$ is at most $C_0e^{-cj}$ times the whole, with $C_0$ independent of $U$.* Indeed, on putting $v=(\sigma-2)u/j$ the density is proportional to $(ve^{1-v})^j$, and the window becomes an interval in $v$ whose ends tend to $4/5$ and $6/5$ as $U\to\infty$. The base $ve^{1-v}$ has its unique maximum $1$ at $v=1$. Off the window it is bounded by a number $\eta'<1$ that tends to $\eta$ as $U\to\infty$, so the tail integral is at most $\eta'^{\,j-1}\int_0^\infty ve^{1-v}\,dv$. A small fixed interval about $1$ has base at least $(1+\eta')/2$. So the fraction outside is $O\big((2\eta'/(1+\eta'))^j\big)$, and this is $O(e^{-cj})$ for $U$ large, because $c<\log((1+\eta)/(2\eta))$. The tail is therefore $O(e^{-cj}(\sigma-2)^{-j-1})=O((\sigma-\theta)^{-j})$, by the choice of $\sigma$. This proves (II.3) along a sequence $j\to\infty$.

Suppose now there is a pole to the right of $\theta$. Let $R$ be the smaller of $\sigma-\theta$ and the distance from $\sigma$ to the nearest pole in $\operatorname{Re}s>0$. Some pole has horizontal distance from the line $\operatorname{Re}s=\sigma$ strictly less than $R$. If $R=\sigma-\theta$, this follows from the supposition. Otherwise take a nearest pole to $\sigma$ and use its nonzero imaginary part. Take $t_0=\operatorname{Im}\rho$ for that pole $\rho$; then the pole nearest to $\sigma+it_0$ is at distance less than $R$. Only finitely many poles lie within $R+1$ of it, and each pair is equidistant from at most one point of the line $\operatorname{Re}s=\sigma$ (both lie to its left). So $t$ near $t_0$ can be chosen so that $z=\sigma+it$ has a unique nearest pole, at distance $d<R$.

Choose $d<r<R$ so that the disk of radius $r$ about $z$ contains just that pole. Subtracting its principal part and applying Cauchy's estimate gives $|A_j(z)|\ge c_1 d^{-j}-O(r^{-j})$ with $c_1>0$ (the principal part $c/(s-\rho)$ contributes exactly $c\,(z-\rho)^{-j-1}$ to $A_j(z)$). At the real centre $\sigma$ the same estimate gives $|A_j(\sigma)|\ll r^{-j}$. This contradicts (II.3) for large $j$, since $d<r<\sigma-\theta$. This proof uses only the poles in two bounded disks. The Lean proof \[1\] reaches the same statement by a slightly different route.
