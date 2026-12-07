---
type: definition
title: "Adelic unitary multiplier action with trivial cocycle"
status: draft
depends_on: [grh_adelic_heis, grh_vacuum_measure, grh_vacuum_fn, grh_weil_multiplier, grh_real_multiplier, grh_orthogonal_sum, grh_adelic_sum, grh_g_mat, grh_weil_data, grh_to_adele_2, grh_gl_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "adelicAction"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "158-168"
  statement_hash: "83b75532ce41"
  proof_hash: "e4fc230e7379"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be any finite index set and $`s:n\to\mathbb Z^\times`$ a sign function. Write $`V_E^\infty`$ for the set of infinite places of $`E`$, $`\mathbb A_{E,f}`$ for its finite adele ring, and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. Set $`W=\mathbb A_E^n`$ and $`G=\prod_{w\in V_E^\infty}U(\mathrm{diag}(s))\times U(1_n,\mathbb A_{E,f})`$, where $`1_n`$ is the identity matrix. Here $`U(J)`$ consists of the invertible matrices $`u`$ satisfying $`u^*Ju=J`$, where $`u^*`$ is the conjugate transpose for the corresponding ring involution. For $`g=((g_w)_w,g_f)`$, the action $`g\cdot x`$ is multiplication of the column $`x`$ by the [adelic matrix](grh_g_mat.md) with components $`(g_w)_w`$ and $`g_f`$.

Write $`j`$ and $`\alpha`$ for the elements of the Weil datum and set $`c_0=(1-j^{-1})/2`$. The bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ is

```math
\beta(x,y)=\psi_E\!\left(\iota(j/2)\,y^*J_{s,\mathbb A}x\right),
```

where $`J_{s,\mathbb A}`$ is the adelic diagonal matrix with infinite components $`\mathrm{diag}(s)`$ and finite component $`1_n`$, and $`\iota`$ is the [diagonal embedding](grh_to_adele_2.md) using the chosen $`\Phi_w`$. The standard adelic character is $`\psi_E(a)=\exp(-2\pi i\sum_{w\in V_E^\infty}2\mathrm{Re}a_w)\psi_f(a_f)`$. The finite character $`\psi_f(b)`$ equals $`\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ with $`b-a\in\widehat{\mathcal O}_E`$, the subring of adeles integral at every finite place. Character values are viewed as complex numbers. Writing $`x_{i,w}`$ and $`x_{i,f}`$ for the infinite and finite coordinates of $`x`$, the [adelic vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ is

```math
\varphi^\circ_{\mathbb A}(x)=\exp\!\left(-\pi\sum_{i\in n}\sum_{w\in V_E^\infty}\mathrm{Im}\Phi_w(j)\,|x_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in n}\overline{x_{i,f}}x_{i,f}\right), & \alpha^{-1}x_{i,f}\in\widehat{\mathcal O}_E\text{ for every }i\in n,\\
0, & \text{otherwise}.
\end{cases}
```

The coefficient $`c_0j/2`$ is viewed in the finite adele ring, and the bar on finite adeles denotes the CM involution. The [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ is the pushforward of the product of $`\pi^{-|V_E^\infty\times n|}`$ times Lebesgue measure on $`\mathbb C^{V_E^\infty\times n}`$ and the additive Haar measure on $`\mathbb A_{E,f}^n`$ giving $`\widehat{\mathcal O}_E^n`$ mass one. The pushforward map assembles the infinite and finite coordinates and multiplies each resulting adelic coordinate by the idele with infinite components $`(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}`$ and finite component $`\alpha`$.

We write $`\mathcal A_s`$ for the adelic unitary multiplier action with trivial cocycle. It uses the matrix action above and has multiplier

```math
\Delta(g)=\left(\prod_{w\in V_E^\infty}\overline{\det(g_w[N,N])}\right)\Delta_{\mathrm{GL}}(g_f),\qquad N=\{i\in n:s_i=-1\},
```

where $`g_w[N,N]`$ is the principal submatrix on $`N`$ and $`\Delta_{\mathrm{GL}}(g_f)`$ is the [finite adelic multiplier](grh_gl_multiplier.md) of the underlying invertible finite adelic matrix. The determinant of an empty principal submatrix and an empty product are both $`1`$.

It is required that $`\beta(g\cdot x,g\cdot y)=\beta(x,y)`$ for every $`g\in G`$ and $`x,y\in W`$, and that for every $`g\in G`$ the map $`x\mapsto g\cdot x`$ is measurable and pushes $`\mu_{\mathbb A}`$ forward to $`\mu_{\mathbb A}`$. It is also required that $`\Delta:G\to\mathbb C`$ is continuous, that $`\Delta(1)=1`$, and that $`\Delta(g^{-1})=\overline{\Delta(g)}`$ for every $`g\in G`$. The cocycle requirement states that for every $`g,h\in G`$,

```math
\Delta(g)\Delta(h)\Delta((gh)^{-1})
\int_W\left[\int_W \varphi^\circ_{\mathbb A}(h\cdot x)\,\varphi^\circ_{\mathbb A}((gh)\cdot y)\,\beta(x,y)\,\varphi^\circ_{\mathbb A}(x+y)\,d\mu_{\mathbb A}(y)\right]d\mu_{\mathbb A}(x)=1.
```

The inner integral is in $`y`$ and the outer integral is in $`x`$. Each is a Bochner integral, with the convention that the integral of a nonintegrable integrand is zero. By the inverse requirement, the third multiplier factor is also $`\overline{\Delta(gh)}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L158-L168)

```lean
/-- The continuous, β- and measure-preserving action of the adelic unitary group on 𝔸^n by matrices,
with multiplier Δ and trivial cocycle: Δ(g)Δ(h)·conj Δ(gh) times the vacuum integral is 1.

Known result: Adelic Weil representation of a unitary group and the invariant theta functional. -/
@[simps Δ] def adelicAction : (adelicHeis E s).MultiplierAction vacuumMeasure vacuumFn (G E s) := by
  use ?_, fun g ↦ .of_semiconj ⟨by fun_prop, rfl⟩ (.prod ((realAction _).2 _) (finAction.2 _))
    (mat_mulVec_adelicSum g · |>.symm) (by fun_prop), weilMultiplier,
    .mul (by fun_prop [realMultiplier]) finAction.4.snd', ?_, ?_, fun g h ↦ (by
    simpa only [weilMultiplier, ← realMultiplier_blockU, ← map_mul, ← map_inv, smul_eq_mat_mulVec,
      ← map_add, OrthogonalSum.beta_equiv, realAction, (adelicSum E s).integral_eq_integral_prod,
      mat_mulVec_adelicSum, OrthogonalSum.vac_equiv, ← integral_prod_mul, mul_mul_mul_comm _ _
      (_ * _), mul_mul_mul_comm _ (realVac _), mul_mul_mul_comm _ (realMultiplier _)] using!
      Submonoid.mul_mem ⊥ ((realAction _).7 (blockU g.1) (blockU h.1)) (finAction.7 g.2 _)) <;>
    simp [adelicHeis, mat, ↓form_mulVec_mulVec, weilMultiplier, realMultiplier,
    finMultiplier_eq_one_of_mem, finMultiplier_inv, ← principalMinor_coe_inv]
```
