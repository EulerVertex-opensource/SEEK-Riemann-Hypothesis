---
type: lemma
title: "The cost of a collision (local jet estimate)"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.5, \"The cost of a collision\", eq. (9.13), pp. 25-26"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_aloc_small_and_marked_primes]
tags: [part2_determinant, section9_short_forms]
---
Here is the local jet calculation used in the proof. Let $p\in\mathcal P$, fix a stage $i<m$, put $n'=n_{i+1}$, and erase the height-one columns at a set $E_0\subseteq\Phi$. Put $l_\tau=a\mathbf1_{\Phi_a\setminus E_0}(\tau)$. Denote by $c_\tau,b_\tau$ the number of columns and boxes of heights $2$ through $n'-1$ at $\tau$. On writing $\tau'=u(-p^e)\tau$, the contribution compared to the prime sum is

$$
(l_\tau/p^e-l_{\tau'}-c_{\tau'})_+
+(b_\tau/p^e-b_{\tau'})_+ -c_\tau/p^e
\qquad(e\in I_p).
$$
Set $C_p(E_0)=\sum a/p^e$, over $e\in I_p$ and $\tau,\tau'\in\Phi_a\setminus E_0$. The predicted stage valuation $D_{p,i}(E_0)$ includes the gain on the erased boxes. The jet estimate is

$$
D_{p,i}(E_0)\ge \gamma_p/m-C_p(E_0)
+v_p|\Phi_a\cap E_0|a/x_1-faL^2/(mp). \tag{9.13}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument; the source refers the charged-frame and coefficient deductions to Appendix A.

Here $v_p$ is the uniformizer valuation defined above. The two positive parts record respectively the unpaired long columns and the unpaired boxes of the other columns. The second one is compared with $k(\kappa(\tau)/p^e-\kappa(\tau'))_+$ using

$$
k\kappa(\tau)\le b_\tau\le k\kappa(\tau)+x^{60},\qquad
c_\tau\le\kappa(\tau)+x^{60}.
$$
The positive part is 1-Lipschitz. Only exponents below $\lceil\log_p\lceil x_1\rceil\rceil$ can make a positive contribution to the desired weight sum. The comparison costs at most $2u$ per place for $u=a/(mp)$, after allowing the long-long collisions at face value $a/p^e$. When the partner is also long, subtracting its length can indeed exhaust the positive part. Erasing a long column instead leaves a surplus $v_p a/x_1$ per erased long place. Comparing the resulting partner sum to the predicted divisibility costs at most another $2fu$. The factorial digit loss is at most $fn'^3(1+\log_p\max(B,1))\le fu$, where $B$ counts the boxes below height $n'$. Thus the total error is at most $5fu\le faL^2/(mp)$.

For clarity, the analytic input to this count is the normal form for the local vacuum series after rescaling its variables by a scalar $\varpi$ of valuation $1/(p^2-1)$ at an inert prime and $1/(2p-2)$ at $p=d$. Its integral factor multiplies an exponential of Frobenius powers of pairings between partner variables. Explicitly, with $\Gamma_e=\sum_{\tau,h}z_{\tau h}^{p^e}z_{u(-p^e)\tau,h}$, it takes the form

$$
F(\varpi z)=W(z)\exp\left(\frac{\varpi^{p+1}}{p}
\sum_{e,j} a_{ej}\Gamma_e^{p^j}\right),
$$
where $W$ and $a_{ej}$ are integral. The exponents are odd in the inert case and include zero in the ramified case. Resolution of the vacuum series gives a product of CM theta factors times an integral series. The normal form for these factors persists under the integral rescaling by the period factor. For a derivative of degree $B$, perform the charged change of directions in each matrix column: on any partner pair touching an erased height-one column, at least one of its two row charges must be positive. This makes the relevant couplings divisible by the local prime in degrees through $B$. The rescaled series then has integral coefficients in degree $B$. Undoing the chain rule costs the sum of the charges of the entries in the filling. In the derivative expansion, coupling one variable at $\tau'$ consumes $p^e$ powers at $\tau$. The minor products enforce the row and column constraints above. The charged-monomial estimate subtracts the allowable paired powers and uses $\operatorname{ord}_p(t!)=(t-s_p(t))/(p-1)$ for the remaining factorials, with $s_p(t)$ the base-$p$ digit sum. This is where the logarithmic term enters. Appendix A proves the charged-frame and coefficient deductions, starting with the one-curve Frobenius series, its integral period rescaling and the moved-vacuum factorization. At $p=d$ the zero-step partner term subtracts a correction; its contribution at each place is at most $\tfrac12(3a/(dm))\le2a/(dm)$ and is included in the second $2fu$ allowance above. Equation (9.13) uses their version for the moved vacuum with the specified columns erased.
