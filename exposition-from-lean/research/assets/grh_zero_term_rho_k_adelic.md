---
type: lemma
title: "The zero term of a splitting is invariant under Heisenberg translation along the isotropic frame"
status: draft
source:
  kind: note
depends_on: [grh_u3f1_apply, grh_apply_vec_at_point_add, grh_data_ext]
uses_definitions: [grh_weil_data, grh_space_2, grh_splitting, grh_k_adelic, grh_space_u3f1, grh_splitting_zero_term, grh_std_form_2, grh_to_adele_2, grh_raw_theta, grh_heis_rep, grh_adelic_heis, grh_std_add_char, grh_quot_mean, grh_space_rat_vectors]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.zeroTerm_rho_kAdelic"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "563-565"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring. Let $`n,n_0,p`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$ be sign functions, and let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$. Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ relative to $`V_0`$ indexed by $`p`$, let $`\tilde k=X_V^{-1}k_{\mathbb A}\in\mathrm{Mat}_{n\times p}(\mathbb A_E)`$ be its [isotropic frame in standard adelic coordinates](../definitions/grh_k_adelic.md), where $`X_V`$ is the chosen adelic frame of $`V`$ and $`k_{\mathbb A}=\iota(k)`$ is the entrywise diagonal image of the isotropic frame $`k`$ of $`D`$, let $`\varrho_V`$ denote the [Heisenberg operators](../definitions/grh_space_u3f1.md) on $`\mathcal S(V)`$, and let $`Z_D\colon\mathcal S(V)\to\mathcal S(V_0)`$ be the [zero-term operator](../definitions/grh_splitting_zero_term.md) of $`D`$. Then for every $`x\in\mathbb A_E^p`$ and every $`f\in\mathcal S(V)`$,

```math
Z_D\bigl(\varrho_V(\tilde k x)f\bigr)=Z_D(f).
```

## Proof

Write $`A=\mathbb A_E`$, let $`X=X_V`$ and $`X_0=X_{V_0}`$ be the adelic frames, and put $`H=J_{s,\mathbb A}`$, the [standard adelic form](../definitions/grh_std_form_2.md). Denote the residual embedding matrix of the splitting by $`i\in\mathrm{Mat}_{n\times n_0}(E)`$ and set

```math
\tilde\iota=X^{-1}i_A X_0,\qquad \tilde k=X^{-1}k_A,
```

where a subscript $`A`$ denotes the entrywise [diagonal adelic embedding](../definitions/grh_to_adele_2.md). For a vector $`g\in\mathcal S(U)`$, with $`U=V`$ or $`V_0`$, use the theta evaluation

```math
\widetilde g(z)=\theta^{\mathrm{raw}}_U\bigl(\varrho_U(z)g\bigr),
```

where $`\theta^{\mathrm{raw}}_U`$ is the [raw theta functional](../definitions/grh_raw_theta.md). These evaluations are continuous in $`z`$: the [Heisenberg representation](../definitions/grh_heis_rep.md) is jointly continuous, and the raw theta functional is continuous. Throughout the proof, values with a tilde mean this evaluation.

The splitting identities $`k^*Jk=0`$ and $`i^*Jk=0`$, together with $`X^*J_A X=H`$, give

```math
\tilde k^*H\tilde k=k_A^*J_Ak_A=0,\qquad
\tilde\iota^*H\tilde k=X_0^*i_A^*J_Ak_A=0.
```

The standard form $`H`$ is Hermitian, since its infinite components are real diagonal sign matrices and its finite component is the identity. Taking conjugate transposes of the second equality therefore also gives $`\tilde k^*H\tilde\iota=0`$. Thus, if $`y\in A^{n_0}`$ and $`b,u\in A^p`$, then

```math
(\tilde k u)^*H(\tilde\iota y+\tilde k b)=0,
\qquad
(\tilde\iota y+\tilde k b)^*H\tilde k u=0.\qquad\text{(1)}
```

Let $`\beta`$ be the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md), so

```math
\beta(z,w)=\psi_E\bigl((j/2)_A\,w^*Hz\bigr),
```

