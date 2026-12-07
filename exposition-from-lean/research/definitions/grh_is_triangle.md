---
type: definition
title: "Weighted triangle of complex inner product spaces"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTriangle"
  module: "New.Exchange.TriangleNorms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleNorms.lean"
  lines: "20-27"
  statement_hash: "412e2cb74e00"
  proof_hash: "4127ed326110"
---

## Statement

Let $`I`$ be a set, let $`V`$ and $`F_{i,n}`$ for $`i,n\in\mathbb N`$ be complex inner product spaces, and let $`m\in\mathbb N`$. Take a weight function $`w:I\times\mathbb N\to\mathbb N`$, a predicate $`M(n,c)`$ on $`n\in\mathbb N`$ and functions $`c:I\to\mathbb C`$, and a proposition $`G`$. For each $`t\in I`$ and $`i,n\in\mathbb N`$, take complex-linear maps $`a_{t,i,n}:F_{i,n}\to F_{i,n+1}`$ and $`d_{t,i,n}:F_{i,n+1}\to F_{i+1,n}`$. For each $`i\in\mathbb N`$, take a complex-linear isometry $`j_i:V\to F_{i,0}`$. Inner products are conjugate-linear in the first entry. Weights in complex scalar products are viewed as complex numbers, functions $`I\to\mathbb C`$ are multiplied pointwise, and the complex inverse of zero is zero.

We say that $`(a,d,j)`$ is a weighted triangle (for $`m`$, $`w`$, $`M`$ and $`G`$) if the following four conditions hold.

- **Unit cost.** $`M(0,\mathbf 1)`$ holds, where $`\mathbf 1:I\to\mathbb C`$ is the constant function with value $`1`$.
- **Multiplicativity of costs.** For all $`n,n',N\in\mathbb N`$ and $`c,c':I\to\mathbb C`$, if $`M(n,c)`$, $`M(n',c')`$, and $`n+n'\le N`$, then $`M(N,cc')`$.
- **Square law.** For every $`i,n\in\mathbb N`$ with $`i+(n+1)< m`$, there exists $`\beta:I\to\mathbb C`$ satisfying both of the following conditions.

  First, for every $`t\in I`$, $`y\in F_{i,n+1}`$, and $`z\in F_{i+1,n+1}`$,

  $`\displaystyle w(t,n)\langle z,a_{t,i+1,n}(d_{t,i,n}y)\rangle =\bigl(\overline{\beta(t)}\bigr)^{-1}w(t,n+2) \langle z,d_{t,i,n+1}(a_{t,i,n+1}y)\rangle.`$

  Second, if $`G`$ holds, then $`M(1,\beta)`$ holds and there exists $`\kappa:I\to\mathbb C`$ with $`M(0,\kappa)`$ such that for every $`t\in I`$ and $`z\in F_{i,n+2}`$ there exists $`x\in F_{i,n+1}`$ satisfying

  $`\displaystyle \langle a_{t,i,n+1}y,z\rangle=\langle y,x\rangle \qquad\text{for every }y\in F_{i,n+1},`$

  and

  $`\displaystyle \langle d_{t,i,n}x,y\rangle =\kappa(t)\langle d_{t,i,n+1}z,a_{t,i+1,n}y\rangle \qquad\text{for every }y\in F_{i+1,n}.`$

- **Length one.** For every $`i\in\mathbb N`$ with $`i< m`$, every $`t\in I`$, and every $`y\in V`$, both of the following hold. For every $`z\in F_{i,1}`$,

  $`\displaystyle \langle z,a_{t,i,0}(j_i y)\rangle =\langle d_{t,i,0}z,j_{i+1}y\rangle.`$

  There also exists $`v\in V`$ such that $`j_{i+1}v=d_{t,i,0}(a_{t,i,0}(j_i y))`$ and $`v=0`$ implies $`y=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleNorms.lean#L20-L27)

```lean
/-- A triangle of inner product spaces with arrows a, d: weighted squares commute up to scalars
(under G graded by M, with an adjoint law); between the copies of V, a is adjoint to d and
da is injective. -/
structure IsTriangle where
  cost_one : M 0 1
  cost_mul {n n' N c c'} : M n c → M n' c' → n + n' ≤ N → M N (c * c')
  square_law i n (h : i + (n + 1) < m) : ∃ β, (∀ t y z, w t n * ⟪z, a t _ n (d t i n y)⟫ =
    conj (β t)⁻¹ * w t (n + 2) * ⟪z, d t i _ (a t i _ y)⟫) ∧ (G → M 1 β ∧ ∃ κ, M 0 κ ∧ ∀ t z, ∃ x,
    (∀ y, ⟪a t i _ y, z⟫ = ⟪y, x⟫) ∧ ∀ y, ⟪d t i n x, y⟫ = κ t * ⟪d t i _ z, a t _ n y⟫)
  length_one i (h : i < m) t y : (∀ z, ⟪z, a t i 0 (j i y)⟫ = ⟪d t i 0 z, j _ y⟫) ∧
    ∃ v, j _ v = d t i 0 (a t i 0 (j i y)) ∧ (v = 0 → y = 0)
```
