---
type: lemma
title: "Extending an invariant irreducible character to a semidirect product"
status: draft
source:
  kind: note
depends_on: [grh_irreducible_criteria_of_is_class_function]
uses_definitions: [grh_is_irr_char_2, grh_class_inner]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsIrrChar.extend_semidirect"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "98-113"
---

## Statement

Let $`G`$ and $`\Gamma`$ be finite groups and $`\alpha\colon\Gamma\to\mathrm{Aut}(G)`$ a homomorphism, and let $`\iota\colon G\to G\rtimes_\alpha\Gamma`$ be the inclusion of the first factor. Let $`Y\colon G\to\mathbb C`$ be an [irreducible character](../definitions/grh_is_irr_char_2.md) of $`G`$ that is $`\Gamma`$-invariant, $`Y(\alpha(\sigma)g)=Y(g)`$ for all $`\sigma\in\Gamma`$ and $`g\in G`$. Let $`\Phi`$ be an integral virtual character of $`G\rtimes_\alpha\Gamma`$, that is, $`\Phi\in\mathrm{vchar}_{\mathbb Z}(G\rtimes_\alpha\Gamma)`$, such that, for the [averaged conjugate pairing](../definitions/grh_class_inner.md),

```math
|\Gamma|\,\langle\Phi,\Phi\rangle=\langle\Phi\circ\iota,\Phi\circ\iota\rangle+(|\Gamma|-1),
```

and let $`m\in\mathbb Z`$ satisfy $`\langle Y,\Phi\circ\iota\rangle=1+|\Gamma|\,m`$. Then the function on $`G\rtimes_\alpha\Gamma`$ that equals $`Y(g)`$ at $`(g,1)`$ and $`\Phi(g,\sigma)`$ at $`(g,\sigma)`$ with $`\sigma\ne1`$ is an irreducible character of $`G\rtimes_\alpha\Gamma`$.

## Proof

Write $`H=G\rtimes_\alpha\Gamma`$, $`N=|\Gamma|`$, $`f`$ for the function in question, and $`I`$ for the function equal to $`Y(g)`$ at $`(g,1)`$ and to $`0`$ off $`\iota(G)`$. Both are class functions on $`H`$: conjugation in $`H`$ preserves $`\iota(G)`$, acts on it through conjugation in $`G`$ and the automorphisms $`\alpha(\sigma)`$, which preserve the class function $`Y`$, and $`\Phi`$ is a class function because it is a virtual character. For any functions $`u,w`$ on $`H`$, splitting the average over $`H`$ according to whether the $`\Gamma`$-component is $`1`$ gives
```math
\mathbb E_{x\in H}\bigl(u(x)\text{ if }x\in\iota(G),\ w(x)\text{ otherwise}\bigr)=\mathbb E_{H}w+\frac{\mathbb E_{G}(u\circ\iota)-\mathbb E_{G}(w\circ\iota)}{N}.
```
We verify the hypotheses of part (1) of [the criteria for irreducible characters](grh_irreducible_criteria_of_is_class_function.md) for $`f`$ with the auxiliary function $`I`$.

By the displayed formula, $`\langle I,f\rangle_H=\langle Y,Y\rangle_G/N=1/N\ne0`$, and, using the hypothesis on $`\langle\Phi,\Phi\rangle`$,
```math
\langle f,f\rangle_H=\langle\Phi,\Phi\rangle_H+\frac{1-\langle\Phi\circ\iota,\Phi\circ\iota\rangle_G}{N}=\frac{(N-1)+1}{N}=1 .
```
Also $`f(1)=Y(1)>0`$.

Let $`\chi`$ be a character of $`H`$ with $`\langle\chi,I\rangle_H\ne0`$ and $`\chi(1)\langle\chi,I(\cdot\,y)\rangle_H=\langle\chi,I\rangle_H\chi(y)`$ for all $`y`$. Put $`\psi=\chi\circ\iota`$, a character of $`G`$, and $`n=\langle Y,\psi\rangle_G`$, a nonnegative integer since $`Y`$ is irreducible; then $`\langle\chi,I\rangle_H=n/N`$, so $`n\ne0`$. For $`y=\iota(g)`$, only $`x\in\iota(G)`$ contribute to $`\langle\chi,I(\cdot\,y)\rangle_H`$, and
```math
N\langle\chi,I(\cdot\,\iota(g))\rangle_H=\mathbb E_{t\in G}\overline{\psi(t)}\,Y(tg)=\mathbb E_{u\in G}\overline{Y(u)}\,\psi(ug)=\frac{n\,Y(g)}{Y(1)}.
```
The middle equality substitutes $`u=(tg)^{-1}`$ and uses $`\overline{\phi(x)}=\phi(x^{-1})`$ for characters (conjugate values on inverse elements) together with $`\psi(g t^{-1})=\psi(t^{-1}g)`$; the last is condition 3 in the definition of an [irreducible character](../definitions/grh_is_irr_char_2.md), applied to $`Y`$ and $`h=\psi`$. The hypothesis on $`\chi`$ then gives $`\chi(1)\,n\,Y(g)/Y(1)=n\,\psi(g)`$, so $`\psi=(\chi(1)/Y(1))\,Y`$, and in particular $`n=\chi(1)/Y(1)`$. Hence, by the displayed formula and $`\langle Y,\Phi\circ\iota\rangle_G=1+Nm`$,
```math
\langle\chi,f\rangle_H=\langle\chi,\Phi\rangle_H+\frac{n-n(1+Nm)}{N}=\langle\chi,\Phi\rangle_H-nm,
```
which is an integer because $`\Phi\in\mathrm{vchar}_{\mathbb Z}(H)`$ pairs integrally with characters. The criterion now shows that $`f`$ is an irreducible character of $`H`$.

## Formalization

```lean
lemma IsIrrChar.extend_semidirect (hY : IsIrrChar Y) (hs : ∀ σ g, Y (α σ g) = Y g) {Φ} (v :
  Φ ∈ virtualChars ℤ _) (h1 : Nat.card Γ * classInner Φ Φ =
  classInner (Φ ∘ inl) (Φ ∘ inl) + (Nat.card Γ - 1)) (m : ℤ) (ha : classInner Y (Φ ∘
  inl) = 1 + Nat.card Γ * m) : IsIrrChar fun x : G ⋊[α] Γ ↦ ite (x.2 = 1) (Y x.1) (Φ x) :=
```
