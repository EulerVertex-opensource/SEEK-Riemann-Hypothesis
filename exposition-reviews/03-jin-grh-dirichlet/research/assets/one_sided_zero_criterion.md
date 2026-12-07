---
type: proposition
title: "The one-sided zero criterion"
status: draft
source:
  kind: "original"
  location: "sections/opening.tex, lines 374-382 (\\label{prop:zeros})"
depends_on: []
uses_definitions: ["def_entire_l_function", "def_mean_and_constant_c_q", "def_modulus_prime_and_quadratic_character", "def_smoothed_remainder"]
tags: ["grh-manuscript", "sec-opening"]
manuscript_label: "prop:zeros"
---

\label{prop:zeros}
Let \(8\mid q_0\), let \(a_0\) be a unit class modulo \(q_0\)
with \(a_0\equiv7\bmod 8\), and let \(\beta>1/2\).
Suppose, for every prime \(d\equiv a_0\bmod q_0\), that
\(R_{q_0}(x)\le x^{\beta-1}\) for all sufficiently large real \(x\),
where the threshold may depend on \(d\).
Then \(L^\natural(\rho,\psi)\ne0\) for every \(\psi\bmod q_0\)
and every \(\rho\) with \(\Re\rho>\beta\).

## Proof

*Transcribed from the manuscript text that proves this result (sections/opening.tex lines 534-694); the manuscript has no proof environment for it.*

\subsection{Proof of the one-sided criterion}

For \(\beta\ge1\), the assertion follows from the convergent
Euler products in \(\Re s>1\). We may assume \(\beta<1\).

The role of the quadratic twist is to separate the poles of
the sum of logarithmic derivatives. We first establish the
nonvanishing needed for this separation. Fix a modulus
\(q\), a real \(T_0\ge0\), and \(1/2<\beta<1\).
For any unit class of primes \(d\equiv7\bmod8\) modulo
\(q\), there exists \(d\) in the class such that all
\(L(s,\psi\chi_d)\), \(\psi\bmod q\), are nonzero in
\[
\Re s\ge\beta,\qquad |\Im s|\le T_0 .
\]

To see this, let \(\psi_0\) be the primitive inducer
of a fixed \(\psi\). The twist of \(\psi_0\) by \(\chi_d\)
is primitive, since the two conductors are coprime.
Extra Euler factors for \(\psi\chi_d\) have no zeros in
\(\Re s>0\). It suffices to bound the exceptional primes
for the primitive twists of each of the finitely many
\(\psi_0\).

For \(j\in\{0,1\}\) put \(g_j(u)=u^j e^{-\pi u^2}\).
For a sequence \(c\) bounded by one, define
\[
\theta_{d,c}(t)=\sum_{n\ge1}c(n)\left(\frac{-d}{n_{\rm odd}}\right)
g_j(nt),
\]
where \(n_{\rm odd}\) is the odd part of \(n\) and the
symbol is Jacobi's. At the chosen primes \(d\), quadratic
reciprocity and \((2/d)=1\) identify this symbol with
\(\chi_d(n)\). Let \(T\ge1\), \(X\le T^2\), and \(\eta>0\).
For \(t\ge T^{-1}\), expansion of the square gives
\begin{equation}\label{eq:theta-mean}
\sum_{1\le d\le X}|\theta_{d,c}(t)|^2
\ll_\eta T^2 t^{-1-2\eta}.
\end{equation}
Indeed, when \(nm\) or \(2nm\) is a square, use \(T^2\)
for the inner sum over \(d\) and
\(g_j(u)\ll_\eta u^{-1/2-\eta}\).
For \(nm\) a square write \(n=a v^2\), \(m=a w^2\)
with the same square-free part \(a\). The resulting
series in \(a,v,w\) converges. For \(2nm\) a square
use the same argument for \(2n,m\), which introduces
only a constant. In the other cases the character in the
\(d\)-sum is nonprincipal modulo the odd part of \(nm\).
Pólya--Vinogradov bounds the sum by
\(O(\sqrt{nm}\log(2nm))\) also for this imprimitive
character \cite[Theorem~9.18]{MV}. With
\(g_j(u)\ll_\eta u^{-3/2-\eta}\), the resulting series
is bounded by \(O_\eta(t^{-3-2\eta})\), since
\(\sum_{n,m}(nm)^{-1-\eta}\log(2nm)<\infty\).
This is at most the right side of \eqref{eq:theta-mean}.

Integrating the Cauchy--Schwarz bound from
\eqref{eq:theta-mean} against \(dt/\sqrt t\) gives
\[
\sum_{1\le d\le X}\int_{1/T}^\infty
|\theta_{d,c}(t)|\,\frac{dt}{\sqrt t}
\ll_\eta T^{2+\eta}.
\]
Choose \(T=(qX)^{1/2}\), use \(c=\psi_0\) and
\(c=\mu\psi_0\) where \(\mu\) is the Möbius function,
and take \(j\) of the parity of \(\psi_0\chi_d\),
which is fixed for these \(d\). Outside a set of at most
\(O_{q,\eta}(X^{1-\eta/2})\) primes, the sum of the two
integrals for \(\chi=\psi_0\chi_d\) is at most \(T^{2\eta}\).

