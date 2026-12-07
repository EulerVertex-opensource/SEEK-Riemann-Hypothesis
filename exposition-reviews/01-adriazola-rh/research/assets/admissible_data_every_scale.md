---
type: theorem
title: "Admissible data at every large scale"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Theorem 3.1, pp. 6-8"
depends_on: [prime_window_in_progression]
uses_definitions: [permissible_pair, admissible_datum, signed_excess]
tags: [part1_analytic]
---
Fix a [permissible pair](../definitions/permissible_pair.md) $(q_0,d)$ and put $K=\mathbb Q(\sqrt{-d})$.
Fix $0<\eta<1/100$. Every sufficiently large integer $x$ occurs as the
length of an [admissible datum](../definitions/admissible_datum.md) for $(q_0,d)$. With $L=\log b$, one may take

$$
x_1=\lfloor\exp(x^{\eta/6})\rfloor,\qquad
x^\eta<L\le x^\eta+1,\qquad \sqrt{x}\le m<2\sqrt{x}. \tag{3.1}
$$
The place counts satisfy $f=A\varphi(q_0)$ and $0<A/B\le L$.
In particular $\log x_1\ge x^{\eta/12}$ eventually. The threshold for $x$
may depend on $q_0,d,\eta$.

## Proof

The source's construction (Section 3, paragraphs following the theorem). It closes: *The readable edition gives the definition of admissibility and bounds on $V_*$ and proves eventual existence with prescribed integer length.*

**Ranks, moduli and weights.**
Write $Y=\log x$, $W=x^{\eta/6}$. Choose $m=2^u$ and $r=3^v$ to be the
least powers at least $\sqrt{x}$ and $x^5$, respectively. Thus
$r<3x^5$. Set

$$
s=22u,\quad o=2^s=m^{22},\quad
\ell_0=3^{\lfloor\log_3s\rfloor+4},\quad
A=3\ell_0 o,\quad q_1=q_0 A,\quad q_2=(q_0d)^{s+6}.
$$
Here $27s<\ell_0\le81s$ and $s<22+11Y/\log 2\le32Y$ eventually, so $o,q_1,q_2^2$ are
polynomially bounded in $x$ with $(q_0,d)$ fixed. Take
$E=K(\zeta_{q_1})$. Its infinite places, represented by embeddings
extending one fixed embedding of $K$, are indexed by
$\Phi=(\mathbb Z/q_1)^\times$. Indeed, $K$ has conductor $d$ and the
cyclotomic conductors $d,q_1$ are coprime. Reduction modulo $q_0$ is
surjective and all its fibres have size $A$, since $q_0$ and $q_1$
have the same prime divisors. The places of class $1\bmod q_0$ form
$\Phi_a$, of size $A$, and $f=|\Phi|=A\varphi(q_0)$.
See the tower and its infinite places.

For $x_1=\lfloor e^W\rfloor$, let $b$ be the least multiple of $q_1x_1$
strictly greater than $e^{W^6}$, and set $a=xb$. Since
$\log(q_1x_1)\le W+O_{q_0,d}(\log x)$, the rounding costs at most
$e^{W^6}$ for large $x$. Consequently

$$
W-1\le\log x_1\le W,\qquad W^6< L\le W^6+1.
$$
These bounds give
$10^6Y\le\log x_1$, $10^6\log x_1\le L$, $(\log x_1)^6\le L$,
and $100\log L\le Y$. The last inequality uses $100\eta<1$.
Also $\log L$ eventually exceeds $10^{12}$ times the fixed parameter
constant in the determinant data.
Give the places in $\Phi_b$ weight $b$ and the remaining places weight $a/x_1$. Both weights are positive integers, and $a/x_1\le b$ for large $x$.

**A large sparse fibre subset.**
Put $k=r+1-m$, $t=5r$, and $D_*=kt$. The determinant estimate requires a set $\Phi_b$ of at least $A/L$ places in the fibre of $-1\bmod q_0$ with the following property. For all primes $p\le D_*$ and integers
$0<i<j<\ell_0$, there do not exist three members $\sigma,\tau,\rho$
with $\tau/\sigma\equiv\pm p^i$ and $\rho/\sigma\equiv\pm p^j$
modulo the largest divisor of $q_1$ prime to $p$. The signs are independent
and repetitions among the three places are allowed. Write $B=|\Phi_b|$.

Here $D_*\ll x^{10}$, $o\ge x^{11}$, so $2\ell_0(D_*+1)<o$ eventually.
Choose an integer $n\ge1$, fixed in $x$ and sufficiently large that
$o,q_2^2,m\le W^n$ eventually. Since $W$ eventually dominates every
fixed power of $Y$, we also have

$$
W\le o,\qquad(2\ell_0)^n\le W,\qquad
3\ell_0 n2^n\le W^3 .
$$
Let $H$ be the largest power of $2$ satisfying $H^n\le o/W$.
Then $H\le W$, $o<W(2H)^n$, and $(2\ell_0H)^n\le o$.

Encode the digit vectors in $\{0,\ldots,H-1\}^n$ in base $2\ell_0H$ (cf. [behrend]).
At least $H^n/(nH^2)$ of them have the same squared Euclidean norm.
Let $S\subset[0,o)$ be the corresponding integers. Consider a congruence with positive integer coefficients $c,c'$ of the form

