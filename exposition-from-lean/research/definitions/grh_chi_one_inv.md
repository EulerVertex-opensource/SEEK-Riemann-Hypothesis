---
type: definition
title: "The ℓ-adic normalizing character attached to an auxiliary pair"
status: draft
depends_on: [grh_has_weight, grh_aux_pair_a, grh_padic_iso, grh_aux_pair_2, grh_has_weight_to_algebraic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chiOneInv"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "68-68"
  statement_hash: "48be991b464d"
  proof_hash: "2b01d57aca67"
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_e, grh_to_cyclo_field, grh_splitting_char, grh_avatar]
---

## Statement

Let $`\ell`$ be a prime natural number, $`P`$ a [parameter record](grh_parameters_2.md), and $`D`$ an [admissible datum](grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field attached](grh_data_e.md) to $`D`$, with its [chosen cyclotomic embedding](grh_to_cyclo_field.md) into $`\Omega=\overline{\mathbb Q}`$. Use the CM type $`\Phi`$ consisting of the embeddings $`E\hookrightarrow\mathbb C`$ extending the given inclusion of the parameter field $`K=\mathbb Q(i\sqrt d)`$, where $`d`$ is the prime in $`P`$. For this CM type take the [Weil datum](../assets/grh_gap_inst_weil_data_e.md) $`\mathcal W_E`$ supplied by $`P`$ at the exponent $`s`$ of $`D`$. Fix the [chosen field isomorphism](grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`I`$ and $`J`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,I,J)`$, with signs $`\varepsilon_O`$. Write $`R=|I|`$ and $`q=|\{i\in I:\varepsilon_O(i)=-1\}|`$.

Let $`\upsilon`$ be the [splitting character](grh_splitting_char.md) of $`\mathcal W_E`$, and write $`\upsilon_{U(1)}`$ for its restriction to the norm-one ideles. The [auxiliary character](grh_aux_pair_a.md) of $`O`$ formed with this datum is $`a_O=\upsilon_{U(1)}^q`$. If a norm-one idele $`u`$ has integral finite part, its inverse $`\bar u`$ also has integral finite part, so every finite component is a unit. Since $`|u_v|=1`$ at each infinite place, the splitting-character formula gives $`a_O^{-1}(u)=\prod_{v\mid\infty}u_v^{-q}`$. Thus $`a_O^{-1}`$ has [weight](grh_has_weight.md) $`-q`$ at every infinite place and trivial tame characters. We write $`\chi_{O,\ell}^{-1}`$ for the [chosen](grh_avatar.md) $`\ell`$-adic avatar of the algebraic Hecke character $`(\upsilon_{U(1)}^{-q})^{\mathrm{alg}}_{-R,0}`$, the [algebraic Hecke character attached to the weighted norm-one character](grh_has_weight_to_algebraic.md) $`\upsilon_{U(1)}^{-q}`$ with integer parameters $`k=-R`$ and $`j=0`$. Explicitly, this algebraic Hecke character is the pair $`(\theta,m)`$. For every finite idele $`x\in(\mathbb A_{E,f})^\times`$, its finite character is

```math
\theta(x)=\upsilon_{U(1)}(x/\bar x)^{-q}\,\upsilon(x)^R\,\lvert x\rvert_{\mathbb A_f}^{R/2}.
```

Here finite ideles are included in the full ideles with archimedean component $`1`$, $`\bar x`$ is CM conjugation, and $`\lvert x\rvert_{\mathbb A_f}^{R/2}`$ is the $`R`$th power of the positive square root of the finite idele norm $`\lvert x\rvert_{\mathbb A_f}`$. For each infinite place $`v`$, let $`\Phi_v`$ be the chosen complex embedding in the CM type. The infinity type is

```math
m(\Phi_v)=R-q,\qquad m(\overline{\Phi_v})=q.
```

The resulting $`\chi_{O,\ell}^{-1}`$ is a continuous multiplicative homomorphism $`\mathrm{Gal}(\Omega/E)\to\overline{\mathbb Q}_\ell^{\times}`$. For every finite idele $`x`$ and every $`g\in\mathrm{Gal}(\Omega/E)`$ whose class in the topological abelianization is the global Artin image of $`x`$, the chosen avatar satisfies

```math
\chi_{O,\ell}^{-1}(g)=\iota_\ell(\theta(x))\prod_{\sigma:E\hookrightarrow\mathbb C}(\iota_\ell\circ\sigma)_{\mathrm{ad}}(x)^{m(\sigma)}.
```

The map $`(\iota_\ell\circ\sigma)_{\mathrm{ad}}`$ takes the component of the finite adele at the place induced by $`\iota_\ell\circ\sigma`$ and applies the continuous extension of that embedding to the completion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L68-L68)

```lean
/-- The ℓ-adic avatar of the algebraic character bc(υ^{−r₋})·υ^r·|·|^{r/2}, r the rank of W and
r₋ its number of signs −1; it normalises representations of forms on V. -/
abbrev chiOneInv := (HasWeight.inv (μ := O.a).toAlgebraic (-card r) 0).avatar
```
