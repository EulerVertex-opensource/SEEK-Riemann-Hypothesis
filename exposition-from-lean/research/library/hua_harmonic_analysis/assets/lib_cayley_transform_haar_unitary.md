---
type: theorem
title: "Haar measure of the unitary group in Cayley coordinates"
status: draft
source:
  kind: textbook
  paper_id: hua_harmonic_analysis
  location: "§3.1, eqs. (3.1.10)-(3.1.14), pp. 53-54 (PDF pp. 58-59); used in Theorem 3.1.1, p. 54 (PDF p. 59)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge1`$, let $`\mathfrak u(n)=\{A\in M_n(\mathbb C):A^*=-A\}`$ be the real vector space of skew-Hermitian matrices, of real dimension $`n^2`$, with Lebesgue measure $`dA`$ in its real coordinates, and let $`U(n)`$ be the unitary group with Haar measure $`dU`$. For $`A\in\mathfrak u(n)`$ the matrix $`I-A`$ is invertible, and the Cayley transform

```math
C(A)=(I+A)(I-A)^{-1}
```

is a diffeomorphism of $`\mathfrak u(n)`$ onto the open subset $`\{U\in U(n):\det(I+U)\ne0\}`$, whose complement in $`U(n)`$ has Haar measure zero; its inverse is $`U\mapsto(U-I)(U+I)^{-1}`$. Under $`C`$ the Haar measure corresponds to

```math
dU=c_n\,|\det(I-A)|^{-2n}\,dA
```

for a constant $`c_n>0`$ depending only on $`n`$ and the normalizations of the two measures.
