---
type: definition
title: "Algebraic modular forms"
status: draft
source:
  kind: paper
  paper_id: gross_algebraic_modular_forms
  location: "§4, (4.1) p. 68 (PDF p. 8) and (4.2) p. 69 (PDF p. 9); Prop. 1.4, p. 63 (PDF p. 3); §8, p. 76 (PDF p. 16)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a connected reductive group over $`\mathbb Q`$ such that $`G(\mathbb R)`$ is compact, and let $`\mathbb A_f`$ be the ring of finite adeles of $`\mathbb Q`$. Let $`V`$ be a finite-dimensional representation of $`G`$ over a field $`F`$ of characteristic zero, on which $`G(\mathbb Q)`$ acts through $`G(\mathbb Q)\subseteq G(F)`$. For an open compact subgroup $`K\subseteq G(\mathbb A_f)`$, the space of algebraic modular forms of weight $`V`$ and level $`K`$ is

```math
M(V,K)=\bigl\{f\colon G(\mathbb A_f)\to V\ :\ f(\gamma g k)=\gamma\cdot f(g)\ \text{for all }\gamma\in G(\mathbb Q),\ g\in G(\mathbb A_f),\ k\in K\bigr\},
```

an $`F`$-vector space under pointwise operations. The space of all algebraic modular forms of weight $`V`$ is the union

```math
M(V)=\bigcup_{K}M(V,K),
```

over all open compact subgroups $`K`$. It consists of the functions $`f\colon G(\mathbb A_f)\to V`$ with $`f(\gamma g)=\gamma\cdot f(g)`$ for $`\gamma\in G(\mathbb Q)`$ whose right stabilizer $`\{k\in G(\mathbb A_f): f(gk)=f(g)\text{ for all }g\}`$ is open. The group $`G(\mathbb A_f)`$ acts on $`M(V)`$ by right translation, $`(hf)(g)=f(gh)`$, and $`M(V,K)`$ is the subspace of $`K`$-invariants.
