---
type: lemma
title: "Sign law for the Artin image of a principal finite idele"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity, grh_char_artin_map_principal_idele_eq_one]
uses_definitions: [grh_is_complex_conj, grh_artin_map_2, grh_to_hom, lib_local_global_artin_maps]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "char_artinMap_principalIdele_eq_one_iff"
  module: "Lib.ClassField.Global.ArtinReciprocity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/ArtinReciprocity.lean"
  lines: "134-141"
  statement_hash: "dbcac7637b2c"
  proof_hash: "596247ece847"
---

## Statement

Let $`K`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`\Gamma`$ be a compact, totally disconnected topological group acting on $`\Omega`$ as the Galois group of $`\Omega/K`$, with open stabilizers of elements of $`\Omega`$. Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$, and let $`\mathrm{Art}`$ be the [global Artin map](../definitions/grh_artin_map_2.md) from the finite ideles of $`K`$ to $`\Gamma^{\mathrm{ab}}`$. Call $`c\in\Gamma`$ a complex conjugation if there is a field embedding $`j\colon\Omega\hookrightarrow\mathbb C`$ such that $`j(c\cdot x)=\overline{j(x)}`$ for every $`x\in\Omega`$.

Let $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous character, with $`\mathbb Q/\mathbb Z`$ discrete. Assume that $`\chi(c)\ne 0`$ for every complex conjugation $`c\in\Gamma`$. Write $`\chi^{\mathrm{ab}}`$ for the character induced on $`\Gamma^{\mathrm{ab}}`$, using additive notation for its values. Then for every $`b\in K^\times`$, with $`b_f`$ the diagonal finite idele attached to $`b`$,

```math
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(b_f)\bigr)=0
\quad\Longleftrightarrow\quad
N_{K/\mathbb Q}(b)>0.
```

## Proof

By the reciprocity law, the Artin image of $`b_f`$ is the product of the archimedean local symbols of $`b`$, which are complex conjugations at the real places where $`b`$ is negative; the hypothesis on $`\chi`$ makes each of them contribute $`\tfrac12`$.

**Setting up.** The action identifies $`\Gamma`$ with $`G_K=\mathrm{Gal}(\Omega/K)`$ as topological groups (a continuous bijective homomorphism from a compact group onto a Hausdorff one; preimages of the basic open subgroups $`\mathrm{Gal}(\Omega/K(z))`$ are stabilizers, hence open), and $`\Gamma^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$. Let $`r_K\colon I_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ be the global norm residue symbol, which is the map $`\mathrm{Art}_K=\prod_v\mathrm{Art}_v`$ of [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md). For a finite idele $`a`$ write $`\iota(a)\in I_K`$ for the idele with the same finite components and component $`1`$ at the archimedean places. By the relation recorded in the definition of the [global Artin homomorphism](../definitions/grh_artin_map_2.md), $`\mathrm{Art}(a)=r_K(\iota(a))^{-1}`$.

**The Artin image of $`b_f`$.** Let $`b\in K^\times`$ and write its principal idele as $`b=\iota(b_f)\,b_\infty`$, where $`b_\infty`$ has component $`b`$ at the archimedean places and $`1`$ at the finite ones. Part 1 of [Artin's global reciprocity law for ideles](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md) gives $`r_K(b)=1`$, hence

```math
\mathrm{Art}(b_f)=r_K(\iota(b_f))^{-1}=r_K(b_\infty)=\prod_{v\mid\infty}\mathrm{Art}_v(b).
```

At a complex place $`\mathrm{Art}_v`$ is trivial. Let $`v`$ be a real place, given by the real embedding $`\sigma_v`$, and let $`j\colon\Omega\hookrightarrow\mathbb C`$ be an embedding extending $`\sigma_v`$; it defines a place of $`\Omega`$ above $`v`$ whose decomposition group is $`\{1,c_j\}`$, where $`c_j`$ is the element acting on $`\Omega`$ by $`z\mapsto j^{-1}(\overline{j(z)})`$. By the cited definition, $`\mathrm{Art}_v(b)`$ is the image of $`c_j`$ if $`\sigma_v(b)<0`$ and is $`1`$ if $`\sigma_v(b)>0`$. Thus, if $`r`$ is the number of real places $`v`$ with $`\sigma_v(b)<0`$ and $`c_v`$ denotes $`c_{j}`$ for such a $`v`$,

```math
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(b_f)\bigr)=\sum_{v\text{ real},\ \sigma_v(b)<0}\chi(c_v).
```

**The value of $`\chi`$ on complex conjugations.** Each $`c_v`$ satisfies $`j(c_v\cdot z)=\overline{j(z)}`$ for every $`z\in\Omega`$, so it is a complex conjugation in the sense of the statement, and $`\chi(c_v)\ne0`$ by hypothesis. Since $`c_v^2=1`$, we have $`2\chi(c_v)=0`$ in $`\mathbb Q/\mathbb Z`$, so $`\chi(c_v)=\tfrac12`$. Therefore

```math
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(b_f)\bigr)=\frac r2\quad\text{in }\mathbb Q/\mathbb Z,
```

which is $`0`$ exactly when $`r`$ is even.

**The sign of the norm.** The norm $`N_{K/\mathbb Q}(b)`$ is the product of $`\sigma(b)`$ over all embeddings $`\sigma\colon K\hookrightarrow\mathbb C`$. The two embeddings belonging to a complex place contribute $`|\sigma(b)|^2>0`$, and the real places contribute $`\prod_v\sigma_v(b)`$, whose sign is $`(-1)^r`$. Hence $`N_{K/\mathbb Q}(b)>0`$ exactly when $`r`$ is even, which by the previous paragraph is exactly when $`\chi^{\mathrm{ab}}(\mathrm{Art}(b_f))=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/ArtinReciprocity.lean#L134-L141)

```lean
/-- Sign law: let K be a number field and χ a continuous character of its Galois group Γ
non-trivial on every complex conjugation in Γ. Then for b in K^×, χ(Art b) is trivial
exactly when the norm of b to ℚ is positive. -/
lemma char_artinMap_principalIdele_eq_one_iff {χ} (h : ∀ c, IsComplexConj c → χ.1 c ≠ 0) b :
  abelianLift χ (artinMap Γ (principalIdele b)) = 1 ↔ 0 < Algebra.norm ℚ b.1 :=
  (artin_reciprocity_cyclotomic ⟨.refl⟩).elim fun ξ ⟨e, l⟩ ↦ (div_eq_one.1 (.trans (by
  rcases artinMap _ _; rfl) (char_artinMap_principalIdele_eq_one (χ - ξ) b fun c g ↦ sub_eq_zero.2 (
  have k χ := (Fin.exists_fin_two.1 (exists_ofZMod ((two_nsmul _).trans (map_mul_eq_one (toHom χ)
  g.mul_self)))).resolve_left ∘ (map_zero _).trans_ne ∘ .symm
  (k _ (h c g)).symm.trans (k _ (nomatch g.cycCharMod_eq_neg_one.symm.trans <|
    e.le ·)))))).congr_left.trans (l b)
```
