---
type: lemma
title: "One-sided Landau criterion"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma 5.2, p. 10"
depends_on: []
uses_definitions: []
tags: [part1_analytic]
---
Let $E$ be real measurable on $[0,\infty)$, with $|E(v)|\le Ce^v$. Suppose its transform $F(s)=\int_0^\infty E(v)e^{(1-s)v}\,dv$ (initially for $\Re s>2$, as in Proposition 5.1) continues meromorphically to $\Re s>0$ with at most simple poles there. Fix $\beta>0$. If $E(v)\le e^{(\beta-1)v}$ eventually and

$$
\Re\operatorname{Res}_{s=u}F(s)\ge0
\quad\text{for each real }u>\beta,
$$
then $F$ is holomorphic for $\Re s>\beta$.

*Source cites [Montgomery–Vaughan, Lemma 15.1] and [Widder, Chapter II, Theorem 5b] for this form of Landau's theorem.*

## Proof

The eventual upper bound and $|E(v)|\le Ce^v$ on the initial bounded
interval give a constant $K\ge1$ with $E(v)e^v\le K e^{\beta v}$ for
every $v\ge0$. Define the positive measure

$$
d\mu(v)=(K e^{\beta v}-E(v)e^v)\,dv
\qquad(v\ge0).
$$
Its Laplace transform $P(s)=\int e^{-sv}\,d\mu(v)$ converges for $\Re s>\max(2,\beta)$, where

$$
P(s)=\frac K{s-\beta}-F(s).
$$
The right side continues $P$ meromorphically to $\Re s>0$.
Let $\alpha$ be the abscissa of convergence of the positive integral,
allowing $\alpha=-\infty$. Local absolute convergence makes $P$
holomorphic on $\Re s>\alpha$.

Suppose $\alpha>\beta$. The continuation of $P$ has at most a simple pole at $\alpha$. Its residue has nonpositive real part by hypothesis, whereas

$$
\lim_{u\downarrow\alpha}(u-\alpha)P(u)
$$
is a nonnegative real number because $P(u)$ is a positive integral there. The limit equals the residue, so the residue vanishes and the continuation is regular at $\alpha$.

Choose $r>0$ so that the continuation is holomorphic on the disc of
radius $3r$ about $\alpha$, and set $u=\alpha+r/2$. Differentiation
in the half-plane of convergence gives
$(-1)^kP^{(k)}(u)=\int v^k e^{-uv}\,d\mu(v)$.
The Taylor series at $u$ converges at $u-r<\alpha$. Its terms at this
point are nonnegative, so monotone convergence gives

$$
\sum_{k\ge0}\frac{r^k}{k!}\int v^k e^{-uv}\,d\mu(v)
=\int e^{-(u-r)v}\,d\mu(v).
$$
This contradicts the definition of $\alpha$. Hence $\alpha\le\beta$, and uniqueness of meromorphic continuation identifies $F=K/(s-\beta)-P$ throughout $\Re s>\beta$. Both terms are holomorphic there.
