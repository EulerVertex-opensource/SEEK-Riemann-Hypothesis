---
type: lemma
title: "Galois action on a family of nonzero Gauss sums"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_discrete_units]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "smul_gaussSum"
  module: "Lib.Cyclotomic.Stickelberger.GaussSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Stickelberger/GaussSums.lean"
  lines: "50-55"
  statement_hash: "80e51078b963"
  proof_hash: "fb50713cebe0"
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`\mathcal O_\Omega`$ be its ring of integers, and put $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$. Let $`r,p\in\mathbb N`$ with $`r\ne 0`$ and $`p`$ prime. Write $`\mathbb Z/n`$ for $`\mathbb Z/n\mathbb Z`$. Let $`\psi`$ be an additive character of $`\mathbb Z/p`$ with values in $`\mathcal O_\Omega`$, and let $`t\mapsto\chi_t`$ be a homomorphism from the additive group $`\mathbb Z/r`$ to the multiplicative group of multiplicative characters of $`\mathbb Z/p`$ with values in $`\mathcal O_\Omega`$. Let $`g\colon\mathbb Z/r\to\Omega^\times`$ be any function such that, for every $`t\in\mathbb Z/r`$, its value in $`\Omega`$ is the Gauss sum

```math
g(t)=\sum_{x\in\mathbb Z/p}\chi_t(x)\psi(x).
```

There exists a family $`(K_\sigma)_{\sigma\in G}`$ of homomorphisms from $`(\mathbb Z/r,+)`$ to $`(\Omega^\times,\cdot)`$ such that, for every $`\sigma\in G`$ and every $`t\in\mathbb Z/r`$,

```math
\sigma\bigl(g(t)\bigr)=K_\sigma(a_\sigma t)\,g(a_\sigma t),\qquad a_\sigma=\bar\chi_r(\sigma).
```

Here $`\bar\chi_r`$ is the cyclotomic character modulo $`r`$, and its value $`a_\sigma\in(\mathbb Z/r)^\times`$ acts by multiplication on $`\mathbb Z/r`$. The group $`\Omega^\times`$ may be written [additively](../definitions/grh_discrete_units.md), with Galois action $`\rho_{\Omega^\times}`$.

## Proof

For $`\sigma\in G`$ put $`a=a_\sigma=\bar\chi_r(\sigma)`$ and $`b=b_\sigma=\bar\chi_p(\sigma)\in(\mathbb Z/p)^\times`$, and define $`K_\sigma(s)=\chi_s(b)^{-1}`$ for $`s\in\mathbb Z/r`$. Since $`s\mapsto\chi_s`$ is a homomorphism and $`b`$ is a unit, $`K_\sigma`$ is a homomorphism from $`\mathbb Z/r`$ to $`\Omega^\times`$.

Each value $`\psi(x)`$ is a $`p`$-th root of unity, because $`\psi(x)^p=\psi(px)=1`$, so $`\sigma(\psi(x))=\psi(x)^b=\psi(bx)`$ by definition of the cyclotomic character modulo $`p`$. For a unit $`x`$, $`\chi_t(x)^r=\chi_{rt}(x)=\chi_0(x)=1`$, so $`\chi_t(x)`$ is an $`r`$-th root of unity and $`\sigma(\chi_t(x))=\chi_t(x)^a=\chi_{at}(x)`$, where $`a`$ is read through any integer representative; for $`x=0`$ both sides vanish. Since $`b\in(\mathbb Z/p)^\times`$ is a unit, $`x\mapsto bx`$ permutes $`\mathbb Z/p`$ with inverse $`y\mapsto b^{-1}y`$, and multiplicativity of $`\chi_{at}`$ gives $`\chi_{at}(b^{-1}y)=\chi_{at}(b)^{-1}\chi_{at}(y)`$ for all $`y\in\mathbb Z/p`$ (including $`y=0`$, where both sides vanish). Substituting $`y=bx`$ therefore yields

```math
\sigma(g(t))=\sum_{x\in\mathbb Z/p}\chi_{at}(x)\,\psi(bx)=\sum_{y\in\mathbb Z/p}\chi_{at}(b^{-1}y)\,\psi(y)=\chi_{at}(b)^{-1}g(at)=K_\sigma(at)\,g(at)
```

in $`\Omega`$, and hence in $`\Omega^\times`$ (where the Galois action $`\rho_{\Omega^\times}`$ and addition correspond to $`\sigma`$ and multiplication in $`\Omega`$). This calculation requires neither $`\chi_t`$ to be nontrivial nor $`\psi`$ to be primitive, so it holds for every $`\sigma\in G`$ and every $`t\in\mathbb Z/r`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Stickelberger/GaussSums.lean#L50-L55)

```lean
/-- Galois action on non-zero Gauss sums g(t) of χ_t and ψ over 𝔽_p, with t ↦ χ_t a homomorphism
on ℤ/r: there are homomorphisms K_σ from ℤ/r to Ω^× with σg(t) = K_σ(at)·g(at), where a is
the cyclotomic character of σ modulo r. -/
lemma smul_gaussSum (hg : ∀ t, (g t).toMul.1 = gaussSum (χ t) ψ) : ∃ K :
    _ → ZMod r →+ DiscreteUnits Ω, ∀ σ t, galUnitsRep σ (g t) = (K σ + g) (cycCharMod Ω r σ * t) :=
    ⟨fun σ ↦ AddMonoidHom.mk' (fun t ↦ .ofNeZero ((χ t)⁻¹ (cycCharMod Ω p σ))
  (by simp [apply_eq_zero_iff])) (by simp [DiscreteUnits.ext_iff, field]), fun σ t ↦
  DiscreteUnits.ext (by simpa [cycCharMod_spec (N := p), cycCharMod_spec (N := r), *, gaussSum,
  sum_eq_add_sum_units, Finset.smul_sum] using congr($(gaussSum_mulShift_eq _ ψ _).val))⟩
```
