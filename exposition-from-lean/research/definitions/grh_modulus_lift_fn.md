---
type: definition
title: "Linear lift of residue-ring functions to finite adelic vectors"
status: draft
depends_on: [grh_modulus_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.liftFn"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "59-60"
  statement_hash: "0a26ff1fe7bd"
  proof_hash: "c9309784b40e"
uses_definitions: [grh_af, grh_modulus_places, grh_modulus_reduction]
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. Let $`\mathfrak m`$ be a [modulus](grh_modulus_2.md): a nonzero ideal of $`\mathcal O_E`$ such that, for every nonzero prime ideal $`w`$, $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\overline w`$, where $`\overline w`$ is the complex conjugate of $`w`$. Let $`I`$ be an arbitrary index set, possibly empty or infinite.

Write $`\mathcal O_E/\mathfrak m`$ for the residue ring of $`\mathfrak m`$, let $`\mathbb A_{E,f}`$ be the finite adele ring, and let $`\widehat{\mathcal O}_E`$ be its subring of adeles integral at every finite place. Let $`\mathrm{red}_{\mathfrak m}\colon\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ be the chosen ring homomorphism, the reduction map of $`\mathfrak m`$. It extends the quotient map on the diagonal copy of $`\mathcal O_E`$ and has kernel $`\mathfrak m\widehat{\mathcal O}_E`$. Set $`S=\mathrm{places}(\mathfrak m)=\{w\text{ finite}:\mathfrak m\subseteq w\}`$, the set of finite places dividing $`\mathfrak m`$, identifying each finite place with its prime ideal. Let $`e_S\in\mathbb A_{E,f}`$ be the idempotent with component $`1`$ at each $`w\in S`$ and component $`0`$ at every other finite place.

We write $`\mathrm{infl}_{\mathfrak m}`$ for the inflation map

```math
\mathrm{infl}_{\mathfrak m}\colon \mathrm{Map}(I\to\mathcal O_E/\mathfrak m,\mathbb C)\longrightarrow \mathrm{Map}(I\to\mathbb A_{E,f},\mathbb C).
```

It is $`\mathbb C`$-linear for pointwise addition and scalar multiplication. For each $`\Psi\colon(I\to\mathcal O_E/\mathfrak m)\to\mathbb C`$ and $`x\colon I\to\mathbb A_{E,f}`$, its value is

```math
\bigl(\mathrm{infl}_{\mathfrak m}(\Psi)\bigr)(x)=
\begin{cases}
\Psi\bigl(i\mapsto\mathrm{red}_{\mathfrak m}(e_S x(i))\bigr), & \text{if }e_S x(i)\in\widehat{\mathcal O}_E\text{ for every }i\in I,\\
0, & \text{otherwise}.
\end{cases}
```

The first branch applies exactly when every $`x(i)`$ is integral at every place dividing $`\mathfrak m`$. In that branch, the definition sets all components outside $`S`$ to zero before reducing each coordinate. For $`I=\varnothing`$ the condition holds vacuously, and the lift takes the value of $`\Psi`$ at the unique empty vector.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L59-L60)

```lean
/-- The function on finite adelic vectors equal to Ψ(x mod 𝔪) if x is integral at the places
dividing 𝔪, read on those components, and 0 otherwise. -/
@[simps -isSimp] def liftFn {n : Type _} : ((n → 𝔪.ResRing) → ℂ) →ₗ[ℂ] (n → 𝔸f E) → ℂ := ⟨⟨fun Ψ
  x ↦ if h : ∀ i, idem 𝔪.places * x i ∈ _ then Ψ (𝔪.reduction ⟨_, h ·⟩) else 0, by aesop⟩, by aesop⟩
```
