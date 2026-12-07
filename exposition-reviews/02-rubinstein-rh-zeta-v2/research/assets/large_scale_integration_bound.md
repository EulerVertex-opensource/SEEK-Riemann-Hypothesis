---
type: lemma
title: "Integration at the large scale (Step 5 of III.2)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.2, Step 5, (III.29), p. 68"
depends_on: [psi_zero_bound_in_zero_free_region]
tags: [part-iii, estimate-c]
---

# Integration at the large scale (Step 5 of III.2)

Let $A>0$, $c'>0$. For large $x$, if $y\ge\frac13\exp(x^{\varepsilon/3})$, $1\le\lambda\le Ax^{\varepsilon/5}(\log x)^2$, and (III.28) holds for $u\ge y$, then $y\int_y^\infty|\psi_0(u,\chi)|u^{-2}du\le y\exp(-c'x^{\varepsilon/8})$.

## Proof

Transcribed from the source:

*Proof.* Substitute $u=e^v$. The integral is at most $C_4\int_V^\infty(v+\lambda)^2\exp(-c_2v/(\lambda+\sqrt v))\,dv$ with $V=\log y\ge\frac12x^{\varepsilon/3}$. For $v\ge\frac12x^{\varepsilon/3}$ and large $x$ we have $\lambda\le v^{61/100}$, because $v^{61/100}\ge2^{-1}x^{\varepsilon/5}x^{\varepsilon/300}$ and $2A(\log x)^2\le x^{\varepsilon/300}$. Also $\sqrt v\le v^{61/100}$ and $\lambda\le v$. Hence the exponent is at least $\frac{c_2}2v^{39/100}$, and $(v+\lambda)^2\le4v^2$. Now $v^{39/100}\ge\frac12x^{13\varepsilon/100}$, so
$$
\exp\big(-\tfrac{c_2}2v^{39/100}\big)\le\exp\big(-\tfrac{c_2}8x^{13\varepsilon/100}\big)\exp\big(-\tfrac{c_2}4v^{39/100}\big), \tag{III.29}
$$
 and $\int_0^\infty v^2\exp(-\frac{c_2}4v^{39/100})dv$ is a finite constant. So the integral is at most a constant times $\exp(-\frac{c_2}8x^{13\varepsilon/100})$. Since $\frac{13}{100}>\frac18$, this is at most $\exp(-c'x^{\varepsilon/8})$ for large $x$. 
