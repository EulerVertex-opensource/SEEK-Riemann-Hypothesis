---
type: definition
title: "Theta lift attached to an abstract kernel"
status: draft
depends_on: [grh_alg_form, grh_weight_rep, grh_weyl_index, grh_conj_weyl_rep, grh_kernel_2, grh_class_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Kernel.lift"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "73-79"
  statement_hash: "22c0a41fb5a9"
  proof_hash: "fef04bd97807"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n,n'`$ be finite index sets. Write $`V_E^\infty`$ for the set of infinite places of $`E`$, and fix maps $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e,e_a:V_E^\infty\to\mathbb Z`$. For $`m=n,n'`$, let $`G_m=U_m(\mathbb A_{E,f})`$ be the finite adelic unitary group of the identity Hermitian form, let $`\iota_m:U_m(E)\to G_m`$ be the finite adelic embedding, and put $`W_m=\mathbb C^{I_{m,\kappa}}`$, where $`I_{m,\kappa}`$ is the [Weyl index set](grh_weyl_index.md). Its elements are families of chosen standard tableaux, one at each infinite place, with rows indexed by $`m`$, heights below $`|m|`$, and multiplicities prescribed by $`\kappa`$. For any map $`d:V_E^\infty\to\mathbb Z`$, write $`\rho^{I_m}_{\kappa,d}`$ for the [weight representation](grh_weight_rep.md) of $`U_m(E)`$ on $`W_m`$ for the standard space $`I_m`$, obtained from the archimedean components via the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,d}`$. Thus the space $`\mathcal A^{\mathrm{sm}}_{\kappa,d}(m)`$ of [algebraic forms](grh_alg_form.md) of weight $`(\kappa,d)`$ is the space of functions $`\psi:G_m\to W_m`$ with open right stabilizer and with $`\psi(\iota_m(\gamma)g)=\rho^{I_m}_{\kappa,d}(\gamma)\psi(g)`$ for all $`\gamma\in U_m(E)`$ and $`g\in G_m`$.

Let $`K\le G_n`$ be an open subgroup contained in the stabilizer of the standard lattice, and let $`S`$ be a complex vector space. Fix an [abstract theta kernel](grh_kernel_2.md) $`k`$ with parameters $`(n,n',\kappa,e,e_a,K,S)`$. Its data are a complex representation $`\omega`$ of $`G_n\times G_{n'}`$ on $`S`$ and a complex-linear map $`\mathcal J_k:S\to\mathrm{Hom}_{\mathbb C}(W_n,W_{n'})`$, the jet matrix of $`k`$. For each $`\Phi\in S`$, the orbit map $`x\mapsto\omega(x)\Phi`$ has open right stabilizer. For all $`\gamma\in U_n(E)`$, $`\delta\in U_{n'}(E)`$, $`\Phi\in S`$, and $`v\in W_n`$, the kernel satisfies

```math
\mathcal J_k\bigl(\omega(\iota_n(\gamma),\iota_{n'}(\delta))\Phi\bigr)\bigl(\rho^{I_n}_{\kappa,e}(\gamma)v\bigr)=\rho^{I_{n'}}_{\kappa,e_a}(\delta)\mathcal J_k(\Phi)(v).
```

We write $`\Theta_k`$ for the theta lift attached to $`k`$: it is the complex-linear map

```math
\Theta_k:S\longrightarrow\mathrm{Hom}_{\mathbb C}\bigl(\mathcal A^{\mathrm{sm}}_{\kappa,e}(n),\mathcal A^{\mathrm{sm}}_{\kappa,e_a}(n')\bigr)
```

defined as follows. For $`\Phi\in S`$, $`\varphi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$, and $`h\in G_{n'}`$, set $`F_h(g)=\mathcal J_k(\omega(g,h)\Phi)(\varphi(g))`$ for $`g\in G_n`$. Put $`\Gamma=\iota_n(U_n(E))`$ and $`K_h=K\cap\{u\in G_n:F_h(gu)=F_h(g)\text{ for every }g\in G_n\}`$. Then the value of the lift at $`h`$ is the [class integral](grh_class_integral.md) normalized by $`\mathrm{vol}(K)=1`$, namely

```math
\bigl(\Theta_k(\Phi)\varphi\bigr)(h)
=\int_{\Gamma\backslash G_n}F_h(g)\,dg_K
=\frac{1}{[K:K_h]}
\sum_{c\in\Gamma\backslash G_n/K_h}
\frac{F_h(g_c)}{|\Gamma\cap g_c K_h g_c^{-1}|},
```

where $`g_c`$ is the chosen representative of $`c`$ and the reciprocals act as rational scalars on $`W_{n'}`$. The output form has open right stabilizer and transforms on the left by $`\rho^{I_{n'}}_{\kappa,e_a}`$ under $`\iota_{n'}(U_{n'}(E))`$. The assignment is complex-linear in each of $`\Phi`$ and $`\varphi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L73-L79)

```lean
/-- The theta lift with datum Φ: φ goes to the smooth form h ↦ ∫ jetMatrix(ω(g,h)Φ)(φ(g)) dg over
Γ\G, Γ the rational points, with vol K = 1. -/
def Kernel.lift : S →ₗ[ℂ] AlgForm n κ e →ₗ[ℂ] AlgForm n' κ ea := by
  apply LinearMap.mk₂ ℂ fun Φ φ ↦ ⟨fun h ↦ classIntegral stdRatPoints K fun g ↦
    k.jetMatrix (k.ω (g, h) Φ) (φ.1 g), (comap (.inr ..) (rightStab (k.ω · Φ))).isOpen_mono (fun _ ↦
    (by simp [← · ⟨_, ·⟩])) ((k.4 Φ).preimage (.prodMk_right 1)), fun γ h ↦ map_classIntegral
    (weightRep _ _ _ γ).toAddMonoidHom 1 (o := by simp [← k.3 1])⟩ <;> intros <;> ext :
    2 <;> simp [classIntegral_add, ← Pi.add_def] <;>
    exact map_classIntegral (DistribSMul.toAddMonoidHom _ _) 1
```
