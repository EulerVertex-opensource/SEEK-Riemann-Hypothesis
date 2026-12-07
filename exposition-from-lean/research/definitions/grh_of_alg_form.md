---
type: definition
title: "Highest-vector coefficient map for algebraic forms"
status: draft
depends_on: [grh_alg_form_coeff, grh_gram_form, grh_highest_vector, grh_weyl_index, grh_std_tableau, grh_conj_weyl_rep, grh_conj_weyl_matrix, grh_alg_form, grh_nabla_basis, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ofAlgForm"
  module: "Lib.GLn.SchurModule.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurOrthogonality.lean"
  lines: "28-29"
  statement_hash: "1d694adb98be"
  proof_hash: "d18bf8707a49"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`\Phi`$ for its set of infinite places. Let $`n`$ be a finite index set. Fix $`l\colon\Phi\times n\to\mathbb Z`$, weight data $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$ and $`e\colon\Phi\to\mathbb Z`$, and signs $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$.

Write $`W=\mathbb C^{I_{n,\kappa}}`$, where an index in the [Weyl index set](grh_weyl_index.md) $`I_{n,\kappa}`$ is a family choosing at each $`w\in\Phi`$ a tableau from the fixed standard set $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa(w,-))`$ of [chosen standard tableaux](grh_std_tableau.md). Put $`G_\infty=\prod_{w\in\Phi}U(\mathrm{diag}s)(\mathbb C)`$, $`G_f=U(I_n)(\mathbb A_{E,f})`$, and $`G=G_\infty\times G_f`$. Here $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$, and $`U(J)`$ consists of invertible matrices $`u`$ satisfying $`u^*Ju=J`$. Over the finite adeles, the adjoint uses the involution induced by CM conjugation. Let $`\overline\rho_{\kappa,e}`$ be the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) of weight $`(\kappa,e)`$ on $`W`$ (of $`G_\infty`$, or of the group with all signs positive, as the argument indicates), acting by the [matrices](grh_conj_weyl_matrix.md) of $`\overline\rho_{\kappa,e}(g)`$ in the Weyl basis.

The domain is the complex vector space $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ of [algebraic forms](grh_alg_form.md): functions $`\phi\colon G_f\to W`$ whose stabilizer under right translation is open in $`G_f`$ and which satisfy $`\phi(\iota_f(\gamma)h)=\overline\rho_{\kappa,e}(\iota_\infty(\gamma))\phi(h)`$ for every $`\gamma\in U(I_n)(E)`$ and $`h\in G_f`$, the action being that of the group for the all-positive signs $`\mathbf 1`$. Here $`\iota_f`$ and $`\iota_\infty`$ are the finite and archimedean components of the rational embedding for the standard space, with $`J=I_n`$ and $`x=1`$.

For $`w\in\Phi`$, $`a\in n`$, and $`j\in\mathbb N`$, define the array $`Y`$ by setting $`Y_{(w,a),j}=1`$ if $`j=\#\{b\in n:l(w,b)>l(w,a)\}`$, and $`Y_{(w,a),j}=0`$ otherwise. Let $`v^+=v^+_{\kappa,l}`$ be the [highest weight coordinate vector](grh_highest_vector.md), whose coordinate at each Weyl index $`i`$ is the value $`b_i^{\mathbb C,n,\kappa}(Y)`$ at $`Y`$ of the corresponding [basis minor product](grh_nabla_basis.md). Let $`G_{n,\kappa}`$ be the integer [Weyl Gram matrix](grh_weyl_gram.md) for $`(n,\kappa)`$ viewed over $`\mathbb C`$. The [Gram pairing](grh_gram_form.md) is $`\langle\xi,\eta\rangle_{G_{n,\kappa}}=\overline{\xi}^{\,\mathsf T}G_{n,\kappa}\eta`$, conjugate-linear in the first argument and linear in the second.

The highest-vector coefficient map is the complex-linear map $`\phi\mapsto F_\phi`$ from $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ to the space of all functions $`G\to\mathbb C`$, where $`F_\phi`$ depends on $`l,\kappa,e,s`$ and is given for every $`(g_\infty,g_f)\in G`$ by

```math
F_\phi(g_\infty,g_f)
=\overline{v^+}^{\,\mathsf T}G_{n,\kappa}\,\overline\rho_{\kappa,e}(g_\infty^{-1})\phi(g_f).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurOrthogonality.lean#L28-L29)

```lean
/-- The linear map φ ↦ F_φ from algebraic forms of weight (κ, e) to functions on G, F_φ(g) =
⟨v⁺, ρ(g_∞⁻¹) φ(g_f)⟩, with v⁺ = `highestVector` for l. -/
noncomputable abbrev ofAlgForm s :=
  algFormCoeff (E := E) (e := e) s (gramForm (n := n) (highestVector κ l))
```
