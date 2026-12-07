---
type: example
title: "Worked example: the table for q = 11, d = 1319, N = 16"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §I.5 (I.27), p. 16; Part II, §4.1–§5.3, (II.12), (II.15), (II.17), (II.25), (II.26), (II.31), (II.32), pp. 35–40"
uses_definitions: [prime_power_table, weighted_prime_sum_and_main_term, residue_sum_r_qd]
tags: [part-ii, example, numerical]
---

# Worked example: the table for q = 11, d = 1319, N = 16

Take $q=11$, $d=1319$, $N=16$ ($n=4$, $H=\{[1],[3],[5],[7]\}$), $t=[1]$; these satisfy $q\equiv3\bmod8$, $d\equiv7\bmod16$, $q\mid d+1=1320$. Primes up to $61$ with nonzero coefficient fall in the cells

$$
\begin{array}{c|cccc}
v\backslash s &[1]&[3]&[5]&[7]\\ \hline
0&17&13,29,61& - &41\\
1&47& - &37,59&23
\end{array}
$$

With $x=1000$, $b=10$, $a=10^4$, weight $10$ at the distinguished cell and $0.05$ elsewhere (one table, $T=T_2=\{[1]\}$, $\delta=1/4$), summing prime powers up to $200000$:

| $u$ | $P_{u,t,1}$ | $M_{u,t,1}$ | $P-M$ |
|---|---:|---:|---:|
| $[1]$ | $84701.0317$ | $84463.3942$ | $237.6375$ |
| $[3]$ | $84163.1372$ | $84463.3942$ | $-300.2570$ |
| $[5]$ | $84286.6628$ | $84463.3942$ | $-176.7314$ |
| $[7]$ | $84692.5272$ | $84463.3942$ | $229.1329$ |

The mean excess is $-2.554507$, split as $-2.703354=(10/8)R_{11,1319}(1000)$ from the distinguished cells and $0.148847$ from the others. The eight constants $C_i$ sum to $-3.097443552\ldots=-1-\gamma+c_{\chi_{1319}}$. Also $G(1000)=1.531$, $G_{\chi_{11}}(1000)=-2.299$, $G_{\chi_{1319}}(1000)=-8.297$, $G_{\chi_{11}\chi_{1319}}(1000)=9.692$, $R_{11,1319}(1000)=-2.163$; and $c_{\chi_{11}}=-0.084218$, $c_{\chi_{1319}}=-1.520228$, $c_\eta=-0.779618$.

The source stresses that these parameters do not satisfy the conditions under which (M) is asserted; the example only illustrates the identities, which hold for any positive weights. The values were computed by the source's scripts and are not proved.
