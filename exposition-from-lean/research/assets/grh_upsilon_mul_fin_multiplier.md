---
type: lemma
title: "Complex conjugation of the finite adelic multiplier"
status: draft
source:
  kind: note
depends_on: [grh_fin_multiplier_inv]
uses_definitions: [grh_fin_multiplier, grh_chi_fin, grh_weil_data, grh_gl_multiplier, grh_saturating_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "upsilon_mul_finMultiplier"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "189-191"
  statement_hash: "6ce5ebadbbfc"
  proof_hash: "f02cbcf105b6"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place, and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota`$ be a finite index set, possibly empty. Write $`\upsilon`$ for the splitting character in the Weil datum, viewed as a complex-valued character, and $`\Delta_f(g)`$ for the [finite adelic multiplier](../definitions/grh_fin_multiplier.md), obtained by applying the [multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ to the underlying invertible matrix of $`g`$. For every $`g\in G_f(E,\iota)`$, the group of invertible $`\iota\times\iota`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$, one has
```math
\upsilon\bigl((1,\det g)\bigr)\,\Delta_f(g)=\overline{\Delta_f(g)}.
```
Here $`g^*`$ is conjugate transpose for the CM involution on the finite adeles, $`\det g`$ is a finite idele, and $`a\mapsto(1,a)`$ extends a finite idele by putting $`1`$ at each infinite place.

## Proof

Let $`\widehat{\mathcal O}_E`$ be the subring of $`\mathbb A_{E,f}`$ consisting of finite adeles integral at every finite place, and set $`S=\mathrm{Mat}_\iota(\widehat{\mathcal O}_E)\subseteq\mathrm{Mat}_\iota(\mathbb A_{E,f})`$. Say that $`u\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ saturates $`h\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ if $`u\in S`$, $`hu\in S`$, and there exist $`\ell,m\in S`$ with $`u^{-1}=\ell+mh`$.

We first show that $`\Delta_{\mathrm{GL}}(h)=\chi_f(\det u)`$ for every matrix $`u`$ saturating $`h`$. Suppose $`u,v\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ both saturate $`h`$. Writing $`u^{-1}=\ell+mh`$ with $`\ell,m\in S`$ and using $`v,hv\in S`$ gives

```math
u^{-1}v=(\ell+mh)v=\ell v+m(hv)\in S.
```

Reversing the roles of $`u`$ and $`v`$ likewise gives $`v^{-1}u\in S`$. Since $`\widehat{\mathcal O}_E`$ is a subring of $`\mathbb A_{E,f}`$, determinants of matrices in $`S`$ lie in $`\widehat{\mathcal O}_E`$; hence $`c=\det(u^{-1}v)\in\mathbb A_{E,f}^\times`$ satisfies $`c\in\widehat{\mathcal O}_E`$ and $`c^{-1}=\det(v^{-1}u)\in\widehat{\mathcal O}_E`$, so $`c\in\widehat{\mathcal O}_E^\times`$. Put $`\widetilde c=(1,c)\in\mathbb A_E^\times`$. By the unit-idele formula for $`\upsilon`$ in the [Weil datum](../definitions/grh_weil_data.md), $`\upsilon(\widetilde c)=\prod_{w\mid\infty}1/|1|=1`$. At each finite place $`w`$, both $`c_w`$ and $`c_w^{-1}`$ belong to the ring of integers $`\mathcal O_{E_w}`$ of $`E_w`$, so the multiplicative local norm satisfies $`|c_w|_w\le 1`$ and $`|c_w|_w^{-1}=|c_w^{-1}|_w\le 1`$, giving $`|c_w|_w=1`$ and thus $`|\widetilde c|_{\mathbb A}=\prod_{w\text{ finite}}|c_w|_w=1`$. From the definition of the [norm-normalized character of the finite ideles](../definitions/grh_chi_fin.md), $`\chi_f(c)=\upsilon(\widetilde c)\,(\sqrt{|\widetilde c|_{\mathbb A}})^{-1}=1`$. By multiplicativity of $`\det`$ and $`\chi_f`$,

```math
\chi_f(\det v)=\chi_f\bigl(\det u\cdot\det(u^{-1}v)\bigr)=\chi_f(\det u)\,\chi_f(c)=\chi_f(\det u).
```

Taking $`v`$ to be the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of $`h`$ yields $`\Delta_{\mathrm{GL}}(h)=\chi_f(\det v)=\chi_f(\det u)`$.

Next, let $`u\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ be the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of the underlying invertible matrix of $`g`$, with $`u^{-1}=\ell+mg`$ for $`\ell,m\in S`$. Then $`gu\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ saturates $`g^{-1}`$: indeed, $`gu\in S`$, $`g^{-1}(gu)=u\in S`$, and

```math
(gu)^{-1}=u^{-1}g^{-1}=(\ell+mg)g^{-1}=m+\ell g^{-1}
```

with $`m,\ell\in S`$. Since $`G_f(E,\iota)`$ is a subgroup of $`\mathrm{GL}_\iota(\mathbb A_{E,f})`$, the underlying matrix of $`g^{-1}`$ is the inverse of the underlying matrix of $`g`$. Applying the independence just proved to $`h=g^{-1}`$ and using multiplicativity of $`\det`$ and $`\chi_f`$, we obtain

```math
\Delta_f(g^{-1})=\Delta_{\mathrm{GL}}(g^{-1})=\chi_f\bigl(\det(gu)\bigr)=\chi_f(\det g)\,\chi_f(\det u)=\chi_f(\det g)\,\Delta_f(g).
```

Finally, put $`z=\Delta_f(g)`$ and $`a=(1,\det g)\in\mathbb A_E^\times`$. Because $`g\in G_f(E,\iota)`$, [inversion conjugates the finite adelic multiplier](grh_fin_multiplier_inv.md) gives $`\Delta_f(g^{-1})=\bar z`$. Combining this with the identity above and the definition of $`\chi_f`$ [↗](../definitions/grh_chi_fin.md) yields

```math
\bar z=\Delta_f(g^{-1})=\upsilon(a)\,r\,z,\qquad r=\bigl(\sqrt{|a|_{\mathbb A}}\bigr)^{-1}.
```

Since $`a`$ is an idele, each finite component $`(\det g)_w`$ is nonzero, so $`|a|_{\mathbb A}=\prod_{w\text{ finite}}|(\det g)_w|_w>0`$ and hence $`r>0`$. If $`z=0`$, both sides of $`\upsilon(a)\,z=\bar z`$ vanish. Otherwise $`z\ne 0`$, and taking absolute values—using $`|\bar z|=|z|>0`$, $`|\upsilon(a)|=1`$ (as $`\upsilon`$ takes values in the unit circle by the [Weil datum](../definitions/grh_weil_data.md)), and $`|r|=r`$—gives $`|z|=r\,|z|`$, hence $`r=1`$. Substituting $`r=1`$ yields $`\upsilon(a)\,z=\bar z`$, that is, $`\upsilon\bigl((1,\det g)\bigr)\,\Delta_f(g)=\overline{\Delta_f(g)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L189-L191)

```lean
/-- For g in G_f, υ(det g)·Δ_f(g) is the complex conjugate of Δ_f(g), where det g is read as an
idele with component 1 at the infinite places. -/
lemma upsilon_mul_finMultiplier : υ.1 (finIdeleIncl g.1.det) * finMultiplier g = conj
  (finMultiplier g) := .symm (finMultiplier_inv g ▸ by simpa [finMultiplier, glMultiplier_inv,
  chiFin, mul_left_eq_self₀, abs_of_nonneg] using congr(‖$(finMultiplier_inv g)‖))
```
