---
type: lemma
title: "Quadratic form of the Casimir operator associated with a relation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_unitary_casimir_ge, grh_casimir_value]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsUnitaryCasimirGe.inner_casimir"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "169-170"
  statement_hash: "43bb5906c900"
  proof_hash: "9cdbbaa91d64"
---

## Statement

Let $`I`$ be a finite index set, $`H`$ a complex inner product space with inner product conjugate-linear in its first argument, $`\varepsilon\colon I\to\mathbb Z^\times`$ a family of signs, $`x\in H`$, and $`l\colon I\to\mathbb Z`$ a doubled Harish–Chandra parameter. Let $`\rho`$ be a $`\mathfrak{gl}_I(\mathbb C)`$-module structure on $`H`$, that is, a complex-linear Lie algebra representation of the complex $`I\times I`$ matrices on $`H`$. Write $`E_{ab}=\rho(e_{ab})`$ for the action of the $`(a,b)`$ matrix unit $`e_{ab}`$ and $`s_{ab}\in\mathbb Z`$ for the integer underlying the unit $`\varepsilon(a)\varepsilon(b)`$. Products of endomorphisms denote composition, with the right factor acting first.

Assume that $`\rho`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$ (for $`\varepsilon`$). Explicitly, for all $`a,b\in I`$ and $`v,w\in H`$,

```math
\langle E_{ab}v,w\rangle=s_{ab}\langle v,E_{ba}w\rangle,
```

and for every $`y\in H`$,

```math
\mathrm{cas}(l)\|y\|^2\le\mathrm{Re}\left\langle y,\left(\sum_{a,b\in I}E_{ab}E_{ba}\right)y\right\rangle,
```

where the [Casimir value](../definitions/grh_casimir_value.md) $`\mathrm{cas}(l)=\frac14\sum_{i\in I}(l(i)^2-d_i^2)`$ is real and $`d_i=\#\{j\in I\mid l(j)< l(i)\}-\#\{j\in I\mid l(i)< l(j)\}`$ is an integer.

For every decidable relation $`r`$ on $`I`$, let $`\mathrm{Cas}_r(\rho)`$ be the Casimir endomorphism of the relation $`r`$,

```math
\mathrm{Cas}_r(\rho)=\sum_{a\in I}\sum_{\substack{b\in I\\r(a,b)}}E_{ab}E_{ba}.
```

Then

```math
\langle x,\mathrm{Cas}_r(\rho)x\rangle=\sum_{a\in I}\sum_{\substack{b\in I\\r(a,b)}}s_{ab}\,\|E_{ba}x\|^2,
```

where the real sum on the right is embedded in $`\mathbb C`$.

## Proof

The adjoint relation with $`v=x`$, $`w=E_{ba}x`$ and the roles of $`a,b`$ exchanged gives $`\|E_{ba}x\|^2=s_{ab}\langle x,E_{ab}E_{ba}x\rangle`$, using $`s_{ba}=s_{ab}`$. Since $`s_{ab}^2=1`$, this gives $`\langle x,E_{ab}E_{ba}x\rangle=s_{ab}\|E_{ba}x\|^2`$, and summing over the pairs with $`r(a,b)`$ proves the claim by linearity of the inner product in its second argument.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L169-L170)

```lean
lemma IsUnitaryCasimirGe.inner_casimir : ⟪x, ρ.casimir r x⟫_ℂ = ∑ a, ∑ b with r a b, (ε a * ε b).1 *
    ‖ρ.E b a x‖ ^ 2 := by simp [casimir, ← inner_conj_symm x, sum_inner, h.1]
```
