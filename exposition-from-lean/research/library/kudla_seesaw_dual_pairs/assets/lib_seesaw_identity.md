---
type: theorem
title: "Seesaw identity for theta lifts"
status: draft
source:
  kind: paper
  paper_id: kudla_seesaw_dual_pairs
  location: "to be located when the source is imported"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k`$ be a number field and $`W`$ a symplectic space over $`k`$. Let $`(G,G')`$ and $`(H,H')`$ be dual reductive pairs in $`\mathrm{Sp}(W)`$ forming a seesaw, that is, $`H\subseteq G`$ and $`G'\subseteq H'`$, and assume the metaplectic cover splits over the adelic points of the four groups (as it does for unitary dual pairs once splitting characters are fixed). For a Schwartz function $`\varphi`$ in the space of the global Weil representation $`\omega`$, let $`\theta_\varphi(x)=\sum_{\xi}(\omega(x)\varphi)(\xi)`$ be the theta kernel on the relevant adelic groups, where the sum runs over the rational points of the Lagrangian used in the Schrödinger model. For automorphic forms $`f`$ on $`H(\mathbb A)`$ and $`f'`$ on $`G'(\mathbb A)`$ define the theta lifts

```math
\theta_\varphi(f)(h')=\int_{[H]}\theta_\varphi(h,h')f(h)\,dh,\qquad \theta_\varphi(f')(g)=\int_{[G']}\theta_\varphi(g,g')f'(g')\,dg',
```

on $`H'(\mathbb A)`$ and $`G(\mathbb A)`$ respectively, where $`[H]=H(k)\backslash H(\mathbb A)`$ and similarly for $`G'`$, with quotients of Haar measures by counting measures. If

```math
\int_{[H]\times[G']}|\theta_\varphi(h,g')\,f(h)\,f'(g')|\,dh\,dg'<\infty,
```

then

```math
\int_{[G']}\theta_\varphi(f)(g')\,f'(g')\,dg'=\int_{[H]}\theta_\varphi(f')(h)\,f(h)\,dh,
```

both sides being equal to $`\int_{[H]\times[G']}\theta_\varphi(h,g')f(h)f'(g')\,dh\,dg'`$.
