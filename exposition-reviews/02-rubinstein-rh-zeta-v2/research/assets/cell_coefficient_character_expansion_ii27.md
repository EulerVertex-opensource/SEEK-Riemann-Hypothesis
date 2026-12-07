---
type: example
title: "The finite character expansion of a cell coefficient (q = 11, d = 1319)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §5.2, (II.27), p. 39"
depends_on: [example_table_q11_d1319]
uses_definitions: [weighted_prime_sum_and_main_term]
tags: [part-ii, example]
---

# The finite character expansion of a cell coefficient (q = 11, d = 1319)

For the table of §5.2 ($q=11$, $d=1319$, $N=16$), let $\xi$ be the character of the pairs modulo $16$ with $\xi([3])=\sqrt{-1}$. For a cell $i=(v,s)$ put $\beta=2v-1$. As a function of a prime power, the coefficient of cell $i$ divided by $\Lambda$ has the finite character expansion
$$
\frac18\sum_{j,l=0}^1\sum_{k=0}^3\beta^j(-1)^l\overline{\xi(s)^k}\,(\chi_{11}^j\chi_{1319}^l\xi^k)_{\rm prim}
$$
(II.27), where the subscript uses the character of smallest modulus inducing the product on units, so a factor with exponent zero is the constant one even at its own prime. Hence: on units the coefficient is $2$ in the prescribed cell (the two sign sums are each $2$ when the signs agree and zero otherwise; the four powers of $\xi$ sum to $4$ precisely in column $s$); at $1319$ the terms with $l=1$ vanish, giving coefficient $1$ in the prescribed cell; at $2$ and $11$ the $\chi_{1319}$ factor sums to zero. Substituting the linear coefficient $-c_\chi$ for each nontrivial character and $-1-\gamma$ for the trivial one gives the displayed $C_i$. For general $t,n$ use the column $t^{-1}s$, the $n$ characters of $H$, and coefficient $1/(2n)$.

## Proof

Transcribed from the source (the passage that gives the argument):

For $q=11,d=1319,n=4,t=[1]$, every cell has $\mu=1/8$. The constants and sums below allow (II.21)--(II.24) to be checked on the individual cells. Here $y_0=1000$ and $y_1=200000$.
$$
\begin{array}{cc|r|rr|rr}
v&s&C_i&S_i(y_0)&S_i(y_1)&R_i(y_0)&R_i(y_1)\\ \hline
0&[1]&-.260399&622.935&253248.083&19.864&176.026\\
0&[3]& .185272&1005.562&341839.067&-43.179&-367.240\\
0&[5]&-.769229&158.362&150230.420&64.122&-1075.524\\
0&[7]&-.356666&476.905&234628.730&-29.898&810.184\\
1&[1]&-.538998&352.750&198411.282&28.278&1059.057\\
1&[3]&-.574173&256.299&189878.990&-32.998&-438.252\\
1&[5]&-.443019&404.588&217066.374&-15.862&518.334\\
1&[7]&-.340232&542.738&236579.027&19.500&-526.431
\end{array} \tag{II.25}
$$
 Summing the eight constants before rounding gives $-3.097443552\ldots=-1-\gamma+c_{\chi_{1319}}$. For $u=[1]$ multiply the $(1,[1])$ entry at $y_0$ by $10$, and each of the other seven entries at $y_1$ by $0.05$. Doing this in the $S$ columns, with the entries before rounding, gives $84701.0317$. Doing it in the $R$ columns gives $237.6375$. The same operations at the four translates give
 $$
 \begin{array}{c|rrr}
 u&P_{u,t,1}&M_{u,t,1}&P_{u,t,1}-M_{u,t,1}\\ \hline
 {[1]}&84701.0317&84463.3942&237.6375\\
 {[3]}&84163.1372&84463.3942&-300.2570\\
 {[5]}&84286.6628&84463.3942&-176.7314\\
 {[7]}&84692.5272&84463.3942&229.1329
 \end{array} \tag{II.26}
 $$
  **How to compute $C_i$ without fitting data.** For this table let $\xi$ be the character of the pairs modulo $16$ with $\xi([3])=\sqrt{-1}$. For $i=(v,s)$ put $\beta=2v-1$. As a function of a prime power, the coefficient of cell $i$ divided by $\Lambda$ has the following finite character expansion:
 $$
 \frac18\sum_{j,l=0}^1\sum_{k=0}^3
 \beta^j(-1)^l\overline{\xi(s)^k}\,(\chi_{11}^j\chi_{1319}^l\xi^k)_{\rm prim}. \tag{II.27}
 $$
  The subscript uses the character of smallest modulus inducing the product on units, so a factor with exponent zero is the constant one even at its own prime. For units, the two sign sums are each $2$ when the signs agree and zero otherwise. The four powers of $\xi$ sum to $4$ precisely in column $s$. This gives coefficient $2$. At $1319$, terms with $l=1$ vanish, giving coefficient $1$ in the prescribed cell. At $2$ and $11$ the $\chi_{1319}$ factor sums to zero. Substituting the linear coefficient $-c_\chi$ for each nontrivial character and $-1-\gamma$ for the trivial one gives the displayed $C_i$. For general $t,n$ use the column $t^{-1}s$, the $n$ characters of $H$, and coefficient $1/(2n)$. \[3\]
