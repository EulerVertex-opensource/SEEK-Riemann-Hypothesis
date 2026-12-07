---
type: lemma
title: "A fixed orthonormal frame for an invertible Hermitian matrix"
status: draft
source:
  kind: note
depends_on: [grh_exists_twisted_root]
uses_definitions: [grh_is_profinite_ring, grh_is_tame_at_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_fixed_orthonormal_frame"
  module: "Lib.GaloisRep.Hilbert90.UnitaryHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/UnitaryHilbert90.lean"
  lines: "79-83"
  statement_hash: "c0f16dc4b8ee"
  proof_hash: "bc2c4ada2b2a"
---

## Statement

Let $`O`$ be a commutative ring with involution $`a\mapsto a^*`$, let $`n`$ be a finite index set, let $`\tau\colon O\to O`$ be a unital ring endomorphism, and let $`p\in\mathbb N`$. Assume that $`O`$ is [profinite](../definitions/grh_is_profinite_ring.md): for every sequence $`(x_j)_{j\in\mathbb N}`$ in $`O`$ there is a unique $`L\in O`$ such that, for every nonzero $`M\in\mathbb N`$, the image of $`M`$ in $`O`$ divides $`x_j-L`$ for all $`j`$ eventually along the fixed hyperfilter (free ultrafilter) on $`\mathbb N`$.

Let $`c\in O`$. Assume that $`\tau`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`0`$, which means here that $`p>0`$, $`\tau^p=\mathrm{id}_O`$, and there is some $`e\in O`$ with $`\sum_{i=0}^{p-1}\tau^i(e)=1`$. The remaining conditions of tameness hold automatically at level $`0`$, since $`\tau(0)=0`$ and every prime ideal contains $`0`$. Assume also that $`\tau(c)=c`$, that $`c-c^*`$ is a unit, and that $`\tau(a^*)=\tau(a)^*`$ for every $`a\in O`$.

For a matrix $`A`$, write $`A^{\mathrm H}`$ for its conjugate transpose and $`\tau(A)`$ for entrywise application of $`\tau`$. If $`Y\in M_n(O)`$ is invertible and satisfies $`Y^{\mathrm H}=Y`$ and $`\tau(Y)=Y`$, then there exist $`g,W\in M_n(O)`$ such that

```math
g=I+W(Y-I),\qquad \tau(g)=g,\qquad g^{\mathrm H}Yg=I.
```

## Proof

Set $`B=Y-I`$ and let $`Q\in O[X]`$ be the characteristic polynomial of $`B`$. Since $`Y`$ is Hermitian, $`B^{\mathrm H}=B`$. Entrywise application of $`\tau`$ is a unital ring endomorphism of $`M_n(O)`$, so $`\tau(B)=B`$. Write $`\tau_*f`$ for the polynomial obtained from $`f`$ by applying $`\tau`$ to its coefficients. Since characteristic polynomials commute with coefficient maps, $`\tau_*Q`$ is the characteristic polynomial of $`\tau(B)=B`$, so $`\tau_*Q=Q`$.

Apply [the existence of a universal twisted root](grh_exists_twisted_root.md) with input matrix $`B`$, scalar $`m=1`$, polynomial $`Q`$, and $`k=0`$. The scalar $`1`$ is fixed by both the involution and $`\tau`$, and $`0\le 1`$. At $`k=0`$ the matrix identity required by the lemma is $`B^{\mathrm H}=B`$, since both zeroth powers are $`I`$. The unit condition holds because $`I+B=Y`$. The ring hypotheses, the tameness hypothesis at level $`0`$, and the conditions on $`c`$ and $`\tau`$ are precisely those assumed.

The lemma gives a polynomial $`y\in O[X]`$ among its witnesses. Specialize its evaluation conclusion to the $`O`$-algebra $`M_n(O)`$ with conjugate transpose as involution and scalar matrices as the image of $`O`$. This algebra satisfies the required compatibility of the involution with scalar multiplication, since $`(aA)^{\mathrm H}=a^*A^{\mathrm H}`$ for $`a\in O`$ and $`A\in M_n(O)`$. By Cayley–Hamilton, we have $`Q(B)=0`$, so the evaluation conclusion applies at $`B`$. It gives $`(\tau_*y)(B)=y(B)`$. Its final implication also applies because $`B^{\mathrm H}=B`$. At $`m=1`$ and $`k=0`$, the matrix denoted by $`T`$ in that conclusion is $`T=I+By(B)`$, and the identity is

```math
T(I+B)T^{\mathrm H}=I.
```

Since polynomial evaluation at a matrix commutes with a change of coefficients, $`\tau(y(B))=(\tau_*y)(\tau(B))=(\tau_*y)(B)=y(B)`$. Thus $`\tau(T)=T`$. Set $`W=y(B)^{\mathrm H}`$ and $`g=T^{\mathrm H}`$. Conjugate transpose reverses products, and $`B^{\mathrm H}=B`$, so $`g=I+WB=I+W(Y-I)`$. Entrywise application of $`\tau`$ commutes with conjugate transpose by the assumption on $`\tau`$ and the involution, so $`\tau(g)=g`$. Finally, $`g^{\mathrm H}=T`$ and $`I+B=Y`$, giving $`g^{\mathrm H}Yg=T(I+B)T^{\mathrm H}=I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Hilbert90/UnitaryHilbert90.lean#L79-L83)

```lean
/-- Over profinite O with τ^p = 1 commuting with star, an element of τ-trace 1 and a τ-fixed c with
c − c* a unit, every invertible τ-fixed hermitian matrix Y has a τ-fixed g = 1 + W(Y − 1) with
gᴴYg = 1. -/
lemma exists_fixed_orthonormal_frame (u : IsUnit Y) (h₁ : Yᴴ = Y) (h₂ : Y.map τ = Y) :
    ∃ g W, g = 1 + W * (Y - 1) ∧ g.map τ = g ∧ gᴴ * Y * g = 1 := (exists_twisted_root hO he hc uc hτ
    (by simp) τ.map_one rfl (by simp_all [← charpoly_map]) bot_le (by simpa)
  (by simpa)).elim fun y ⟨_, _, c⟩ ↦ have := c (Y - 1).aeval_self_charpoly
  ⟨_, (y.aeval (Y - 1))ᴴ, rfl, by simp_all [conjTranspose_map _ hτ, map_aeval_matrix]⟩
```
