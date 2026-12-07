---
type: definition
title: "Projection onto the vacuum above a set of finite places, restricted to the finite part"
status: draft
depends_on: [grh_space_2, grh_proj_on, grh_weil_data, grh_std_form_2, grh_fin_heis_op, grh_vac_elem, grh_space_finite_part]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOnFinPart"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "351-352"
  statement_hash: "b69b80a5b583"
  proof_hash: "b1eb757c907a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the adelic image of $`J`$ and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Let $`S`$ be any subset of the finite places of $`E`$.

Write $`\varrho_f(y)`$ for the [finite Heisenberg operator](grh_fin_heis_op.md) on $`\mathcal S(V)`$ indexed by $`y\in\mathbb A_{E,f}^{n}`$, and write $`\varphi^\circ_V`$ for the [vacuum vector](grh_vac_elem.md) in $`\mathcal S(V)`$. The [finite part](grh_space_finite_part.md) is the complex linear span

```math
\mathcal W_f(V)=\mathrm{span}_{\mathbb C}\{\varrho_f(y)\varphi^\circ_V:y\in\mathbb A_{E,f}^{n}\}.
```

Let $`L=\widehat{\mathcal O}_E^{\,n}`$ be the standard lattice in $`\mathbb A_{E,f}^{n}`$ and let $`\mu`$ be the additive Haar measure normalized by $`\mu(L)=1`$. Put $`A=S\cup\overline S`$ and let $`e_A`$ be the finite adele with component $`1`$ at the places in $`A`$ and $`0`$ elsewhere. The [finite-place averaging operator](grh_proj_on.md) on the ambient space is the strong integral

```math
P_V^S=\int_{L}\varrho_f(e_Ay)\,d\mu(y),
```

where $`e_A`$ multiplies each coordinate of $`y`$. Here the strong integral is the bounded complex-linear operator given by $`f\mapsto\int_L\varrho_f(e_Ay)f\,d\mu(y)`$ when that map is bounded and complex-linear. Otherwise it is an unspecified bounded complex-linear operator. The vector integral is taken to be zero for a nonintegrable integrand.

We write $`P^S_V|_{\mathcal W_f(V)}`$ for the complex-linear endomorphism

```math
\mathcal W_f(V)\longrightarrow\mathcal W_f(V),\qquad f\longmapsto P_V^S f,
```

formed by restricting the underlying linear map of $`P_V^S`$ in both domain and codomain. The fact that [the projection onto a set of finite places preserves the finite part](../assets/grh_proj_on_mem_finite_part.md) supplies the required codomain membership $`P_V^S f\in\mathcal W_f(V)`$ for every $`f\in\mathcal W_f(V)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L351-L352)

```lean
/-- The projection `Space.projOn` on the vectors that are vacua above S, restricted to an
endomorphism of the finite part `Space.finitePart` of 𝒮(V). -/
abbrev Space.projOnFinPart {s} (V : Space E n s) S := (V.projOn S).1.restrict fun _ ↦
  projOn_mem_finitePart
```
