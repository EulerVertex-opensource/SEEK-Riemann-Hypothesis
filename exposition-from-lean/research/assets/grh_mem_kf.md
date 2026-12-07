---
type: lemma
title: "Membership in the maximal compact subgroup K_f of the finite adelic unitary group is checked on entries only"
status: draft
source:
  kind: note
depends_on: [grh_mem_int_gl, grh_star_mem_ohat, grh_u_inv_val_eq_conj_transpose, grh_mem_ud4]
uses_definitions: [grh_kf, grh_int_gl_2, grh_af]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "mem_Kf"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "189-190"
  statement_hash: "9b871adaac86"
  proof_hash: "668ef5f207f0"
---

## Statement

Let $`E`$ be a CM field (so $`E`$ is a number field that is totally complex and quadratic over its maximal totally real subfield, and $`\mathbb A_{f,E}`$ carries the involution $`x\mapsto\bar x`$ induced by complex conjugation). Let $`n`$ be a finite index type. Let $`G_f = G_f(E,n) = U(1)\subseteq \mathrm{GL}_n(\mathbb A_{f,E})`$ be the group of finite adelic unitary matrices, that is, the invertible $`g`$ with $`g^{*}g=1`$ for $`g^*=\bar g^{T}`$ (conjugate transpose). Let $`\widehat{\mathcal O}_E\subseteq \mathbb A_{f,E}`$ be the ring of integral finite adeles. Let

```math
K_f=\{\,g\in G_f \;:\; g\in H\,\},
```

where $`H`$ is the image of $`\mathrm{GL}_n(\widehat{\mathcal O}_E)\to \mathrm{GL}_n(\mathbb A_{f,E})`$. Equivalently, $`K_f`$ is the pullback of $`H`$ along the inclusion of $`G_f`$. Then for every $`g\in G_f`$,

```math
g\in K_f \iff \forall i,j\in n,\; g_{ij}\in \widehat{\mathcal O}_E .
```

Here $`g_{ij}`$ is the $`(i,j)`$ entry of the underlying matrix of $`g`$.

## Proof

**Step 1 (unfold $`K_f`$).** Fix $`g\in G_f`$ and identify it with its image in $`\mathrm{GL}_n(\mathbb A_{f,E})`$. By the pullback definition of $`K_f`$ in [Definition A.132](../definitions/grh_kf.md), $`g\in K_f`$ if and only if $`g\in H`$.

**Step 2 (entries of $`g`$ and $`g^{-1}`$).** The ring operations on $`\mathbb A_{f,E}`$ are componentwise by [Definition A.98](../definitions/grh_af.md), so $`\mathbb A_{f,E}`$ is commutative. The ring $`\widehat{\mathcal O}_E`$ is a subring as defined in the statement of [Lemma A.87](grh_mem_ud4.md). By [Definition A.46](../definitions/grh_int_gl_2.md), the image $`H`$ is $`\mathrm{intGL}_n(\widehat{\mathcal O}_E)`$ for this subring inclusion. By [Entrywise characterization of the image of a general linear group over a subring](grh_mem_int_gl.md),

```math
g\in H \iff
\bigl(\forall i,j\in n,\ g_{ij}\in\widehat{\mathcal O}_E\bigr)
\ \wedge\
\bigl(\forall i,j\in n,\ (g^{-1})_{ij}\in\widehat{\mathcal O}_E\bigr).
```

**Step 3 (the inverse is the conjugate transpose).** The involution on $`\mathbb A_{f,E}`$ is induced by complex conjugation on $`E`$, and $`g`$ is unitary for the identity form. By [The inverse of a unitary matrix is its conjugate transpose](grh_u_inv_val_eq_conj_transpose.md), we have $`g^{-1}=g^*`$ as matrices. Hence

```math
(g^{-1})_{ij}=\overline{g_{ji}}
\qquad(i,j\in n).
```

**Step 4 (conjugation preserves integrality).** Let $`x\in\widehat{\mathcal O}_E`$. Apply [Complex conjugation preserves everywhere-integral finite adeles](grh_star_mem_ohat.md) to the CM field $`E`$ and the finite adele $`x`$, using the involution from the statement. It gives $`\bar x\in\widehat{\mathcal O}_E`$.

**Step 5 (conclude).**
- If $`g\in K_f`$, Steps 1 and 2 give $`g_{ij}\in\widehat{\mathcal O}_E`$ for all $`i,j`$.
- Conversely, suppose all entries of $`g`$ are integral. For each $`i,j`$, apply Step 4 to $`x=g_{ji}`$. By Step 3, $`(g^{-1})_{ij}=\overline{g_{ji}}\in\widehat{\mathcal O}_E`$. Step 2 gives $`g\in H`$, and Step 1 gives $`g\in K_f`$.

$`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L189-L190)

```lean
lemma mem_Kf {g} : g ∈ Kf E n ↔ ∀ i j, g.1 i j ∈ Ô E :=
  mem_intGL.trans (U.inv_val_eq_conjTranspose g ▸ by simp_all [star_mem_Ô])
```
