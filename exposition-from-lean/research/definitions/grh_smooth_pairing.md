---
type: definition
title: "Normalized sesquilinear pairing on smooth algebraic modular forms"
status: draft
depends_on: [grh_space_forms, grh_class_integral, grh_space_gamma_f, lib_unitary_group_hermitian_adelic, grh_space_2, grh_weyl_index, grh_weight_rep, grh_conj_weyl_rep, grh_emb_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "smoothPairing"
  module: "Lib.Adelic.CuspForms.SmoothFormPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/SmoothFormPairing.lean"
  lines: "54-56"
  statement_hash: "091da060948c"
  proof_hash: "9b46b598d461"
uses_definitions: [grh_kf]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Fix a [Hermitian space with a chosen adelic point](grh_space_2.md) $`V=(J,x)`$ of signature $`1`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^*J_{\mathbb A_E}x`$ is the identity at every infinite place and on the finite adeles, where $`J_{\mathbb A_E}`$ is the entrywise adelic image of $`J`$.

Write $`V_E^\infty`$ for the set of infinite places and fix a weight $`\kappa=(\lambda,e)`$ with $`\lambda:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Let $`W=\mathbb C^{I_{n,\lambda}}`$, the space of complex-valued functions on the [set](grh_weyl_index.md) $`I_{n,\lambda}`$ of families of chosen standard fillings for $`\lambda`$. Let $`\rho=\rho^V_{\lambda,e}`$ be the [weight representation](grh_weight_rep.md) of $`U(J)(E)`$ on $`W`$, obtained by applying the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\lambda,e}`$ to the infinite components of $`x^{-1}\gamma x`$. Here $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^*J\gamma=J\}`$.

Set $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$. Write $`(x^{-1}\gamma x)_f`$ for the [finite component](grh_emb_fin.md) of $`x^{-1}\gamma x`$ and let $`\Gamma_f`$ be the [image](grh_space_gamma_f.md) of $`U(J)(E)`$ under this map. Let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. The complex vector space $`F=\mathcal A_\kappa(V)`$ of [algebraic modular forms of weight](grh_space_forms.md) $`\kappa`$ consists of the functions $`\phi:G_f\to W`$ whose right-translation stabilizer is open and which satisfy

```math
\phi((x^{-1}\gamma x)_fg)=\rho(\gamma)\phi(g)
\qquad(\gamma\in U(J)(E),\ g\in G_f).
```

Let $`\sigma:\mathbb C\to\mathbb C`$ be a unital ring homomorphism. Fix a pairing $`B:W\times W\to\mathbb C`$ that is additive and $`\sigma`$-semilinear in its first argument and complex-linear in its second argument. Assume that

```math
B(\rho(\gamma)v,\rho(\gamma)v')=B(v,v')
\qquad(\gamma\in U(J)(E),\ v,v'\in W).
```

We write $`\langle\cdot,\cdot\rangle_B`$ for the $`\sigma`$-semilinear map from $`F`$ to $`\mathrm{Hom}_{\mathbb C}(F,\mathbb C)`$ defined as follows. For $`\phi,\psi\in F`$, put $`f(g)=B(\phi(g),\psi(g))`$ and let $`H=\{k\in K_0:f(gk)=f(g)\text{ for every }g\in G_f\}`$. The value $`\langle\phi,\psi\rangle_B`$ is the [class integral](grh_class_integral.md) $`\int_{\Gamma_f\backslash G_f}f\,dg_{K_0}`$ of $`f`$ over $`\Gamma_f\backslash G_f`$ with normalization $`\mathrm{vol}(K_0)=1`$, given by

```math
\langle\phi,\psi\rangle_B
=\bigl([K_0:H]_0\bigr)^{-1}
\sum_{c\in\Gamma_f\backslash G_f/H}^{\mathrm{fin}}
\bigl(\#_0(\Gamma_f\cap g_c H g_c^{-1})\bigr)^{-1}
B(\phi(g_c),\psi(g_c)),
```

where $`g_c`$ is a chosen representative of $`c`$. The definition uses the stated invariance of $`B`$. The subscript $`0`$ means that an infinite index or cardinality is recorded as zero. The reciprocals are taken in $`\mathbb Q`$ with $`0^{-1}=0`$ and act on $`\mathbb C`$ by scalar multiplication. The finite-support sum sums the nonzero terms when their support is finite and equals zero when that support is infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/SmoothFormPairing.lean#L54-L56)

```lean
/-- For a σ-sesquilinear B invariant under the weight κ action of U(J)(E), V definite, the
pairing (φ, φ') ↦ ∫ B(φ(g), φ'(g)) dg of forms, over Γ\G_f with vol K₀ = 1. -/
def smoothPairing : V.forms κ →ₛₗ[σ] V.forms κ →ₗ[ℂ] ℂ := by apply (LinearMap.mk₂'ₛₗ _ _ fun φ φ' ↦
           classIntegral V.Γf (Kf ..) fun g ↦ B (φ.1 g) (φ'.1 g)) <;> simp [classIntegral_add,
  ← Pi.add_def, *]
```
