---
type: lemma
title: "Descent of a kernel-conjugation-invariant function along a root choice"
status: draft
source:
  kind: note
depends_on: [grh_restrict_subgroup, grh_class_inner_eq_fibre_mean]
uses_definitions: [grh_descends_on_coset, grh_is_root_choice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRootChoice.descendsOnCoset_comp"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "142-147"
  statement_hash: "660e4e7e2840"
  proof_hash: "5cbac4b782cb"
---

## Statement

Let $`E`$, $`\Gamma`$, and $`G`$ be finite groups, let $`\pi\colon E\to\Gamma`$ and $`j\colon G\to E`$ be group homomorphisms, let $`\sigma\in\Gamma`$, and set $`n=\mathrm{ord}(\sigma)`$. Let $`r\colon G\to E`$ be a [root choice](../definitions/grh_is_root_choice.md) for $`(\pi,\sigma,j)`$. Thus $`j`$ is injective, and for every $`\gamma\in G`$ one has $`\pi(r(\gamma))=\sigma`$ and $`r(\gamma)^n=j(\gamma)`$. For every $`v,\gamma\in G`$ one has $`r(v\gamma v^{-1})=j(v)r(\gamma)j(v)^{-1}`$. For every $`x\in E`$ and $`\gamma,\delta\in G`$, if $`\pi(x)=1`$ and $`xr(\delta)x^{-1}=r(\gamma)`$, then $`x\in j(G)`$.

Let $`g\colon E\to\mathbb C`$ satisfy $`g(xsx^{-1})=g(s)`$ for every $`s,x\in E`$ with $`\pi(x)=1`$. Then for every $`s\in E`$ and every $`\gamma\in G`$, if $`\pi(s)=\sigma`$ and $`s^n=j(\gamma)`$, then $`g(s)=g(r(\gamma))`$.

## Proof

Fix $`s\in E`$ and $`\gamma\in G`$ with $`\pi(s)=\sigma`$ and $`s^n=j(\gamma)`$. Let $`H=C_E(j(\gamma))`$ be the centralizer of $`j(\gamma)`$ in $`E`$ and set $`H_0=j^{-1}(H)`$. Since $`s`$ commutes with its own power $`s^n=j(\gamma)`$, we have $`s\in H`$.

For each $`\delta\in H_0`$, the homomorphism property of $`j`$ and the fact that $`j(\delta)`$ commutes with $`j(\gamma)`$ give $`j(\gamma\delta\gamma^{-1})=j(\delta)`$. Injectivity gives $`\gamma\delta\gamma^{-1}=\delta`$. By the conjugation condition on the root choice,

```math
j(\gamma)r(\delta)j(\gamma)^{-1}=r(\gamma\delta\gamma^{-1})=r(\delta).
```

Thus $`r(\delta)\in H`$, so the [restriction of a root choice to subgroups](grh_restrict_subgroup.md) gives a root choice for $`\pi|_H\colon H\to\Gamma`$ and $`j|_{H_0}\colon H_0\to H`$, with root map $`r|_{H_0}\colon H_0\to H`$. Apply the first assertion of the [conjugacy coverage of the fibre](grh_class_inner_eq_fibre_mean.md) to this root choice and to $`s\in H`$ with $`\pi(s)=\sigma`$. It gives $`x\in H`$ and $`\delta\in H_0`$ such that $`\pi(x)=1`$ and $`xr(\delta)x^{-1}=s`$.

Conjugation preserves powers, so the root equation and $`s^n=j(\gamma)`$ give

```math
xj(\delta)x^{-1}=xr(\delta)^n x^{-1}=s^n=j(\gamma).
```

Since $`x\in H`$, it commutes with $`j(\gamma)`$, and hence $`j(\delta)=x^{-1}j(\gamma)x=j(\gamma)`$. Injectivity gives $`\delta=\gamma`$. Now $`\pi(x)=1`$ implies $`g(s)=g(xr(\gamma)x^{-1})=g(r(\gamma))`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L142-L147)

```lean
lemma IsRootChoice.descendsOnCoset_comp (c : ∀ s x, π x = 1 → g (x * s * x⁻¹) = g s) :
  DescendsOnCoset π σ j g (g ∘ r) := fun s γ q e ↦
  by obtain ⟨x, δ, u, ⟨⟩⟩ := (R.restrict_subgroup (centralizer {j γ}) rfl (by simp_all [← map_mul,
       R.injective.eq_iff, ← R.map_conj, ← mul_inv_eq_iff_eq_mul])).classInner_eq_fibre_mean.1
       ⟨s, by simp [← e, pow_mul_comm']⟩ q
     simp_all [R.pow_eq, mul_inv_eq_iff_eq_mul, x.2 _, R.injective.eq_iff]
```
