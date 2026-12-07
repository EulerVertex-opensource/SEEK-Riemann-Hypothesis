---
type: definition
title: "Finite idele character attached to a Galois character"
status: draft
depends_on: [grh_artin_map_2, lib_local_global_artin_maps]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QZChar.ideleChar"
  module: "Lib.ClassField.Grunwald.Grunwald"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Grunwald/Grunwald.lean"
  lines: "60-60"
  statement_hash: "e14378f41d55"
  proof_hash: "c611b00409fa"
---

## Statement

Let $`E`$ be a number field equipped with an $`E`$-algebra structure on the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Put $`G=\mathrm{Gal}(\Omega/E)`$ and let $`\chi:G\to\mathbb Q/\mathbb Z`$ be a continuous group homomorphism, with $`\mathbb Q/\mathbb Z`$ given the discrete topology. Write $`G^{\mathrm{ab}}=G/\overline{[G,G]}`$ for the topological abelianization. The induced homomorphism $`\chi^{\mathrm{ab}}:G^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ satisfies $`\chi^{\mathrm{ab}}(g\overline{[G,G]})=\chi(g)`$. This is well-defined because the kernel of $`\chi`$ is closed and contains the commutator subgroup.

Let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$ and let $`\mathrm{Art}_E:\mathbb A_{E,f}^{\times}\to G^{\mathrm{ab}}`$ be the [global Artin homomorphism](grh_artin_map_2.md). We write $`\chi_{\mathbb A}:\mathbb A_{E,f}^{\times}\to\mathbb C^{\times}`$ for the homomorphism given by

```math
\chi_{\mathbb A}(a)=\exp(2\pi i r),\qquad r\in\mathbb Q,\quad r+\mathbb Z=\chi^{\mathrm{ab}}\bigl(\mathrm{Art}_E(a)\bigr).
```

Changing $`r`$ by an integer leaves the value unchanged. The exponential $`x\mapsto e^{2\pi i x}`$ sends the zero class to $`1`$ and addition of classes to multiplication, so the composite sends the identity idele to $`1`$ and preserves multiplication.

## Relation to the standard definition

The [global Artin homomorphism](grh_artin_map_2.md) $`\mathrm{Art}_E`$ is the inverse of the global Artin map of [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md) on finite ideles. Hence $`\chi_{\mathbb A}`$ is the restriction to $`\mathbb A_{E,f}^\times`$ of $`\omega_\chi^{-1}=\omega_{-\chi}`$, the inverse of the finite-order Hecke character that the "Characters" paragraph of that definition attaches to $`\chi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Grunwald/Grunwald.lean#L60-L60)

```lean
/-- For a ℚ/ℤ-valued character χ of Gal(Ω/E), the character exp(2πi χ∘Art) of the finite ideles
of E. -/
noncomputable abbrev QZChar.ideleChar := QZ.expUnit.comp ((abelianLift χ).comp (artinMap _))
```
