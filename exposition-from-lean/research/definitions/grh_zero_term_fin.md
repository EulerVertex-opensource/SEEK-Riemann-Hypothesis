---
type: definition
title: "Finite constant-term map for an adapted Fock vacuum"
status: draft
depends_on: [grh_integrated, grh_real_weil, grh_vac_vector, grh_space_finite_part, grh_weil_data, grh_at_unif, grh_std_form_2, grh_hyp_space, grh_fock_space, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_adelic_sum, grh_splitting_zero_term, grh_quot_mean, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zeroTermFin"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "24-27"
  statement_hash: "057c5744d089"
  proof_hash: "6de962bc04f1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$, and let $`W`$ be the set of infinite places. Write $`\mathbb A_E=\mathbb C^W\times\mathbb A_{E,f}`$ and use these embeddings in the diagonal map $`E\to\mathbb A_E`$. Fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$. This consists of a stably unramified structure, meaning that $`E`$ contains a primitive $`5040`$th root of unity, and a splitting character $`\upsilon`$, together with $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$. The character is a continuous unitary Hecke character with $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ and $`\upsilon(x)=\prod_{w\in W}x_w/|x_w|`$ whenever the finite component of $`x`$ is a unit of the everywhere integral finite adeles. The remaining conditions are $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ for every $`w\in W`$, integrality of $`(1-j^{-1})/2`$ over $`\mathbb Z`$, the self-duality condition that at every finite place the valuation of $`j\alpha\bar\alpha`$ is given by the multiplicity of that place in the different, and $`\upsilon(\varpi_w)=-1`$ at every finite place $`w`$ fixed by conjugation, where $`\varpi_w`$ is the chosen [uniformizer](grh_at_unif.md) of $`E_w`$.

Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$, and let $`V=(J,x)`$ and $`V_0=(J_0,x_0)`$ be spaces with these signs. Here $`J`$ is an $`n\times n`$ matrix over $`E`$, and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. The data of $`V_0`$ satisfy the corresponding condition for $`n_0,s_0`$. The subscript $`\mathbb A`$ denotes entrywise diagonal embedding, and $`*`$ denotes conjugate transpose. A splitting $`D`$ consists of matrices $`k,l\in\mathrm{Mat}_{n\times p}(E)`$ and $`i\in\mathrm{Mat}_{n\times n_0}(E)`$ with

```math
k^*Jk=l^*Jl=0,\qquad l^*Jk=I_p,\qquad i^*Ji=J_0,\qquad i^*Jk=i^*Jl=0,\qquad |n|=|n_0|+2|p|.
```

Put $`K=x^{-1}k_{\mathbb A}`$, $`L=x^{-1}l_{\mathbb A}`$, and $`B=x^{-1}i_{\mathbb A}x_0`$. Let $`g_D\in G(E,s)=U(\mathrm{diag}s)^W\times G_f(E,n)`$ be a fixed element, for $`t=I_p`$, that is adapted to the splitting and satisfies the frame equality below; such an element exists by [an existence result for adapted elements of a splitting](../assets/grh_gap_exists_is_adapted_and_frame_eq.md). The finite group factor $`G_f(E,n)`$ here is the unitary group of the identity form over $`\mathbb A_{E,f}`$. Writing $`M_g`$ for the adelic matrix of $`g`$, the adaptation condition is that $`M_{g_D}^{-1}[L\mid K\mid B]`$ has orthonormal columns at each infinite place and everywhere integral finite entries. The same element satisfies the frame equality for some bijection $`e:(p\sqcup p)\sqcup n_0\to n`$. Namely, $`s\circ e`$ is $`+1`$ on the first copy of $`p`$, $`-1`$ on the second, and $`s_0`$ on $`n_0`$, and

```math
[L\mid K\mid B]\begin{pmatrix}x_H&0\\0&I_{n_0}\end{pmatrix}=\bigl((M_{g_D})_{a,e(b)}\bigr)_{a,b},
```

where $`x_H`$ is the adelic frame of the [hyperbolic space](grh_hyp_space.md) $`\mathbb H_p`$. Form $`u_D=\bigoplus_{w\in W}(g_D)_w`$, the block diagonal complex matrix with the infinite-place components of $`g_D`$ as its blocks, indexed by $`I=W\times n`$ with signs $`\varepsilon(w,a)=s(a)`$.

On $`\mathbb C^I`$, let $`\varphi^\circ_\infty(z)=\exp(-\sum_{a\in I}|z_a|^2/2)`$ and let $`d\mu_{\mathbb R}`$ be Lebesgue measure scaled by $`\pi^{-|I|}`$. The [Fock space](grh_fock_space.md) $`\mathcal F_\varepsilon`$ is the $`L^1`$-normed space of integrable functions satisfying the pointwise reproducing identity for this vacuum and the bicharacter

```math
\beta_\varepsilon(z,y)=\exp\!\left(\frac{y^*\mathrm{diag}(\varepsilon)z-z^*\mathrm{diag}(\varepsilon)y}{2}\right).
```

The vector used in the definition is $`v_D=\omega^\infty_\varepsilon(u_D)\varphi^\circ_\varepsilon`$, where $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$ is the [Gaussian vacuum vector](grh_vac_vector.md). Here $`\omega^\infty_\varepsilon`$ is the [Fock Weil representation](grh_real_weil.md), whose operator at $`u`$ sends $`c`$ to the vector-valued integral $`\overline{\det d(u)}\int c(y)\rho_{\mathcal F}(uy)\varphi^\circ_\varepsilon\,d\mu_{\mathbb R}(y)`$, where $`d(u)`$ is the negative–negative block and $`\rho_{\mathcal F}`$ is the Fock Heisenberg action.

Write $`\mathcal S(V)`$ and $`\mathcal S(V_0)`$ for the complex Banach spaces of integrable functions in the respective adelic vacuum models. In each model the defining identity is $`c(x)=\int c(y)\beta(y,x)\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y)`$ for every $`x`$, using the bicharacter $`\beta`$ of the corresponding [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, the [adelic vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$, and the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, with the $`L^1(\mu_{\mathbb A})`$ norm. Let $`\rho_{V,\infty}`$ be the restriction of the Heisenberg representation $`\varrho_V`$ to $`y\mapsto\Sigma_s(y,0)`$ in real Fock coordinates, where $`\Sigma_s`$ is the map of [orthogonal-sum coordinates](grh_adelic_sum.md). For $`f\in\mathcal S(V)`$ put

```math
T_D f=\int_{\mathbb C^I}v_D(y)\,\rho_{V,\infty}(y)f\,d\mu_{\mathbb R}(y).
```

Thus $`T_D=I_V(v_D)`$ is the [integrated Archimedean Heisenberg action](grh_integrated.md) of $`v_D`$.

Let $`Z_D`$ be the [zero term along the splitting](grh_splitting_zero_term.md) $`D`$, a fixed choice of continuous complex-linear map. Its defining evaluation averages along $`K`$. For $`h\in\mathcal S(V)`$ and $`z\in\mathbb A_E^{n_0}`$ it is

```math
(Z_Dh)(z)=\int_{\mathbb A_E^p/E^p} h(Bz+K\tilde q)\,dq,
```

where $`E^p`$ is embedded diagonally, $`\tilde q`$ is the chosen representative of $`q`$, and $`dq`$ is Haar probability measure, as in the [Haar mean over chosen coset representatives](grh_quot_mean.md). Evaluations of vectors in $`\mathcal S`$ in this formula use the convention $`h(a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)h)`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](grh_raw_theta.md), with the corresponding convention for $`V_0`$ on the left.

We write $`Z^{\mathrm{fin}}_D`$ for the continuous $`\mathbb C`$-linear map

```math
Z^{\mathrm{fin}}_D:\mathcal S(V)\longrightarrow\mathcal S(V_0),\qquad f\longmapsto Z_D(T_D f).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L24-L27)

```lean
/-- The map f ↦ zero term along D of v ⊗ f, where v is the Fock vacuum moved by a chosen real
element adapted to D: the finite part of the constant term. -/
@[local simp] def zeroTermFin := D.zeroTerm ∘L V.integrated (realWeil
  (blockU (D.exists_isAdapted_and_frame_eq 1).choose.1) vacVector)
```
