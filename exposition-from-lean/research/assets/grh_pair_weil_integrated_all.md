---
type: lemma
title: "Archimedean and finite factorization of the integrated Weil action for a unitary dual pair"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_integrated, grh_pair_weil_integrated_fin]
uses_definitions: [grh_has_weight, grh_pair_weil, grh_integrated, grh_real_pair_weil, grh_weil_data, grh_space_2, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_integrated_all"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "109-112"
  statement_hash: "985be3c23216"
  proof_hash: "568fe10d04c1"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Let $`n,n'`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$ be sign functions. Fix integer weights $`\gamma,\gamma'`$ on the infinite places of $`E`$, a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',s')`$. Their adelic frames identify their Gram matrices with $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at the infinite places and with the respective identity matrices at the finite places.

For each finite place $`w`$, let $`\psi_w,\psi'_w`$ be complex-valued multiplicative characters of the residue field at $`w`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the rational points. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame residue characters $`\psi`$, and that $`b`$ has weight $`\gamma'`$ with tame residue characters $`\psi'`$. For either triple $`(\chi,e,\eta)`$, this means that all but finitely many $`\eta_w`$ are trivial and that for every norm-one adele $`u`$ with integral finite part,

```math
\chi(u)=\left(\prod_{\tau\mid\infty}u_\tau^{e(\tau)}\right)\prod_{w\text{ finite}}^{\mathrm{fin}}\eta_w(u_f\bmod w),
```

where $`\prod^{\mathrm{fin}}`$ is the product over the places where the factor differs from $`1`$ if that set is finite, and $`1`$ otherwise.

Write $`V=\mathrm{Hom}(S,T)`$ for the [Hom space](../definitions/grh_space_hom.md), with signs $`s'(i)s(j)`$ on $`n'\times n`$, and let $`\mathcal F_{s,s'}`$ be the Gaussian Fock vacuum model with those signs repeated at each infinite place. Write $`I_V(v)f`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) on the adelic vacuum model $`\mathcal S(V)`$. Let $`\omega_{a,b}`$ be the [twisted adelic Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$ and let $`\omega^\infty_{\gamma,\gamma'}`$ be the [weighted archimedean Weil representation](../definitions/grh_real_pair_weil.md) on $`\mathcal F_{s,s'}`$.

For every $`x\in G_\infty(E,s)`$, $`k\in G_f(E,n)`$, $`y\in G_\infty(E,s')`$, $`k'\in G_f(E,n')`$, $`v\in\mathcal F_{s,s'}`$, and $`f\in\mathcal S(V)`$, one has

```math
\omega_{a,b}((x,k),(y,k'))\,I_V(v)f
= I_V\!\left(\omega^\infty_{\gamma,\gamma'}(x,y)v\right)\bigl(\omega_{a,b}((1,k),(1,k'))f\bigr).
```

Here $`G_\infty(E,s)`$ is the product over the infinite places of the complex unitary group of $`\mathrm{diag}(s)`$, with the analogous convention for $`s'`$, and $`G_f(E,n)`$ is the unitary group of the identity form on $`n`$ coordinates over the finite adeles, with the analogous convention for $`n'`$.

## Proof

Factor $`((x,k),(y,k'))=((1,k),(1,k'))\cdot((x,1),(y,1))`$ in the product of adelic unitary groups and use that $`\omega_{a,b}`$ is multiplicative. The archimedean factor sends $`I_V(v)f`$ to $`I_V(\omega^\infty_{\gamma,\gamma'}(x,y)v)f`$ by the archimedean equivariance of the adelic Weil representation on integrated vectors, which is where the two weight hypotheses enter, and the finite factor then passes through $`I_V`$ because [finite adelic Weil operators commute with archimedean integration](./grh_pair_weil_integrated_fin.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L109-L112)

```lean
lemma pairWeil_integrated_all {a b} [HasWeight a γ ψ] [HasWeight b γ' ψ'] x k y k' v f :
  pairWeil S T a b ((x, k), y, k')
  (integrated _ v f) = integrated _ (realPairWeil γ γ' (x, y) v) (pairWeil S T a b (k, k') f) := by
  rw [← pairWeil_integrated_fin, ← pairWeil_integrated S T a b, rep_apply_apply]; simp
```
