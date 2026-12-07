---
type: lemma
title: "The Weil action commutes with the projection at integral places"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_omega_left, grh_data_inner_proj_on, grh_eq_zero_of_data_inner_self, grh_fin_heis_op_proj_on, grh_map_proj_on_eq_const, grh_proj_on_union]
uses_definitions: [grh_space_omega, grh_proj_on, grh_weil_data, grh_space_2, grh_kw, grh_heis_rep, grh_vac_elem, grh_fin_heis_op, grh_fin_vec_2, grh_semichar, grh_data_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ω_projOn"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "169-175"
  statement_hash: "d538f45d4fbf"
  proof_hash: "e2db1e3bc973"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign vector, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$, whose Gram matrix is $`\mathrm{diag}(s)`$ at the infinite places and the identity at the finite places. Let $`S`$ be any set of finite places of $`E`$ and let $`g=(g_\infty,g_f)\in G(E,s)=G_\infty(E,s)\times G_f(E,n)`$, where the infinite factor is the product of the groups $`U(\mathrm{diag}(s))`$ and the finite factor is the unitary group of the identity form over the finite adeles. Suppose that for every $`w\in S`$, the local component $`(g_f)_w`$ belongs to the integral subgroup $`K_w=\mathrm{GL}_n(\mathcal O_w)\subseteq\mathrm{GL}_n(E_w)`$, where $`\mathcal O_w`$ is the ring of integers of the completion $`E_w`$.

Write $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) on the Banach model $`\mathcal S(V)`$, and write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong average of the finite Heisenberg operators indexed by standard lattice vectors restricted to the conjugation closure $`S\cup\overline S`$. Then for every $`f\in\mathcal S(V)`$,

```math
\omega_V(g)(P^S_V f)=P^S_V(\omega_V(g)f).
```

## Proof

We first derive finite Heisenberg covariance $`\omega_V(a)\varrho_f(x)=\varrho_f(a_fx)\,\omega_V(a)`$ for every $`a=(a_\infty,a_f)\in G(E,s)`$ and $`x\in\mathbb A_{E,f}^n`$. Let $`\varrho_V`$ be the [adelic Heisenberg representation](../definitions/grh_heis_rep.md) on $`\mathcal S(V)`$ and $`\varphi^\circ_V\in\mathcal S(V)`$ the [vacuum element](../definitions/grh_vac_elem.md), with bicharacter $`\beta`$ and vacuum Haar measure $`\mu_{\mathbb A}`$ as in the definition of $`\omega_V`$. Because $`\beta`$ is multiplicative in each variable and alternating ($`\beta(w,w)=1`$), we have $`\beta(u,z+u)=\beta(u,z)`$ and $`\beta(v,-u)=\beta(v,u)^{-1}=\beta(u,v)`$, and hence $`\varrho_V(u)\varrho_V(v)=\beta(u,v)\,\varrho_V(u+v)`$ for all $`u,v\in\mathbb A_E^n`$. For any $`u\in\mathbb A_E^n`$ and $`h\in\mathcal S(V)`$, substituting $`y=z+u`$ in the defining Bochner integral for $`\omega_V(a)(\varrho_V(u)h)`$ by translation invariance of $`\mu_{\mathbb A}`$, and using that the action of $`a`$ is additive and preserves $`\beta`$, gives

```math
\omega_V(a)\bigl(\varrho_V(u)h\bigr)
=\Delta(a)\int_{\mathbb A_E^n}\beta(u,y)\,h(y-u)\,\varrho_V(a\cdot y)\varphi^\circ_V\,d\mu_{\mathbb A}(y)
=\Delta(a)\int_{\mathbb A_E^n}h(z)\,\beta(a\cdot u,a\cdot z)\,\varrho_V(a\cdot u+a\cdot z)\varphi^\circ_V\,d\mu_{\mathbb A}(z).
```

