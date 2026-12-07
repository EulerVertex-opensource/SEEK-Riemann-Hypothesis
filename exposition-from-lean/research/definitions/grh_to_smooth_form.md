---
type: definition
title: "Inclusion of level forms into smooth forms of weight (κ, e)"
status: draft
depends_on: [grh_std_space_2, grh_level_form, grh_cm_type_2, grh_level_places, grh_place_at, grh_space_forms]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.toSmoothForm"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "96-97"
  statement_hash: "a49b2b29bbad"
  proof_hash: "b4c473db5860"
uses_definitions: []
---

## Statement

We consider the canonical inclusion of the space of level forms into the space of smooth forms of weight $`(\kappa,e)`$, as a $`\mathbb{C}`$-linear map.

**Scope and conventions.** $`E`$ is a field equipped with a [CM type](grh_cm_type_2.md), $`n`$ is a finite set, and $`\mathsf P`$ is a [level-places datum](grh_level_places.md) on $`E`$. $`H`$ is a subgroup of $`\prod_i \mathrm{GL}_n(k_{w_i})`$, where $`k_{w_i}`$ is the residue field at the [place](grh_place_at.md) $`w_i`$ of $`\mathsf P`$. $`\chi: H\to\mathbb{C}`$ is a monoid homomorphism, where $`\mathbb{C}`$ carries its multiplicative structure. Since $`H`$ is a group, $`\chi`$ takes values in $`\mathbb{C}^\times`$. The weight data are $`\kappa:V_E^\infty\to\mathbb{N}\to\mathbb{N}`$ and $`e:V_E^\infty\to\mathbb{Z}`$.

Write $`\mathcal A_{\kappa,e}`$ for the space of [level forms](grh_level_form.md) for $`(\mathsf P,H,\chi,\kappa,e)`$, and $`\mathcal{A}=\mathcal A_{(\kappa,e)}(I_n)`$ for the space of [forms of weight](grh_space_forms.md) $`(\kappa,e)`$ on the [standard definite space](grh_std_space_2.md) $`I_n`$. By definition, $`\mathcal A_{\kappa,e}`$ is the level space of the right translation $`R_{\kappa,e}`$ for the level $`K`$ and the character $`\chi\circ r`$, where $`r`$ is the reduction map on $`K`$, with the induced $`\mathbb{C}`$-module structure.

**Definition.** We write $`\mathcal A_{\kappa,e}\hookrightarrow\mathcal A`$ for the submodule inclusion

```math
\mathcal A_{\kappa,e}\longrightarrow_{\mathbb{C}}\mathcal{A},\qquad \varphi\longmapsto\varphi,
```

that is, $`\varphi`$ is sent to itself, viewed as an element of $`\mathcal A`$. This map is additive and $`\mathbb{C}`$-homogeneous. Since $`\mathcal A_{\kappa,e}`$ is a $`\mathbb{C}`$-submodule of $`\mathcal{A}`$ and the map is its inclusion, the map is injective.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L96-L97)

```lean
def LevelForm.toSmoothForm : S.LevelForm H χ κ e →ₗ[ℂ] (stdSpace E n).forms (κ, e) :=
  Submodule.subtype _
```
