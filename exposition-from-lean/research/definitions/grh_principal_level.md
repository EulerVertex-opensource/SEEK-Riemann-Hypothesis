---
type: definition
title: "Principal congruence level of $a$ in the finite-adelic unitary group"
status: draft
depends_on: [grh_kf, grh_int_gl_2]
uses_definitions: [grh_congruence_gl, grh_kf]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "principalLevel"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "63-64"
  statement_hash: "dafdb3974b7a"
  proof_hash: "a6e64f17c623"
---

## Statement

The principal level of $`a`$ is the subgroup of $`G_f`$ consisting of elements of $`K_f`$ whose matrix is congruent to the identity modulo $`a\hat{\mathcal O}_E`$ entrywise.

**Setting.** Let $`E`$ be a CM number field, $`n`$ a finite index set, and $`a\in\mathcal O_E`$, where $`\mathcal O_E`$ is the ring of integers of $`E`$. Let $`\hat{\mathcal O}_E\subset\mathbb A_{E,f}`$ be the ring of finite integral adeles. The finite adelic unitary group $`G_f=G_f(E,n)`$ consists of the matrices $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`g^\dagger g=I_n`$, where $`g^\dagger`$ is the conjugate transpose for the involution on finite adeles induced by CM conjugation on $`E`$. The [integral subgroup](grh_kf.md) $`K_f\le G_f`$ is the preimage of the [integral general linear group](grh_int_gl_2.md) $`\mathrm{GL}_n(\hat{\mathcal O}_E)`$ under the inclusion $`G_f\hookrightarrow\mathrm{GL}_n(\mathbb A_{E,f})`$, with $`\mathrm{GL}_n(\hat{\mathcal O}_E)`$ viewed as a subgroup via the entrywise inclusion.

**Definition.** Write $`K(a)`$ for the principal congruence subgroup of $`G_f`$ at $`a`$.

```math
K(a)=\Bigl\{\,g\in K_f \;\Big|\; \forall i,j\in n,\ \exists y\in\hat{\mathcal O}_E,\ (g-1)_{ij}=a\,y\Bigr\}.
```

Here $`g`$ denotes the underlying matrix in $`M_n(\mathbb A_{E,f})`$, and $`a`$ is mapped into $`\mathbb A_{E,f}`$ by the canonical algebra map. The witness $`y=y_{ij}`$ may depend on $`(i,j)`$.

The displayed set is the preimage in $`G_f`$ of the [principal congruence subgroup](grh_congruence_gl.md) $`\Gamma(a\hat{\mathcal O}_E)`$. Membership in $`K_f`$ imposes the integral general linear group condition, and each entry $`(g-1)_{ij}`$ belongs to $`a\hat{\mathcal O}_E`$ exactly when it equals $`a\,y`$ for some $`y\in\hat{\mathcal O}_E`$. Thus $`K(a)`$ is a subgroup of $`G_f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L63-L64)

```lean
def principalLevel : Subgroup (Gf E n) := .copy ((congruenceGL (Ô E ∙ _) id).subgroupOf _) {g ∈
  Kf .. | ∀ i j, ∃ y ∈ _, (g.1.1 - 1) i j = algebraMap _ _ a * y} (by aesop (add simp congruenceGL))
```
