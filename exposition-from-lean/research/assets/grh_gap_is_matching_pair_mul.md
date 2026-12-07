---
type: lemma
title: "Products of matching pairs on orthogonal idempotents match on their sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_matching_pair]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsMatchingPair.mul"
  module: "Lib.GaloisRep.BaseChange.UnitaryRoots"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/UnitaryRoots.lean"
  lines: "144-153"
---

## Statement

Let $`R`$ be a commutative ring with involution $`x\mapsto x^*`$, let $`n`$ be a finite index set, let $`A`$ be a set, and write $`U=\{g\in\mathrm{GL}_n(R)\mid g^\dagger g=I\}`$. Let $`\sigma\colon R\to R`$ be a ring endomorphism with $`\sigma(x^*)=\sigma(x)^*`$ for every $`x\in R`$, let $`q\in\mathbb N`$, let $`D\le R^\times`$ be a subgroup, and let $`j\colon A\to U`$ be a map. Let $`u,v\in R`$, let $`K,L\le U`$ be subgroups, and let $`f,f'\colon A\to\mathbb C`$ and $`\varphi,\varphi'\colon U\to\mathbb C`$. Suppose that $`(f,\varphi)`$ is a [matching pair](../definitions/grh_is_matching_pair.md) for $`(\sigma,q,u,D,j,K)`$ and that $`(f',\varphi')`$ is a matching pair for $`(\sigma,q,v,D,j,L)`$. If

```math
uv=0,\qquad u^2=u,\qquad v^2=v,\qquad u^*=u,\qquad v^*=v,
```

then the pointwise products $`(ff',\varphi\varphi')`$ form a matching pair for $`(\sigma,q,u+v,D,j,K\cap L)`$.

## Proof

We verify the two conditions of a [matching pair](../definitions/grh_is_matching_pair.md) for $`(ff',\varphi\varphi')`$.

Condition 1. For $`k\in K\cap L`$ and $`\delta\in U`$, the invariance of $`\varphi`$ under $`K`$ and of $`\varphi'`$ under $`L`$ give $`(\varphi\varphi')(k^{-1}\delta\tau(k))=(\varphi\varphi')(\delta)`$.

Condition 2. The support of $`ff'`$ lies in the supports of $`f`$ and of $`f'`$, and likewise for $`\varphi\varphi'`$. Hence every $`P`$ in the set attached to $`(ff',\varphi\varphi')`$ lies in the sets attached to $`(f,\varphi)`$ and to $`(f',\varphi')`$. If $`\sigma_*(P)=P`$, we obtain $`z`$ for $`(f,\varphi)`$ with the parameter $`u`$ and $`w`$ for $`(f',\varphi')`$ with the parameter $`v`$, and we show that $`zw`$ satisfies the requirements for the parameter $`u+v`$. Since $`uv=0`$, we have $`1-u-v=(1-u)(1-v)`$ and

```math
(1-u-v)zw=(1-v)\bigl((1-u)z\bigr)w=(1-u)(1-v)w=(1-u)(1-v)=1-u-v .
```

Multiplying $`(1-v)w=1-v`$ by $`u`$ and using $`u(1-v)=u`$ gives $`uw=u`$; symmetrically $`vz=v`$.

Let $`\gamma\in U`$ with $`\chi_\gamma=P`$. For every square matrix $`B`$ with $`P(B)=0`$, $`\det\bigl((zw)(B)\bigr)=\det z(B)\det w(B)`$ lies in $`D`$, since $`D`$ is a subgroup. The ring $`R[T]`$ is commutative, so by the product formula for the twisted norm the twisted norm of $`zw`$ is the product $`W_zW_w`$ of the twisted norms of $`z`$ and $`w`$. All the matrices $`\gamma`$, $`\gamma^{-1}=\gamma^\dagger`$, $`W_z(\gamma)`$, $`W_w(\gamma)`$ and their conjugate transposes are polynomials in $`\gamma`$ and $`\gamma^{-1}`$, so they commute with one another and with the scalars $`u,v`$. Using $`I+(u+v)(\gamma-I)=\bigl(I+u(\gamma-I)\bigr)\bigl(I+v(\gamma-I)\bigr)`$, which holds because $`uv=0`$, we get

```math
\bigl(I+(u+v)(\gamma-I)\bigr)\bigl(W_zW_w\bigr)(\gamma)^\dagger=\Bigl(\bigl(I+u(\gamma-I)\bigr)W_z(\gamma)^\dagger\Bigr)\Bigl(\bigl(I+v(\gamma-I)\bigr)W_w(\gamma)^\dagger\Bigr)=W_z(\gamma)W_w(\gamma).
```

Finally let $`\gamma,a\in U`$ with $`\chi_\gamma=P`$ and $`a\,\bigl(((u+v)zw)(\gamma)\bigr)^\dagger=((u+v)zw)(\gamma)`$. Since $`u^2=u`$, $`uv=0`$ and $`uw=u`$, we have $`u(u+v)zw=uz`$, so $`(uz)(\gamma)=u\cdot((u+v)zw)(\gamma)`$. As $`u^*=u`$ is a scalar,

```math
a\,\bigl((uz)(\gamma)\bigr)^\dagger=u\cdot a\,\bigl(((u+v)zw)(\gamma)\bigr)^\dagger=u\cdot((u+v)zw)(\gamma)=(uz)(\gamma),
```

and in the same way $`a\,((vw)(\gamma))^\dagger=(vw)(\gamma)`$. The last requirement for $`z`$ and for $`w`$ therefore applies to $`(\gamma,a)`$. If $`j(g)=\gamma`$ and $`\mathrm{N}_{\tau,q}(a)=\gamma`$, it gives $`f(g)=\varphi(a)`$ and $`f'(g)=\varphi'(a)`$, hence $`(ff')(g)=(\varphi\varphi')(a)`$. If $`\mathrm{N}_{\tau,q}(\delta)=\gamma`$ and $`(\varphi\varphi')(\delta)\ne0`$, then $`\varphi(\delta)\ne0`$ and $`\varphi'(\delta)\ne0`$, so $`a^{-1}\delta`$ lies in $`K`$ and in $`L`$.

## Formalization

```lean
lemma IsMatchingPair.mul {A j K L f f' φ φ'} (h : IsMatchingPair (A := A) (n := n) hσ p u D j K f φ)
  (h' : IsMatchingPair hσ p v D j L f' φ') : u * v = 0 → u * u = u → v * v = v → star u = u →
  star v = v → IsMatchingPair hσ p (u + v) D j (K ⊓ L) (f * f') (φ *
  φ') :=
```
