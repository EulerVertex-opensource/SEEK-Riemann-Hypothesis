---
type: lemma
title: "Invariance of the adelic vacuum under a standard coordinate change"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_vacuum_fn, grh_adelic_sum, grh_orthogonal_sum, grh_fin_heis, grh_lattice_measure, grh_fin_vac, grh_semichar, grh_std_lattice_half, grh_weil_data, grh_std]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.vacuumFn_apply"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "52-55"
  statement_hash: "02a5565b2e6e"
  proof_hash: "02477c9a070f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n_1`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`s_1\colon n_1\to\mathbb Z^\times`$ be sign functions, and let $`\sigma\colon\mathbb C\to\mathbb C`$ be a unital ring homomorphism. Take an [adelic coordinate change](../definitions/grh_std.md) $`D\in\mathrm{Std}_\sigma(s_1,s)`$, with adelic coordinate map $`\phi\colon\mathbb A_E^n\to\mathbb A_E^{n_1}`$. For every $`x\in\mathbb A_E^n`$, the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ satisfies
```math
\varphi^\circ_{\mathbb A}(\phi(x))=\varphi^\circ_{\mathbb A}(x),
```
with $`\varphi^\circ_{\mathbb A}`$ taken on $`\mathbb A_E^{n_1}`$ on the left and on $`\mathbb A_E^n`$ on the right. Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. On either index set, writing the coordinates of $`x`$ as $`(x_{i,w})_w`$ and $`x_{i,f}`$, the vacuum is
```math
\varphi^\circ_{\mathbb A}(x)=\exp\!\left(-\pi\sum_{i,w}\mathrm{Im}(\Phi_w(j))\lvert x_{i,w}\rvert^2\right)
\begin{cases}
\psi_f\!\left(\dfrac{c_0j}{2}\sum_i x_{i,f}^*x_{i,f}\right),&\alpha^{-1}x_{i,f}\in\widehat{\mathcal O}_E\text{ for every }i,\\
0,&\text{otherwise}.
\end{cases}
```
The elements $`j`$ and $`\alpha`$ come from the Weil datum, $`c_0=(1-j^{-1})/2`$, $`\psi_f`$ is the standard finite adelic additive character viewed as complex-valued, and $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. For a finite adele $`a`$, the notation $`a^*`$ denotes its image under the involution induced by CM conjugation on $`E`$.

## Proof

Write $`x=\Sigma_s(u,z)`$ in [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md); then $`\phi(x)=\Sigma_{s_1}(\phi_\infty u,\phi_fz)`$, and on both sides the vacuum factors as a Gaussian in the archimedean coordinates times the [finite vacuum](../definitions/grh_fin_vac.md) in the finite ones. The Gaussian factor is preserved by the defining condition on $`D`$. For the finite factor, $`\phi_f`$ preserves the standard lattice and negates the Hermitian square $`\sum_iz_i^*z_i`$, so on the standard lattice, with $`t=\tfrac{c_0}{2}\sum_i z_i^*z_i`$, the value $`\psi_0(t)`$ becomes $`\psi_0(-t)=\overline{\psi_0(t)}`$, which equals $`\psi_0(t)`$ because the finite vacuum is real-valued.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L52-L55)

```lean
/-- A change of adelic coordinates φ as in `Std` keeps the vacuum function e = `vacuumFn`:
e(φx) = e(x) for all x. -/
lemma Std.vacuumFn_apply : ∀ x, vacuumFn (D.φ x) = vacuumFn x := by
  simpa [reindex_equiv (adelicSum E s).equiv, OrthogonalSum.vac_equiv, apply_adelicSum,
    vac_realEquiv] using fun _ x ↦ isVacuum_finVac.4 x ▸ by aesop (add simp [stdLattice.finVac,
    dot_finEquiv, finEquiv_mem, Complex.inv_eq_conj, AddChar.map_neg_eq_inv])
```
