---
type: definition
title: "The module $D_{\\mathrm{pcris}}$ of potentially crystalline periods"
status: draft
source:
  kind: paper
  paper_id: fontaine_ladic_potentiellement_semistables
  location: "Remarque 2.3.3, p. 337 (PDF p. 18) (definition of D̂_pbr); n° 2.3 and Théorème 2.3.2, pp. 335-336 (PDF pp. 16-17) (𝓗, D̂_pst, dimension bound); Lemme 1.2.3 and Remarque 1.2.4, pp. 325-326 (PDF pp. 6-7) (Déco, descent from P_0 to K_0^nr); n° 1.1.1, p. 322 (PDF p. 3) (P_0)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ inside an algebraic closure $`\overline K`$, let $`G_K=\mathrm{Gal}(\overline K/K)`$, and let $`B_{\mathrm{cris}}`$ be Fontaine's crystalline period ring with its continuous action of $`G_K`$. For a $`p`$-adic representation $`V`$ of $`G_K`$ (a finite-dimensional $`\mathbb Q_p`$-vector space with continuous linear $`G_K`$-action), let $`G_K`$ act diagonally on $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$, $`g(b\otimes v)=g(b)\otimes g(v)`$, and put

```math
D_{\mathrm{pcris}}(V)=\bigcup_{L}\,(B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)^{G_L}=\varinjlim_L\,(B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)^{G_L},
```

the union over the finite extensions $`L`$ of $`K`$ in $`\overline K`$, where $`G_L=\mathrm{Gal}(\overline K/L)`$. Since the open subgroups of $`G_K`$ are exactly the $`G_L`$, $`D_{\mathrm{pcris}}(V)`$ is the set of $`x\in B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ whose stabilizer in $`G_K`$ is open, equivalently that are fixed by every element of some neighborhood of $`1`$ in $`G_K`$. It is a vector space over the maximal unramified extension $`\mathbb Q_p^{\mathrm{ur}}=\bigcup_LL_0`$ of $`\mathbb Q_p`$ in $`\overline K`$, where $`L_0`$ is the maximal unramified subextension of $`L/\mathbb Q_p`$, of dimension at most $`\dim_{\mathbb Q_p}V`$, and it is stable under the Frobenius of $`B_{\mathrm{cris}}`$ and under the action of $`G_K`$.
