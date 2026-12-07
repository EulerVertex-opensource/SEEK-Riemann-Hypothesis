---
type: proposition
title: "Divisibility of Schur derivatives"
status: draft
source:
  kind: "original"
  location: "sections/derivatives.tex, lines 442-604 (running text of the manuscript)"
depends_on: ["coupling_of_the_places"]
uses_definitions: ["def_definite_weights"]
tags: ["grh-manuscript", "sec-derivatives"]
---

The assertions established in this passage of the running text (`sections/derivatives.tex, lines 442-604 (running text of the manuscript)`, under the heading “Divisibility of Schur derivatives”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Fix a list of Frobenius exponents \(J\) as in
Lemma~\ref{lem:coupling}. At \(v\in\Phi\) let \(\kappa_{v,h}\)
be the number of columns of height \(h<n'\) in a Young diagram,
and let \(B=\sum_{v,h} h\kappa_{v,h}\) be its total number of
boxes, summed over \(v\). For a set of places \(V_0\) define
\[
t_v=\mathbf 1_{v\notin V_0}\kappa_{v,1},\qquad
r_v=\sum_{h\ge2}\kappa_{v,h},\qquad
B_v=\sum_{h\ge2}h\kappa_{v,h}.
\]
The set \(V_0\) marks the height-one columns for which
divisibility will be supplied by a scalar on the indicated rows.
The cost of cancelling all other pairings is
\begin{equation}\label{eq:coupling-cost}
C=\sum_{\substack{j\in J,\ v\in\Phi\\v'=[-p^j]v}}
\left\{\min\left(\frac{t_v}{p^j},r_{v'}+t_{v'}\right)
+\frac{r_v}{p^j}
+\min\left(\frac{B_v}{p^j},B_{v'}\right)\right\}.
\end{equation}

For \(B\ge1\), the derivatives of the entries of the
Schur matrix in this target row have valuation at least
\begin{equation}\label{eq:schur-derivative-val}
\left(\frac{1}{p-1}-\rho_p\right)B
-\nu C - f(n')^3(1+\lfloor\log_p B\rfloor)-m_T .
\end{equation}
Here the diagrams have height at most \(n\) in the source,
with height \(n\) included as a determinant factor.

## Proof

*Transcribed verbatim: sections/derivatives.tex, lines 442-604 (running text of the manuscript).*

\subsection{Divisibility of Schur derivatives}

Fix a list of Frobenius exponents \(J\) as in
Lemma~\ref{lem:coupling}. At \(v\in\Phi\) let \(\kappa_{v,h}\)
be the number of columns of height \(h<n'\) in a Young diagram,
and let \(B=\sum_{v,h} h\kappa_{v,h}\) be its total number of
boxes, summed over \(v\). For a set of places \(V_0\) define
\[
t_v=\mathbf 1_{v\notin V_0}\kappa_{v,1},\qquad
r_v=\sum_{h\ge2}\kappa_{v,h},\qquad
B_v=\sum_{h\ge2}h\kappa_{v,h}.
\]
The set \(V_0\) marks the height-one columns for which
divisibility will be supplied by a scalar on the indicated rows.
The cost of cancelling all other pairings is
\begin{equation}\label{eq:coupling-cost}
C=\sum_{\substack{j\in J,\ v\in\Phi\\v'=[-p^j]v}}
\left\{\min\left(\frac{t_v}{p^j},r_{v'}+t_{v'}\right)
+\frac{r_v}{p^j}
+\min\left(\frac{B_v}{p^j},B_{v'}\right)\right\}.
\end{equation}

To see this, let \(Y_{v,a,i}\in R\) be arbitrary, with
\(a\) a row index and \(0\le i<n'\). At each \(v,h\), we
may replace the length-\(h\) column of coordinates
\((Y_{v,a,i})_{i<h}\) by its product with a single
\(h\times h\) matrix \(M_{v,h}\) over \(R\). Write \(m_a\)
for a coordinate of this product and \(m'_a\) for a
coordinate at \(v',h'\). We impose
\(\sum_a m_a^{p^j}m'_a=0\bmod\pi\) except when \(h=1\)
and either \(v\in V_0\) or \(h'=1,\ v'\in V_0\).

An \(R\)-linear functional on the allowed rows of a matrix
can be made divisible by \(c\in R\setminus\{0\}\) at a
determinant cost \(v_p(c)\). Indeed, after any previously
imposed conditions the vector of its values on the chosen
rows has entries in \(R\). A unimodular row operation
concentrates all its values in one entry, by choosing a
nonzero entry of least valuation and eliminating the
others. Multiply that row by \(c\). If the vector is zero
the restriction is vacuous. The resulting rows remain
\(R\)-linear combinations of the previous ones.

For one pair \(v,v'\) and exponent \(j\), write
\(P=p^j\) and choose \(\pi_j^P=\pi\).
There are three restrictions.
\begin{enumerate}
\item For height one at \(v\) with \(v\notin V_0\), we may
multiply the source coordinate by \(\pi_j\).
Alternatively, at every height at \(v'\) other than
height one in \(V_0\), require the linear functional with
coefficients \(Y_{v,a,0}^P\) to take values in \(\pi R\)
on the transformed coordinates. The costs, counted over
the determinant factors for all columns, are respectively
\(\nu t_v/P\) and \(\nu(r_{v'}+t_{v'})\). Choose the smaller.
\item For height at least two at \(v\) paired with height
one at \(v'\), use the functional whose coefficients
are \(P\)-th roots of \(Y_{v',a,0}\). Impose divisibility
by \(\pi_j\) at each height \(h\ge2\) at \(v\).
Its \(P\)-th power modulo \(\pi\) gives the desired pairing
with the original coordinate at \(v'\). Any change of the
height-one coordinate at \(v'\) is a scalar, so this
also kills the pairing with the changed coordinate.
The cost is at most \(\nu r_v/P\).
\item For heights at least two at both places, multiply
every coordinate on the cheaper side, by \(\pi_j\) on
the source or by \(\pi\) on the target. The cost is
\(\nu\min(B_v/P,B_{v'})\).
\end{enumerate}
These computations use Frobenius in \(R/(\pi)\), which
has characteristic \(p\). Every constraint survives
further integral row operations. They can thus be
imposed for all the pairs with
\begin{equation}\label{eq:tilt-determinant}
\sum_{v,h}\kappa_{v,h}\,v_p(\det M_{v,h})\le\nu C .
\end{equation}

Now let \(\Theta\) be a series in matrix variables
\(z_{v,b,a}\), with \(1\le b\le n'\) and \(1\le a\le n\).
Suppose \(\Theta(\varpi_p Z)\) is integral through degree
\(B\) for substitutions satisfying \eqref{eq:null-couplings}
for \(j\in J\), where \(v_p(\varpi_p)=\rho_p\). This is
the conclusion of Lemma~\ref{lem:coupling} for the rescaled
theta product. Choose a product of minors \(F_T\) at the
target, indexed by a tableau \(T\). Each column of height
\(h\) uses its listed \(h\) rows and the first \(h\)
auxiliary columns. For each target row \(b\) and height \(h\)
assign a nonnegative integer \(g_{v,h,b}\).
Require a positive charge at one end of every exempt
pair of heights, with the same row index \(b\) at \(v,v'\).
Let \(m_T\) be the sum of the charges over the boxes of \(T\).

For \(B\ge1\), the derivatives of the entries of the
Schur matrix in this target row have valuation at least
\begin{equation}\label{eq:schur-derivative-val}
\left(\frac{1}{p-1}-\rho_p\right)B
-\nu C - f(n')^3(1+\lfloor\log_p B\rfloor)-m_T .
\end{equation}
Here the diagrams have height at most \(n\) in the source,
with height \(n\) included as a determinant factor.

For the calculation, fix \(Y\) and use variables \(X_{v,b,h,i}\)
for \(i<h<n'\). Set
\[
Z_{v,b,a}
=\sum_{h,\,i<h}X_{v,b,h,i}\,
p^{g_{v,h,b}}(M_{v,h}Y_{v,a,\bullet})_i .
\]
The sum of \(Z_{v,b,a}^{p^j} Z_{v',b,a}\) over \(v,b,a\)
is zero modulo \(\pi\). Each coefficient is either a
cancelled pairing or is divisible by \(p\) by the charge
condition. Thus the substituted series
\(\Theta(\varpi_p Z)\) is integral to the required degree.
On the \(X\)'s take the product of minors in \(T\), with
the \(h\)-th family of variables used for columns of
height \(h\), and apply its differential operator.
For a monomial of degree \(B\) the jet multiplies its
series coefficient by \(\prod_u d_u!\), where
\(\sum_u d_u=B\). The number of variables is at most
\(f(n')^3\), and the digit-sum formula for \(v_p(d_u!)\)
gives
\[
\sum_u v_p(d_u!)\ge
\frac{B}{p-1}-f(n')^3(1+\lfloor\log_p B\rfloor).
\]
Expansion of the determinants uses integral coefficients,
so the same lower bound holds for the differential
operator of the product of minors.

By the chain rule this jet is the jet of \(F_T(zY)\)
against \(\Theta\) times
\[
\varpi_p^B p^{m_T}
\prod_{v,h}(\det M_{v,h})^{\kappa_{v,h}} .
\]
Indeed for each column the change among its first \(h\)
coordinates is \(M_{v,h}\), and each chosen row contributes
one \(p^{g_{v,h,b}}\). This identity holds even if several
columns use the same auxiliary variables, since constant
coefficient differential operators commute. Division by
the displayed factor and \eqref{eq:tilt-determinant} prove
the bound for the jet of \(F_T(zY)\) for every integral \(Y\).

The coefficients of a polynomial in \(Y\) satisfy the
same valuation bound if all of its evaluations on \(R\)
do. Otherwise, divide by a coefficient of least
valuation, and the nonzero reduction is nonvanishing
at some point over the infinite residue field.
In the expansion of \(F_T(zY)\) in standard tableau
polynomials in \(Y\), the coefficients are the indicated
entries of the Schur matrix in \(z\). Passing from
monomial coefficients to them costs no valuation.
For the term order taking the diagonal of every minor,
the standard tableau products have distinct leading
monomials of coefficient one. Their row entries are
weakly increasing along each row of the tableau, so
the multiplicities in each auxiliary column of a
leading monomial recover that row. Successive
subtraction of leading terms then gives the claim for
the coefficients of the individual Schur derivatives.
