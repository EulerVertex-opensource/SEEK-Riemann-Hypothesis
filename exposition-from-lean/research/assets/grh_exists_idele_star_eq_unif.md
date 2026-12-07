---
type: lemma
title: "A finite idele with prescribed conjugate uniformizers and inverse modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_uniformizer_2, grh_split_tame_char, grh_eval_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_idele_star_eq_unif"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "160-165"
  statement_hash: "ebd5d998278f"
  proof_hash: "c522e23f1273"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`\mu`$ be an integer-valued function on its infinite places. Fix a [split tame character](../definitions/grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$ and write $`S`$ for its finite set of finite places. Write $`\bar v`$ for the conjugate of a finite place $`v`$, $`E_w`$ for the completion at $`w`$, $`\varpi_w\in E_w^\times`$ for the [chosen uniformizer](../definitions/grh_uniformizer_2.md) at $`w`$, and $`q_w`$ for the cardinality of the residue field at $`w`$. Let $`x\mapsto x_S`$ be component evaluation into $`\prod_{w\in S}E_w`$, and write $`\lvert\cdot\rvert_{\mathbb A_f}`$ for the absolute value of a finite idele, the real-valued adelic modulus evaluated with all infinite components set to $`1`$. There exists a finite idele $`c\in\mathbb A_{E,f}^\times`$ such that
```math
\bigl(\forall v\text{ a finite place of }E,\ \bar v\notin S\ \Longrightarrow\ c_v=1\bigr),\qquad
(\bar c)_S=(\varpi_w)_{w\in S},\qquad
\lvert c^{-1}\rvert_{\mathbb A_f}=\prod_{w\in S}q_w,
```
where $`\bar c`$ denotes conjugation on finite ideles and the product on the right is taken in $`\mathbb R`$.

## Proof

Take $`c=\bar d`$ with $`d=\prod_{w\in S}[\varpi_w]_w`$, where $`[\varpi_w]_w`$ is the finite idele with component $`\varpi_w`$ at $`w`$ and $`1`$ at every other finite place. Conjugation on finite ideles moves the component at $`w`$ to $`\bar w`$, so $`c`$ has component $`\overline{\varpi_w}`$ at $`\bar w`$ for $`w\in S`$ and $`1`$ elsewhere, which gives the first condition, and $`\bar c=d`$ gives the second. Conjugation preserves the modulus, so $`\lvert c^{-1}\rvert_{\mathbb A_f}=\lvert d\rvert_{\mathbb A_f}^{-1}=\prod_{w\in S}q_w`$, because each uniformizer $`\varpi_w`$ has absolute value $`q_w^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L160-L165)

```lean
lemma exists_idele_star_eq_unif : ∃ c, (∀ v, star v ∉ 𝔠.S → c.1 v = 1) ∧ evalPlaces 𝔠.S (star c.1) =
  ϖ.1 ∧ finIdeleAbs c⁻¹ = ∏ i : 𝔠.S, ↑i.1.q := by
  use star (∏ i : 𝔠.S, locIdele _ (uniformizer i)), ?_,
    funext (by simp_all [evalPlaces, Finset.prod_eq_single ·,
    eq_comm, ϖ]) <;> simp [← _root_.evalAt_apply, star_locIdele, norm_locField_eq_q_zpow]
  simp +contextual (disch := aesop)
```
