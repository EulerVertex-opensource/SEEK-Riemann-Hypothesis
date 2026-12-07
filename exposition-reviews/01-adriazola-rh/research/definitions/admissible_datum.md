---
type: definition
title: "Definition (admissible datum)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 8, \"Scales and places\", p. 15; Section 2.2, p. 5"
depends_on: [permissible_pair]
tags: [part1_analytic, part2_determinant]
---
For a positive multiple $q_0$ of $18480$ and a prime $d\equiv q_0/2-1\pmod{q_0}$,
write $P=(q_0,d)$. The following conditions specify an admissible datum
$D$ for $P$. Theorem 3.1 constructs such data at every
sufficiently large integer length. The construction hypotheses on forms
and lifts will be imposed separately for each datum.

The positive integers $x,x_1,b$ have logarithms satisfying

$$
10^{12}C_P\le\log L,\quad L^{100}\le x,\quad x^{10^6}\le x_1,
\quad x_1^{10^6}\le b,\quad (\log x_1)^6\le L,\qquad L=\log b .
$$

The parameter constant $C_P$ is the fixed constant in
the definition of admissibility.
In particular $C_P\ge64$ and it bounds
$|c_K|$, where $c_K=\gamma-\Re(L'/L)(1,\chi_d)$ and $\chi_d(n)=(n/d)$.
The length $m$ is a positive power of two in $[\sqrt x,2\sqrt x]$ and the
unitary rank $r$ a positive power of three in $[x^5,3x^5]$.
Take $s=22\log_2 m\le32\log x$,
$\ell_0=3^{\lfloor\log_3s\rfloor+4}$,
$A=3\ell_0 2^s$, $q_1=q_0A$ and $q_2=(q_0d)^{s+6}$, with $q_1x_1\mid b$.
Put $a=xb$, $K=\mathbb Q(\sqrt{-d})$ and $E=K(\zeta_{q_1})$.
Represent its infinite places by the embeddings extending a fixed embedding of
$K$. They form the group $\Phi\simeq(\mathbb Z/q_1)^\times$ and $f=|\Phi|$.
The fibre $\Phi_a$ over $1\bmod q_0$ has size $A$. In the fibre over
$-1$ choose $\Phi_b$ with $|\Phi_b|L\ge A$. Put $k=r+1-m$.
For every prime $p\le k(5r)$ and $0<i<j<\ell_0$, there are no
$\sigma,\tau,\rho\in\Phi_b$ with
$\tau/\sigma\equiv\pm p^i$, $\rho/\sigma\equiv\pm p^j$
modulo the prime-to-$p$ part of $q_1$, with the signs chosen independently.
The place weight $\kappa(\tau)$ equals $b$ on $\Phi_b$ and $a/x_1$ elsewhere.

The distinct level primes $p_0,p_1$ lie in $[b^{10},b^{11}]$ and the
auxiliary prime $N$ has the logarithmic window below. All three are
$1\bmod q_2^2$. Write $M=p_0p_1$, $\log\bar\kappa=f^{-1}\sum_\tau\log\kappa(\tau)$,
and $\mathrm{rd}_E=|\mathrm{disc}(E)|^{1/(2f)}$. There is an integer of $K$
whose product with its conjugate is $M$ and an integer of $E$ with corresponding
product $N$; these choices are part of $D$. The required window is

$$
\log N_-\le\log N\le\log N_-+\sqrt L,\quad
\log N_-=m\log\bar\kappa+(m-1)\log(M\mathrm{rd}_E/(2\pi))-15L/2 .
$$

**Place counts (Section 2.2).** In an admissible datum the CM field is $E=\mathbb Q(\sqrt{-d},\zeta_{q_1})$, where $q_0\mid q_1$ and $q_0,q_1$ have the same prime divisors. The infinite places of $E$ are identified with $\Phi=(\mathbb Z/q_1)^\times$ by choosing the representatives extending a fixed embedding of $\mathbb Q(\sqrt{-d})$. Denote by $\Phi_a$ the full fibre of $1\bmod q_0$ and by $\Phi_b$ the prescribed sparse subset in the fibre of $-1\bmod q_0$. Write

$$
A=|\Phi_a|,\quad B=|\Phi_b|,\quad f=|\Phi|=A\varphi(q_0),\quad
L=\log b,\quad A\le BL.
$$

*Source notes.* (1) The constant $C_P$ is defined only by a link to the Lean file `New/Reduction/Data/AdmissibleData` line 50 (lsernau/grh-lean, commit 72fead1); the text records only $C_P\ge64$ and $|c_K|\le C_P$. (2) The source writes the logarithmic window for $N$ with $+\sqrt L$ here, but the construction in the proof of Theorem 3.1 uses a window of width $W$ (then $\le V_*+L$). (3) The letter $A$ denotes both $3\ell_0 2^s=q_1/q_0$ and $|\Phi_a|$; Section 3 asserts that every fibre of reduction mod $q_0$ has size $A$.
