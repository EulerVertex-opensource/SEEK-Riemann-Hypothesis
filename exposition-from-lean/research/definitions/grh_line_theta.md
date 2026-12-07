---
type: definition
title: "Theta value on a signed Hermitian line"
status: draft
depends_on: [grh_signed_space, grh_is_vacuum_vac_elem, grh_weil_data, grh_norm_neg_one_idele, grh_std_add_char, grh_vacuum_measure, grh_adelic_sum, grh_quot_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lineTheta"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "61-62"
  statement_hash: "7dfec7a1344d"
  proof_hash: "245803b76183"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring, $`\iota\colon E\to\mathbb A_E`$ for the diagonal embedding given by the $`\Phi_w`$ at infinity, and $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Bars denote CM conjugation and its induced action on adeles.

The Weil data require that $`E`$ contain a primitive $`5040`$th root of unity. They specify a splitting character $`\upsilon`$, a continuous unitary character of the ideles trivial on $`E^\times`$. It satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ for every idele $`x`$, equals $`\prod_{w\mid\infty}x_w/|x_w|`$ when $`x_f\in\widehat{\mathcal O}_E^\times`$, and takes the value $`-1`$ at the local idele of the chosen uniformizer at each conjugation-fixed finite place. The data also specify $`j\in E`$ with $`\bar j=-j`$ and $`\mathrm{Im}\Phi_w(j)>0`$ at each infinite place, such that $`c_0=(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. They specify a finite idele $`\alpha`$ satisfying the self-duality condition: at each finite place $`w`$, the multiplicative valuation of the $`w`$-component of $`j\alpha\bar\alpha`$ is the element $`\mathrm{exp}(m_w)`$ of the value group, the multiplicative copy of $`\mathbb Z`$, where $`m_w`$ is the multiplicity of $`w`$ in the different ideal of $`E/\mathbb Q`$.

For $`c\in\mathbb Z^\times=\{1,-1\}`$, let $`V_c`$ be the standard [signed Hermitian line](grh_signed_space.md) on a singleton index set. Its Gram matrix is $`(c)`$. Its adelic frame $`b_c`$ is $`1`$ for $`c=1`$ and the [chosen idele of norm](grh_norm_neg_one_idele.md) $`-1`$ $`\varepsilon_{\mathbb A}`$ for $`c=-1`$. This idele is $`1`$ at every infinite place and has an integral finite component $`\varepsilon`$ with $`\bar\varepsilon\varepsilon=-1`$. The Gram element in the frame $`b_c`$ is $`d_c=((c)_{w\mid\infty},1)`$, and the rational-vector subgroup is $`\Gamma_c=b_c^{-1}\iota(E)`$.

Identify singleton-indexed adelic vectors with $`\mathbb A_E`$. The Heisenberg bicharacter is $`\beta_c(x,y)=\psi_E(\iota(j/2)\,\bar y\,d_c x)`$, where $`\psi_E`$ is the [standard additive character](grh_std_add_char.md) of $`\mathbb A_E`$. Its value at $`x`$ is $`\exp(-2\pi i\sum_{w\mid\infty}2\mathrm{Re}x_w)\,\psi_f(x_f)`$, where $`\psi_f(t)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(u))`$ for any $`u\in E`$ whose image satisfies $`t-u\in\widehat{\mathcal O}_E`$. The vacuum function is

```math
e(z)=\exp\!\left(-\pi\sum_{w\mid\infty}\mathrm{Im}\Phi_w(j)\,|z_w|^2\right)
\begin{cases}
\psi_f\bigl((c_0j/2)\bar z_f z_f\bigr),&\alpha^{-1}z_f\in\widehat{\mathcal O}_E,\\
0,&\text{otherwise},
\end{cases}
```

where $`c_0j/2`$ acts through its image in the finite adeles. Let $`\mu=\mu_{\mathbb A}`$ be the [vacuum Haar measure](grh_vacuum_measure.md), the pushforward under the [orthogonal-sum coordinates](grh_adelic_sum.md) $`\Sigma_{\mathbf 1}`$ for the all-positive sign function $`\mathbf 1`$ of the product of two measures. The archimedean measure is Lebesgue measure divided by $`\pi`$ to the power of the number of infinite places, and the finite adelic Haar measure gives $`\widehat{\mathcal O}_E`$ mass one. The model $`\mathcal M_c`$ consists of the complex-valued $`\mu`$-integrable functions $`v`$ on $`\mathbb A_E`$ satisfying

```math
v(z)=\int_{\mathbb A_E}v(y)\beta_c(y,z)e(z-y)\,d\mu(y)\qquad(z\in\mathbb A_E).
```

The model carries the $`L^1(\mu)`$ norm. Its [vacuum vector](grh_is_vacuum_vac_elem.md) is $`e`$ viewed as an element of $`\mathcal M_c`$, and the Heisenberg operator acts by $`(\rho_c(x)v)(z)=\beta_c(x,z)v(z-x)`$.

Let $`\theta_c\colon\mathcal M_c\to\mathbb C`$ be the particular continuous complex-linear functional chosen, for $`V_c`$, by the [existence of a normalized adelic theta functional](../assets/grh_exists_is_theta_functional.md). It satisfies $`\theta_c(\rho_c(\gamma)v)=\theta_c(v)`$ for every $`\gamma\in\Gamma_c`$ and every $`v\in\mathcal M_c`$, and

```math
\int_{\mathbb A_E/\Gamma_c}\bigl|\theta_c(\rho_c(r(q))e)\bigr|^2\,d\nu_c(q)=1,
```

where $`\nu_c`$ is Haar probability measure on the quotient and $`r(q)`$ is the coset representative used by the [Haar mean over chosen coset representatives](grh_quot_mean.md). For every adele $`a\in\mathbb A_E`$, using this same chosen functional, we write $`\theta^{\mathrm{line}}_c(a)`$ for the theta value

```math
\theta^{\mathrm{line}}_c(a)=\theta_c(\rho_c(a)e)=\theta_c\bigl(z\mapsto\beta_c(a,z)e(z-a)\bigr)\in\mathbb C.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L61-L62)

```lean
/-- For a sign c and an adele a, the number θ(ϱ(a)vac), with θ a chosen theta functional of the
standard hermitian line of sign c. -/
def lineTheta c a :=
  (signedSpace E fun _ ↦ c).exists_isThetaFunctional.choose (heisOp (fun () ↦ a) IsVacuum.vacElem)
```