For a primitive nonprincipal \(\chi\) of this parity
and conductor \(Q\le T^2\), write
\(\theta_\chi(t)=\sum_{n\ge1}\chi(n)g_j(nt)\).
The theta transformation obtained by Poisson summation
gives
\[
|\theta_\chi(t)|=(\sqrt Q\,t)^{-1}
|\theta_{\overline\chi}(1/(Qt))| .
\]
In particular
\(\int_0^{1/T}|\theta_\chi(t)|\,dt/\sqrt t\)
is bounded by its integral from \(1/T\) to infinity,
using \(Q\le T^2\) and
\(|\theta_{\overline\chi}|=|\theta_\chi|\).
Let \(G_j(s)=\tfrac12\pi^{-(s+j)/2}\Gamma((s+j)/2)\).
The Mellin transform with \(t^{s-1}dt\) of
\(\theta_\chi\) is \(G_j(s)L(s,\chi)\), first by
absolute convergence and then by the theta
transformation. Write
\(M_{\mu\chi}(s)=\int_{1/T}^\infty
t^{s-1}\theta_{\mu\chi}(t)\,dt\).
On the strip \(1/2\le\Re s\le2\), consider
\[
G_j(s)^2-G_j(s)L(s,\chi) M_{\mu\chi}(s).
\]
It is bounded on the strip by the integral formulas,
and on the left edge is \(O(T^{4\eta})\) by the two
bounds on the tail integrals. On the right edge the
Euler product for \(L(s,\chi)^{-1}\) shows that the
difference is \(G_j(s)L(s,\chi)\) times the integral
of \(\theta_{\mu\chi}\) from \(0\) to \(1/T\).
Since \(\sum_n|g_j(nt)|\ll t^{-1}\) for \(0<t\le1\),
this contribution is \(O(1/T)\). The three-lines
inequality gives a bound \(O(T^{-2\eta})\) on
\(\Re s\ge1/2+9\eta\) within the strip. At a zero of
\(L(s,\chi)\), the expression equals \(G_j(s)^2\),
which is bounded away from zero on
\(1/2\le\Re s\le1,\ |\Im s|\le T_0\).
For all large \(T\) this excludes such zeros for
the nonexceptional primes. Choose \(0<9\eta<\beta-1/2\).
The prime number theorem in the prescribed progression
provides \(\gg_q X/\log X\) eligible primes, exceeding
the union of the exceptional sets of the finitely
many inducer characters. This proves the asserted
nonvanishing.

Now fix a possible zero \(\rho\) with \(\Re\rho>\beta\)
of one of the \(L^\natural(s,\psi)\), take
\(q=q_0\) and \(T_0=|\Im\rho|\), and choose \(d\) as above.
The definitions of \(G_q,R_q\) apply to every such
coprime pair \(q,d\). In \(\Re s>1\), integrating the
prime powers and the logarithmic term gives
\[
\int_1^\infty R_q(x)x^{-s}\,dx
=\frac{G_q(s)/s-c_q}{s-1}.
\]
This expression extends meromorphically to \(\Re s>0\).
It is regular at \(1\), since \(G_q(1)=c_q\). Away
from \(1\), its possible poles are simple, with residues
\[
\frac{\sum_{\psi\bmod q}\bigl(
\ord_z L^\natural(s,\psi)-\ord_z L^\natural(s,\psi\chi_d)
\bigr)}
{\varphi(q) z(1-z)} .
\]
Here \(\ord_z\) denotes the order at \(s=z\).
At real points \(z\in(\beta,1)\), the numerator is
nonnegative, by the choice of \(d\).

By the hypothesis of Proposition~\ref{prop:zeros},
\(A(x)=x^{\beta-1}-R_q(x)\) is eventually nonnegative.
Its Mellin transform is
\[
\int_1^\infty A(x)x^{-s}\,dx
=\frac1{s-\beta}-\frac{G_q(s)/s-c_q}{s-1}.
\]
If its abscissa of convergence were a real point
\(z>\beta\), the transform would have a singularity
there by Landau's lemma \cite[Lemma~15.1]{MV}.
There is no singularity at or to the right of \(1\)
on the real axis. At a real pole in \((\beta,1)\) the residue
would have to be negative, by the preceding residue formula.
Approaching such a pole from the right would make the transform
tend to minus infinity, whereas the contribution of the
eventually nonnegative part is nonnegative and the initial
bounded interval contributes a bounded function. This is
impossible. Thus the transform is holomorphic in
\(\Re s>\beta\). At \(\rho\), the twist orders are zero and
the sum of the untwisted orders is positive. As \(\rho\ne1\),
the formula gives a genuine pole there, a contradiction.
This proves Proposition~\ref{prop:zeros}.
