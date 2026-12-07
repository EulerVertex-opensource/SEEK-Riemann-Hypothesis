---
type: theorem
title: "Local Tate duality makes $H^1_f(K,V)$ and $H^1_f(K,V^*(1))$ exact annihilators"
status: draft
source:
  kind: paper
  paper_id: bloch_lfunctions_tamagawa_numbers
  location: "§3, Proposition 3.8 (case 'e and g both replaced by f'), p. 354 (PDF p. 22); proof for f, p. 356 (PDF p. 24), via Cor. 3.8.4, p. 355 (PDF p. 23)"
depends_on: []
uses_definitions: [lib_bloch_kato_finite_local_condition]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$, and let $`V`$ be a de Rham $`p`$-adic representation of $`G_K`$. Let $`V^*(1)=\mathrm{Hom}_{\mathbb Q_p}(V,\mathbb Q_p(1))`$ be its Tate dual, where $`\mathbb Q_p(1)`$ is $`\mathbb Q_p`$ with $`G_K`$ acting through the cyclotomic character. Consider the local Tate pairing given by cup product followed by evaluation and the invariant map,

```math
H^1(K,V)\times H^1(K,V^*(1))\longrightarrow H^2(K,\mathbb Q_p(1))\cong\mathbb Q_p,
```

which is a perfect pairing of finite-dimensional $`\mathbb Q_p`$-vector spaces. Then $`H^1_f(K,V)`$ and $`H^1_f(K,V^*(1))`$ are exact annihilators of each other under this pairing:

```math
H^1_f(K,V)^{\perp}=H^1_f(K,V^*(1)).
```
