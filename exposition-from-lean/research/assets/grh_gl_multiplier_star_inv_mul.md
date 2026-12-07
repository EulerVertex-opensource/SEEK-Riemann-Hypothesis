---
type: lemma
title: "Finite Weil multiplier of the conjugate transpose of an inverse"
status: draft
source:
  kind: note
depends_on: [grh_v_det_saturating_elem, grh_upsilon_eq_prod_mul_of_v_eq, grh_is_valuation_pair_ohat, grh_smith_normal_form]
uses_definitions: [grh_gl_multiplier, grh_chi_fin, grh_weil_data, grh_saturating_elem, grh_sat, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "glMultiplier_star_inv_mul"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "140-141"
  statement_hash: "f7017b0aa6b6"
  proof_hash: "2aaf0eade1ce"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set. For every $`b\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$ and every choice of [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, one has

```math
\Delta_{\mathrm{GL}}\bigl((b^{-1})^*\bigr)\,\Delta_{\mathrm{GL}}(b)
=|\Delta_{\mathrm{GL}}(b)|^2\,\overline{\chi_f(\det b)}.
```

Here $`\mathbb A_{E,f}`$ is the finite adele ring, $`*`$ is conjugate transpose using the involution induced by CM conjugation on $`E`$, and the bar and absolute value on complex scalars denote complex conjugation and modulus. The [character](../definitions/grh_chi_fin.md) $`\chi_f`$ sends a finite idele $`x`$ to $`\upsilon(\widetilde x)|\widetilde x|_{\mathbb A}^{-1/2}`$, where $`\widetilde x`$ extends $`x`$ by $`1`$ at every infinite place, $`\upsilon`$ is the splitting character of the Weil datum, and $`|\cdot|_{\mathbb A}`$ is the idele norm. The [multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}(g)`$ is $`\chi_f(\det u_g)`$ for the [chosen saturating matrix](../definitions/grh_saturating_elem.md) $`u_g`$, the invertible matrix such that $`u_g`$ and $`gu_g`$ are integral at every finite place and $`u_g^{-1}=l+mg`$ for some matrices $`l,m`$ integral at every finite place.

## Proof

Write $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ for the subring of finite adeles integral at every finite place, and $`M_\iota(\widehat{\mathcal O}_E)`$ for the subring of $`\iota\times\iota`$ matrices with entries in $`\widehat{\mathcal O}_E`$. For each finite place $`w`$ of $`E`$, write $`E_w`$ for the completion at $`w`$, $`\mathcal O_w`$ for its valuation ring, $`q_w`$ for its residue field cardinality, and $`v_w`$ for its multiplicative valuation. First, if two finite ideles $`x,y\in\mathbb A_{E,f}^\times`$ satisfy $`v_w(x_w)=v_w(y_w)`$ at every finite place $`w`$, then $`\chi_f(x)=\chi_f(y)`$. Indeed, applying [splitting character values for ideles with matching finite valuations](grh_upsilon_eq_prod_mul_of_v_eq.md) to the idele $`\widetilde x=(1,x)`$ and the finite idele $`y`$ (using the splitting character $`\upsilon`$ from the [Weil datum](../definitions/grh_weil_data.md) and the fact that every infinite component of $`\widetilde x`$ is $`1`$) yields $`\upsilon(\widetilde x)=\upsilon(\widetilde y)`$. Moreover, at each finite place $`w`$ the local norm $`|a_w|_w`$ is determined by $`v_w(a_w)`$ and $`q_w`$, so $`v_w(x_w)=v_w(y_w)`$ implies $`|x_w|_w=|y_w|_w`$, and since $`\widetilde x`$ and $`\widetilde y`$ both have component $`1`$ at every infinite place, $`|\widetilde x|_{\mathbb A}=|\widetilde y|_{\mathbb A}`$. Thus $`\chi_f(x)=\chi_f(y)`$. Next, if $`g,u\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and $`u`$ [saturates](../definitions/grh_sat.md) $`g`$ relative to $`M_\iota(\widehat{\mathcal O}_E)`$, then $`\Delta_{\mathrm{GL}}(g)=\chi_f(\det u)`$. Indeed, for every finite place $`w`$, evaluation at $`w`$ is a ring homomorphism $`\mathbb A_{E,f}\to E_w`$ carrying $`\widehat{\mathcal O}_E`$ into $`\mathcal O_w`$, so entrywise evaluation shows that $`u_w`$ saturates $`g_w`$ relative to $`M_\iota(\mathcal O_w)`$. Applying [determinant valuation of a saturating matrix at a finite place](grh_v_det_saturating_elem.md) at each finite place $`w`$ (to $`g`$, with local component $`g_w`$ and local saturator $`u_w`$) gives $`v_w((\det u_g)_w)=v_w(\det(u_w))=v_w((\det u)_w)`$, since evaluation at $`w`$ commutes with the determinant. Hence $`\Delta_{\mathrm{GL}}(g)=\chi_f(\det u_g)=\chi_f(\det u)`$.

We next prove the inverse formula $`\Delta_{\mathrm{GL}}(g^{-1})=\chi_f(\det g)\,\Delta_{\mathrm{GL}}(g)`$ for every $`g\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$. Let $`u_g`$ be the chosen saturating matrix of $`g`$, so $`u_g,gu_g\in M_\iota(\widehat{\mathcal O}_E)`$ and $`u_g^{-1}=\ell+mg`$ for some $`\ell,m\in M_\iota(\widehat{\mathcal O}_E)`$. Put $`v=gu_g\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$. Then $`v\in M_\iota(\widehat{\mathcal O}_E)`$, $`g^{-1}v=u_g\in M_\iota(\widehat{\mathcal O}_E)`$, and

```math
v^{-1}=u_g^{-1}g^{-1}=(\ell+mg)g^{-1}=m+\ell g^{-1},
```

with $`m,\ell\in M_\iota(\widehat{\mathcal O}_E)`$. Hence $`gu_g`$ saturates $`g^{-1}`$ relative to $`M_\iota(\widehat{\mathcal O}_E)`$. By independence of $`\Delta_{\mathrm{GL}}`$ from the saturating matrix and the multiplicativity of $`\det`$ and $`\chi_f`$,

```math
\Delta_{\mathrm{GL}}(g^{-1})=\chi_f\bigl(\det(gu_g)\bigr)=\chi_f(\det g)\,\chi_f(\det u_g)=\chi_f(\det g)\,\Delta_{\mathrm{GL}}(g).
```

Next we establish invariance under left and right multiplication by the [integral general linear group](../definitions/grh_int_gl_2.md) $`\mathrm{GL}_\iota(\widehat{\mathcal O}_E)\le\mathrm{GL}_\iota(\mathbb A_{E,f})`$, whose elements are the matrices $`k\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ with $`k,k^{-1}\in M_\iota(\widehat{\mathcal O}_E)`$. For any $`g\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and $`k,k'\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$, write $`u_g^{-1}=\ell+mg`$ with $`\ell,m\in M_\iota(\widehat{\mathcal O}_E)`$ and set $`y=k'^{-1}u_g\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$. Then $`y\in M_\iota(\widehat{\mathcal O}_E)`$, $`(kgk')y=k(gu_g)\in M_\iota(\widehat{\mathcal O}_E)`$, and

```math
y^{-1}=u_g^{-1}k'=(\ell+mg)k'=\ell k'+(mk^{-1})(kgk'),
```

where $`\ell k',mk^{-1}\in M_\iota(\widehat{\mathcal O}_E)`$. Thus $`k'^{-1}u_g`$ saturates $`kgk'`$ relative to $`M_\iota(\widehat{\mathcal O}_E)`$, giving $`\Delta_{\mathrm{GL}}(kgk')=\chi_f(\det k'^{-1})\,\chi_f(\det u_g)`$. Since $`k'^{-1}`$ and $`k'`$ both have entries in $`\widehat{\mathcal O}_E`$, both $`\det k'^{-1}`$ and its inverse $`\det k'`$ lie in $`\widehat{\mathcal O}_E`$; at every finite place $`w`$, this yields $`v_w((\det k'^{-1})_w)\le 1`$ and $`v_w((\det k'^{-1})_w)^{-1}=v_w((\det k')_w)\le 1`$, so $`v_w((\det k'^{-1})_w)=1=v_w(1_w)`$ and hence $`\chi_f(\det k'^{-1})=\chi_f(1)=1`$. Therefore $`\Delta_{\mathrm{GL}}(kgk')=\Delta_{\mathrm{GL}}(g)`$. In particular, for any $`a\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$, its transpose $`a^{\mathsf T}`$ lies in $`\mathrm{GL}_\iota(\mathbb A_{E,f})`$ (with inverse $`(a^{-1})^{\mathsf T}`$) and satisfies $`\Delta_{\mathrm{GL}}(a^{\mathsf T})=\Delta_{\mathrm{GL}}(a)`$: by [the everywhere-integral finite adeles form a valuation pair](grh_is_valuation_pair_ohat.md), $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ is a valuation pair, so [Smith normal form over a valuation pair](grh_smith_normal_form.md) yields $`p,q\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$ and a diagonal matrix $`D`$ over $`\mathbb A_{E,f}`$ with $`a=pDq`$. Transposing gives

```math
a^{\mathsf T}=q^{\mathsf T}Dp^{\mathsf T}=(q^{\mathsf T}p^{-1})\,a\,(q^{-1}p^{\mathsf T}),
```

where $`q^{\mathsf T}p^{-1},q^{-1}p^{\mathsf T}\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$ because transposition preserves $`\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$ over the commutative ring $`\widehat{\mathcal O}_E`$. Bi-invariance then gives $`\Delta_{\mathrm{GL}}(a^{\mathsf T})=\Delta_{\mathrm{GL}}(a)`$.

We now prove the conjugation identity $`\Delta_{\mathrm{GL}}(c^*)=\overline{\Delta_{\mathrm{GL}}(c)}`$ for every $`c\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$. Denote CM conjugation on $`\mathbb A_{E,f}`$ by $`x\mapsto\bar x`$ and its entrywise action on matrices by $`M\mapsto\bar M`$. Since CM conjugation is an automorphism of $`E`$, it permutes the finite places bijectively via $`w\mapsto\bar w`$ and induces isomorphisms $`E_{\bar w}\xrightarrow{\sim}E_w`$ carrying $`\mathcal O_{\bar w}`$ onto $`\mathcal O_w`$, preserving multiplicative valuations via $`v_w(\bar x_w)=v_{\bar w}(x_{\bar w})`$ and preserving residue field cardinalities $`q_{\bar w}=q_w`$. In particular, $`x\mapsto\bar x`$ is a ring automorphism of $`\mathbb A_{E,f}`$ preserving $`\widehat{\mathcal O}_E`$, so $`M\mapsto\bar M`$ is a ring automorphism of $`M_\iota(\mathbb A_{E,f})`$ preserving $`M_\iota(\widehat{\mathcal O}_E)`$. Applying it to the saturation relations for $`u_c`$ and $`c`$ shows that $`\overline{u_c}\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ saturates $`\bar c\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ relative to $`M_\iota(\widehat{\mathcal O}_E)`$. Since $`c^*=(\bar c)^{\mathsf T}`$, transposition invariance and independence of the saturating matrix give

```math
\Delta_{\mathrm{GL}}(c^*)=\Delta_{\mathrm{GL}}\bigl((\bar c)^{\mathsf T}\bigr)=\Delta_{\mathrm{GL}}(\bar c)=\chi_f(\det\overline{u_c})=\chi_f(\overline{\det u_c}),
```

where the last equality holds because the ring homomorphism $`x\mapsto\bar x`$ commutes with the determinant. Set $`a=\det u_c\in\mathbb A_{E,f}^\times`$ and $`\widetilde a=(1,a)\in\mathbb A_E^\times`$. Because CM conjugation on $`\mathbb A_E^\times`$ acts by complex conjugation at each infinite place (fixing $`1`$) and by CM conjugation on $`\mathbb A_{E,f}^\times`$, we have $`\widetilde{\bar a}=\overline{\widetilde a}`$. By the defining properties of the [Weil datum](../definitions/grh_weil_data.md), $`\upsilon`$ takes values in the unit circle $`\{z\in\mathbb C:|z|=1\}`$ and satisfies $`\upsilon(\overline{\widetilde a})=\upsilon(\widetilde a)^{-1}`$, which equals $`\overline{\upsilon(\widetilde a)}`$ since $`z^{-1}=\bar z`$ on the unit circle. Moreover, at every finite place $`w`$ the identities $`v_w(\bar a_w)=v_{\bar w}(a_{\bar w})`$ and $`q_{\bar w}=q_w`$ give $`|\bar a_w|_w=|a_{\bar w}|_{\bar w}`$; reindexing the finite-place product by the bijection $`w\mapsto\bar w`$ (while every infinite component is $`1`$) yields $`|\overline{\widetilde a}|_{\mathbb A}=|\widetilde a|_{\mathbb A}`$. Because each component $`a_w`$ is nonzero and only finitely many factors differ from $`1`$, $`|\widetilde a|_{\mathbb A}`$ is a positive real number, so $`\bigl(\sqrt{|\widetilde a|_{\mathbb A}}\bigr)^{-1}`$ is real and fixed by complex conjugation. Consequently,

```math
\Delta_{\mathrm{GL}}(c^*)=\chi_f(\bar a)=\upsilon(\overline{\widetilde a})\,\bigl(\sqrt{|\overline{\widetilde a}|_{\mathbb A}}\bigr)^{-1}=\overline{\upsilon(\widetilde a)}\,\bigl(\sqrt{|\widetilde a|_{\mathbb A}}\bigr)^{-1}=\overline{\chi_f(a)}=\overline{\Delta_{\mathrm{GL}}(c)}.
```

Finally, applying the conjugation identity with $`c=b^{-1}`$ and the inverse formula to $`b`$ gives

```math
\Delta_{\mathrm{GL}}\bigl((b^{-1})^*\bigr)\,\Delta_{\mathrm{GL}}(b)
=\overline{\Delta_{\mathrm{GL}}(b^{-1})}\,\Delta_{\mathrm{GL}}(b)
=\overline{\chi_f(\det b)\,\Delta_{\mathrm{GL}}(b)}\,\Delta_{\mathrm{GL}}(b)
=\overline{\chi_f(\det b)}\,\overline{\Delta_{\mathrm{GL}}(b)}\,\Delta_{\mathrm{GL}}(b).
```

Since $`\bar z z=|z|^2`$ for $`z\in\mathbb C`$, this equals $`|\Delta_{\mathrm{GL}}(b)|^2\,\overline{\chi_f(\det b)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L140-L141)

```lean
/-- For b, b′ in GL_ι(𝔸_f) with b′ the conjugate transpose of b⁻¹, one has Δ_f(b′)Δ_f(b) =
|Δ_f(b)|² · conj χ_f(det b), where χ_f = υ|·|^(−1/2). -/
lemma glMultiplier_star_inv_mul : glMultiplier (star b⁻¹) * glMultiplier b = ‖glMultiplier
  b‖ ^ 2 * conj (chiFin b.det) := by grind [glMultiplier_star, glMultiplier_inv, Complex.conj_mul']
```
