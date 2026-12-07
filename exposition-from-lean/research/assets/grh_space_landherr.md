---
type: lemma
title: "Landherr’s theorem for Hermitian spaces with adelic frames"
status: draft
source:
  kind: note
depends_on: [lib_landherr_hasse_principle_hermitian, grh_is_hermitian_j]
uses_definitions: [grh_space_2, grh_signed_space, grh_to_adele_2, grh_std_form_2, grh_norm_neg_one_idele]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.landherr"
  module: "Lib.Adelic.Landherr.Landherr"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Landherr/Landherr.lean"
  lines: "82-86"
  statement_hash: "8ef1171f1aa9"
  proof_hash: "bbe0cd3806f3"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity, and fix, for each infinite place $`w`$ of $`E`$, a complex embedding $`\Phi_w`$ inducing $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$. Write $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ for the adele ring, and write $`J_{\mathbb A}`$ for the entrywise image of a matrix $`J`$ under the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota`$ defined by the $`\Phi_w`$ at infinity and the canonical embedding into the finite adeles. The notation $`\dagger`$ denotes conjugate transpose for the CM involution on $`E`$ or the corresponding involution on its adeles.

Let $`V=(J_V,x_V)`$ and $`W=(J_W,x_W)`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus, for $`U\in\{V,W\}`$, the data are $`J_U\in M_n(E)`$ and $`x_U\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying

```math
x_U^\dagger(J_U)_{\mathbb A}x_U=J_{s,\mathbb A},
```

where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity in $`M_n(\mathbb A_{E,f})`$. Then there exists $`a\in\mathrm{GL}_n(E)`$ such that

```math
a^\dagger J_Va=J_W.
```

## Proof

Let $`F`$ be the maximal real subfield of $`E`$, so that $`E/F`$ is quadratic and its nontrivial automorphism is the CM involution. The cited result compares two Hermitian forms place by place. Here each space is encoded by a matrix $`J_U`$ together with an adelic frame $`x_U`$ that carries it to the standard form, so the local invariants are read off from the frame. The hypothesis that $`E`$ contains a primitive $`5040`$th root of unity is not needed.

**The forms are Hermitian and nondegenerate.** For $`U\in\{V,W\}`$, the relation $`x_U^\dagger(J_U)_{\mathbb A}x_U=J_{s,\mathbb A}`$ with $`x_U`$ invertible shows that $`(J_U)_{\mathbb A}`$ is invertible and equal to its conjugate transpose, because $`J_{s,\mathbb A}`$ is. Since $`\iota`$ is injective and commutes with the involutions, $`J_U`$ is invertible and $`J_U^\dagger=J_U`$. So $`J_U`$ defines a nondegenerate Hermitian form $`h_U`$ on $`E^n`$.

**Local isometry at every place of $`F`$.** Let $`v`$ be a place of $`F`$ and $`E_v=E\otimes_FF_v=\prod_{w\mid v}E_w`$, with the involution induced by that of $`E`$. If $`v`$ is finite, the components of $`x_U`$ at the places $`w\mid v`$ form a matrix $`x_{U,v}\in\mathrm{GL}_n(E_v)`$, and the finite part of the defining relation gives $`x_{U,v}^\dagger J_Ux_{U,v}=I_n`$. So $`h_{U,v}`$ is isometric over $`E_v`$ to the unit form, for $`U=V`$ and $`U=W`$. If $`v`$ is infinite, it is real, since $`F`$ is totally real, and the single place $`w`$ above it is complex because $`E`$ is totally complex. The embedding $`\Phi_w`$ identifies $`E_v`$ with $`\mathbb C`$, and the CM involution with complex conjugation. The $`w`$-component of the defining relation gives $`x_{U,w}^\dagger\,\Phi_w(J_U)\,x_{U,w}=\mathrm{diag}(s)`$, so $`h_{U,v}`$ is isometric to the form $`\mathrm{diag}(s)`$ for both $`U`$. Hence $`h_{V,v}`$ and $`h_{W,v}`$ are isometric over $`E_v`$ at every place $`v`$ of $`F`$.

**Conclusion.** By [Landherr's theorem](../library/landherr_aquivalenz_hermitescher/assets/lib_landherr_hasse_principle_hermitian.md), $`h_V`$ and $`h_W`$ are isometric over $`E`$. In matrix form, an isometry from $`h_W`$ to $`h_V`$ is a matrix $`a\in\mathrm{GL}_n(E)`$ with $`a^\dagger J_Va=J_W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Landherr/Landherr.lean#L82-L86)

```lean
/-- Landherr's theorem: over stably unramified E (`StablyUnram`), two spaces V, W with the same
signs have isometric hermitian matrices: aᴴ J_V a = J_W for some a in GL_n(E).

Known result: Landherr's Hasse principle for hermitian forms; weak approximation for unitary
groups. -/
lemma Space.landherr : ∃ a : GL n E, a.1ᴴ * V.J * a = W.J := by
  choose a H using fun V : Space E n s ↦ exists_rat_frame_of_adelic (s := s) .univ ⟨V.isHermitian_J,
    (gram_mul_of_gram_eq V.3 (gram_inv_of_gram_eq (signedSpace ..).3)).trans (by simp)⟩
  have u V := isUnit_of_mul_isUnit_right ((H V).substr (by simp))
  use (u V).unit / (u W).unit, gram_mul_of_gram_eq (H V) (gram_inv_of_gram_eq (H W))
```
