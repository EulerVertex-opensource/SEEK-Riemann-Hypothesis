---
type: definition
title: "Schrödinger translation operator supported at a set of finite places"
status: draft
depends_on: [grh_weil_data]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schrodingerAct"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "90-91"
  statement_hash: "f17b9d6ceec3"
  proof_hash: "9f11d3a88289"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`I`$ be a finite index set, let $`S`$ be any subset of the finite places of $`E`$, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles, and use a bar for the CM involution and its induced action on adeles and ideles.

The Weil data require $`E`$ to contain a primitive $`5040`$th root of unity. They include a continuous unitary idele character $`\upsilon`$ trivial on the diagonal $`E^\times`$, with $`\upsilon(\bar t)=\upsilon(t)^{-1}`$ for every idele $`t`$. If the finite part of $`t`$ is a unit in the ring of integral finite adeles, then $`\upsilon(t)=\prod_{w\mid\infty}t_w/|t_w|`$, where $`t_w`$ denotes the complex component at $`w`$. At each finite place fixed by conjugation, $`\upsilon`$ takes the value $`-1`$ on the local idele given by the chosen uniformizer there. The data also include $`j\in E`$ and $`\alpha\in A^\times`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at each infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. At each finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is $`\exp(m_w)`$, where $`m_w`$ is the multiplicity of $`w`$ in the different ideal of $`E/\mathbb Q`$ and the value group is written multiplicatively.

Let $`e_S\in A`$ be the idempotent with component $`1`$ at each place of $`S`$ and $`0`$ at every other finite place. Define $`\chi(u)=\psi_f(j\alpha\bar\alpha\,u)`$, using the diagonal embedding of $`E`$ into $`A`$. Here the standard additive character $`\psi_f(a)`$ is $`\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(b))`$ for any $`b\in E`$ such that $`a-b`$ is an integral finite adele. For each $`y\in A^I`$, we write $`\sigma_S(y)`$ for the Schrödinger translation operator, the complex-linear endomorphism of the space of all functions $`A^I\to\mathbb C`$ given, for every such function $`\Psi`$ and every $`x\in A^I`$, by
```math
\bigl(\sigma_S(y)\Psi\bigr)(x)
=\chi\!\left(\frac12\sum_{i\in I}\overline{y_i}\,e_S\bigl(x_i+(x_i+y_i)\bigr)\right)\Psi(x+y).
```
The factor $`1/2`$ is the diagonal image of $`2^{-1}\in E`$. The sum is taken in $`A`$ and equals zero if $`I`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L90-L91)

```lean
/-- The Schrödinger model above S: y acts on functions by Ψ ↦ (x ↦ χ(½ y*(2x + y)_S) Ψ(x + y)),
where χ(z) = ψ_f(ȷ α ᾱ z). -/
def schrodingerAct [WeilData E] (y : n → 𝔸f E) : Module.End ℂ ((n → 𝔸f E) → ℂ) :=
  .pi fun x ↦ psi₀ E (half * star y ⬝ᵥ idem S • (x + (x + y))) • .proj (x + y)
```
