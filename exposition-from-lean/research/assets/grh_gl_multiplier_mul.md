---
type: lemma
title: "Multiplicativity of the finite Weil multiplier for disjoint local supports"
status: draft
source:
  kind: note
depends_on: [grh_v_det_saturating_elem, grh_upsilon_eq_prod_mul_of_v_eq]
uses_definitions: [grh_gl_multiplier, grh_saturating_elem, grh_weil_data, grh_chi_fin, grh_sat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "glMultiplier_mul"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "123-126"
  statement_hash: "684bea7cef91"
  proof_hash: "e29e53be3412"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`\iota`$ be a finite index set. Let $`b,b'\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. For each finite place $`w`$, write $`g_w\in\mathrm{GL}_{\iota}(E_w)`$ for the component of an adelic matrix $`g`$ in the completion $`E_w`$. Suppose that for every finite place $`w`$, either $`b_w=I`$ or $`b'_w=I`$. Then the [finite Weil multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ satisfies

```math
\Delta_{\mathrm{GL}}(bb')=\Delta_{\mathrm{GL}}(b)\Delta_{\mathrm{GL}}(b').
```

## Proof

For each $`g\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$, let $`u_g`$ be its [chosen saturating matrix](../definitions/grh_saturating_elem.md) and put $`d_g=\det u_g\in\mathbb A_{E,f}^{\times}`$, so that $`\Delta_{\mathrm{GL}}(g)=\chi_f(d_g)`$, where $`\chi_f`$ is the [norm-normalized character of the finite ideles](../definitions/grh_chi_fin.md). Since $`\chi_f`$ is a monoid homomorphism, $`\Delta_{\mathrm{GL}}(b)\Delta_{\mathrm{GL}}(b')=\chi_f(d_b)\chi_f(d_{b'})=\chi_f(d_b d_{b'})`$, so it suffices to show that $`\chi_f(d_{bb'})=\chi_f(d_b d_{b'})`$.

For each finite place $`w`$ of $`E`$, write $`\mathcal O_w`$ for the valuation ring of $`E_w`$ and $`v_w`$ for its multiplicative valuation, with values in the multiplicative copy of $`\mathbb Z`$ with zero adjoined so that a uniformizer has valuation $`\exp(-1)`$. First, if $`x,y\in\mathbb A_{E,f}^{\times}`$ satisfy $`v_w(x_w)=v_w(y_w)`$ at every finite place $`w`$, then $`\chi_f(x)=\chi_f(y)`$. Indeed, let $`\widetilde x=(1,x)`$ and $`\widetilde y=(1,y)`$ be their extensions to $`\mathbb A_E^{\times}`$ with component $`1`$ at every infinite place. Applying [splitting character values for ideles with matching finite valuations](grh_upsilon_eq_prod_mul_of_v_eq.md) to the idele $`\widetilde x`$ and the finite idele $`y`$ gives $`\upsilon(\widetilde x)=(\prod_{w\mid\infty} 1/|1|)\,\upsilon(\widetilde y)=\upsilon(\widetilde y)`$. Moreover, at each finite place $`w`$, the components $`x_w,y_w`$ lie in $`E_w^{\times}`$ and the local norm $`|a|_w`$ of a nonzero element $`a\in E_w`$ is determined by $`v_w(a)`$ (specifically $`|a|_w=q_w^{n}`$ when $`v_w(a)=\exp(n)`$, where $`q_w`$ is the cardinality of the residue field at $`w`$), so $`v_w(x_w)=v_w(y_w)`$ implies $`|x_w|_w=|y_w|_w`$ for every finite place $`w`$ and hence $`|\widetilde x|_{\mathbb A}=\prod_{w\text{ finite}}|x_w|_w=\prod_{w\text{ finite}}|y_w|_w=|\widetilde y|_{\mathbb A}`$. Therefore $`\chi_f(x)=\upsilon(\widetilde x)\,(\sqrt{|\widetilde x|_{\mathbb A}})^{-1}=\upsilon(\widetilde y)\,(\sqrt{|\widetilde y|_{\mathbb A}})^{-1}=\chi_f(y)`$.

It therefore suffices to verify that $`v_w((d_{bb'})_w)=v_w((d_b d_{b'})_w)`$ at every finite place $`w`$. Fix a finite place $`w`$. Since evaluation at $`w`$ is a ring homomorphism $`\mathbb A_{E,f}\to E_w`$ mapping $`\widehat{\mathcal O}_E`$ into $`\mathcal O_w`$, it preserves matrix products, inverses, and determinants; in particular, $`(bb')_w=b_w b'_w`$, $`(d_b d_{b'})_w=(d_b)_w(d_{b'})_w`$, and $`(d_{bb'})_w=\det((u_{bb'})_w)`$. Since $`u_{bb'}`$ [saturates](../definitions/grh_sat.md) $`bb'`$ relative to $`\mathrm M_{\iota}(\widehat{\mathcal O}_E)`$, we have $`u_{bb'},(bb')u_{bb'}\in\mathrm M_{\iota}(\widehat{\mathcal O}_E)`$ and $`u_{bb'}^{-1}=L+M(bb')`$ for some $`L,M\in\mathrm M_{\iota}(\widehat{\mathcal O}_E)`$; applying evaluation at $`w`$ entrywise gives $`(u_{bb'})_w,(bb')_w(u_{bb'})_w\in\mathrm M_{\iota}(\mathcal O_w)`$ and $`(u_{bb'})_w^{-1}=L_w+M_w(bb')_w`$ with $`L_w,M_w\in\mathrm M_{\iota}(\mathcal O_w)`$, so $`(u_{bb'})_w\in\mathrm{GL}_{\iota}(E_w)`$ saturates $`(bb')_w`$ relative to $`\mathrm M_{\iota}(\mathcal O_w)`$. Also, the identity matrix $`I\in\mathrm{GL}_{\iota}(E_w)`$ saturates $`I`$ relative to $`\mathrm M_{\iota}(\mathcal O_w)`$, since $`I,I\cdot I\in\mathrm M_{\iota}(\mathcal O_w)`$ and $`I^{-1}=I+0\cdot I`$ with $`I,0\in\mathrm M_{\iota}(\mathcal O_w)`$.

Now consider the two cases given by the hypothesis at $`w`$. If $`b_w=I`$, then the [determinant valuation of a saturating matrix at a finite place](grh_v_det_saturating_elem.md), applied to $`b`$ with $`x=y=I`$, gives $`v_w((d_b)_w)=v_w(\det I)=1`$. At the same time, $`(bb')_w=b_w b'_w=b'_w`$, so $`(u_{bb'})_w`$ saturates $`b'_w`$ relative to $`\mathrm M_{\iota}(\mathcal O_w)`$; applying the [determinant valuation of a saturating matrix at a finite place](grh_v_det_saturating_elem.md) to $`b'`$ with $`x=b'_w`$ and $`y=(u_{bb'})_w`$ gives $`v_w((d_{b'})_w)=v_w(\det((u_{bb'})_w))=v_w((d_{bb'})_w)`$. Since $`v_w`$ is multiplicative,

```math
v_w\bigl((d_{bb'})_w\bigr)=v_w\bigl((d_{b'})_w\bigr)=v_w\bigl((d_b)_w\bigr)\,v_w\bigl((d_{b'})_w\bigr)=v_w\bigl((d_b d_{b'})_w\bigr).
```

Symmetrically, if $`b'_w=I`$, applying the [determinant valuation of a saturating matrix at a finite place](grh_v_det_saturating_elem.md) to $`b'`$ with $`x=y=I`$ gives $`v_w((d_{b'})_w)=v_w(\det I)=1`$, while $`(bb')_w=b_w`$ means $`(u_{bb'})_w`$ saturates $`b_w`$ relative to $`\mathrm M_{\iota}(\mathcal O_w)`$, so the same result applied to $`b`$ with $`x=b_w`$ and $`y=(u_{bb'})_w`$ yields $`v_w((d_b)_w)=v_w(\det((u_{bb'})_w))=v_w((d_{bb'})_w)`$. Again,

```math
v_w\bigl((d_{bb'})_w\bigr)=v_w\bigl((d_b)_w\bigr)=v_w\bigl((d_b)_w\bigr)\,v_w\bigl((d_{b'})_w\bigr)=v_w\bigl((d_b d_{b'})_w\bigr).
```

Thus $`v_w((d_{bb'})_w)=v_w((d_b d_{b'})_w)`$ for every finite place $`w`$, which gives $`\chi_f(d_{bb'})=\chi_f(d_b d_{b'})`$ and hence $`\Delta_{\mathrm{GL}}(bb')=\Delta_{\mathrm{GL}}(b)\Delta_{\mathrm{GL}}(b')`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L123-L126)

```lean
/-- If b, b′ in GL_n(𝔸_f) are such that at every finite place at least one of them has component
1, then Δ_f(bb′) = Δ_f(b)Δ_f(b′). -/
lemma glMultiplier_mul (h : ∀ w, b.map (evalAt w) = 1 ∨ b'.map (evalAt w) = 1) :
  glMultiplier (b * b') = glMultiplier b * glMultiplier b' :=
  (chiFin_congr (by cases h · <;> simp [*, v_det_saturatingElem _ ∘ .of_mem,
  ((saturatingElem (b * b')).2.map_evalAt _).v_det_saturatingElem])).trans (map_mul ..)
```
