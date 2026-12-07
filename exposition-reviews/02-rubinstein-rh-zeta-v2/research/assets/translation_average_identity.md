---
type: lemma
title: "Averaging over translates isolates S_{q,d}"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §5.3, (II.28)–(II.30), p. 40"
uses_definitions: [weighted_prime_sum_and_main_term, residue_sum_r_qd, prime_power_table]
depends_on: [cell_decomposition_identity, coefficient_vanishes_at_two_and_q]
tags: [part-ii, table]
---

# Averaging over translates isolates S_{q,d}

Fix $t,j$ and replace each distinguished weight by $b$. For each admissible prime power $r$,

$$
\frac1n\sum_{u\in H}\mathbf1_{\{v(r)=1,\ t[r]\in uT_2\}}=\frac{\delta}{2}(1+\chi_q(r)),
$$

hence, with $a=a_t$,

$$
\frac1n\sum_u\sum_{i\ {\rm distinguished\ at}\ u} bS_i(a/b)=\frac{\delta b}{2}S_{q,d}(a/b),\qquad
\frac1n\sum_u\sum_{i\ {\rm distinguished\ at}\ u} bR_i(a/b)=\frac{\delta b}{2}R_{q,d}(a/b).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

Fix $t,j$. First replace each distinguished weight by $b$. For a given column $s$, the equation $s=uz$, $z\in T_2$, gives exactly $|T_2|$ choices $u=sz^{-1}$. Thus for each admissible prime power $r$
$$
\frac1n\sum_{u\in H}\mathbf1_{\{v(r)=1,\ t[r]\in uT_2\}}
=\delta\,\mathbf1_{\{\chi_q(r)=1\}}
=\frac{\delta}{2}(1+\chi_q(r)). \tag{II.28}
$$
 Here $\mathbf1$ equals one when its condition holds and zero otherwise. Multiplication by $1-\chi_d(r)$ gives the right contribution at the three special primes as well, with zero understood at the two omitted primes. Hence, with $a=a_t$,
   $$
   \frac1n\sum_u\sum_{i\ {\rm distinguished\ at}\ u} b S_i(a/b)
   =\frac{\delta b}{2}S_{q,d}(a/b). \tag{II.29}
   $$
    This is an identity for every common argument $y=a/b$. The map sending a sum with expansion $\alpha y\log y+\beta y+o(y)$ to its remainder after subtracting those two terms is linear. The coefficients are unique by taking limits. Applying it to (II.29) gives
           $$
           \frac1n\sum_u\sum_{i\ {\rm distinguished\ at}\ u} b R_i(a/b)
           =\frac{\delta b}{2}R_{q,d}(a/b). \tag{II.30}
           $$
            In particular, with $\eta=\chi_q\chi_d$, the right side involves $G+G_{\chi_q}-G_{\chi_d}-G_\eta$. The plus sign on $G$ comes from expanding $(1+\chi_q)(1-\chi_d)$.

In the example each of the four row-$1$ cells is distinguished once. From the $S_i(1000)$ column we get
$$
\tfrac{10}{4}(352.749714+256.298804+404.588288+542.737992)
\simeq3890.936997 . \tag{II.31}
$$
 Direct summation with the two quadratic signs gives the same value $(10/8)S_{11,1319}(1000)$. For (II.30), the four remainders give $-2.703354\ldots$ to six decimals, or $(10/8)R_{11,1319}(1000)$. There is a separate check using the three $L$-values:
       $$
       \begin{array}{c|rrrr|r}
       y&G&G_{\chi_{11}}&G_{\chi_{1319}}&G_{\chi_{11}\chi_{1319}}&R_{11,1319}\\ \hline
       1000&1.531&-2.299&-8.297&9.692&-2.163\\
       1000000&11.040&-266.971&912.895&-618.737&-550.088
       \end{array} \tag{II.32}
       $$
        To six decimals the three constants are $c_{\chi_{11}}=-0.084218$, $c_{\chi_{1319}}=-1.520228$, and $c_\eta=-0.779618$. They can be computed by grouping the Dirichlet series into residue classes and differentiating its Laurent expansion at $1$. The mean excess in section 5.2 is $-2.554507$ to six decimals. Its distinguished part accounts for $-2.703354$ and the other cells for $0.148847$, rounded separately. The latter need an estimate in the asymptotic proof. \[3, 6\]
