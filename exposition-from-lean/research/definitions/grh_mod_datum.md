---
type: definition
title: "Modulus datum on the Hermitian Hom space"
status: draft
depends_on: [grh_space_hom, grh_name, grh_modulus_lift_fn, grh_vec_to_mat, grh_vac_elem, grh_weil_data, grh_std_form_2, grh_modulus_2, grh_adelic_heis, grh_std_add_char, grh_adelic_sum, grh_trace_one, grh_vacuum_fn, grh_schrodinger_comb, grh_schrodinger_act, grh_heis_rep, grh_heisenberg_comb, grh_fin_vec_2, grh_proj_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modDatum"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "66-67"
  statement_hash: "4a8a659dae85"
  proof_hash: "3cfdbe57b9db"
uses_definitions: [grh_modulus_places]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. This includes the existence of a primitive root of unity of order $`5040`$ and an element $`j\in E`$ satisfying $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and integrality of $`(1-j^{-1})/2`$ over $`\mathbb Z`$. It also includes a finite idele $`\alpha`$ such that, at each finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is the value-group exponential of the multiplicity of $`w`$ in the different of $`E/\mathbb Q`$. The splitting character $`\upsilon`$ is a continuous unitary idele character trivial on $`E^\times`$. It satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ and equals $`\prod_w x_w/|x_w|`$, over the infinite places, whenever the finite part of $`x`$ is a unit of $`\widehat{\mathcal O}_E`$, the ring of everywhere-integral finite adeles. At each finite place fixed by conjugation, its value on the local idele of the chosen uniformizer is $`-1`$.

Let $`N,N'`$ be finite index sets with sign functions $`s:N\to\{\pm1\}`$ and $`s':N'\to\{\pm1\}`$, and let $`S,T`$ be framed Hermitian spaces with these signs, respectively. The data of such a space $`U`$ on an index set $`K`$ with signs $`a`$ are a matrix $`J_U`$ over $`E`$, a frame $`x_U\in\mathrm{GL}_K(\mathbb A_E)`$, and the identity $`x_U^*J_U^{\mathbb A}x_U=J_{a,\mathbb A}`$. Here $`J_U^{\mathbb A}`$ is the entrywise adelic image of $`J_U`$, and the [standard adelic sign form](grh_std_form_2.md) $`J_{a,\mathbb A}`$ is $`\mathrm{diag}(a)`$ at every infinite place and the identity at every finite place. Put $`I=N'\times N`$ and let $`V=\mathrm{Hom}(S,T)`$ be the [Hermitian Hom space](grh_space_hom.md). Its Gram matrix is $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, its frame is $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and its signs are $`\eta(i,j)=s'(i)s(j)`$.

Let $`\mathfrak m`$ be a [modulus](grh_modulus_2.md): a nonzero ideal of $`\mathcal O_E`$ with the property that for every finite place $`w`$, viewed as a prime ideal, $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\bar w`$. Put $`\Pi=\mathrm{places}(\mathfrak m)=\{w:\mathfrak m\subseteq w\}`$, the set of finite places dividing $`\mathfrak m`$, and $`R=\mathcal O_E/\mathfrak m`$. Take any function $`\Psi:\mathrm{Mat}_{N',N}(R)\to\mathbb C`$, followed by any $`v`$ in the real vacuum model on $`W_\infty=\mathbb C^D`$, where $`D=V_E^\infty\times I`$ and $`V_E^\infty`$ is the set of infinite places of $`E`$. If $`A`$ is the diagonal matrix with entry $`\eta(i,j)`$ at $`(w,(i,j))`$, this model uses the bicharacter $`\beta_\infty(x,y)=\exp((y^*Ax-x^*Ay)/2)`$, the vacuum $`e_\infty(x)=\exp(-\|x\|_2^2/2)`$, and the measure $`\mu_\infty=\pi^{-|D|}\lambda_D`$, where $`\lambda_D`$ is Lebesgue measure on $`\mathbb C^D`$. A vacuum model for $`(\beta,e,\mu)`$ consists of the complex-valued $`\mu`$-integrable functions $`u`$ that satisfy $`u(x)=\int u(y)\beta(y,x)e(x-y)\,d\mu(y)`$ at every $`x`$, with the $`L^1(\mu)`$ norm.

The output is an element of $`\mathcal S(V)`$, the adelic vacuum model on $`\mathbb A_E^I`$ for the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,\eta}`$ with signs $`\eta`$. Its bicharacter is $`\psi_E((j/2)y^*J_{\eta,\mathbb A}x)`$, where $`\psi_E`$ is the [standard additive character](grh_std_add_char.md) of $`\mathbb A_E`$ and $`j/2`$ is embedded in the adeles. For a sign function $`a`$ on $`I`$, write $`\Sigma_a`$ for the [orthogonal-sum coordinates](grh_adelic_sum.md) of $`\mathbb A_E^I`$ with signs $`a`$. The model measure is the pushforward under $`\Sigma_1`$, for the constant sign $`1`$, of the product of $`\mu_\infty`$ and the finite Haar measure giving $`\widehat{\mathcal O}_E^I`$ mass one. Its [vacuum element](grh_vac_elem.md) $`\varphi^\circ_V`$ is the function with Gaussian factor $`\exp(-\pi\sum_{k\in I}\sum_w\mathrm{Im}(\Phi_w(j))|x_{k,w}|^2)`$ and finite factor $`\psi_{f,E}((\tau_{\mathcal W}\,j/2)\sum_{k\in I}\overline{x_{k,f}}x_{k,f})`$ when $`x_f\in\alpha\widehat{\mathcal O}_E^I`$. The finite factor is zero elsewhere. Here $`\tau_{\mathcal W}=(1-j^{-1})/2`$ is the [trace-one element](grh_trace_one.md) of the Weil datum, the scalar used in the [vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$.

For a set $`Q`$ of finite places let $`e_Q`$ be the finite adele with component $`1`$ on $`Q`$ and $`0`$ elsewhere. Let $`\mathrm{red}_{\mathfrak m}:\widehat{\mathcal O}_E\to R`$ be the reduction map of $`\mathfrak m`$, the chosen ring homomorphism extending reduction on $`\mathcal O_E`$, with kernel $`t\widehat{\mathcal O}_E`$ for an integral idele $`t`$ equal to $`1`$ off $`\Pi`$. Define the lift $`F_\Psi`$ on $`(\mathbb A_{E,f})^I`$, the [inflation](grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}`$ of $`\Psi`$ read through [the matrix of a function on index pairs](grh_vec_to_mat.md) $`\mathrm{vec}^{-1}`$, by

```math
F_\Psi(z)=
\begin{cases}
\Psi\bigl((\mathrm{red}_{\mathfrak m}(e_\Pi z_{ij}))_{i\in N',\,j\in N}\bigr),& e_\Pi z_{ij}\in\widehat{\mathcal O}_E\text{ for all }(i,j)\in I,\\
0,&\text{otherwise}.
\end{cases}
```

Thus the lift tests integrality at the places dividing $`\mathfrak m`$, and $`\mathrm{vec}^{-1}`$ takes the first index as the row and the second as the column.

Let $`C^{\mathrm{Sch}}_\Pi`$ be the [Schrödinger combination map](grh_schrodinger_comb.md) for $`\Pi`$. It sends a finitely supported complex coefficient function $`c`$ on $`(\mathbb A_{E,f})^I`$ to the sum with coefficients $`c(z)`$ of the [Schrödinger translation operators](grh_schrodinger_act.md) $`\sigma_\Pi(z)`$ applied to the indicator of vectors integral at all places in $`\Pi`$. Let $`G_\Pi`$ be the fixed linear generalized inverse given by the existence of a linear generalized inverse, so $`C^{\mathrm{Sch}}_\Pi G_\Pi C^{\mathrm{Sch}}_\Pi=C^{\mathrm{Sch}}_\Pi`$. Write $`\varrho_V`$ for the [Heisenberg representation](grh_heis_rep.md) on $`\mathcal S(V)`$. The [naming map](grh_name.md) sends $`F_\Psi`$ to $`\mathcal N_\Pi(F_\Psi)=C^{\mathrm{H}}_{V,\Pi}(G_\Pi F_\Psi)`$, where the [Heisenberg combination map](grh_heisenberg_comb.md) is

```math
C^{\mathrm{H}}_{V,\Pi}(c)=\sum_{z\in\mathrm{supp}c}c(z)\,\varrho_V\bigl(\lambda_f(e_{\Pi\cup\bar\Pi}z)\bigr)\circ P^\Pi_V.
```

Here $`\lambda_f`$ is the [finite-place vector embedding](grh_fin_vec_2.md), which inserts the finite vector scaled by $`\alpha`$ into the adeles with zero infinite component, and $`P^\Pi_V`$ is the [finite-place averaging operator](grh_proj_on.md). Apply the naming operator to $`\varphi^\circ_V`$ and integrate the real Heisenberg action against $`v`$. We write $`v\otimes\Psi\otimes\varphi^\circ`$ for the resulting modulus datum, with $`S`$, $`T`$ and $`\mathfrak m`$ fixed by the context; it is the $`\mathcal S(V)`$-valued integral

```math
v\otimes\Psi\otimes\varphi^\circ
=\int_{W_\infty}v(y)\,\varrho_V\bigl(\Sigma_\eta(y,0)\bigr)\bigl(\mathcal N_\Pi(F_\Psi)\,\varphi^\circ_V\bigr)\,d\mu_\infty(y).
```

The definition permits empty index sets and the unit ideal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L66-L67)

```lean
/-- The datum v ⊗ Ψ ⊗ vac on Hom(S,T): real part v, the function Ψ on matrices modulo 𝔪 named at
the places dividing 𝔪, the vacuum elsewhere. -/
def _root_.modDatum Ψ v :=
  (S.hom T).integrated v (Space.name _ (𝔪.places) (𝔪.liftFn (Ψ ∘ vecToMat)) (Space.vacElem _))
```
