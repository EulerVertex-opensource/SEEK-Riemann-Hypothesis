---
type: lemma
title: "The Local Artin Symbol of a Uniformizer Is the Class of an Inverse Arithmetic Frobenius"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_law, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_local_artin, grh_is_local_galois, grh_is_local_artin_2, grh_is_frob_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.exists_frob_inv_eq_localArtin"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "132-135"
  statement_hash: "5474cef4cac9"
  proof_hash: "9694815ba554"
---

## Statement

Let $`K`$ be a number field with a chosen embedding $`\iota\colon K\hookrightarrow\Omega`$, where $`\Omega`$ is the fixed algebraic closure of $`\mathbb Q`$. Let $`w`$ be a finite place of $`K`$, viewed as a nonzero prime ideal of $`\mathcal O_K`$, and write $`K_w`$ for the completion and $`q_w=|\mathcal O_K/w|`$ for the residue field cardinality. Let $`\Gamma`$ be a compact, totally disconnected topological group acting on $`\Omega`$ by field automorphisms as the Galois group of the Galois extension $`\Omega/K`$, with open stabilizers of every element of $`\Omega`$.

Let $`A`$ be a valuation subring of $`\Omega`$ lying over $`w`$, in the sense that $`\iota(a)\in\mathfrak m_A`$ if and only if $`a\in w`$ for every $`a\in\mathcal O_K`$. Write $`D_A`$ for the subgroup of $`\Gamma`$ stabilizing $`A`$ and $`[g]`$ for the image of $`g\in D_A`$ in the topological abelianization $`D_A^{\mathrm{ab}}`$. Let $`\mathrm{Art}_{K_w,A}\colon K_w^\times\to D_A^{\mathrm{ab}}`$ be the chosen [local Artin map](../definitions/grh_local_artin.md).

For every $`x\in K_w^\times`$ with $`v_w(x)=\exp(-1)`$ in the normalized multiplicative valuation of $`K_w`$, there exists $`s\in D_A`$ such that
```math
s(a)-a^{q_w}\in\mathfrak m_A\quad\text{for every }a\in A,
\qquad
\mathrm{Art}_{K_w,A}(x)=[s^{-1}].
```

## Proof

By [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), for every finite unramified extension of $`K_w`$ the norm residue symbol of a uniformizer is the Frobenius automorphism. The element $`x`$ is a uniformizer of $`K_w`$, since $`v_w(x)=\exp(-1)`$, so its norm residue symbol acts on the maximal unramified extension of $`K_w`$ as the arithmetic Frobenius.

Item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$, applied to $`A`$, identifies $`D_A`$ with $`\mathrm{Gal}(\overline{K_w}/K_w)`$, and hence $`D_A^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K_w^{\mathrm{ab}}/K_w)`$. Choose $`s\in D_A`$ whose class corresponds to the norm residue symbol of $`x`$. Let $`a\in A`$. Since $`s\in D_A`$ stabilizes $`A`$, it is a ring automorphism of $`A`$ and therefore stabilizes its unique maximal ideal $`\mathfrak m_A`$. If $`a\in\mathfrak m_A`$, then $`s(a)\in\mathfrak m_A`$, and $`a^{q_w}\in\mathfrak m_A`$ because $`q_w=|\mathcal O_K/w|>0`$, so $`s(a)-a^{q_w}\in\mathfrak m_A`$. If $`a\notin\mathfrak m_A`$, its residue class $`\bar a\in A/\mathfrak m_A`$ is nonzero. Because $`A/\mathfrak m_A`$ is an algebraic closure of the finite residue field $`\mathcal O_K/w`$ of cardinality $`q_w`$ (item 3 of the same result), $`\bar a`$ lies in a finite extension $`\mathbb F_{q_w^n}`$ and therefore satisfies $`\bar a^{\,q_w^n-1}=1`$. Since $`q_w^n-1`$ is coprime to the residue characteristic, the $`q_w^n-1`$ roots of $`X^{q_w^n-1}-1`$ in $`\Omega`$ lie in $`A`$ and reduce bijectively onto $`\mathbb F_{q_w^n}^\times`$; thus there is a $`(q_w^n-1)`$-th root of unity $`\zeta\in A`$ with $`a-\zeta\in\mathfrak m_A`$. Under the embedding $`\Omega\hookrightarrow\overline{K_w}`$ of item 1, $`K_w(\zeta)/K_w`$ is a finite unramified extension, so the restriction of $`s`$ to $`K_w(\zeta)`$ is the arithmetic Frobenius and sends $`\zeta`$ to $`\zeta^{q_w}`$. Since $`s`$ stabilizes $`\mathfrak m_A`$ and $`a\equiv\zeta\pmod{\mathfrak m_A}`$, it follows that $`s(a)-a^{q_w}=s(a-\zeta)+(\zeta^{q_w}-a^{q_w})\in\mathfrak m_A`$. Thus $`s(a)-a^{q_w}\in\mathfrak m_A`$ for every $`a\in A`$. By the relation recorded in [The Local Artin Map at a Finite Place](../definitions/grh_local_artin.md), $`\mathrm{Art}_{K_w,A}`$ is the norm residue symbol followed by inversion, so $`\mathrm{Art}_{K_w,A}(x)=[s]^{-1}=[s^{-1}]`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L132-L135)

```lean
/-- For A lying over w and a uniformiser x of K_w, the local Artin symbol of x is the class of s⁻¹
for some arithmetic Frobenius s in the decomposition group of A. -/
lemma exists_frob_inv_eq_localArtin {x} (hx : v x.1 = exp (-1)) : ∃ s : decompGroup Γ A, IsFrob A
  w.q s.1 ∧ localArtin Γ A w x = s⁻¹ := (h.exists_isCompletionEmb Γ).elim fun _ ⟨_, _, _, ⟨F⟩⟩ ↦
  ((h.isLocalArtin_localArtin F).1.exists_frob_of_isUniformiser (F.isUniformiser_iff.2 hx)).imp
  fun _ ↦ .imp_left (F.residueCard_eq ▸ F.comap_eq ▸ ·.map F.equivariant)
```
