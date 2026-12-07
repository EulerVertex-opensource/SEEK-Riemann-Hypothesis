---
type: definition
title: "Theta-lift identity for families of algebraic forms"
status: draft
depends_on: [grh_std_space_2, grh_alg_form, grh_twisted_pair_weil, grh_integrated, grh_poly_vector, grh_alg_form_coeff, grh_weil_data, grh_aut_char, grh_space_finite_part, grh_weyl_index, grh_conj_weyl_rep, grh_adelic_sum, grh_space_theta, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsThetaLift"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "48-51"
  statement_hash: "7ceb92b1101e"
  proof_hash: "ab24a6f66a7f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places. Let $`\iota,\iota'`$ be finite index sets and let $`O`$ be an arbitrary index set. Fix $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e,e':V_E^\infty\to\mathbb Z`$. For each $`o\in O`$ and each finite index set $`n`$, let $`a_o(n)\in\widehat{[U(1)]}`$, the [group of continuous circle-valued characters](grh_aut_char.md) of the norm-one adeles that are trivial on rational points; write $`\mathbf a_o`$ for the family $`n\mapsto a_o(n)`$.

For a finite index set $`n`$, write $`I_n`$ for the [standard definite space](grh_std_space_2.md) with Gram matrix and adelic frame both equal to the identity. Its adelic unitary group is $`G_n=G_{n,\infty}\times G_{n,f}`$, where $`G_{n,\infty}=\prod_{w\in V_E^\infty}U_n(\mathbb C)`$ and $`G_{n,f}=\{u\in\mathrm{GL}_n(\mathbb A_{E,f}):u^*u=1\}`$. Set $`H=\mathrm{Hom}(I_\iota,I_{\iota'})`$, with coordinates indexed by $`\iota'\times\iota`$ and all signs positive. Let $`\mathcal W_f(H)\subseteq\mathcal S(H)`$ be the [finite part](grh_space_finite_part.md), the complex span of the finite Heisenberg translates of the vacuum in the adelic model $`\mathcal S(H)`$. For each $`o`$ we are given a complex-linear map

```math
k_o:\mathcal W_f(H)\longrightarrow \mathrm{Hom}_{\mathbb C}\bigl(\mathcal A^{\mathrm{sm}}_{\kappa,e}(\iota),\mathcal A^{\mathrm{sm}}_{\kappa,e'}(\iota')\bigr)
```

between spaces of [algebraic forms](grh_alg_form.md).

Put $`W_{n,\kappa}=\mathbb C^{I_{n,\kappa}}`$, the space of functions on the [Weyl index set](grh_weyl_index.md) $`I_{n,\kappa}`$ of specified families of standard tableaux. An algebraic form of weight $`(\kappa,d)`$ is a function $`\phi:G_{n,f}\to W_{n,\kappa}`$ with open right stabilizer and satisfying $`\phi(\gamma_f u)=\overline\rho_{\kappa,d}(\gamma_\infty)\phi(u)`$ for each rational unitary element $`\gamma`$ and each $`u\in G_{n,f}`$, where $`\overline\rho_{\kappa,d}`$ is the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) at the all-positive sign vector on $`n`$. Thus its [coefficient](grh_alg_form_coeff.md) against a complex-linear functional $`L`$ at $`q=(q_\infty,q_f)`$ is $`F^L_\phi(q)=L\bigl(\overline\rho_{\kappa,d}(q_\infty^{-1})\phi(q_f)\bigr)`$.

For $`J=V_E^\infty\times(\iota'\times\iota)`$ and a complex polynomial $`P`$ in variables indexed by $`J`$, the [polynomial vector](grh_poly_vector.md) in the Fock space is $`v_P(z)=P((\overline{z_j})_{j\in J})\exp(-\sum_{j\in J}|z_j|^2/2)`$. For $`\Phi\in\mathcal W_f(H)`$, write $`I_H(v_P)\Phi`$ for the [integrated Heisenberg representation](grh_integrated.md) applied to $`v_P`$ and the underlying element of $`\mathcal S(H)`$ of $`\Phi`$. This is the integral of $`v_P(y)R_\infty(y)\Phi`$ over $`\mathbb C^J`$ with Lebesgue measure scaled by $`\pi^{-|J|}`$, where $`R_\infty`$ is the Heisenberg action through the archimedean summand of the [orthogonal-sum coordinates](grh_adelic_sum.md) $`\Sigma_1`$. Let $`\theta_H`$ be the bounded [theta functional](grh_space_theta.md) of $`H`$. Write $`\omega_{\mathbf a_o}(g,h)`$ for the [determinant-twisted Weil representation](grh_twisted_pair_weil.md) of the pair $`(I_\iota,I_{\iota'})`$ with character family $`\mathbf a_o`$. It acts by the Weil operator for $`X\mapsto hXg^{-1}`$ multiplied by $`a_o(\iota)(\det h)\,a_o(\iota')(\det g)^{-1}`$. Let $`\mu_{I_\iota}`$ be the [cutoff-weighted quotient measure](grh_space_quot_measure.md) for $`I_\iota`$, the Haar measure on $`G_\iota`$ weighted by the chosen cutoff for counting measure on its rational unitary subgroup.

We say that the $`k_o`$ are theta lifts for the characters $`a_o`$ (with weights $`\kappa,e,e'`$) if for every such polynomial $`P`$ and every complex-linear functional $`t:W_{\iota,\kappa}\to\mathbb C`$, there exists a complex-linear functional $`t':W_{\iota',\kappa}\to\mathbb C`$ such that for every $`o\in O`$, every $`\Phi\in\mathcal W_f(H)`$, every $`\phi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(\iota)`$, and every $`h=(h_\infty,h_f)\in G_{\iota'}`$, one has

```math
\int_{G_\iota}
\theta_H\!\left(\omega_{\mathbf a_o}(g,h)\,I_H(v_P)\Phi\right)
\,t\!\left(\overline\rho_{\kappa,e}(g_\infty^{-1})\phi(g_f)\right)
\,d\mu_{I_\iota}(g)
=
t'\!\left(\overline\rho_{\kappa,e'}(h_\infty^{-1})\bigl(k_o(\Phi)(\phi)\bigr)(h_f)\right).
```

The same $`t'`$ works for all $`o,\Phi,\phi,h`$ once $`P`$ and $`t`$ are fixed. The left-hand integral is taken to be zero when the integrand is not integrable.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L48-L51)

```lean
/-- The k o are theta lifts for the characters a o: for every polynomial P and functional t, some t′
satisfies ∫ θ(`twistedPairWeil` (a o) (g, h)(v_P ⊗ Φ))·t(g_∞⁻¹φ(g_f)) dg = t′(h_∞⁻¹(k o Φ φ)(h_f))
for all o, Φ, φ, h. -/
def Space.IsThetaLift {O : Type*} κ e e' (a : O → _) (k : O → ((stdSpace E ι).hom
  (stdSpace E ι')).finitePart →ₗ[ℂ] AlgForm (E := E) ι κ e →ₗ[ℂ] AlgForm ι' κ e') := ∀ P t, ∃ t',
  ∀ o Φ φ h, ∫ g, θ _ (twistedPairWeil (a o) (g, h) (integrated _ (polyVector _ P) Φ.1)) *
  algFormCoeff 1 t φ g ∂(stdSpace ..).quotMeasure = algFormCoeff 1 t' (k o Φ φ) h
```
