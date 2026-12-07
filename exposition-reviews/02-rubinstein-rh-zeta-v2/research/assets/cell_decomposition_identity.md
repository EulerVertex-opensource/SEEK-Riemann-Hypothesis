---
type: proposition
title: "Cell-by-cell subtraction of the main term"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §5.1, (II.20)–(II.24), pp. 38–39"
uses_definitions: [weighted_prime_sum_and_main_term, prime_power_table, twisted_prime_sum_g_chi]
depends_on: [coefficient_vanishes_at_two_and_q]
tags: [part-ii, table, analytic]
---

# Cell-by-cell subtraction of the main term

Fix $t$. For a cell $i$ let $S_i(y)=\sum_{r\in i}c(r)(y/r-1)_+$, $\Psi_i(z)=\sum_{r\in i,\,r\le z}c(r)$, $\mu=1/(2n)$, $C_i=\int_1^\infty(\Psi_i(z)-\mu z)\,dz/z^2$ and

$$
R_i(y)=-y\int_y^\infty(\Psi_i(z)-\mu z)\frac{dz}{z^2},\qquad\text{so}\qquad S_i(y)=\mu y\log y+C_iy+R_i(y).
$$

Then $P_{u,t,j}=\sum_iw_iS_i(a/w_i)$, $\sum_iC_i=-1-\gamma+c_{\chi_d}$, and

$$
P_{u,t,j}-M_{u,t,j}=\sum_i w_iR_i(a/w_i).
$$

For fixed moduli $R_i(y)=o(y)$.

## Proof

Transcribed from the source (the passage that gives the argument):

Keep $t$ fixed; the quantities $S_i$, $\Psi_i$, $C_i$, $R_i$ below depend on $t$, through the column $t[r]$. Let $\sum_{r\in i}$ denote a sum over prime powers assigned to cell $i$ by section 4. The smoothed sum in that cell and its unsmoothed counting function are
$$
S_i(y)=\sum_{r\in i}c(r)(y/r-1)_+,\qquad
\Psi_i(z)=\sum_{\substack{r\in i\\r\le z}}c(r). \tag{II.20}
$$
 For $y\ge1$, integrating each step of $\Psi_i$ proves the first identity below. The second follows term by term from (II.14).
 $$
 S_i(y)/y=\int_1^y\Psi_i(z)\frac{dz}{z^2},\qquad
 P_{u,t,j}=\sum_i w_iS_i(a/w_i). \tag{II.21}
 $$
  For fixed moduli, among primes not dividing $2qd$ the fraction contributing to a given cell is $1/(4n)$. One half are nonsquares modulo $d$, one half have the specified sign modulo $q$, and $1/n$ have the specified pair modulo $N$. The Chinese remainder theorem makes these conditions independent among the invertible residue classes. The prime number theorem in progressions gives their density among primes. The coefficient $2\log p$ doubles this density in $\Psi_i$. Thus $\Psi_i(z)$ has main term $\mu z$, where $\mu=1/(2n)$.

The fixed-modulus prime number theorem gives an error $O_A(z/(\log z)^A)$ as $z\to\infty$ for each fixed $A>0$. Higher prime powers and the one exceptional prime fit within this bound. The constants may depend on the moduli.

Set $C_i=\int_1^\infty(\Psi_i(z)-\mu z)\,dz/z^2$, which converges by that estimate. Subtract the integral from $y$ to infinity to obtain the exact formula
$$
S_i(y)=\mu y\log y+C_i y+R_i(y),\qquad
R_i(y)=-y\int_y^\infty(\Psi_i(z)-\mu z)\frac{dz}{z^2}. \tag{II.22}
$$
 In particular $R_i(y)=o(y)$ for fixed moduli, meaning $R_i(y)/y\to0$. The uniform estimate needed when the moduli vary with $x$ comes later.

What is $\sum_i C_i$? Write $S_1(y)$ for the ordinary smoothed von Mangoldt sum and $S_\chi(y)$ for the same sum with coefficient $\chi(r)$. Then
$$
\sum_i S_i(y)= S_1(y)-S_{\chi_d}(y). \tag{II.23}
$$
 This identity includes powers of $d$, and both sides vanish termwise at $p=2,q$. For a nonprincipal character, partial summation and the convergent series for $-L'(1,\chi)/L(1,\chi)$ give $S_\chi(y)/y\to-c_\chi$. For the ordinary sum, the constant in $\sum_{r\le y}\Lambda(r)/r-\log y$ is $-\gamma$, by the Laurent expansion of $-\zeta'/\zeta$ at $1$ and partial summation. Subtracting $y^{-1}\sum_{r\le y}\Lambda(r)\to1$ gives the linear coefficient $-1-\gamma$. Comparison with (II.22) yields
 $$
 \sum_i C_i=-1-\gamma+c_{\chi_d},\qquad
 P_{u,t,j}-M_{u,t,j}=\sum_i w_iR_i(a/w_i). \tag{II.24}
 $$
  For the last equality expand $\mu a\sum_i\log(a/w_i)=a\log a-a\langle\log w\rangle$ and insert the sum of the constants.
