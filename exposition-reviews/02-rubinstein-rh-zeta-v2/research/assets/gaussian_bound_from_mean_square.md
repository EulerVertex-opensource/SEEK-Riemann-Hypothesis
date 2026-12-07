---
type: lemma
title: "Sup bound for a quasi-periodic entire function by its mean square"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'Where the Gaussian bound comes from', (III.50)–(III.52), p. 75"
tags: [part-iii, size, theta]
---

# Sup bound for a quasi-periodic entire function by its mean square

Let $A$ be a lattice in $\mathbb C^g$ with a fundamental domain $D$ of volume $1$, and $v\ge1$ with $\|x\|^2\ge1/v$ for every nonzero $x\in A$. Let $G$ be entire on $\mathbb C^g$ such that $N(z)=|G(z)|^2e^{-\pi\|z\|^2}$ is $A$-invariant. Then for every $z$

$$
|G(z)|^2e^{-\pi\|z\|^2}\le3\,(2gv+1)^g\int_DN(w)\,dw .
$$

## Proof

Transcribed from the source:

*Proof.* Let $r^2=1/(4v)$ and let $B$ be the ball of radius $r$ about $z$. Two translates of $B$ by different elements of $A$ are disjoint, since their centres are at distance at least $2r$. As $N$ is periodic, $\int_BN\le\int_DN$. Put $\varphi(u)=G(u)\exp(-\pi\langle u-z,z\rangle)$, where $\langle u,z\rangle=\sum_ju_j\bar z_j$; it is entire in $u$ and $\varphi(z)=G(z)$. Now $|\varphi(z)|^2$ is at most the mean of $|\varphi|^2$ over $B$: expand $\varphi$ in its Taylor series about $z$ and integrate $|\varphi|^2$ over each sphere centred at $z$; the mixed terms integrate to zero and the constant term contributes $|\varphi(z)|^2$. The volume of $B$ is $\pi^gr^{2g}/g!$. From $\|u\|^2=\|z\|^2+2\operatorname{Re}\langle u-z,z\rangle+\|u-z\|^2$ one gets $|\varphi(u)|^2e^{-\pi\|z\|^2}=e^{\pi\|u-z\|^2}N(u)\le3N(u)$ on $B$, because $\pi r^2\le\pi/4<1$. Hence
 $$
 |G(z)|^2e^{-\pi\|z\|^2}\le3\,g!\Big(\frac{4v}{\pi}\Big)^g\int_BN\le3\,(2gv+1)^g\int_DN, \tag{III.51}
 $$
  using $g!\le g^g$ and $4/\pi<2$. 
