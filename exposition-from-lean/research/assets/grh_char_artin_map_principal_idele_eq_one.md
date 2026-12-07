---
type: lemma
title: "Artin reciprocity for principal finite ideles and characters trivial on complex conjugations"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity, grh_artin_reciprocity]
uses_definitions: [grh_is_complex_conj, grh_artin_map_2, grh_cyclic_class]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "char_artinMap_principalIdele_eq_one"
  module: "Lib.ClassField.Global.ArtinReciprocity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/ArtinReciprocity.lean"
  lines: "122-124"
  statement_hash: "317e61e78fb7"
  proof_hash: "49d6f7f217f2"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`\Gamma`$ be a topological group acting on $`\Omega`$ by field automorphisms. Assume that $`\Omega/K`$ is Galois, that $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, that $`\Gamma`$ is compact and totally disconnected, and that the stabilizer of each element of $`\Omega`$ is open.

Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$. Let $`\mathrm{Art}`$ be the [global Artin homomorphism](../definitions/grh_artin_map_2.md) from the group of finite ideles $`\mathbb A_{K,f}^\times`$ to $`\Gamma^{\mathrm{ab}}`$, and let $`x\mapsto x_f`$ be the diagonal homomorphism $`K^\times\to\mathbb A_{K,f}^\times`$. For every continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ with discrete target and every $`x\in K^\times`$, assume that $`\chi(c)=0`$ for every $`c\in\Gamma`$ for which there exists a field embedding $`j\colon\Omega\hookrightarrow\mathbb C`$ satisfying $`j(c\cdot y)=\overline{j(y)}`$ for all $`y\in\Omega`$. Then the character $`\chi^{\mathrm{ab}}`$ induced on $`\Gamma^{\mathrm{ab}}`$, with $`\mathbb Q/\mathbb Z`$ written multiplicatively, satisfies
```math
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(x_f)\bigr)=1.
```

## Proof

In the classical [global reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md) on full ideles, $`x\in K^\times`$ has trivial symbol, and the archimedean components of $`x`$ contribute complex conjugations. On finite ideles this is replaced by the cohomological [reciprocity law](grh_artin_reciprocity.md), whose hypothesis that an open subgroup contains all complex conjugations takes the place of the archimedean factors; we verify its hypotheses.

Let $`U=\ker\chi`$, an open subgroup of $`\Gamma`$ because $`\chi`$ is continuous with discrete target. By hypothesis $`U`$ contains every complex conjugation. The [cyclic class](../definitions/grh_cyclic_class.md) $`\delta\chi\cup x`$ is represented by the cocycle $`(g,h)\mapsto\mathrm{carry}(\chi(g),\chi(h))\,x`$. For $`g,h\in U`$ both representatives $`\{\chi(g)\}`$ and $`\{\chi(h)\}`$ are $`0`$, so the carry is $`0`$, and the restriction of $`\delta\chi\cup x`$ to $`U`$ is represented by the zero cocycle. The reciprocity law with $`\xi=\chi`$ gives $`\chi^{\mathrm{ab}}(\mathrm{Art}(x_f))=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/ArtinReciprocity.lean#L122-L124)

```lean
/-- Artin reciprocity: if χ kills all complex conjugations, then χ kills the Artin image of the
principal finite idele of every x ∈ K^×.

Known result: Global class field theory: Albert–Brauer–Hasse–Noether, reciprocity, existence,
norms. -/
lemma char_artinMap_principalIdele_eq_one χ x (h : ∀ c, IsComplexConj c → χ.1 c = 0) :
    abelianLift χ (artinMap Γ (principalIdele x)) = 1 :=
  artin_reciprocity _ h (((cyclicClass_spec χ).1 _).2 ⟨x, rfl⟩)
```
