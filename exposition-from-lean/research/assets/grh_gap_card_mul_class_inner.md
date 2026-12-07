---
type: lemma
title: "Inner products of class functions on the Galois semidirect product with descents"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_root_choice_gl, grh_class_inner_eq_fibre_mean]
uses_definitions: [grh_hall, grh_descends_to, grh_class_inner]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "DescendsTo.card_mul_classInner"
  module: "Lib.LocalGL.Shintani.ShintaniLifting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/ShintaniLifting.lean"
  lines: "159-168"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields with a $`k`$-algebra structure on $`k'`$ such that $`[k':k]`$ is prime, put $`\Gamma=\mathrm{Gal}(k'/k)`$ and $`N=|\Gamma|`$, and let $`n`$ be a finite index set. Let $`F,G\in\mathrm{Hall}(k)`$ be [functions on similarity classes](../definitions/grh_hall.md), and let $`\Phi,\Psi`$ be complex-valued class functions on the semidirect product $`\mathrm{GL}_n(k')\rtimes\Gamma`$ such that $`\Phi`$ [descends](../definitions/grh_descends_to.md) to $`F`$ and $`\Psi`$ descends to $`G`$ over $`k`$. Write $`\iota\colon\mathrm{GL}_n(k')\to\mathrm{GL}_n(k')\rtimes\Gamma`$ for the inclusion of the first factor. Then, with the [averaged conjugate pairing](../definitions/grh_class_inner.md) on each finite group and with the rank-$`|n|`$ pairing $`\langle F,G\rangle_{|n|}`$ given by the average of $`\overline{F([g])}\,G([g])`$ over $`g\in\mathrm{GL}_{|n|}(k)`$,

```math
N\langle\Phi,\Psi\rangle=\langle\Phi\circ\iota,\Psi\circ\iota\rangle+(N-1)\langle F,G\rangle_{|n|}.
```

## Proof

Put $`E=\mathrm{GL}_n(k')\rtimes\Gamma`$ with projection $`\pi\colon E\to\Gamma`$, which is surjective with kernel $`\iota(\mathrm{GL}_n(k'))`$, so $`[E:\ker\pi]=N`$. Splitting the average over $`E`$ by the fibres of $`\pi`$,
```math
N\langle\Phi,\Psi\rangle=\sum_{\sigma\in\Gamma}N\,\frac1{|E|}\sum_{\pi(s)=\sigma}\overline{\Phi(s)}\,\Psi(s).
```
The fibre over $`\sigma=1`$ is $`\iota(\mathrm{GL}_n(k'))`$, and since $`|E|=N\,|\mathrm{GL}_n(k')|`$ its term is $`\langle\Phi\circ\iota,\Psi\circ\iota\rangle`$.

Let $`\sigma\ne1`$. Since $`[k':k]`$ is prime, $`\sigma`$ has fixed field $`k`$ by the fixed field of a nontrivial automorphism in prime degree. Let $`j(\gamma)=(\gamma,1)`$ for $`\gamma\in\mathrm{GL}_n(k)`$, and take a root choice $`r`$ for $`(\pi,\sigma,j)`$ given by [the existence of root choices for general linear groups](grh_exists_is_root_choice_gl.md). That $`\Phi`$ and $`\Psi`$ [descend](../definitions/grh_descends_to.md) to $`F`$ and $`G`$ says exactly that $`\Phi(s)=F([\gamma])`$ and $`\Psi(s)=G([\gamma])`$ whenever $`\pi(s)=\sigma`$ and $`s^{\mathrm{ord}\sigma}=j(\gamma)`$. Being class functions, $`\Phi`$ and $`\Psi`$ are invariant under conjugation by elements of $`\ker\pi`$. Part 2 of [the fibre-mean formula](grh_class_inner_eq_fibre_mean.md) therefore gives
```math
N\,\frac1{|E|}\sum_{\pi(s)=\sigma}\overline{\Phi(s)}\,\Psi(s)=\frac1{|\mathrm{GL}_n(k)|}\sum_{\gamma\in\mathrm{GL}_n(k)}\overline{F([\gamma])}\,G([\gamma])=\langle F,G\rangle_{|n|},
```
where $`\mathrm{GL}_n(k)\cong\mathrm{GL}_{|n|}(k)`$ preserves similarity classes. Summing over the $`N-1`$ elements $`\sigma\ne1`$ gives the formula.

## Formalization

```lean
lemma DescendsTo.card_mul_classInner (hp : (finrank k k').Prime) {F G : Hall k} {Φ Ψ : GalSemidirect
  k k' n → ℂ} (v : IsClassFunction Φ) (w : IsClassFunction Ψ) (l : DescendsTo Φ F) (m :
  DescendsTo Ψ G) : let N : ℂ := Nat.card Gal(k'/k); N * _root_.classInner Φ Ψ = _root_.classInner
    (Φ ∘ SemidirectProduct.inl) (Ψ ∘ SemidirectProduct.inl) + (N - 1) * rankInner (.card n)
    F G :=
```
