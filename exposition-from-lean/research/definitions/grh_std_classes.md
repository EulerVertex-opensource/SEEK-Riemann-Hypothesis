---
type: definition
title: "Double cosets of the standard definite unitary space at level $K$"
status: draft
depends_on: [grh_std_space_2, grh_cm_type_2, grh_space_gamma_f]
uses_definitions: [grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "StdClasses"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "93-93"
  statement_hash: "bb3893931be3"
  proof_hash: "df5ba1dc0ddf"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`w`$ of $`E`$, of a complex embedding $`E\hookrightarrow\mathbb C`$ that induces $`w`$. Let $`n`$ be a finite index set, and write $`I_n`$ for the identity matrix indexed by $`n`$. Write $`\mathbb A_f(E)`$ for the ring of finite adeles of $`E`$. The operation $`g^*`$ is conjugate transpose, using CM conjugation on $`E`$ and its induced involution on $`\mathbb A_f(E)`$. Define

```math
G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_f(E))\mid g^*g=I_n\}.
```

The [standard definite space](grh_std_space_2.md) has Gram matrix $`I_n`$ and distinguished adelic point $`I_n`$. Its subgroup $`\Gamma_f`$ is the image of $`\{\gamma\in\mathrm{GL}_n(E)\mid\gamma^*\gamma=I_n\}`$ under the entrywise canonical map $`E\to\mathbb A_f(E)`$. Write $`G_f`$ for $`G_f(E,n)`$ and $`\Gamma_{I_n,f}`$ for $`\Gamma_f`$. For any subgroup $`K\le G_f(E,n)`$, the set of double cosets at level $`K`$ is

```math
\Gamma_{I_n,f}\backslash G_f/K.
```

Thus $`g,h\in G_f(E,n)`$ represent the same class exactly when $`h=\gamma gk`$ for some $`\gamma\in\Gamma_f`$ and $`k\in K`$.

The construction uses the following definitions.

- The finite adelic unitary group of a CM field
- Double coset space of two subgroups


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L93-L93)

```lean
/-- The set of classes of I_n at level K: double cosets of the finite adelic unitary group by
its rational points on the left and K on the right. -/
abbrev StdClasses (K : Subgroup (Gf E n)) := DoubleCosets (stdSpace ..).Γf K
```
