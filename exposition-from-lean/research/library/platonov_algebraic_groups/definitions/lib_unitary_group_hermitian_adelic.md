---
type: definition
title: "Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup"
status: draft
source:
  kind: textbook
  paper_id: platonov_algebraic_groups
  location: "§2.3.3, pp. 84–85 (PDF p. 49), unitary group definition and (2.21); §5.1, pp. 248–250 (PDF pp. 131–132), linear and finite adelic groups"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E`$ be a CM field with maximal totally real subfield $`F`$, let $`c`$ be the nontrivial automorphism of $`E/F`$, and write $`\bar a=c(a)`$. For a commutative $`F`$-algebra $`R`$, $`c\otimes\mathrm{id}`$ is an involution of $`E\otimes_FR`$, and for a matrix $`g`$ over $`E\otimes_FR`$ write $`g^*`$ for its conjugate transpose. Let $`J\in\mathrm{GL}_n(E)`$ be Hermitian, $`J^*=J`$. The unitary group of $`J`$ is the linear algebraic group $`U(J)`$ over $`F`$ with

```math
U(J)(R)=\{g\in\mathrm{GL}_n(E\otimes_FR):g^*Jg=J\}
```

for every commutative $`F`$-algebra $`R`$, with the group law of $`\mathrm{GL}_n`$. The same formula with an arbitrary ring with involution $`(A,\sigma)`$ and a Hermitian $`J\in\mathrm{GL}_n(A)`$ defines the subgroup $`U(J)\subseteq\mathrm{GL}_n(A)`$ of matrices preserving $`J`$.

1. Real points. For each infinite place $`v`$ of $`F`$ there is exactly one infinite place $`w`$ of $`E`$ above it, and $`E\otimes_FF_v\cong E_w\cong\mathbb C`$ with $`c`$ acting as complex conjugation. Hence

   $`\displaystyle U(J)(F\otimes_{\mathbb Q}\mathbb R)=\prod_{w\mid\infty}U(J_w),\qquad U(J_w)=\{g\in\mathrm{GL}_n(\mathbb C):g^*J_wg=J_w\},`$

   where $`J_w`$ is the image of $`J`$ under $`E\to E_w=\mathbb C`$; $`U(J_w)`$ is isomorphic to the indefinite unitary group $`U(p_w,q_w)`$ of the diagonal sign matrix with $`p_w`$ entries $`+1`$ and $`q_w`$ entries $`-1`$, the signature of $`J_w`$.

2. Finite adelic points. With $`\mathbb A_{E,f}=E\otimes_F\mathbb A_{F,f}`$ and the involution induced by $`c`$,

   $`\displaystyle U(J)(\mathbb A_{F,f})=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*Jg=J\},`$

   a closed subgroup of the locally compact group $`\mathrm{GL}_n(\mathbb A_{E,f})`$, with the subspace topology; it is locally compact, Hausdorff and second countable.

3. Integral subgroup. For each nonzero prime ideal $`\mathfrak P`$ of the ring of integers of $`E`$, let $`\mathcal O_{E,\mathfrak P}`$ be the valuation ring of the completion of $`E`$ at $`\mathfrak P`$. With $`\widehat{\mathcal O}_E=\prod_{\mathfrak P}\mathcal O_{E,\mathfrak P}\subset\mathbb A_{E,f}`$,

```math
K=U(J)(\mathbb A_{F,f})\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)
```

is a compact open subgroup of $`U(J)(\mathbb A_{F,f})`$; an element $`g`$ lies in $`K`$ exactly when the entries of $`g`$ and of $`g^{-1}`$ lie in $`\widehat{\mathcal O}_E`$.
