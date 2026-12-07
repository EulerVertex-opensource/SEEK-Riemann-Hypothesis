---
type: lemma
title: "Integral conductor of the additive character induced by a finite-adele projection"
status: draft
source:
  kind: note
depends_on: [grh_continuous_psi0, grh_psi_apply, grh_forall_psi0_mul_eq_one_iff]
uses_definitions: [grh_reads_at_2, grh_reads_at_psi, grh_weil_data, grh_semilocal_field, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ReadsAt.hasIntegralConductor_psi"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "77-81"
  statement_hash: "38cbdf281236"
  proof_hash: "ff723fbffb54"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished subring $`\mathcal O_F`$. Let $`S`$ be a set of finite places of $`E`$, let $`e_S`$ be the idempotent adele with component $`1`$ on $`S`$ and $`0`$ elsewhere, and let $`\pi\colon\mathbb A_{E,f}\to F`$ be a unital ring homomorphism.

Assume that $`\pi`$ [reads the components](../definitions/grh_reads_at_2.md) at $`S`$. This means that $`S`$ is disjoint from its conjugate, that $`\pi(x)\in\mathcal O_F`$ if and only if $`e_Sx\in\widehat{\mathcal O}_E`$ for every $`x\in\mathbb A_{E,f}`$, and that $`\pi`$ is continuous and admits a continuous additive section $`\sigma\colon F\to\mathbb A_{E,f}`$ satisfying $`\pi(\sigma(y))=y`$ for every $`y\in F`$ and $`\sigma(\pi(x))=e_Sx`$ for every $`x\in\mathbb A_{E,f}`$.

For the chosen section, define the complex-valued [additive character](../definitions/grh_reads_at_psi.md) $`\psi_\pi=\psi_0\circ\sigma`$, where $`\psi_0(z)=\psi_f(j\alpha\overline\alpha z)`$ is the [Weil-data character](../definitions/grh_std_lattice_psi0.md), $`\psi_f`$ is the standard finite-adelic additive character viewed as complex-valued, and $`j`$ and $`\alpha`$ are from the Weil data, with $`j`$ embedded diagonally. Then $`\psi_\pi`$ is continuous and, for every $`t\in F`$,
```math
\bigl(\forall s\in\mathcal O_F,\ \psi_\pi(ts)=1\bigr)
\quad\Longleftrightarrow\quad t\in\mathcal O_F.
```

## Proof

The chosen section $`\sigma`$ is continuous by the definition of reading the components at $`S`$, and $`\psi_0`$ is [continuous](grh_continuous_psi0.md). Their composition $`\psi_\pi`$ is therefore continuous.

The image of $`\widehat{\mathcal O}_E`$ under $`\pi`$ is exactly $`\mathcal O_F`$. Indeed, if $`u\in\widehat{\mathcal O}_E`$, then $`e_Su\in\widehat{\mathcal O}_E`$ because $`e_S\in\widehat{\mathcal O}_E`$ and this subring is closed under multiplication. Thus $`\pi(u)\in\mathcal O_F`$ by the integrality condition in the definition. Conversely, if $`s\in\mathcal O_F`$, set $`u=\sigma(s)`$. Then $`\pi(u)=s`$, and the section identity gives $`e_Su=\sigma(\pi(u))=\sigma(s)=u`$. Applying the integrality condition to $`u`$ now gives $`u\in\widehat{\mathcal O}_E`$.

Fix $`t\in F`$ and set $`x=\sigma(t)`$, so that $`\pi(x)=t`$. For each $`u\in\widehat{\mathcal O}_E`$, multiplicativity of $`\pi`$ and [the evaluation](grh_psi_apply.md) of $`\psi_\pi`$ on projected adeles give
```math
\psi_\pi(t\pi(u))=\psi_\pi(\pi(xu))=\psi_0(e_S(xu))=\psi_0((e_Sx)u).
```
Since $`\pi(\widehat{\mathcal O}_E)=\mathcal O_F`$, the condition $`\psi_\pi(ts)=1`$ for every $`s\in\mathcal O_F`$ is equivalent to $`\psi_0((e_Sx)u)=1`$ for every $`u\in\widehat{\mathcal O}_E`$. By [the self-duality](grh_forall_psi0_mul_eq_one_iff.md) of $`\widehat{\mathcal O}_E`$ under $`\psi_0`$, this holds exactly when $`e_Sx\in\widehat{\mathcal O}_E`$. By the integrality condition and $`\pi(x)=t`$, that is equivalent to $`t\in\mathcal O_F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L77-L81)

```lean
lemma ReadsAt.hasIntegralConductor_psi (h : ReadsAt S π) :
  HasIntegralConductor h.ψ := have ⟨c, e, _⟩ := h.3.2.choose_spec; ⟨continuous_psi₀.comp c, by
    simp [Function.Surjective.forall (⟨_, e ·⟩), ← map_mul, psi_apply, h.2]
    use fun x ↦ .trans ⟨by simp_all [mul_assoc, mul_mem], by grind [idem_mul_self]⟩
      (forall_psi₀_mul_eq_one_iff _)⟩
```