where $`j`$ belongs to the Weil datum and $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md). Since $`\psi_E(0)=1`$, both pairings in (1) yield a scalar factor equal to $`1`$.

Fix $`y\in A^{n_0}`$ and define

```math
F_y(b)=\widetilde f(\tilde\iota y+\tilde k b)\qquad(b\in A^p).
```

This is continuous. It is periodic under $`E^p`$ embedded diagonally in $`A^p`$. To see this, take $`\gamma\in E^p`$ and let $`\gamma_A\in A^p`$ be its image. The vector

```math
v=\tilde k\gamma_A=X^{-1}(k\gamma)_A
```

is a [rational vector](../definitions/grh_space_rat_vectors.md) of $`V`$. Apply [quasi-periodicity under rational translations](grh_apply_vec_at_point_add.md) with rational vector $`k\gamma\in E^n`$ and adelic vector $`z=\tilde\iota y+\tilde k b`$. It gives

```math
\beta(v,z)\,\widetilde f(v+z)=\widetilde f(z).
```

The second equality in (1) says $`\beta(v,z)=1`$, and hence $`F_y(b+\gamma_A)=F_y(b)`$. Consequently $`F_y`$ descends to a well-defined continuous function $`\overline F_y`$ on the compact additive quotient $`Q=A^p/E^p`$. Continuity follows from the defining quotient topology. The function is Borel measurable and bounded, since its image is a compact subset of $`\mathbb C`$; thus it is integrable for the Haar probability measure $`\mu_Q`$.

Now fix the vector $`x\in A^p`$ of the statement. By the [pointwise Heisenberg formula in the theta realization](grh_u3f1_apply.md), for every $`b\in A^p`$,

```math
\begin{aligned}
\widetilde{\varrho_V(\tilde k x)f}(\tilde\iota y+\tilde k b)
&=\beta(\tilde\iota y+\tilde k b,\tilde k x)\,
  \widetilde f(\tilde\iota y+\tilde k b+\tilde k x)\\
&=F_y(b+x).
\end{aligned}\qquad\text{(2)}
```

The scalar is $`1`$ by the first equality in (1). Write $`r(q)\in A^p`$ for the representatives used in the [quotient Haar mean](../definitions/grh_quot_mean.md), and $`[x]\in Q`$ for the image of $`x`$. The [defining formula for the zero term](../definitions/grh_splitting_zero_term.md), (2), periodicity, and translation invariance of $`\mu_Q`$ imply

```math
\begin{aligned}
\widetilde{Z_D(\varrho_V(\tilde k x)f)}(y)
&=\int_Q F_y(r(q)+x)\,d\mu_Q(q)\\
&=\int_Q\overline F_y(q+[x])\,d\mu_Q(q)\\
&=\int_Q\overline F_y(q)\,d\mu_Q(q)\\
&=\widetilde{Z_Df}(y).
\end{aligned}
```

Both quotient integrands are continuous and integrable, as already proved, so the convention assigning zero to a nonintegrable mean has no effect. This equality holds for every $`y\in A^{n_0}`$. Applying [extensionality by theta evaluation](grh_data_ext.md) to $`V_0`$ yields

```math
Z_D\bigl(\varrho_V(\tilde k x)f\bigr)=Z_D(f).
```

All computations allow empty index sets. In particular, if $`p`$ is empty, then $`x=0`$ and the quotient has one element; if $`n_0`$ is empty, extensionality still applies to its single adelic vector. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L563-L565)

```lean
lemma zeroTerm_rho_kAdelic : D.zeroTerm (V.ϱ (D.kAdelic *ᵥ x) f) = D.zeroTerm f := by
```

The section variables supply `{E : Type _} [Field E] [CMType E] [WeilData E] {n : Type _} [Fintype n] {s : n → ℤˣ} {n₀ p : Type _} [Fintype n₀] [Fintype p] {s₀ : n₀ → ℤˣ} {V : Space E n s} {V₀ : Space E n₀ s₀} {D : V.Splitting V₀ p} (x) (f : 𝒮 V)`, and `kAdelic = V.x⁻¹.1 * D.k.map toAdele`.
