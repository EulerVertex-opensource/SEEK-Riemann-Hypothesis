---
type: lemma
title: "Hilbert 90 for the unitary group at level $m$"
status: draft
source:
  kind: note
depends_on: [grh_hilbert90_gl, grh_exists_fixed_orthonormal_frame]
uses_definitions: [grh_is_tame_at_level, grh_twisted_norm, grh_u_of, grh_is_profinite_ring]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unitary_hilbert90_at_level"
  module: "Lib.GaloisRep.Hilbert90.UnitaryHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/UnitaryHilbert90.lean"
  lines: "88-96"
  statement_hash: "1516a5610cf0"
  proof_hash: "e28583e9b8c2"
---

## Statement

Let $`O`$ be a commutative ring with involution $`x\mapsto x^*`$, let $`n`$ be a finite index type, let $`\tau:O\to O`$ be a ring endomorphism, and let $`p\in\mathbb N`$. Assume that every sequence $`x:\mathbb N\to O`$ has a unique $`L\in O`$ such that, for every nonzero $`M\in\mathbb N`$, the image of $`M`$ in $`O`$ divides $`x(N)-L`$ for almost all $`N`$ along the fixed hyperfilter (free ultrafilter) on $`\mathbb N`$. That is, $`O`$ is [profinite](../definitions/grh_is_profinite_ring.md).

For $`a\in O`$, $`\tau`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`a`$ when $`\tau(a)=a`$, there exists $`e\in O`$ with $`a\mid\bigl(\sum_{i=0}^{p-1}\tau^i(e)-1\bigr)`$, $`\tau^p=\mathrm{id}_O`$, $`p>0`$, and for every $`i\in\mathbb N`$ with $`0< i< p`$ and every prime ideal $`P\subseteq O`$, if $`\tau^i(x)-x\in P`$ for all $`x\in O`$, then $`a\in P`$.

Let $`m,c\in O`$. Assume that $`\tau`$ is tame of order $`p`$ at level $`0`$, that $`\tau(c)=c`$, that $`c-c^*`$ is a unit of $`O`$, and that $`\tau(x^*)=\tau(x)^*`$ for every $`x\in O`$. Write $`A^*`$ for the conjugate transpose of a matrix $`A`$, write $`I`$ for the identity matrix, and use $`\tau`$ also for its entrywise action on matrices. Let $`Y\in M_n(O)`$ and $`s\in U(I)`$, where $`U(I)=\{u\in\mathrm{GL}_n(O):u^*u=I\}`$. Suppose that $`m^*=m`$, that $`\tau`$ is tame of order $`p`$ at level $`m`$, that $`s=I+mY`$ as matrices, and that the ordered product $`s\,\tau(s)\cdots\tau^{p-1}(s)`$ equals $`I`$ as a matrix. Then there exist $`g\in U(I)`$ and $`W\in M_n(O)`$ such that

```math
s\,\tau(g)=g,\qquad g=I+mW.
```

The first equality is in $`U(I)`$ and the second is in $`M_n(O)`$.

## Proof

The subgroup inclusion $`U(I)\hookrightarrow\mathrm{GL}_n(O)`$ intertwines the entrywise endomorphism $`\tau_U`$ of $`U(I)`$ with the general linear group endomorphism induced by entrywise application of $`\tau`$. Since homomorphisms intertwining the twists preserve twisted norms, the inclusion takes the unitary twisted norm to the general linear twisted norm. The latter therefore has underlying matrix $`I`$. An element of $`\mathrm{GL}_n(O)`$ is determined by its underlying matrix, so this norm is the group identity. Apply [Hilbert's Theorem 90 for the general linear group at a tame level](grh_hilbert90_gl.md) at level $`m`$, using the profinite-ring hypothesis in its Artinian-or-profinite alternative. It gives $`k\in\mathrm{GL}_n(O)`$ and $`K\in M_n(O)`$ with

```math
s\,\tau(k)=k,\qquad k=I+mK.
```

Set $`A=k^*k`$. Conjugate transpose takes invertible matrices to invertible matrices, so $`A`$ is invertible. It is Hermitian since $`(k^*k)^*=k^*k`$. Because $`\tau`$ commutes with conjugate transpose and $`s^*s=I`$, we have

```math
A=(s\,\tau(k))^*(s\,\tau(k))=\tau(k)^*s^*s\,\tau(k)=\tau(k)^*\tau(k)=\tau(A).
```

Apply [the existence of a fixed orthonormal frame](grh_exists_fixed_orthonormal_frame.md) to $`A`$ using the profinite-ring hypothesis, tameness at level $`0`$, the conditions on $`c`$, and commutation with the involution. It gives $`F,B\in M_n(O)`$ such that

```math
F=I+B(A-I),\qquad \tau(F)=F,\qquad F^*AF=I.
```

The matrix $`kF`$ satisfies $`(kF)^*(kF)=F^*AF=I`$. Thus $`kF`$ [defines an element](../definitions/grh_u_of.md) $`g\in U(I)`$ with underlying matrix $`kF`$. At the matrix level,

```math
s\,\tau(kF)=s\,\tau(k)\tau(F)=kF.
```

Since the unitary group is faithfully represented by its underlying matrices, this is the required equality in $`U(I)`$.

Finally, $`m^*=m`$ gives $`k^*=I+mK^*`$. Expanding $`A=(I+mK^*)(I+mK)`$ yields $`A-I=mD`$, where $`D=K^*+K+mK^*K`$. Scalar multiplication by $`m`$ commutes with matrix products, so $`F=I+mBD`$. Hence

```math
g=(I+mK)(I+mBD)=I+m\bigl(K+BD+mKBD\bigr).
```

Taking $`W=K+BD+mKBD`$ gives the required matrix equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Hilbert90/UnitaryHilbert90.lean#L88-L96)

```lean
/-- Hilbert 90 for the unitary group at level m: under the hypotheses on O and τ of
`exists_fixed_orthonormal_frame`, with m* = m and τ tame at level m, a unitary s ≡ 1 mod m of
twisted norm 1 is g · τ(g)⁻¹ with g unitary, g ≡ 1 mod m. -/
lemma unitary_hilbert90_at_level (s : U 1) (sM : star m = m) (t : IsTameAtLevel τ p m) (hs :
  s.1.1 = 1 + m • Y) (hN : (twistedNorm (mapEnd hτ) p s).1.1 = 1) : ∃ g W, s * mapEnd hτ g = g ∧
  g.1.1 = 1 + m • W := by
  choose k _ H _ using
    t.hilbert90_gl (.inr hO) _ hs (by ext1; erw [← map_twistedNorm (U 1).subtype] <;> tauto)
  choose g _ _ a b using exists_fixed_orthonormal_frame hO he hc uc hτ (star k * k).isUnit (by simp)
    (by simpa [conjTranspose_map _ hτ, ← inv_val_eq_conjTranspose] using congr($Hᴴ * $H))
  use of isUnit_one (k * g) (by simpa using b)
  simp [Units.ext_iff, U.map, ← mul_assoc, H, a]; simp [*, mul_add, ← smul_add]
```
