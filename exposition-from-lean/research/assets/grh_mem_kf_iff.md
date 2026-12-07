---
type: lemma
title: "Membership in the integral subgroup $K_f$ of the finite-adelic unitary group is tested place by place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kf, grh_gf_at_place, grh_kw, grh_fin_place, grh_int_gl_2, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "mem_Kf_iff"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "57-57"
  statement_hash: "11d36e2bd882"
  proof_hash: "38d98eab4b61"
---

## Statement

Let $`E`$ be a CM number field and let $`n`$ be a finite index set. Let $`\mathbb{A}_f`$ be the ring of finite adeles of $`E`$ and $`\hat O\subseteq\mathbb{A}_f`$ the subring of integral finite adeles. For a [finite place](../definitions/grh_fin_place.md) $`w`$ of $`E`$, let $`E_w`$ be the completion at $`w`$, $`O_w\subseteq E_w`$ its [ring of integers](../definitions/grh_loc_int_2.md), and $`\mathrm{ev}_w\colon\mathbb{A}_f\to E_w`$ the $`w`$-component ring homomorphism.

- $`G_f\subseteq\mathrm{GL}_n(\mathbb{A}_f)`$ is the unitary group for the identity matrix $`I_n`$, consisting of the invertible matrices $`g`$ with $`g^\dagger g=I_n`$. Here $`g^\dagger`$ is the conjugate transpose for the involution induced by CM conjugation on $`E`$. The group operations are inherited from $`\mathrm{GL}_n(\mathbb{A}_f)`$.
- Identify $`\mathrm{GL}_n(\hat O)`$ with its image in $`\mathrm{GL}_n(\mathbb{A}_f)`$, the [integral general linear subgroup](../definitions/grh_int_gl_2.md) for the subring $`\hat O`$. The [integral subgroup](../definitions/grh_kf.md) $`K_f`$ is $`\mathrm{GL}_n(\hat O)\cap G_f`$, viewed as a subgroup of $`G_f`$.
- The [local integral subgroup](../definitions/grh_kw.md) $`K_w`$ is the image of $`\mathrm{GL}_n(O_w)\to\mathrm{GL}_n(E_w)`$.
- The [component map](../definitions/grh_gf_at_place.md) $`r_w^{G_f}\colon G_f\to\mathrm{GL}_n(E_w)`$ is the group homomorphism $`\mathrm{GL}_n(\mathrm{ev}_w)\circ(G_f\hookrightarrow\mathrm{GL}_n(\mathbb{A}_f))`$. Write $`g_w=r_w^{G_f}(g)`$.

Then every $`g\in G_f`$ satisfies

```math
g\in K_f \iff \forall w\ \text{finite place of }E,\ g_w\in K_w .
```

## Proof

Fix $`g\in G_f`$ with underlying element $`\tilde g\in\mathrm{GL}_n(\mathbb{A}_f)`$.

**Step 1 (membership in $`K_f`$).** By definition, $`K_f`$ is the inverse image of the integral general linear subgroup under the inclusion of $`G_f`$ in $`\mathrm{GL}_n(\mathbb{A}_f)`$. Hence

```math
g\in K_f \iff \tilde g\in\mathrm{GL}_n(\hat O).
```

**Step 2 (the component at $`w`$).** By definition, $`r_w^{G_f}`$ is the homomorphism $`\mathrm{GL}_n(\mathrm{ev}_w)`$ composed with the inclusion of the unitary group. Thus $`g_w=\mathrm{GL}_n(\mathrm{ev}_w)(\tilde g)`$. This homomorphism applies $`\mathrm{ev}_w`$ entry by entry to the invertible adelic matrix and takes values in $`\mathrm{GL}_n(E_w)`$. The local criterion for membership in the integral adelic general linear group uses the same induced homomorphism.

**Step 3 (apply the local–global criterion).** The local criterion for membership in the integral adelic general linear group gives, for every $`h\in\mathrm{GL}_n(\mathbb{A}_f)`$,

```math
h\in\mathrm{GL}_n(\hat O)\iff \forall w\ \text{finite place of }E,\ \mathrm{GL}_n(\mathrm{ev}_w)(h)\in K_w .
```

Take $`h=\tilde g`$. By Steps 1 and 2, the left side is $`g\in K_f`$ and the right side is $`\forall w,\ g_w\in K_w`$. $`\blacksquare`$

The criterion rests on the fact that $`\tilde g\in\mathrm{GL}_n(\hat O)`$ exactly when both $`\tilde g`$ and $`\tilde g^{-1}`$ have entries in $`\hat O`$. An adele $`x\in\mathbb{A}_f`$ belongs to $`\hat O`$ exactly when $`\mathrm{ev}_w(x)\in O_w`$ for every finite place $`w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L57-L57)

```lean
lemma mem_Kf_iff : g ∈ Kf .. ↔ ∀ w, g.atPlace w ∈ Kw .. := mem_intGL_Ô
```
