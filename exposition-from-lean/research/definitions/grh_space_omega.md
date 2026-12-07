---
type: definition
title: "The adelic Weil representation in the vacuum model"
status: draft
depends_on: [grh_u1d4ae, grh_adelic_action, grh_weil_data, grh_space_2, grh_std_form_2, grh_vacuum_measure, grh_adelic_sum, grh_adelic_heis, grh_std_add_char, grh_vacuum_fn, grh_weil_rep, grh_fin_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ω"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "100-100"
  statement_hash: "b36849bbc542"
  proof_hash: "210e8cd25cd7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$, and fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. It requires a primitive $`5040`$th root of unity in $`E`$ and specifies an element $`j\in E`$ and a finite idele $`\alpha\in\mathbb A_{E,f}^\times`$. They satisfy $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and $`c_0=(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. At every finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is $`\mathrm{exp}(m_w)`$ in the multiplicative value group, where $`m_w`$ is the multiplicity of the prime at $`w`$ in the different of $`E/\mathbb Q`$. The datum also specifies a continuous unitary Hecke character $`\upsilon`$ on the ideles, trivial on $`E^\times`$, with $`\upsilon(\bar a)=\upsilon(a)^{-1}`$. If the finite part of $`a`$ is an integral unit, then $`\upsilon(a)=\prod_{w\mid\infty}a_w/|a_w|`$. At each finite place fixed by conjugation, $`\upsilon`$ takes the value $`-1`$ on the idele of the chosen local uniformizer.

Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V=(J,P)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`P\in\mathrm{GL}_n(\mathbb A_E)`$, and $`P^*J_{\mathbb A}P=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and $`J_{s,\mathbb A}`$ is the [standard form](grh_std_form_2.md), $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. Put $`W=\mathbb A_E^n`$, with $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places, and set

```math
G(E,s)=\left(\prod_{w\mid\infty}U(\mathrm{diag}(s),\mathbb C)\right)\times U(1_n,\mathbb A_{E,f}).
```

Here $`U(Q,R)=\{g\in\mathrm{GL}_n(R):g^*Qg=Q\}`$, $`1_n`$ is the identity matrix, and $`G(E,s)`$ acts on $`W`$ by adelic matrix [multiplication](../assets/grh_weil_op_mul.md). Let $`\mu_{\mathbb A}`$ be the [vacuum Haar measure](grh_vacuum_measure.md). It is the pushforward under the [orthogonal-sum coordinate isomorphism](grh_adelic_sum.md) $`\Sigma_{\mathbf 1}`$ for the all-positive sign vector $`\mathbf 1`$ of the product of Lebesgue measure on $`\mathbb C^{V_E^\infty\times n}`$ scaled by $`\pi^{-|V_E^\infty\times n|}`$ and the additive Haar measure on $`\mathbb A_{E,f}^n`$ that gives $`\widehat{\mathcal O}_E^n`$ mass one. Here $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place.

The bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ is $`\beta(x,y)=\psi_E((j/2)y^*J_{s,\mathbb A}x)`$, where $`\psi_E`$ is the [standard additive character](grh_std_add_char.md) of $`\mathbb A_E`$ and the scalar acts through the diagonal adelic embedding. The [adelic vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ is

```math
\varphi^\circ_{\mathbb A}(x)=\exp\!\left(-\pi\sum_{i\in n}\sum_{w\mid\infty}\mathrm{Im}\Phi_w(j)\,|x_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in n}\overline{x_{i,f}}x_{i,f}\right),&x_f\in\alpha\widehat{\mathcal O}_E^n,\\
0,&\text{otherwise},
\end{cases}
```

where $`\psi_f`$ is the standard finite adelic additive character and the scalar in its argument is embedded into the finite adeles. The [complex Banach space](grh_u1d4ae.md) $`\mathcal S(V)`$ consists of the $`\mu_{\mathbb A}`$-integrable functions $`c:W\to\mathbb C`$ satisfying, at every $`x\in W`$,

```math
c(x)=\int_W c(y)\,\beta(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y),
```

with norm $`\|c\|=\int_W|c(y)|\,d\mu_{\mathbb A}(y)`$. This model depends on $`V`$ through its signs $`s`$.

We write $`\omega_V`$ for the adelic Weil representation: the [Weil representation](grh_weil_rep.md) $`\omega_{\mathcal A_s}`$ of the [adelic multiplier action with trivial cocycle](grh_adelic_action.md) $`\mathcal A_s`$. It is a monoid homomorphism from $`G(E,s)`$ to the continuous complex-linear endomorphisms of $`\mathcal S(V)`$, with composition as multiplication and the identity operator as unit. Its value at $`g=(g_\infty,g_f)`$ is the operator given, for every $`c\in\mathcal S(V)`$, by

```math
\omega_V(g)c=\Delta(g)\int_W c(y)\,\varrho_V(g\cdot y)\,\varphi^\circ_V\,d\mu_{\mathbb A}(y),
\qquad
\Delta(g)=\left(\prod_{w\mid\infty}\overline{\det d_w}\right)\Delta_f(g_f).
```

Here $`\varrho_V`$ is the Heisenberg representation of the model, $`\varphi^\circ_V`$ is the vacuum vector of $`\mathcal S(V)`$ represented by $`\varphi^\circ_{\mathbb A}`$, $`\Delta_f`$ is the [finite multiplier](grh_fin_multiplier.md), and $`d_w`$ is the block of $`g_w`$ with rows and columns indexed by $`\{i\in n:s_i=-1\}`$. An empty block has determinant $`1`$. The operator formula uses the Bochner integral in $`\mathcal S(V)`$. The identity and multiplication laws are $`\omega_V(1)=\mathrm{id}_{\mathcal S(V)}`$ and $`\omega_V(gh)=\omega_V(g)\circ\omega_V(h)`$; they hold because the cocycle of $`\mathcal A_s`$ is identically one.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L100-L100)

```lean
/-- The Weil representation: the homomorphism from the adelic unitary group G to bounded
operators on 𝒮(V) given by ω(g)c = Δ(g) ∫ c(y) ϱ(gy)vac dy. -/
def ω : G E s →* 𝒮 V →L[ℂ] 𝒮 V := weilRep adelicAction
```