$$
(c+c')e_2\equiv ce_1+c'e_3\pmod o,\qquad
e_1,e_2,e_3\in S,\quad c,c'>0,\quad c+c'\le2\ell_0 ,
$$
where each digit on either side is at most $(c+c')(H-1)<2\ell_0H$. Thus no carries occur. Both sides are less than $(2\ell_0H)^n\le o$. The congruence is therefore an equality in each digit. The middle vector is a convex combination, with both coefficients positive, of the other two vectors on the same sphere. Strict convexity of the squared norm forces $e_1=e_2=e_3$.

Set $g=1+3\ell_0q_0$ and take $\Phi_b=\{-g^e\bmod q_1:e\in S\}$.
If $v_2(q_0)=v$, then $v\ge4$ and $g$ has order $2^s$ modulo
$2^{s+v}$ because successive squaring increases $v_2(g^{2^i}-1)$ from $v$
to $v+i$. Thus the places are distinct and in the prescribed fibre. Moreover

$$
A=3\ell_0o
<\frac{H^n}{nH^2}\,(3\ell_0 n2^n)WH^2
\le B W^6\le BL .
$$
For odd $p$ the two forbidden ratios, squared to remove their signs
and raised to powers $j,i$, imply
$2j e_2\equiv2(j-i)e_1+2i e_3\pmod o$.
Hence all exponents agree. Since $2^{s+v}$ divides the part of $q_1$ prime to $p$, the first squared ratio would give $p^{2i}\equiv1\bmod 2^{s+1}$.
The identity
$v_2(p^{2i}-1)=v_2(p-1)+v_2(p+1)+v_2(i)$ for odd $p$ implies
$2^s\le (p+1)2i$, contrary to the choice of $o$. For $p=2$, every place
has the same residue modulo $3\ell_0$, so a forbidden first ratio gives
$4^i\equiv1\bmod 3\ell_0$. But $4=1+3$ has order $\ell_0$ there,
whereas $0<i<\ell_0$. This proves sparseness. These arguments specialize
the digit-sphere and order calculations in
the construction of sparse places.

**Two principal-level primes.**
All three level primes must be $1\bmod q_2^2$. We use the following
consequence of the classical Siegel--Walfisz theorem. For a fixed $C>0$
and all sufficiently large $W$, if $1\le Q\le W^C$ and
$W\le V\le W^C$, some prime $p\equiv1\bmod Q$ has
$V\le\log p\le V+W$. To see this, put $Z=e^{V+W}$. Then $Q\le(\log Z)^C$,
so the weighted prime count
$\sum_{p\le Z,\ p\equiv1\,(Q)}\log p$ has main term $Z/\varphi(Q)$
and error $O_C(Z e^{-c_C\sqrt{\log Z}})$. The error is
$o(Z/\varphi(Q))$ uniformly. Removing primes below $e^V$ costs
at most $Ve^V=o(Z/\varphi(Q))$, as $V,Q$ are polynomial in $W$.
We use the prime-weighted Siegel--Walfisz estimate of Montgomery and Vaughan [MV, Corollary 11.21]. Corollary 11.19 gives the von Mangoldt form. The readable edition works with
$Q=(q_0d)^{2(s+6)}$. Real characters at these levels are induced from the fixed modulus $(q_0d)^2$. The zero-free region and Newman's contour
argument then give the restricted prime window.
The classical estimate used here allows ineffective thresholds.

Let $h$ be the class number of $K$. For $i=0,\dots,h$ place logarithmic
windows of width $W$ at $10L+2iW$. They are disjoint and contained in
$[10L,11L]$ since $(2h+1)W\le L$ eventually. The preceding estimate
with $Q=q_2^2$ supplies $h+1$ distinct primes, all split in $K$
because they are $1\bmod d$. Select a prime ideal above each. Two have
the same ideal class. For their underlying primes $p_0,p_1$, the
product of the first ideal and the conjugate of the second is principal.
Its integral generator $\alpha$ has $\alpha\bar\alpha=M=p_0p_1$.
In particular $b^{20}\le M\le b^{22}$.

**The level matched to the weights.**
Let $\kappa_*=\exp(f^{-1}\sum_{\tau\in\Phi}\log\kappa(\tau))$ and
$\delta_E$ be the root discriminant. After choosing $M$ put

$$
V_*=m\log\kappa_*+(m-1)\log(M\delta_E/(2\pi))
-\tfrac{15}{2}L .
$$
We choose the third level prime using $V_*$, which now incorporates the mean weight of the selected places. Since
$E\subseteq\mathbb Q(\zeta_{q_1d})$, the root-discriminant tower
inequality and the cyclotomic discriminant formula give
$1\le\delta_E\le q_1d\le b$ for all large $x$. Also
$1\le\kappa_*\le b$. Hence
$19L\le\log(M\delta_E/(2\pi))\le23L$ eventually, and

$$
mL\le V_*\le24mL
$$
since $m\ge2$. The modulus $q_2^2$ and $24mL$ are bounded by fixed
powers of $W$, and $V_*\ge W$. Apply the prime-window estimate once
more to choose a prime $N\equiv1\bmod q_2^2$ with
$V_*\le\log N\le V_*+W\le V_*+\sqrt L$.
Since $m\to\infty$, eventually $\log N\ge mL>11L$, so $N$ differs from $p_0$ and $p_1$. Finally $N\equiv1\bmod4$ is a sum of two integral squares and
$\sqrt{-1}\in E$. Thus $N=\beta\bar\beta$ with
$\beta\in\mathcal O_E$. This gives the required level and norm generators $\alpha$ and $\beta$. The bound $\log x_1\ge W-1\ge\sqrt W=x^{\eta/12}$ for large $W$ completes the proof of Theorem 3.1.
The readable edition gives the definition of admissibility and
bounds on $V_*$ and
proves eventual existence with prescribed
integer length.
