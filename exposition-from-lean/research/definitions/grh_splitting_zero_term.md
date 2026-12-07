---
type: definition
title: "Zero-term operator along the isotropic frame of a splitting"
status: draft
depends_on: [grh_weil_data, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.zeroTerm"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "556-556"
  statement_hash: "42a4afbb58bb"
  proof_hash: "53b6f727142d"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`A=\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ and use the diagonal embedding $`E\hookrightarrow A`$ determined by the chosen embeddings. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times=\{\pm1\}`$ a sign function. Let $`n_0,p`$ be finite index sets and $`s_0:n_0\to\mathbb Z^\times`$ another sign function. The index sets may be empty.

Take Hermitian spaces with chosen adelic points $`V`$ for $`(E,n,s)`$ and $`V_0`$ for $`(E,n_0,s_0)`$. Write $`J,J_0`$ for their Gram matrices over $`E`$ and $`X,X_0`$ for their invertible adelic frames. The frames carry the adelic Gram matrices to the respective standard forms, which are diagonal with entries $`s`$ or $`s_0`$ at each infinite place and are the identity at the finite places. Fix a splitting $`D`$ of $`V`$ over $`V_0`$ indexed by $`p`$. Its matrices $`k,\ell\in\mathrm{Mat}_{n\times p}(E)`$ and $`\iota\in\mathrm{Mat}_{n\times n_0}(E)`$ satisfy

```math
k^*Jk=\ell^*J\ell=0,\qquad \ell^*Jk=I_p,\qquad \iota^*J\iota=J_0,\qquad \iota^*Jk=\iota^*J\ell=0,\qquad |n|=|n_0|+2|p|,
```

where $`*`$ denotes conjugate transpose. If $`M_A`$ denotes entrywise diagonal embedding of a matrix $`M`$ over $`E`$, put $`\tilde\iota=X^{-1}\iota_A X_0`$ and $`\tilde k=X^{-1}k_A`$.

Write $`\mathcal S(V)`$ and $`\mathcal S(V_0)`$ for the complex Banach models of the respective adelic Heisenberg data, with their $`L^1`$ norms. For $`U=V`$ or $`V_0`$, evaluation of a model vector $`g`$ at an adelic vector $`z`$ means $`g(z)=\theta^{\mathrm{raw}}_U(\varrho_U(z)g)`$, where $`\theta^{\mathrm{raw}}_U`$ is the chosen [raw theta functional](grh_raw_theta.md) of $`U`$ and $`\varrho_U`$ is its Heisenberg operator.

Let $`Q=A^p/E^p`$ be the compact additive quotient by the coordinatewise diagonal image of $`E^p`$. Write $`r(q)\in A^p`$ for a fixed representative of $`q\in Q`$ and $`\mu_Q`$ for the additive Haar probability measure on $`Q`$. The integral is taken to be zero when the integrand is not integrable. We write $`Z_D:\mathcal S(V)\to\mathcal S(V_0)`$ for the zero term, a fixed choice of continuous complex-linear map with the following property; such a map exists by [a project result on splittings](../assets/grh_gap_exists_zero_term.md). For every $`f\in\mathcal S(V)`$ and every $`y\in A^{n_0}`$,

```math
(Z_Df)(y)=\int_Q f\bigl(\tilde\iota y+\tilde kr(q)\bigr)\,d\mu_Q(q).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L556-L556)

```lean
/-- The zero term along k: the bounded map 𝒮(V) → 𝒮(V₀) with (ev f)(y) the mean of f(ιy + kb)
over b in 𝔸^p modulo E^p. -/
def zeroTerm := D.exists_zeroTerm.choose
```
