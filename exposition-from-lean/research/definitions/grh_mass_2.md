---
type: definition
title: "Mass of the genus of the standard Hermitian lattice"
status: draft
depends_on: [grh_std_space_2, lib_unitary_group_hermitian_adelic, grh_class_sum]
uses_definitions: [grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mass"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "314-314"
  statement_hash: "c881a94a705f"
  proof_hash: "82610087670a"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$ of $`E`$, with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing $`w`$. The mass is a real-valued function of $`\ell\in\mathbb N`$, including $`\ell=0`$. Use the coordinate set $`\{0,\ldots,\ell-1\}`$ and the [standard Hermitian space](grh_std_space_2.md) $`I_\ell`$ with Gram matrix $`I_\ell`$ and adelic point $`I_\ell`$.

Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. The involution on $`E`$ is CM conjugation, and the involution on $`\mathbb A_{E,f}`$ is induced by it. Write $`g^*`$ for conjugate transpose. Set

```math
G_f=\{g\in\mathrm{GL}_\ell(\mathbb A_{E,f}):g^*g=I_\ell\},\qquad
K_0=G_f\cap\mathrm{GL}_\ell(\widehat{\mathcal O}_E).
```

In the definition of the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0`$, both the matrix and its inverse must have integral entries. Let $`\Gamma`$ be the image in $`G_f`$ of $`\{\gamma\in\mathrm{GL}_\ell(E):\gamma^*\gamma=I_\ell\}`$ under the diagonal embedding into the finite adeles. For each double coset $`c\in\Gamma\backslash G_f/K_0`$, let $`g_c`$ be its chosen representative. We write $`\mathrm{mass}_E(\ell)`$ for the [stabilizer-weighted class sum](grh_class_sum.md) of the constant function $`1`$, given by the formula

```math
\mathrm{mass}_E(\ell)=
\sum_{c\in\Gamma\backslash G_f/K_0}^{\mathrm{fin}}
\left[\left(\#(\Gamma\cap g_cK_0g_c^{-1})\right)^{-1}\right]_{\mathbb Q\to\mathbb R}.
```

Here $`\#`$ is the ordinary cardinality for a finite group, with the convention that it is $`0`$ for an infinite group. Each inverse is taken in $`\mathbb Q`$, with $`0^{-1}=0`$, and then viewed in $`\mathbb R`$. The finite-support sum adds the nonzero terms if there are finitely many and is defined to be $`0`$ if there are infinitely many.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L314-L314)

```lean
/-- The mass of the genus of O_E^l: the sum of 1/#Aut over the classes Γ\G_f/K_0 for the space
I_l. -/
def mass l := (classSum (stdSpace E (Fin l)).Γf (Kf ..) 1 : ℝ)
```
