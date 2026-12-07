---
type: lemma
title: "The zero term of an integrated Heisenberg action"
status: draft
source:
  kind: note
depends_on: [grh_gap_mixed_model]
uses_definitions: [grh_integrated, grh_proj_real, grh_weil_data, grh_space_2, grh_splitting, grh_fock_space, grh_splitting_zero_term, grh_real_measure, grh_real_vec_2, grh_mixed_model]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zeroTerm_integrated"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "60-62"
  statement_hash: "0d06bf4005ba"
  proof_hash: "fa4a8523b81b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place, and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring and $`V_E^\infty`$ for its set of infinite places. Let $`n,n_0,p`$ be finite index sets, let $`s`$ and $`s_0`$ be sign functions on $`n`$ and $`n_0`$, and let $`V`$ for $`(E,n,s)`$ and $`V_0`$ for $`(E,n_0,s_0)`$ be the corresponding [Hermitian spaces with adelic frames](../definitions/grh_space_2.md). Fix a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$ and $`t\in\mathrm{GL}_p(\mathbb A_E)`$. Assume, as the hypothesis $`h`$, that the identity is adapted to $`t`$ for $`D`$. Thus the matrix with column blocks $`\ell_{\mathbb A}(t^{-1})^*, k_{\mathbb A}t, i_{\mathbb A}`$ has orthonormal columns at each infinite place and integral finite entries, where the three subscripted matrices are the splitting maps in standard adelic coordinates.

Write $`\mathcal F_\varepsilon`$ for the Gaussian reproducing [Fock space](../definitions/grh_fock_space.md) on $`\mathbb C^{V_E^\infty\times n}`$ with sign function $`\varepsilon(\tau,j)=s(j)`$, and define $`\mathcal F_{\varepsilon_0}`$ using $`n_0,s_0`$. Write $`\mathcal S(V)`$ and $`\mathcal S(V_0)`$ for the adelic reproducing models. Let $`Z_D:\mathcal S(V)\to\mathcal S(V_0)`$ be the [zero term](../definitions/grh_splitting_zero_term.md) along $`k`$. For $`W=V,V_0`$, write $`I_W(v)f`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), the integral of $`v(y)\varrho_W(\lambda_\infty(y))f`$ over the archimedean Fock coordinates with the [normalized Lebesgue measure](../definitions/grh_real_measure.md), where $`\lambda_\infty`$ is the [archimedean scaling map](../definitions/grh_real_vec_2.md). Put $`P^\infty_Vf=I_V(\varphi^\circ_\varepsilon)f`$ for the [real vacuum projection](../definitions/grh_proj_real.md), where $`\varphi^\circ_\varepsilon(y)=e^{-\lVert y\rVert^2/2}`$. For $`a\in\mathbb C^{V_E^\infty\times p}`$, write $`S_{h,a}:\mathcal F_\varepsilon\to\mathcal F_{\varepsilon_0}`$ for the slice at $`a`$ in the [mixed model](../definitions/grh_mixed_model.md) $`\mathcal M^{\mathrm{mix}}_h`$ [attached](grh_gap_mixed_model.md) to $`h`$.

For every $`v\in\mathcal F_\varepsilon`$ and every $`f\in\mathcal S(V)`$, the following equality holds in $`\mathcal S(V_0)`$.

```math
Z_D\bigl(I_V(v)f\bigr)=I_{V_0}\bigl(S_{h,0}v\bigr)Z_D(P^\infty_Vf).
```

## Proof

The hypotheses of [the mixed Schrödinger–Fock model of an adapted splitting](grh_gap_mixed_model.md) hold directly from the statement: $`E`$ is a CM number field with a chosen complex embedding inducing each infinite place and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, $`n,n_0,p`$ are finite index sets with sign functions $`s`$ and $`s_0`$, $`V`$ and $`V_0`$ are the corresponding [Hermitian spaces with adelic frames](../definitions/grh_space_2.md), $`D\in\mathrm{Spl}_p(V,V_0)`$ is a [splitting](../definitions/grh_splitting.md), and $`t\in\mathrm{GL}_p(\mathbb A_E)`$ satisfies $`h`$, meaning that the frame at $`1`$ with column blocks $`\ell_{\mathbb A}(t^{-1})^*`$, $`k_{\mathbb A}t`$, and $`i_{\mathbb A}`$ has orthonormal columns at every infinite place and integral finite entries.

By [the mixed Schrödinger–Fock model of an adapted splitting](grh_gap_mixed_model.md), the fixed [mixed model](../definitions/grh_mixed_model.md) $`\mathcal M^{\mathrm{mix}}_h`$ between $`\mathcal F_\varepsilon`$ and $`\mathcal F_{\varepsilon_0}`$ attached to $`h`$ has zero slice $`S_{h,0}\colon\mathcal F_\varepsilon\to\mathcal F_{\varepsilon_0}`$ satisfying

```math
Z_D\bigl(I_V(v)f\bigr)=I_{V_0}\bigl(S_{h,0}v\bigr)Z_D(P^\infty_Vf)
```

for every $`v\in\mathcal F_\varepsilon`$ and every $`f\in\mathcal S(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/FourierCoefficient.lean#L60-L62)

```lean
/-- For a splitting D with the point 1 adapted to t, the zero term of v ⊗ f is v[0] ⊗ ev(f°),
with v[0] the slice at 0 in the real mixed model and f° the real vacuum projection of f. -/
lemma zeroTerm_integrated : ∀ v f, D.zeroTerm (V.integrated v f) =
  V₀.integrated (h.mixedModel.slice 0 v) (D.zeroTerm (V.projReal f)) := by
  simpa using (h.exists_real_zeroTerm isMixedLaw_mixedTerm).choose_spec
```
