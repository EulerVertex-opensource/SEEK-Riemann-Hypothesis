---
type: definition
title: "Product of inverted bump functions over the infinite places"
status: draft
depends_on: [grh_g_inf_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "bumpProduct"
  module: "Lib.Adelic.CuspForms.RealConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/RealConvolution.lean"
  lines: "65-67"
  statement_hash: "252f159eeca3"
  proof_hash: "1e0489413c34"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place $`w`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times`$ a sign vector. Put $`J=\mathrm{diag}(s)`$, with the signs viewed in $`\mathbb C`$, and let $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*Jg=J\}`$, where $`g^*`$ denotes the conjugate transpose. Write $`V_E^\infty`$ for the set of infinite places of $`E`$ and $`G_\infty(E,s)=\prod_{w\in V_E^\infty}U(J)`$ for the [archimedean unitary group](grh_g_inf_2.md), with its product topology. For each $`w\in V_E^\infty`$, let $`\alpha_w`$ be a bump function for $`s`$. This means that $`\alpha_w\colon U(J)\to\mathbb C`$ is the restriction of a real $`C^\infty`$ function on the space of complex $`n\times n`$ matrices and has compact topological support in $`U(J)`$.

We write $`\check\alpha`$ for the element of $`C_c(G_\infty(E,s),\mathbb C)`$ whose underlying function is

```math
x=(x_w)_{w\in V_E^\infty}\longmapsto \prod_{w\in V_E^\infty}\alpha_w(x_w^{-1}).
```

The product runs over all infinite places, with the empty product equal to $`1`$. Continuity follows from continuity of coordinate projections, group inversion, each $`\alpha_w`$, and finite multiplication. Compact support uses the compact set $`K=\prod_{w\in V_E^\infty}(\mathrm{tsupp}\alpha_w)^{-1}`$, where $`\mathrm{tsupp}\alpha_w`$ is the closure of the nonzero set and the inverse of a set is its image under group inversion. Each factor set is compact by continuity of inversion, so $`K`$ is compact. If $`x\notin K`$, then $`x_w^{-1}\notin\mathrm{tsupp}\alpha_w`$ for some $`w`$, and the corresponding factor is zero. Thus the function vanishes outside $`K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/RealConvolution.lean#L65-L67)

```lean
/-- For smooth compactly supported functions α_w on U(diag s), one per infinite place w, the
compactly supported continuous function x ↦ ∏_w α_w(x_w⁻¹) on G_∞. -/
noncomputable def bumpProduct (α : _ → Bumps s) := (⟨⟨fun x ↦ ∏ w, (α w).1.1 (x w)⁻¹, by fun_prop⟩,
  .intro (isCompact_univ_pi (α · |>.2.inv)) (by grind [prod_eq_zero_iff,
  image_eq_zero_of_notMem_tsupport, Set.mem_inv])⟩ : C_c(GInf E s, ℂ))
```
