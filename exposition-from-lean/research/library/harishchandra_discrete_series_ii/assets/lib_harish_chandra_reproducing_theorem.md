---
type: theorem
title: "Harish-Chandra's reproducing theorem for $Z(\\mathfrak g)$-finite $K$-finite functions"
status: draft
source:
  kind: textbook
  paper_id: harishchandra_discrete_series_ii
  location: "§8, Theorem 1, p. 18 (setting §7, p. 15); stated for connected G and the right identity f = f*α; the left identity (apply it to f(x^{-1})) and groups with several components (apply it on G^0 to the tuple of translates f(g_i ·)) are short deductions not written in the source"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a real reductive Lie group of Harish-Chandra's class (for instance the group of real points of a connected reductive group over $`\mathbb R`$, or a closed subgroup of $`\mathrm{GL}_n(\mathbb C)`$ of the form $`\mathrm U(p,q)`$), let $`K`$ be a maximal compact subgroup of $`G`$, let $`\mathfrak g`$ be the complexified Lie algebra of $`G`$, let $`Z(\mathfrak g)`$ be the center of its universal enveloping algebra, acting on smooth functions as left-invariant differential operators, and fix a Haar measure $`dx`$ on $`G`$. For functions $`\alpha,f`$ on $`G`$ with $`\alpha`$ compactly supported put

```math
(\alpha*f)(g)=\int_G\alpha(x)f(x^{-1}g)\,dx,\qquad(f*\alpha)(g)=\int_G f(gx^{-1})\alpha(x)\,dx.
```

Let $`f\in C^\infty(G)`$ be $`Z(\mathfrak g)`$-finite, that is, $`Z(\mathfrak g)f`$ is finite-dimensional. If $`f`$ is $`K`$-finite under right translations, then for every neighbourhood $`U`$ of $`1`$ in $`G`$ there is $`\alpha\in C_c^\infty(G)`$ with support in $`U`$ such that $`f=f*\alpha`$. If $`f`$ is $`K`$-finite under left translations, there is likewise $`\alpha\in C_c^\infty(G)`$ with support in $`U`$ such that $`f=\alpha*f`$; in particular, if $`f`$ is $`K`$-finite on both sides, both identities hold. Writing $`\check\alpha(x)=\alpha(x^{-1})`$, the second identity applied to $`\check\alpha`$ in place of $`\alpha`$ reads

```math
\int_G\alpha(x^{-1})f(x^{-1}g)\,dx=f(g)\qquad(g\in G).
```
