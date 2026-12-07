---
type: definition
title: "Finite adelic unitary multiplier action for the standard lattice vacuum"
status: draft
depends_on: [grh_fin_heis, grh_lattice_measure, grh_fin_vac, lib_unitary_group_hermitian_adelic, grh_fin_multiplier, grh_chi_fin, grh_chi_adelic, grh_weil_data, grh_trace_one, grh_gl_multiplier, grh_saturating_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.finProjAction"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "21-28"
  statement_hash: "5a61a4b1e3dd"
  proof_hash: "8c03c42c656b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the finite adeles, $`W=\mathbb A_{E,f}^\iota`$, and $`L=\widehat{\mathcal O}_E^\iota`$, where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. Let $`\mu_f`$ be the [additive Haar measure](grh_lattice_measure.md) on $`W`$ normalized by $`\mu_f(L)=1`$. The [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md)

```math
G_f=\{g\in\mathrm{GL}_\iota(\mathbb A_{E,f}):g^*g=1\}
```

acts on $`W`$ by matrix multiplication $`x\mapsto gx`$, where $`g^*`$ is the conjugate transpose for the involution induced by CM conjugation.

Use the finite additive character $`\psi_f`$ of the construction and the parameters $`j`$ and $`\alpha`$ of the Weil datum. Write $`\tau_{\mathcal W}=(1-j^{-1})/2`$ for its [trace-one element](grh_trace_one.md), viewed as a finite adele, and $`y^*x=\sum_{i\in\iota}\overline{y_i}x_i`$. The bicharacter of the [finite Heisenberg datum](grh_fin_heis.md) $`\mathsf H_f`$ and the [finite vacuum](grh_fin_vac.md) $`\varphi^\circ_f`$ are

```math
\beta_f(x,y)=\psi_f\!\left(\tfrac12 j\alpha\overline\alpha\,y^*x\right),
\qquad
\varphi^\circ_f(x)=\begin{cases}
\psi_f\!\left(\tfrac12 \tau_{\mathcal W}j\alpha\overline\alpha\,x^*x\right),&x\in L,\\
0,&x\notin L.
\end{cases}
```

We write $`(c_f,\widetilde{\mathcal A}_f)`$ for the finite adelic unitary multiplier action for the standard lattice vacuum: the pair consisting of a function $`c_f:G_f\times G_f\to\mathbb C`$ and a multiplier action $`\widetilde{\mathcal A}_f`$ for $`\beta_f`$, $`\mu_f`$, $`\varphi^\circ_f`$, and $`G_f`$ with cocycle $`c_f`$. Its multiplier is the [finite multiplier](grh_fin_multiplier.md) $`\Delta_f(g)`$, the value $`\Delta_{\mathrm{GL}}`$ of the [multiplier of an invertible finite adelic matrix](grh_gl_multiplier.md) on the underlying invertible matrix of $`g`$. Explicitly, let $`u_g`$ be the [chosen saturating matrix](grh_saturating_elem.md) for that matrix. Both $`u_g`$ and $`gu_g`$ have integral entries, and there are integral matrices $`\ell,m`$ such that $`\ell u_g+m(gu_g)=1`$. With $`\upsilon`$ the splitting character of the Weil datum, the multiplier is

```math
\Delta_f(g)=\upsilon((1,\det u_g))\,|\det u_g|_{\mathbb A_f}^{-1/2},
```

where $`(1,a)`$ extends a finite idele $`a`$ by $`1`$ at every infinite place and $`|a|_{\mathbb A_f}`$ is the adelic absolute value of that extension.

It is required that $`\beta_f(gx,gy)=\beta_f(x,y)`$ for all $`g\in G_f`$ and $`x,y\in W`$, and that for each $`g\in G_f`$ the map $`x\mapsto gx`$ is measurable and pushes $`\mu_f`$ forward to $`\mu_f`$. The action stores $`\Delta_f`$, and it is required that $`\Delta_f`$ is continuous, that $`\Delta_f(1)=1`$, and that $`\Delta_f(g^{-1})=\overline{\Delta_f(g)}`$ for every $`g\in G_f`$. Finally, it is required that $`c_f`$ is given, for every $`g,h\in G_f`$, by

```math
c_f(g,h)=\Delta_f(g)\Delta_f(h)\Delta_f((gh)^{-1})
\int_W\left(\int_W \varphi^\circ_f(hx)\varphi^\circ_f((gh)y)\beta_f(x,y)\varphi^\circ_f(x+y)\,d\mu_f(y)\right)d\mu_f(x).
```

The integrals are Bochner integrals, with value zero for a nonintegrable integrand.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L21-L28)

```lean
/-- The action of G_f on finite adelic vectors by matrix multiplication, as a
`Heisenberg.MultiplierAction` for the finite vacuum, with multiplier Δ_f and cocycle
`stdLattice.finProjAction.1`. -/
def stdLattice.finProjAction : Σ c,
  (finHeis E ι).MultiplierAction (latticeMeasure ..) finVac (Gf E ι) c := ⟨_, by simp [finHeis,
  HSMul.hSMul, SMul.smul], fun g ↦ ⟨by fun_prop, (map_mulVec_haar_finAdele ..).trans (by
  obtain := congr(‖$(finMultiplier_inv g)‖), finMultiplier_ne_zero g; simp_all [finMultiplier,
    glMultiplier_inv, chiFin, chiAdelic, finIdeleAbs, Circle.norm_coe, abs_of_nonneg])⟩, _,
  (isLocallyConstant_of_eventually_mul ((isOpen_Kf.eventually_mem (by simp)).mono fun _ h g ↦ by
  simpa using! glMultiplier_mul_of_mem g (one_mem _) h)).continuous,
  finMultiplier_eq_one_of_mem (by simp), finMultiplier_inv, by tauto⟩
```
