---
type: theorem
title: "A potentially crystalline representation is crystalline iff inertia acts trivially on $D_{\\mathrm{pcris}}$"
status: draft
source:
  kind: paper
  paper_id: fontaine_ladic_potentiellement_semistables
  location: "Remarque 2.3.3 (b)-(c), p. 337 (PDF p. 18); with Théorème 2.3.2, p. 336 (PDF p. 17), n° 2.1.1, p. 331 (PDF p. 12) ('bonne réduction' = cristalline), Lemme 1.2.3, p. 325 (PDF p. 6), n° 1.3.5 p. 329 (PDF p. 10), n° 1.3.7 p. 330 (PDF p. 11) and n° 2.3.7 p. 339 (PDF p. 20) (Weil–Deligne)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$, let $`G_K=\mathrm{Gal}(\overline K/K)`$ with inertia subgroup $`I_K`$, let $`K_0`$ be the maximal unramified subextension of $`K/\mathbb Q_p`$, and let $`K_0^{\mathrm{ur}}`$ be the maximal unramified extension of $`\mathbb Q_p`$ in $`\overline K`$. Let $`V`$ be a finite-dimensional continuous $`\mathbb Q_p`$-representation of $`G_K`$ that is potentially crystalline, that is $`V|_{G_L}`$ is crystalline for some finite extension $`L`$ of $`K`$. Let $`B_{\mathrm{cris}}`$ be Fontaine's crystalline period ring. Put
```math
D_{\mathrm{pcris}}(V)=\bigcup_{L}\,(B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)^{G_L},
```
the union over finite extensions $`L`$ of $`K`$ in $`\overline K`$. It is a $`K_0^{\mathrm{ur}}`$-vector space of dimension $`\dim_{\mathbb Q_p}V`$, with a Frobenius $`\varphi`$ and a semilinear action of $`G_K`$ commuting with $`\varphi`$ whose stabilizers are open; $`I_K`$ acts $`K_0^{\mathrm{ur}}`$-linearly. Then $`V`$ is crystalline if and only if $`I_K`$ acts trivially on $`D_{\mathrm{pcris}}(V)`$. In that case $`D_{\mathrm{cris}}(V)=D_{\mathrm{pcris}}(V)^{G_K}`$ and $`D_{\mathrm{pcris}}(V)=K_0^{\mathrm{ur}}\otimes_{K_0}D_{\mathrm{cris}}(V)`$. Equivalently, $`V`$ is crystalline if and only if the Weil–Deligne representation attached to $`V`$ is unramified.
