---
type: definition
title: "Weight and tame residue characters of an automorphic character"
status: draft
depends_on: [grh_aut_char, grh_cm_type_2, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AutChar.HasWeight"
  module: "Lib.ClassField.HeckeCharacter.CharacterDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterDefs.lean"
  lines: "56-59"
  statement_hash: "dced2583b0a0"
  proof_hash: "1fd16f5fba4e"
uses_definitions: [grh_fin_place, grh_reduce_at_2]
---

## Statement

This definition specifies an integral weight and a family of residue-field characters describing an automorphic character on unitary adeles with integral finite part.

Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md), and write
```math
\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f},
```
where $`V_E^\infty`$ is the set of infinite places of $`E`$.
Let
```math
U(1)(\mathbb A_E)=\{u\in\mathbb A_E:u^*u=1\ \text{and}\ uu^*=1\}.
```
Fix $`\mu\in\widehat{[U(1)]}`$, a [continuous character of the norm-one adeles trivial on diagonal field elements](grh_aut_char.md): a continuous multiplicative map $`U(1)(\mathbb A_E)\to\mathbb S^1`$ that equals $`1`$ whenever the underlying adele belongs to the image of $`E`$ under the [diagonal embedding](grh_to_adele_2.md) $`\iota`$. Fix
```math
e:V_E^\infty\to\mathbb Z,
\qquad
\psi_w:k_w\to\mathbb C
\quad(w\in\Sigma_f(E)),
```
where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, the nonzero primes of $`\mathcal O_E`$, and each $`\psi_w`$ is a multiplicative character: it preserves multiplication and $`1`$ and vanishes on nonunits. Here $`k_w`$ is the residue field of the ring of integers in the $`w`$-adic completion.

We say that $`\mu`$ has weight $`e`$ with tame residue characters $`\psi=(\psi_w)_w`$ if precisely these two conditions hold:

- the set $`\{w:\psi_w\ne1\}`$ is finite;
- for every $`u\in U(1)(\mathbb A_E)`$ whose finite component $`u_f`$ belongs to $`\widehat{\mathcal O}_E`$, one has, viewing $`\mu(u)`$ as a complex number,

  $`\displaystyle \mu(u)=\left(\prod_{v\in V_E^\infty}u_\infty(v)^{e(v)}\right) \prod_w^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).`$

  The condition $`u_f\in\widehat{\mathcal O}_E`$ means that its component at every finite place has valuation at most $`1`$. The reduction map $`\mathrm{red}_w`$ evaluates that integral finite adele at $`w`$ and then takes its residue class. The character $`1`$ is the trivial multiplicative character, equal to $`1`$ on nonzero elements and $`0`$ at zero. The symbol $`\prod^{\mathrm{fin}}`$ denotes the product over the indices where the factor differs from $`1`$ if that set is finite, and $`1`$ otherwise. Integer powers are taken in $`\mathbb C`$, with the convention $`0^{-1}=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/CharacterDefs.lean#L56-L59)

```lean
class AutChar.HasWeight (μ : AutChar E) (e : outParam (_ → ℤ))
    (ψ : outParam (∀ w : FinPlace E, MulChar (ResField w) ℂ)) where
  finite_ramified : {w | ψ w ≠ 1}.Finite
  apply_eq u h : μ.1 u = (∏ v, u.1.1 v ^ e v) * ∏ᶠ w, ψ w (reduceAt w ⟨u.1.2, h⟩)
```
