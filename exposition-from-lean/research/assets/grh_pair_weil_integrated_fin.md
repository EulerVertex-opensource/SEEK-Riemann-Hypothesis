---
type: lemma
title: "Finite adelic Weil operators commute with archimedean integration"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pair_weil, grh_integrated, grh_weil_data, grh_real_heis, grh_adelic_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_integrated_fin"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "101-102"
  statement_hash: "1a54cb98ddde"
  proof_hash: "7c1be9a166eb"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\{\pm1\}`$ and $`s'\colon n'\to\{\pm1\}`$. Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`S`$ and $`T`$ be hermitian spaces with adelic frames of types $`(n,s)`$ and $`(n',s')`$, respectively. In these frames the Gram matrices are $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at each infinite place and the identity at the finite adeles. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$ that are trivial on the norm-one elements of $`E^\times`$.

Take $`k\in G_f(E,n)`$ and $`k'\in G_f(E,n')`$, where $`G_f(E,m)=\{u\in\mathrm{GL}_m(\mathbb A_{E,f})\mid u^*u=1\}`$. Put $`V=\mathrm{Hom}(S,T)`$, with Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, adelic frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and signs $`r(i,j)=s'(i)s(j)`$ on $`n'\times n`$. Let $`v`$ lie in the archimedean Fock space of $`V`$. This is the vacuum model for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ on $`\mathbb C^\iota`$, where $`\iota=V_E^\infty\times(n'\times n)`$, with $`V_E^\infty`$ the set of infinite places of $`E`$, and $`\varepsilon(w,(i,j))=r(i,j)`$, with Gaussian vacuum $`y\mapsto e^{-\|y\|^2/2}`$ and measure $`\pi^{-|\iota|}`$ times Lebesgue measure. Let $`f\in\mathcal S(V)`$, the adelic vacuum model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,r}`$ with the prescribed vacuum and measure.

Write $`I_V(v)f`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), the bounded bilinear map obtained by integrating the archimedean Heisenberg action against $`v`$. Write $`\omega_{a,b}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$, and put $`p=((1,k),(1,k'))`$, with $`1`$ the identity at every infinite place. Then

```math
\omega_{a,b}(p)\,I_V(v)f=I_V(v)\bigl(\omega_{a,b}(p)f\bigr).
```

## Proof

Put $`g=(1,k)`$ and $`h=(1,k')`$. The element $`q=\rho_{\mathrm{Hom}}(g,h)`$ of the unitary group of $`V`$ acts by $`X\mapsto hXg^{-1}`$, so its archimedean components are identities, and the equivariance of the integrated Fock action under the adelic Weil representation $`\omega_V`$ of $`V`$ therefore reads $`\omega_V(q)I_V(v)f=I_V(v)(\omega_V(q)f)`$. Since $`\omega_{a,b}(p)`$ is the scalar $`a(\det h)b(\det g)^{-1}`$ times $`\omega_V(q)`$ and $`I_V(v)`$ is complex-linear, the identity follows.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L101-L102)

```lean
@[simp] lemma pairWeil_integrated_fin k k' v f : pairWeil S T a b ((1, k), 1, k') (integrated _ v
  f) = integrated _ v (pairWeil S T a b ((1, k), 1, k') f) := by simp [← Pi.one_def]
```