The integrand equals $`\varrho_V(a\cdot u)\bigl(h(z)\,\varrho_V(a\cdot z)\varphi^\circ_V\bigr)`$. Since $`h`$ is $`\mu_{\mathbb A}`$-integrable while $`z\mapsto\varrho_V(a\cdot z)\varphi^\circ_V`$ is continuous and has constant norm $`\|\varphi^\circ_V\|`$, the function $`z\mapsto h(z)\,\varrho_V(a\cdot z)\varphi^\circ_V`$ is Bochner integrable, so the bounded linear operator $`\varrho_V(a\cdot u)`$ pulls outside the integral to give adelic covariance $`\omega_V(a)(\varrho_V(u)h)=\varrho_V(a\cdot u)(\omega_V(a)h)`$. For the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f(x)=\mathrm{sc}(x)\,\varrho_V(\lambda_f(x))`$, the [embedded vector](../definitions/grh_fin_vec_2.md) $`\lambda_f(x)=(0,\alpha x)`$ satisfies $`a\cdot\lambda_f(x)=(0,a_f(\alpha x))=(0,\alpha(a_fx))=\lambda_f(a_fx)`$, and since $`a_f\in U(1_n,\mathbb A_{E,f})`$ satisfies $`a_f^*a_f=1_n`$, we have $`(a_fx)^*(a_fx)=x^*a_f^*a_fx=x^*x`$ and thus $`\mathrm{sc}(a_fx)=\mathrm{sc}(x)`$ for the [semicharacter](../definitions/grh_semichar.md). Applying adelic covariance at $`u=\lambda_f(x)`$ together with complex-linearity of $`\omega_V(a)`$ therefore yields

```math
\omega_V(a)\bigl(\varrho_f(x)h\bigr)
=\mathrm{sc}(x)\,\omega_V(a)\bigl(\varrho_V(\lambda_f(x))h\bigr)
=\mathrm{sc}(a_fx)\,\varrho_V\bigl(\lambda_f(a_fx)\bigr)\bigl(\omega_V(a)h\bigr)
=\varrho_f(a_fx)\bigl(\omega_V(a)h\bigr).
```

Now write $`T=S\cup\overline S`$ and let $`e_T\in\mathbb A_{E,f}`$ be its idempotent. Because $`g_f\in U(1_n,\mathbb A_{E,f})`$ satisfies $`g_f^{-1}=g_f^*`$, for each finite place $`w`$ the local component $`(g_f^{-1})_w=(g_f)_w^{-1}`$ is the conjugate transpose of $`(g_f)_{\bar w}`$ under the local conjugation isomorphism $`E_{\bar w}\xrightarrow{\sim}E_w`$ (which maps $`\mathcal O_{\bar w}`$ onto $`\mathcal O_w`$). Since $`K_w`$ is a subgroup, $`(g_f)_w\in K_w`$ for all $`w\in S`$ implies $`(g_f)_w\in K_w`$ for all $`w\in T`$, and hence $`(a_f^{-1})_w\in K_w`$ for every $`w\in T`$ and both $`a\in\{g,g^{-1}\}`$. For such $`a`$, any $`h\in\mathcal S(V)`$, and any $`y\in\widehat{\mathcal O}_E^n`$, set $`z=a_f^{-1}(e_Ty)`$. Then $`z_w=(a_f^{-1})_w y_w\in\mathcal O_w^n`$ for $`w\in T`$ and $`z_w=0\in\mathcal O_w^n`$ for $`w\notin T`$, so $`z\in\widehat{\mathcal O}_E^n`$ and $`e_Tz=z=a_f^{-1}(e_Ty)`$. By [invariance](grh_fin_heis_op_proj_on.md) of $`P^S_V`$ under lattice translations supported on the conjugation closure applied to $`z\in\widehat{\mathcal O}_E^n`$, we have $`\varrho_f(e_Tz)(P^S_Vh)=P^S_Vh`$. Applying $`\omega_V(a)`$ and using finite covariance at $`x=e_Tz`$ gives

```math
\varrho_f(e_Ty)\bigl(\omega_V(a)(P^S_Vh)\bigr)
=\omega_V(a)\bigl(\varrho_f(e_Tz)(P^S_Vh)\bigr)
=\omega_V(a)(P^S_Vh).
```

Since this holds for every $`y\in\widehat{\mathcal O}_E^n`$, [averaging finite Heisenberg operators preserves a constant image](grh_map_proj_on_eq_const.md) (with the identity operator on $`\mathcal S(V)`$) yields $`P^S_V(\omega_V(a)(P^S_Vh))=\omega_V(a)(P^S_Vh)`$ for both $`a\in\{g,g^{-1}\}`$ and every $`h\in\mathcal S(V)`$.

Finally, let $`\langle\cdot,\cdot\rangle_V`$ be the [bounded sesquilinear form](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$. For any $`h'\in\mathcal S(V)`$, applying [self-adjointness](grh_data_inner_proj_on.md) of $`P^S_V`$, [moving a Weil operator across the pairing](grh_data_inner_omega_left.md), and the identity $`P^S_V\omega_V(a)P^S_V=\omega_V(a)P^S_V`$ for $`a=g`$ and $`a=g^{-1}`$ gives

```math
\langle\omega_V(g)(P^S_Vf),h'\rangle_V
=\langle P^S_V\omega_V(g)P^S_Vf,h'\rangle_V
=\langle f,P^S_V\omega_V(g^{-1})P^S_Vh'\rangle_V
=\langle f,\omega_V(g^{-1})P^S_Vh'\rangle_V
=\langle P^S_V(\omega_V(g)f),h'\rangle_V.
```

Taking $`h'=\omega_V(g)(P^S_Vf)-P^S_V(\omega_V(g)f)`$ and using conjugate-linearity in the first argument yields $`\langle h',h'\rangle_V=0`$, whence $`\omega_V(g)(P^S_Vf)=P^S_V(\omega_V(g)f)`$ by [vanishing self-pairing in the adelic vacuum model](grh_eq_zero_of_data_inner_self.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L169-L175)

```lean
/-- If g in G has component in GL_n(O_w) at every place w of S, then ω(g) commutes with P^S =
`Space.projOn` S. -/
lemma ω_projOn {g : G E s} (h : ∀ w ∈ S, g.2.atPlace w ∈ Kw ..) f :
    V.ω g (V.projOn S f) = V.projOn S (V.ω g f) := sub_eq_zero.1 (V.eq_zero_of_dataInner_self (by
  have A g h f := V.map_projOn_eq_const (.id ..) fun y
    l ↦ by simpa using congrArg (V.ω g) (V.finHeisOp_projOn (S :=
    S) ((g.2⁻¹.mulVec_mem_integralBox h).2 (smul_mem_stdLattice (idem_mem_Ô S.conjClosure) l)) f)
  simp_all [dataInner_projOn, dataInner_omega_left, ← projOn_union, ← inv_mk, or_imp,
    atPlace_star_mem_iff.1 ∘ h _]))
```
