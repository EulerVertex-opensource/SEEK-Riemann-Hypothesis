---
type: lemma
title: "Inversion conjugates the finite adelic multiplier"
status: draft
source:
  kind: note
depends_on: [grh_is_valuation_pair_ohat, grh_smith_normal_form, grh_v_det_saturating_elem, grh_upsilon_eq_prod_mul_of_v_eq]
uses_definitions: [grh_fin_multiplier, grh_gl_multiplier, grh_weil_data, grh_chi_fin, grh_sat, grh_saturating_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finMultiplier_inv"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "172-173"
  statement_hash: "4eb90e1204da"
  proof_hash: "7afb79bcd5e4"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`G_f(E,\iota)`$ for the subgroup of $`\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$ consisting of matrices $`g`$ with $`g^*g=I`$, where $`g^*`$ is the conjugate transpose for the involution induced by CM conjugation. Let $`\Delta_f`$ be the [finite multiplier](../definitions/grh_fin_multiplier.md), the restriction to this subgroup of the [multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ of an invertible finite adelic matrix. Then for every $`g\in G_f(E,\iota)`$,

```math
\Delta_f(g^{-1})=\overline{\Delta_f(g)}.
```

## Proof

For $`g\in G_f(E,\iota)`$ the relation $`g^*g=I`$ gives $`g^{-1}=g^*`$, so $`\Delta_f(g^{-1})=\Delta_{\mathrm{GL}}(g^*)`$. It therefore suffices to show that $`\Delta_{\mathrm{GL}}(b^*)=\overline{\Delta_{\mathrm{GL}}(b)}`$ for every $`b\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$.

Write $`S=M_\iota(\widehat{\mathcal O}_E)`$, and let $`\chi_f`$ be the [norm-normalized character of the finite ideles](../definitions/grh_chi_fin.md). If $`x,y\in\mathbb A_{E,f}^\times`$ satisfy $`v_w(x_w)=v_w(y_w)`$ at every finite place $`w`$, then $`\chi_f(x)=\chi_f(y)`$: their extensions $`\widetilde x=(1,x)`$ and $`\widetilde y=(1,y)`$ agree at every infinite place, so [splitting character values for ideles with matching finite valuations](grh_upsilon_eq_prod_mul_of_v_eq.md) gives $`\upsilon(\widetilde x)=\upsilon(\widetilde y)`$, and the local norms $`|x_w|_w=|y_w|_w`$ depend only on the valuations $`v_w`$, so $`|\widetilde x|_{\mathbb A}=|\widetilde y|_{\mathbb A}`$. Consequently, if $`a,z\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ are such that $`z`$ [saturates](../definitions/grh_sat.md) $`a`$ relative to $`S`$, then $`\Delta_{\mathrm{GL}}(a)=\chi_f(\det z)`$: evaluating at each finite place $`w`$ maps $`\widehat{\mathcal O}_E`$ into $`\mathcal O_w`$ and hence preserves saturation, so $`z_w`$ saturates $`a_w`$ relative to $`M_\iota(\mathcal O_w)`$, and [determinant valuation of a saturating matrix at a finite place](grh_v_det_saturating_elem.md) gives $`v_w((\det u_a)_w)=v_w(\det(z_w))=v_w((\det z)_w)`$ for every finite place $`w`$, whence $`\Delta_{\mathrm{GL}}(a)=\chi_f(\det u_a)=\chi_f(\det z)`$.

Next, $`\Delta_{\mathrm{GL}}(K_1 a K_2)=\Delta_{\mathrm{GL}}(a)`$ for any $`a\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and $`K_1,K_2\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$. Indeed, let $`u_a`$ be the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of $`a`$, with $`u_a^{-1}=\ell+ma`$ for $`\ell,m\in S`$, and put $`v=K_2^{-1}u_a`$. Then $`v\in S`$, $`(K_1 a K_2)v=K_1(au_a)\in S`$, and

```math
v^{-1}=u_a^{-1}K_2=(\ell K_2)+(mK_1^{-1})(K_1 a K_2)
```

with $`\ell K_2,mK_1^{-1}\in S`$, so $`v`$ saturates $`K_1 a K_2`$ relative to $`S`$. Since $`K_2`$ and $`K_2^{-1}`$ have entries in $`\widehat{\mathcal O}_E`$, $`\det K_2\in\widehat{\mathcal O}_E^\times`$ has valuation $`1`$ at every finite place, so $`\chi_f(\det K_2)=\chi_f(1)=1`$ and

```math
\Delta_{\mathrm{GL}}(K_1 a K_2)=\chi_f(\det(K_2^{-1}u_a))=\chi_f(\det K_2)^{-1}\chi_f(\det u_a)=\Delta_{\mathrm{GL}}(a).
```

Now let $`b\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and let $`u=u_b`$ be its chosen saturating matrix relative to $`S`$, with $`u^{-1}=\ell+mb`$ ($`\ell,m\in S`$). Because CM conjugation is a ring automorphism of $`\mathbb A_{E,f}`$ preserving $`\widehat{\mathcal O}_E`$, entrywise conjugation preserves $`S`$, so $`\bar u`$ saturates $`\bar b`$ relative to $`S`$ (with $`\bar u^{-1}=\bar\ell+\bar m\bar b`$) and hence $`\Delta_{\mathrm{GL}}(\bar b)=\chi_f(\det\bar u)`$. By [the valuation pair property of the integral finite adeles](grh_is_valuation_pair_ohat.md) and [Smith normal form over a valuation pair](grh_smith_normal_form.md), there exist $`k_1,k_2\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$ and a diagonal matrix $`D`$ over $`\mathbb A_{E,f}`$ such that $`\bar b=k_1 D k_2`$. Since $`D^{\mathsf T}=D`$, taking transposes yields

```math
b^*=(\bar b)^{\mathsf T}=k_2^{\mathsf T}Dk_1^{\mathsf T}=(k_2^{\mathsf T}k_1^{-1})\,\bar b\,(k_2^{-1}k_1^{\mathsf T}).
```

Both $`k_2^{\mathsf T}k_1^{-1}`$ and $`k_2^{-1}k_1^{\mathsf T}`$ lie in $`\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$, so bi-invariance gives $`\Delta_{\mathrm{GL}}(b^*)=\Delta_{\mathrm{GL}}(\bar b)=\chi_f(\det\bar u)`$.

Finally, entrywise conjugation is a ring homomorphism, so $`\det\bar u=\overline{\det u}`$, and extending by $`1`$ at all infinite places gives $`\widetilde{\det\bar u}=\overline{\widetilde{\det u}}`$. Put $`x=\widetilde{\det u}\in\mathbb A_E^\times`$. By the defining properties of the splitting character $`\upsilon`$ in the [Weil datum](../definitions/grh_weil_data.md), $`\upsilon(\bar x)=\upsilon(x)^{-1}`$, and since $`\upsilon`$ takes values in $`\mathrm U(1)`$, $`\upsilon(x)^{-1}=\overline{\upsilon(x)}`$. For the idele norm, every infinite component of $`x`$ is $`1`$, while CM conjugation permutes the finite places bijectively via isometric isomorphisms $`E_w\xrightarrow{\sim} E_{\bar w}`$ preserving local norms, so $`|\bar x|_{\mathbb A}=|x|_{\mathbb A}`$. Since $`(\sqrt{|x|_{\mathbb A}})^{-1}`$ is real, we conclude that

```math
\Delta_{\mathrm{GL}}(b^*)=\chi_f(\det\bar u)=\upsilon(\bar x)\,\bigl(\sqrt{|\bar x|_{\mathbb A}}\bigr)^{-1}=\overline{\upsilon(x)}\,\bigl(\sqrt{|x|_{\mathbb A}}\bigr)^{-1}=\overline{\chi_f(\det u)}=\overline{\Delta_{\mathrm{GL}}(b)},
```

and therefore $`\Delta_f(g^{-1})=\Delta_{\mathrm{GL}}(g^*)=\overline{\Delta_f(g)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L172-L173)

```lean
/-- For g in the finite adelic unitary group G_f, Δ_f(g⁻¹) is the complex conjugate of Δ_f(g). -/
lemma finMultiplier_inv : finMultiplier g⁻¹ = conj (finMultiplier g) :=
  .trans congr(glMultiplier $(Units.ext (U.inv_val_eq_conjTranspose g))) glMultiplier_star
```
