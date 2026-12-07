---
type: definition
definition_kind: assumption
title: "Assumption (the top-level inequality LinkG_at of the source)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §1, (III.77)–(III.80), pp. 85–86"
depends_on: [prime_classes_and_gain_formulas]
tags: [part-iii, divisibility, assumption, quoted]
---

# Assumption (the top-level inequality LinkG_at of the source)

Transcribed from the Lean statement `LinkG` (file `GlobalTheoremInputs.lean`, third clause of `LinkG_at`); taken from the source without proof. Scale $x>1$, $0<\varepsilon<1/52$, $b=\exp(x^\varepsilon)$, $a=xb$, $X'=\exp(x^{\varepsilon/3})$, $b'=a/X'$, $w''=b'/(xn)$, $X''=a/w''$, $p_0=k^2x^{26}$, $\delta_1=x^{-\varepsilon/8}$, $f=2n$, $N_m=k+m(t_0+1)$. Given data: integers $a\le a_t\le a+a/(kx^{13})$ ($t\in\mathcal T$); reals $\mathrm{gain}(j,w)$, $\tau(w)$, $\mathrm{wPart}(j,t,p,i)\ge1$; subsets $\mathcal T_w\subset\mathcal T$; reals $\mathrm{Sc},\eta,\Lambda_G$. Put

$$
V(j,t,p)=\sum_{\substack{i\ \mathrm{odd}\\ i<\lfloor\log_pa_t\rfloor+2}}\Big(\frac{a_t}{p^i}-\mathrm{wPart}(j,t,p,i)\Big)_+,
$$

$\mathrm{fl}_G(p)=CfN_m^2\log_pa+Cf(\log_pa)^2$, $\mathrm{lo}_G(p)=C(\mathrm{Sc}+k+\eta)\log_p(2a)+\mathrm{pr}(p)+\mathrm{or}(p)$ with $\mathrm{pr}(p)$ and $\mathrm{or}(p)$ as follows (transcribed from the source, (III.79)): $\mathrm{pr}(p)$ and $\mathrm{or}(p)$ vanish unless $p$ is of the class `inertClass` (defined below), and for such $p$, with $r_G=\lceil8(4+8\varepsilon)/\varepsilon\rceil+1$ and $e_p=\lceil\log_p(k^2x^{78})\rceil+1$,
 $$
 \begin{aligned}
 \mathrm{pr}(p)&=\begin{cases}C\,r_G\,b'\log x,& p<p_0,\\
 C\big(b'/x+\eta+\mathrm{Sc}+(w''+t_0)\,\delta_1^{-1}\log x\big)+b_o,& p_0\le p<X',\\ 0,&p\ge X',\end{cases}\\
 \mathrm{or}(p)&=C\log x\Big(\frac{\Lambda_G\,a}{p\,k}+\begin{cases}a\,p^{-e_p},&p<p_0\\ a/p^2,&p\ge p_0\end{cases}\Big)
 \quad(p<X'),\qquad \mathrm{or}(p)=0\quad(p\ge X').
 \end{aligned}
 $$
  *(equations (III.79))* In the definition of $\mathrm{pr}(p)$ the three cases are taken in this order, and the first that applies is used, as in the Lean (an `if … else if … else`). This matters only when $X'\le p_0$. Here $m$ is the number of lifts, $k$ and $t_0$ are integer parameters of the construction, $n$ is the order of the group $H$ of columns, $f=2n$; the classes `signal` and `inertClass` of primes and the places $w$ (with residue characteristic $p$) are as in the definition of the prime classes. The clause: for every place $w$ with residue characteristic $p\le X''$ of class `signal` or `inertClass`, $0\le\mathrm{gain}(j,w)\le4|\mathcal T|a/p$ and

$$
\sum_{j=1}^m\sum_{t\in\mathcal T_w}\Big(V(j,t,p)-\mathrm{lo}_G(p)\Big)-m\,\mathrm{fl}_G(p)\le\sum_{j=1}^m\mathrm{gain}(j,w)-\tau(w),
$$

for all large $x$, with a constant $C$ and $b_o=b^{\delta(x)}$, $\delta(x)\to0$. The source notes that in the Lean this is an inequality between numbers identified with explicit formulas, not by itself a statement about valuations.
