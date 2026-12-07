---
type: lemma
title: "Norm character and coset descent on a semidirect product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_descends_on_coset, grh_is_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_norm_char_semidirect"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "336-344"
  statement_hash: "712551eeb662"
  proof_hash: "8972a5c46552"
---

## Statement

Let $`k`$ and $`k'`$ be fields, with $`k'`$ a finite field equipped with a $`k`$-algebra structure, and put $`\Gamma=\mathrm{Gal}(k'/k)`$. Let $`S`$ be a finite monoid, let $`\alpha\colon\Gamma\to\mathrm{Aut}(S^\times)`$ be a monoid homomorphism, and let $`\nu\colon S\to(\mathbb C,\cdot,1)`$ be a monoid homomorphism. Write $`E=S^\times\rtimes_\alpha\Gamma`$, let $`\pi\colon E\to\Gamma`$ be the second projection, and let $`\iota\colon S^\times\to E`$ be given by $`\iota(u)=(u,1)`$. In an expression $`\nu(u)`$ with $`u\in S^\times`$, evaluate $`\nu`$ on the underlying element of $`S`$.

There exists a character $`\vartheta\colon E\to\mathbb C`$ of a finite-dimensional complex representation of $`E`$ such that, for every $`(u,g)\in E`$,

```math
\vartheta(u,g)=\prod_{\tau\in\Gamma}\nu(\alpha(\tau)(u)).
```

For every $`\sigma\in\Gamma`$ whose fixed points in $`k'`$ are exactly the image of $`k`$, this same $`\vartheta`$ satisfies the following condition. For every $`s\in E`$ and $`t\in S^\times`$, if $`\pi(s)=\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=\iota(t)`$, then $`\vartheta(s)=\nu(t)`$.

## Proof

Define $`\vartheta`$ by the displayed product. The product is finite because $`\Gamma`$ is a group of permutations of the finite set $`k'`$. Each factor is $`1`$ at $`(1,1)`$, so $`\vartheta(1,1)=1`$. For $`(u,g),(v,h)\in E`$, the semidirect product law gives $`(u,g)(v,h)=(u\alpha(g)(v),gh)`$. Since each $`\alpha(\tau)`$ is a monoid automorphism and $`\nu`$ is multiplicative, we obtain

```math
\begin{aligned}
\vartheta((u,g)(v,h))
&=\prod_{\tau\in\Gamma}\nu(\alpha(\tau)(u))\,\nu(\alpha(\tau g)(v))\\
&=\left(\prod_{\tau\in\Gamma}\nu(\alpha(\tau)(u))\right)
  \left(\prod_{\tau\in\Gamma}\nu(\alpha(\tau)(v))\right)
=\vartheta(u,g)\vartheta(v,h).
\end{aligned}
```

The second equality uses commutativity in $`\mathbb C`$ and the bijection $`\tau\mapsto\tau g`$ of $`\Gamma`$. Thus $`\vartheta`$ is a monoid homomorphism. Its values are nonzero because $`\vartheta(s)\vartheta(s^{-1})=1`$ for every $`s\in E`$. Scalar multiplication by $`\vartheta(s)`$ therefore defines a one-dimensional representation of $`E`$ on $`\mathbb C`$, with trace $`\vartheta(s)`$. This is the construction of the one-dimensional character attached to a complex-valued monoid homomorphism; thus $`\vartheta`$ is a character of $`E`$.

Now fix $`\sigma\in\Gamma`$ whose fixed points are exactly the image of $`k`$. Put $`H=\langle\sigma\rangle`$ and $`d=\mathrm{ord}(\sigma)`$. An element of $`k'`$ is fixed by $`H`$ exactly when it is fixed by $`\sigma`$, so the fixed field $`(k')^H`$ is the image of $`k`$. The extension $`k'/k`$ is finite-dimensional since the finite set $`k'`$ spans it over $`k`$. The fixed-field theorem of Galois theory for subgroups of the automorphism group of a finite-dimensional extension identifies $`H`$ with the subgroup of $`\Gamma`$ fixing $`(k')^H`$ pointwise. Every element of $`\Gamma`$ fixes the image of $`k`$ pointwise, so $`H=\Gamma`$. Consequently the powers $`\sigma^i`$ for $`0\le i< d`$ enumerate $`\Gamma`$ exactly once. They exhaust $`H`$ by reducing exponents modulo $`d`$, and equality of two such powers forces the difference of their exponents to be divisible by $`d`$.

Take $`s=(u,\sigma)\in E`$ and $`t\in S^\times`$ such that $`s^d=\iota(t)`$. For every integer $`m\ge 0`$, the semidirect product law gives

```math
s^m=\left(\alpha(\sigma^0)(u)\,\alpha(\sigma^1)(u)\cdots\alpha(\sigma^{m-1})(u),\ \sigma^m\right),
```

where the first component is the ordered product with increasing exponents, and is $`1`$ for $`m=0`$. The formula holds at $`m=0`$. Multiplying on the right by $`(u,\sigma)`$ appends $`\alpha(\sigma^m)(u)`$ to the first component and changes the second to $`\sigma^{m+1}`$, proving the induction step. At $`m=d`$, comparison with $`\iota(t)`$ identifies the first component with $`t`$. Applying $`\nu`$ to this ordered product and using the enumeration of $`\Gamma`$ gives

```math
\nu(t)=\prod_{i=0}^{d-1}\nu(\alpha(\sigma^i)(u))
=\prod_{\tau\in\Gamma}\nu(\alpha(\tau)(u))=\vartheta(s).
```

This is the equality required for every such pair $`s,t`$, so $`\vartheta`$ [descends](../definitions/grh_descends_on_coset.md) to $`\nu`$ on the coset $`\pi^{-1}(\sigma)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L336-L344)

```lean
lemma exists_norm_char_semidirect {S} [Monoid S] [Finite S] α (ν : S →* ℂ) : ∃ ϑ, IsChar ϑ ∧
  (∀ s : Sˣ ⋊[α] Gal(k'/k), ϑ s
  = ∏ τ, ν (α τ s.1)) ∧ ∀ σ, HasFixedField k σ → DescendsOnCoset rightHom σ inl ϑ (ν ·.1) :=
  ⟨_, isChar_monoidHom ⟨⟨_, by simp⟩, fun a b ↦ by simp [← Equiv.prod_comp (.mulRight a.2) (ν <| α ·
  b.1)]⟩, fun _ ↦ rfl, fun σ s t _ e p ↦ .trans (by
  simp [pow_injOn_Iio_orderOf, ← IsCyclic.image_range_orderOf fun τ ↦
    (IntermediateField.fixingSubgroup_fixedField _).le fun x ↦
    (s.ge (x.2 ⟨σ, 1, rfl⟩)).rec (by bound)]; induction orderOf σ <;> cases e <;>
  simp_all [pow_add, prod_range_succ, ↓← map_pow]) (congrArg (ν ·.1) p)⟩
```
