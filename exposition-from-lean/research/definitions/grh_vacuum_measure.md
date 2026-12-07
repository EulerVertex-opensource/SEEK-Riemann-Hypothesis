---
type: definition
title: "The vacuum Haar measure on adelic vectors"
status: draft
depends_on: [grh_real_measure, grh_lattice_measure, grh_adelic_sum, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vacuumMeasure"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "135-136"
  statement_hash: "48908916565a"
  proof_hash: "c7ff6260ff4b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`N`$ be any finite index set, possibly empty, and let $`V_E^\infty`$ be the set of infinite places of $`E`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the adele ring.

Let $`\lambda`$ be Lebesgue measure on $`\mathbb C^{V_E^\infty\times N}`$, viewed as a real coordinate space. Let $`\mu_f`$ be the [additive Haar measure](grh_lattice_measure.md) on $`(\mathbb A_{E,f})^N`$ that assigns mass one to $`\widehat{\mathcal O}_E^{\,N}`$, where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. With $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ from the Weil datum, define

```math
\kappa_w=\bigl(2\pi\,\mathrm{Im}\Phi_w(j)\bigr)^{-1/2}\qquad(w\in V_E^\infty).
```

The square root is the positive real one, since the Weil datum gives $`\mathrm{Im}\Phi_w(j)>0`$. The continuous additive isomorphism $`\Sigma_{\mathbf 1}:\mathbb C^{V_E^\infty\times N}\times(\mathbb A_{E,f})^N\to(\mathbb A_E)^N`$ of the [orthogonal-sum decomposition](grh_adelic_sum.md) with all signs equal to $`+1`$ is given by

```math
\Sigma_{\mathbf 1}(y,z)_i=\bigl((\kappa_w y_{(w,i)})_{w\in V_E^\infty},\,\alpha z_i\bigr)\qquad(i\in N).
```

We write $`\mu_{\mathbb A}`$ for the vacuum measure, the additive Haar measure on $`(\mathbb A_E)^N`$ defined by

```math
\mu_{\mathbb A}=(\Sigma_{\mathbf 1})_*\bigl((\pi^{-|V_E^\infty\times N|}\lambda)\otimes\mu_f\bigr).
```

Here pushforward assigns to each Borel set $`B\subseteq(\mathbb A_E)^N`$ the product measure of $`\Sigma_{\mathbf 1}^{-1}(B)`$. The resulting measure is an additive Haar measure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L135-L136)

```lean
/-- The Haar measure on 𝔸^n that is the image of the product of `realMeasure` and `latticeMeasure`
under the isomorphism `adelicSum` from real and finite coordinates. -/
def vacuumMeasure :=
  ((realMeasure _).prod (latticeMeasure E n)).map (adelicSum E 1).equiv deriving IsAddHaarMeasure
```
