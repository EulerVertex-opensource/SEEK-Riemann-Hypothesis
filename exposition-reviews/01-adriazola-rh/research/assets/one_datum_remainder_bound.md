---
type: proposition
title: "One-datum bound for the smoothed remainder"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Corollary 2.2, p. 5"
depends_on: [two_cutoff_identity]
uses_definitions: [admissible_datum, determinant_bound_d, smoothed_prime_remainder]
tags: [part1_analytic]
---
For each [admissible datum](../definitions/admissible_datum.md) $D$ satisfying the pointwise estimate (D), one has

$$
R_{d,q_0}(x)\le\frac{\varphi(q_0)L^6}{m}
+|R_{d,q_0}(x_1)|+L|R_{d,1}(x_1)|. \tag{2.7}
$$
## Proof

Solve (2.6) for $R_{d,q_0}(x)$ to obtain
$\mathcal T_D/(aB)+R_{d,q_0}(x_1)-(A/B)R_{d,1}(x_1)$. Since $aB>0$, (D) bounds the first term from above by $(A/B)\varphi(q_0)L^5/m$. Use $A/B\le L$ and take absolute values of the two secondary-cutoff errors.
