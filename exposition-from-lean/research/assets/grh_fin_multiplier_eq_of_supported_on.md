---
type: lemma
title: "The finite multiplier for support on disjoint conjugate sets"
status: draft
source:
  kind: note
depends_on: [grh_gl_multiplier_mul, grh_gl_multiplier_star_inv_mul]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_supported_on, grh_cut_gl, grh_fin_multiplier, grh_gl_multiplier, grh_chi_fin, grh_weil_data, grh_saturating_elem, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finMultiplier_eq_of_supportedOn"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "195-200"
  statement_hash: "780d774b957a"
  proof_hash: "6eac14a0151e"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and $`G_f(E,\iota)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of matrices $`g\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$ satisfying $`g^*g=I`$, where $`*`$ is conjugate transpose for the adelic involution. Write $`\Delta_{\mathrm{GL}}`$ for the [multiplier of an invertible finite adelic matrix](../definitions/grh_gl_multiplier.md) on $`\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$, $`\Delta_f`$ for its restriction to $`G_f(E,\iota)`$, the [finite multiplier](../definitions/grh_fin_multiplier.md), and $`\chi_f`$ for the [norm-normalized character](../definitions/grh_chi_fin.md) on the finite ideles $`(\mathbb A_{E,f})^\times`$. Thus $`\chi_f(x)=\upsilon(\widetilde x)|\widetilde x|_{\mathbb A}^{-1/2}`$, where $`\upsilon`$ is the splitting character and $`\widetilde x`$ extends $`x`$ by $`1`$ at every infinite place. For $`h\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$, the definition of $`\Delta_{\mathrm{GL}}(h)`$ is $`\chi_f(\det u_h)`$, where $`u_h`$ is the [chosen saturating matrix](../definitions/grh_saturating_elem.md), the invertible matrix such that $`u_h`$ and $`hu_h`$ are integral at every finite place and $`u_h^{-1}=L+Mh`$ for some matrices $`L,M`$ integral at every finite place.

Let $`S`$ be a set of finite places of $`E`$ such that $`S\cap\overline S=\varnothing`$, where $`\overline S=\{\bar w:w\in S\}`$. Let $`g\in G_f(E,\iota)`$ satisfy $`g_w=I`$ at every finite place $`w\notin S\cup\overline S`$. Set $`a=e_Sg+(1-e_S)I\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$, where $`e_S`$ is the finite adele with component $`1`$ at places in $`S`$ and $`0`$ elsewhere. Then, as an equality in $`\mathbb C`$,

```math
\Delta_f(g)=\bigl|\Delta_{\mathrm{GL}}(a)\bigr|^2\,\overline{\chi_f(\det a)}.
```

## Proof

For a finite place $`w`$, write $`x_w`$ for the component of an adelic matrix $`x`$ in $`\mathrm{GL}_{\iota}(E_w)`$. The idempotent $`e_S`$ gives the [endomorphism](../definitions/grh_cut_gl.md) $`h\mapsto e_Sh+(1-e_S)`$ of the adelic general linear group. By the local evaluation of an idempotent cut, the component $`a_w`$ is $`g_w`$ for $`w\in S`$ and $`I`$ otherwise.

Set $`b=(a^{-1})^*`$. Let $`c_w\colon E_{\bar w}\to E_w`$ be the ring homomorphism induced by CM conjugation, and use the same notation for its entrywise action on matrices. Evaluation at $`\bar w`$ preserves inverses because it is a group homomorphism. The evaluation of the conjugate transpose at conjugate finite places therefore gives $`b_w=c_w(a_{\bar w}^{-1})^{\mathsf T}`$. The corresponding local identity for finite adelic unitary matrices likewise gives $`g_w=c_w(g_{\bar w}^{-1})^{\mathsf T}`$. Consequently $`b_w=g_w`$ when $`\bar w\in S`$, and $`b_w=I`$ otherwise.

If $`w\in S`$, disjointness gives $`\bar w\notin S`$, so $`b_w=I`$ and $`a_w=g_w`$. If $`w\in\overline S`$, then $`\bar w\in S`$ and $`w\notin S`$, so $`b_w=g_w`$ and $`a_w=I`$. Outside $`S\cup\overline S`$ both factors are $`I`$, and the support hypothesis gives $`g_w=I`$ there. Thus $`(ba)_w=g_w`$ at every finite place, and at least one of $`b_w,a_w`$ is the identity at every such place. Since finite-place evaluations determine an invertible adelic matrix, the underlying adelic matrix of $`g`$ equals $`ba`$.

By definition $`\Delta_f(g)=\Delta_{\mathrm{GL}}(ba)`$. The local identity condition on the two factors is exactly the hypothesis of [the multiplicativity](grh_gl_multiplier_mul.md) of $`\Delta_{\mathrm{GL}}`$ for disjoint local supports, so $`\Delta_{\mathrm{GL}}(ba)=\Delta_{\mathrm{GL}}(b)\Delta_{\mathrm{GL}}(a)`$. Applying [the formula](grh_gl_multiplier_star_inv_mul.md) for $`\Delta_{\mathrm{GL}}`$ of the conjugate transpose of an inverse to $`a`$ identifies this product with $`|\Delta_{\mathrm{GL}}(a)|^2\,\overline{\chi_f(\det a)}`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L195-L200)

```lean
/-- Let S be a set of finite places disjoint from S̄, and g in G_f supported on S ∪ S̄. If a
equals g above S and 1 elsewhere, then Δ_f(g) = |Δ_f(a)|² · conj χ_f(det a). -/
lemma finMultiplier_eq_of_supportedOn {S} (hS : S.IsConjDisjoint) {g : Gf E ι} (hg :
  g ∈ Gf.supportedOn ι S) : let a := cutGL (idem_mul_self S) g.1; finMultiplier g = ‖glMultiplier
    a‖ ^ 2 * conj (chiFin a.det) := by rw [finMultiplier, congrArg glMultiplier (GL_ext_evalAt _),
  glMultiplier_mul, glMultiplier_star_inv_mul] <;> intro w <;> by_cases w ∈ S <;> by_cases star w ∈
  S <;> simp_all [Gf.atPlace, map_evalAt_cutGL, -coe_units_inv, Units.ext_iff,
  evalAt_star_GL (star_star _), -star_inv, Set.disjoint_left]; apply g.atPlace_star
```
