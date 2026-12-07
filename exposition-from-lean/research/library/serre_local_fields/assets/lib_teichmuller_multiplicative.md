---
type: proposition
title: "Teichmüller representatives in Witt vectors are multiplicative"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. II, §6, 'The Maps V and r', p. 43 (PDF p. 51); unit element: proof of Th. 7, p. 42 (PDF p. 50)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime and let $`A`$ be a commutative ring. In the ring $`W(A)`$ of $`p`$-typical Witt vectors, whose elements are the sequences $`(x_0,x_1,x_2,\dots)`$ of elements of $`A`$, the zero element is $`(0,0,0,\dots)`$ and the unit element is $`(1,0,0,\dots)`$. For $`x\in A`$ put $`[x]=(x,0,0,\dots)\in W(A)`$, the Teichmüller representative of $`x`$. Then

```math
[xy]=[x]\,[y]\qquad\text{for all }x,y\in A,
```

and $`[0]=0`$, $`[1]=1`$. Moreover, for every ring homomorphism $`f\colon A\to A'`$ the induced ring homomorphism $`W(f)\colon(x_n)_n\mapsto(f(x_n))_n`$ satisfies $`W(f)([x])=[f(x)]`$.
