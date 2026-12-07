---
type: lemma
title: "Subadditivity of height under pointwise multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_height_le, grh_prime_padic_iso]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HeightLe.mul"
  module: "New.Heights.Heights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/Heights.lean"
  lines: "47-50"
  statement_hash: "95c1110a969c"
  proof_hash: "6df99b6d5a6b"
---

## Statement

Let $`\mathcal I`$ be the [set of pairs](../definitions/grh_prime_padic_iso.md) $`i=(\ell,\varphi)`$ where $`\ell`$ is a natural-number prime and $`\varphi\colon\mathbb C\simeq\overline{\mathbb Q_\ell}`$ is a field isomorphism to the algebraic closure of $`\mathbb Q_\ell`$. For $`c\in\mathbb R`$ and $`y\colon \mathcal I\to\mathbb C`$, say that $`y`$ has [height at most](../definitions/grh_height_le.md) $`c`$ if there exist $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`e\colon\mathbb N\to\mathbb R`$ such that

```math
\|\sigma(H)\|\le \exp(\alpha)\quad\text{for every field automorphism }\sigma\colon\mathbb C\simeq\mathbb C,
```

```math
\|\varphi(Hy(i))\|\le \exp(e(\ell))\quad\text{for every }i=(\ell,\varphi)\in \mathcal I,
```

and, for all sufficiently large $`M\in\mathbb N`$,

```math
\alpha+\sum_{\substack{\ell< M\\\ell\text{ prime}}}e(\ell)\le c.
```

For every $`c,c'\in\mathbb R`$ and every $`y,y'\colon \mathcal I\to\mathbb C`$, if $`y`$ has height at most $`c`$ and $`y'`$ has height at most $`c'`$, then $`yy'`$ has height at most $`c+c'`$, where $`(yy')(i)=y(i)y'(i)`$.

## Proof

Choose witnesses $`H,\alpha,e`$ for the height bound $`c`$ of $`y`$ and $`K,\beta,f`$ for the height bound $`c'`$ of $`y'`$. Use $`HK`$, $`\alpha+\beta`$, and the function $`g(\ell)=e(\ell)+f(\ell)`$ as witnesses for the product. Since $`H`$ and $`K`$ are both nonzero, $`HK\ne 0`$.

For each field automorphism $`\sigma`$ of $`\mathbb C`$, multiplicativity of $`\sigma`$ and of the norm gives the first equality below. The witness bounds can be multiplied because norms and exponentials are nonnegative. The final equality is the addition formula for the exponential.

```math
\|\sigma(HK)\|=\|\sigma(H)\|\,\|\sigma(K)\|\le \exp(\alpha)\exp(\beta)=\exp(\alpha+\beta).
```

For each $`i=(\ell,\varphi)\in \mathcal I`$, commutativity in $`\mathbb C`$ gives $`(HK)(yy')(i)=(Hy(i))(Ky'(i))`$. Applying multiplicativity of $`\varphi`$ and of the norm, and then multiplying the two nonnegative local bounds, gives

```math
\|\varphi((HK)(yy')(i))\|=\|\varphi(Hy(i))\|\,\|\varphi(Ky'(i))\|\le \exp(e(\ell))\exp(f(\ell))=\exp(g(\ell)).
```

Choose natural-number thresholds $`M_0`$ and $`M_1`$ for the eventual bounds of the two witnesses. For every $`M\ge\max(M_0,M_1)`$ both bounds hold. Distributing the finite sum over addition and adding the two bounds yields

```math
(\alpha+\beta)+\sum_{\substack{\ell< M\\\ell\text{ prime}}}g(\ell)
=\left(\alpha+\sum_{\substack{\ell< M\\\ell\text{ prime}}}e(\ell)\right)
+\left(\beta+\sum_{\substack{\ell< M\\\ell\text{ prime}}}f(\ell)\right)
\le c+c'.
```

Thus the witnesses satisfy the eventual bound and all the other conditions defining the statement that $`yy'`$ has height at most $`c+c'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/Heights.lean#L47-L50)

```lean
/-- Subadditivity of the height: if the families y and y' have heights at most c and c', then their
pointwise product yy' has height at most c + c'. -/
lemma HeightLe.mul : HeightLe c y → HeightLe c' y' → HeightLe (c + c') (y * y') :=
  fun ⟨H, α, e, a⟩ ⟨K, β, f, b⟩ ↦
  ⟨H * K, α + β, e + f, by simp_all [exp_add, mul_le_mul, exp_nonneg, mul_mul_mul_comm H K]
                           use a.2.2.2.choose + b.2.2.2.choose; grind⟩
```
