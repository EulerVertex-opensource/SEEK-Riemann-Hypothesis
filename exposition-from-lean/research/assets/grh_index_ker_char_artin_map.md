---
type: lemma
title: "The kernel index of a character composed with the finite-idelic Artin map"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity, grh_artin_map_surjective_2, lib_infinite_galois_theory]
uses_definitions: [grh_artin_map_2, grh_is_pro_galois]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "index_ker_char_artinMap"
  module: "Lib.ClassField.Global.NormTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/NormTheorems.lean"
  lines: "56-58"
  statement_hash: "91912e515fb5"
  proof_hash: "2f44c517063e"
---

## Statement

Fix the algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms, and assume that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. This requires that $`\Gamma`$ act faithfully on $`\Omega`$ with fixed field $`K`$, that $`\Omega/K`$ is Galois, that $`\Gamma`$ is a compact, totally disconnected topological group, and that the stabilizer of every $`x\in\Omega`$ is open.

Let $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous group homomorphism, with $`\mathbb Q/\mathbb Z`$ discrete. Let $`L`$ be a number field with a chosen embedding into $`\Omega`$ and a $`K`$-algebra structure for which $`K\to L\to\Omega`$ agrees with the chosen embedding of $`K`$. Assume that the subgroup $`\ker\chi`$, with the inherited topology and restricted action, is a profinite Galois group of $`\Omega/L`$.

Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$, let $`\chi^{\mathrm{ab}}\colon\Gamma^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ be the induced character, and let $`\mathrm{Art}\colon\mathbb A_{K,f}^\times\to\Gamma^{\mathrm{ab}}`$ be the [global Artin map](../definitions/grh_artin_map_2.md) for $`\Gamma`$ on the units of the finite adele ring of $`K`$. Then

```math
\bigl[\mathbb A_{K,f}^\times:\ker(\chi^{\mathrm{ab}}\circ\mathrm{Art})\bigr]=[L:K].
```

## Proof

Classically this is the isomorphism $`I_K/K^\times N_{L/K}I_L\cong\mathrm{Gal}(L/K)`$ of the [global reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md); on finite ideles it follows from the surjectivity of the Artin map. First we identify $`\Gamma`$ with $`\mathrm{Gal}(\Omega/K)`$ endowed with the Krull topology. Because $`\Gamma`$ acts on $`\Omega`$ by field automorphisms fixing $`K`$ pointwise, the action defines a group homomorphism $`\Phi\colon\Gamma\to\mathrm{Gal}(\Omega/K)`$, which is injective by faithfulness. For every finite subextension $`M=K(x_1,\dots,x_n)`$ of $`\Omega/K`$, the preimage $`\Phi^{-1}(\mathrm{Gal}(\Omega/M))=\bigcap_{i=1}^n\mathrm{Stab}_\Gamma(x_i)`$ is a finite intersection of open stabilizers and is therefore open in $`\Gamma`$; since the cosets of such subgroups form a basis for the Krull topology and $`\Phi`$ is a group homomorphism, $`\Phi`$ is continuous. By the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\mathrm{Gal}(\Omega/K)`$ is Hausdorff in the Krull topology. Since $`\Gamma`$ is compact, the image $`\Phi(\Gamma)`$ is compact and hence a closed subgroup of $`\mathrm{Gal}(\Omega/K)`$. Its fixed field in $`\Omega`$ is the fixed field of $`\Gamma`$, which is $`K`$, so the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) gives $`\Phi(\Gamma)=\mathrm{Gal}(\Omega/K)`$. Thus $`\Phi`$ is a continuous bijection from a compact space onto a Hausdorff space, hence an isomorphism of topological groups $`\Gamma\xrightarrow{\sim}\mathrm{Gal}(\Omega/K)`$.

Now $`\Gamma`$ satisfies the hypotheses of [surjectivity of the global Artin map](grh_artin_map_surjective_2.md). Write $`\pi\colon\Gamma\to\Gamma^{\mathrm{ab}}`$ for the quotient map. By [surjectivity of the global Artin map](grh_artin_map_surjective_2.md) and of $`\pi`$, the image of $`\chi^{\mathrm{ab}}\circ\mathrm{Art}`$ is $`\chi^{\mathrm{ab}}(\Gamma^{\mathrm{ab}})=\chi(\Gamma)`$, so by the first isomorphism theorem

```math
\bigl[\mathbb A_{K,f}^\times:\ker(\chi^{\mathrm{ab}}\circ\mathrm{Art})\bigr]=\#\chi(\Gamma)=[\Gamma:\ker\chi].
```

Since $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ is continuous and $`\mathbb Q/\mathbb Z`$ is discrete, $`\ker\chi`$ is a closed subgroup of $`\Gamma`$, so $`\Phi(\ker\chi)`$ is a closed subgroup of $`\mathrm{Gal}(\Omega/K)`$ as $`\Phi`$ is a homeomorphism. Because $`\ker\chi`$ is a profinite Galois group of $`\Omega/L`$, its fixed field in $`\Omega`$ is $`L`$ (identified with its image under the chosen $`K`$-algebra embedding $`L\to\Omega`$), so $`\Omega^{\Phi(\ker\chi)}=L`$. By the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\Phi(\ker\chi)=\mathrm{Gal}(\Omega/L)`$. Since $`K`$ and $`L`$ are number fields, $`L/K`$ is a finite extension, so the same theorem yields

```math
[\Gamma:\ker\chi]=[\mathrm{Gal}(\Omega/K):\mathrm{Gal}(\Omega/L)]=[L:K].
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/NormTheorems.lean#L56-L58)

```lean
lemma index_ker_char_artinMap : ((abelianLift χ).comp (artinMap Γ)).ker.index = finrank K L :=
  eq_fixingSubgroup_of_isProGalois (J := J).2 ▸ ((abelianLift χ).ker.index_comap_of_surjective
  (artinMap_surjective _)).trans (index_comap_of_surjective _ (mk'_surjective _)).symm
```
