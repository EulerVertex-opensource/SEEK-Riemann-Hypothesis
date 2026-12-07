---
type: lemma
title: "Integrality at all places above a split level"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_split_level, grh_local_level, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.mem_integralAbove_of_inclGL_eq"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "387-390"
  statement_hash: "b941c94cef04"
  proof_hash: "315c74ccc829"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. For each finite place $`w`$, write $`E_w`$ for its completion, $`\mathcal O_w`$ for the local ring of integers, $`\mathfrak p_w`$ for the corresponding prime ideal of $`\mathcal O_E`$, and $`\bar w`$ for its conjugate place. Let $`P`$ be a finite set of finite places of $`E`$ and let $`N\in\mathbb N`$. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md): for every $`w\in P`$, one has $`\bar w\notin P`$, $`|\mathcal O_E/\mathfrak p_w|=N`$, and $`N`$ has normalized additive valuation $`1`$ in $`E_w`$. For every finite place $`w`$, assume also

```math
N\in\mathfrak p_w \quad\Longleftrightarrow\quad w\in P\ \text{or}\ \bar w\in P,
```

where $`N`$ is viewed in $`\mathcal O_E`$ on the left.

Write $`E_P=\prod_{w\in P}E_w`$ and $`\mathcal O_P=\prod_{w\in P}\mathcal O_w\subseteq E_P`$, with empty products interpreted as one-element rings. Regard $`\mathrm{GL}_n(\mathcal O_P)\subseteq\mathrm{GL}_n(E_P)`$ through the entrywise inclusion, and let $`g\mapsto g_P`$ be the map taking the components at $`P`$. For every $`g\in G_f(E,n)=\{u\in\mathrm{GL}_n(\mathbb A_{E,f}):u^*u=I_n\}`$, where $`u^*`$ is conjugate transpose for the CM involution, and every $`a\in\mathrm{GL}_n(\mathcal O_P)`$, if the image of $`a`$ in $`\mathrm{GL}_n(E_P)`$ equals $`g_P`$, then $`g`$ lies in the level subgroup $`K_N`$ of elements integral above $`N`$. This means that for every finite place $`w`$ with $`N\in\mathfrak p_w`$, the local component $`g_w`$ and its inverse both have all entries in $`\mathcal O_w`$.

## Proof

Set $`b=g_P`$. The hypothesis identifies $`b`$ with the image of $`a`$ under the map on general linear groups induced by $`\mathcal O_P\hookrightarrow E_P`$. This map is a group homomorphism, so it also sends $`a^{-1}`$ to $`b^{-1}`$. Thus both $`b`$ and $`b^{-1}`$ have entries in $`\mathcal O_P`$. This is the entrywise criterion applied to the witness $`a`$ for membership in the image of $`\mathrm{GL}_n(\mathcal O_P)`$ in $`\mathrm{GL}_n(E_P)`$.

Fix $`v\in P`$. Evaluation at $`v`$ sends $`\mathcal O_P`$ into $`\mathcal O_v`$ by the definition of the integral subring of the local product. The map $`g\mapsto g_P`$ applies the restriction $`x\mapsto x_P`$ entrywise, and the $`v`$-coordinate of $`x_P`$ is the component $`x_v`$. Hence evaluation of $`b`$ at $`v`$ gives the local component $`g_v`$ by definition. Evaluation likewise sends $`b^{-1}`$ to $`g_v^{-1}`$ because the induced map on general linear groups preserves inverses. Both matrices therefore have entries in $`\mathcal O_v`$. By the entrywise criterion and the definition of the integral subgroup at $`v`$, this gives $`g_v\in K_v`$, where $`K_v`$ is the image of $`\mathrm{GL}_n(\mathcal O_v)`$ in $`\mathrm{GL}_n(E_v)`$.

Now fix any finite place $`w`$ with $`N\in\mathfrak p_w`$. The forward implication of the fourth split-level condition gives $`w\in P`$ or $`\bar w\in P`$. In the first case the preceding argument gives $`g_w\in K_w`$. In the second case, $`\bar w\in P`$, so $`g_{\bar w}`$ and $`g_{\bar w}^{-1}`$ both have entries in $`\mathcal O_{\bar w}`$. The CM involution carries $`\mathfrak p_{\bar w}`$ to $`\mathfrak p_w`$ and hence induces a valuation-preserving map $`c:E_{\bar w}\to E_w`$. It sends $`\mathcal O_{\bar w}`$ into $`\mathcal O_w`$ because the [local rings of integers](../definitions/grh_loc_int_2.md) consist of the elements of multiplicative valuation at most $`1`$. Since $`g`$ is unitary, evaluating $`g^{-1}=g^*`$ at $`w`$ gives $`g_w^{-1}=c(g_{\bar w})^{\mathsf T}`$, with $`c`$ applied entrywise. Taking inverses gives $`g_w=c(g_{\bar w}^{-1})^{\mathsf T}`$. Thus both $`g_w^{-1}`$ and $`g_w`$ have entries in $`\mathcal O_w`$, so $`g_w\in K_w`$. We have established the required local membership for every $`w`$ with $`N\in\mathfrak p_w`$. By the definitions of $`K_N`$ and of the [local level subgroup](../definitions/grh_local_level.md) $`K_S`$, this is exactly the claimed subgroup membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L387-L390)

```lean
lemma mem_integralAbove_of_inclGL_eq {g : Gf E n} {a} (e : inclGL a = atPlaces P g) :
  g ∈ integralAbove n N := fun w o ↦ by
  refine ((h.4 w).1 o).elim ?_ (atPlace_star_mem_iff.1 ∘ ?_) <;> exact fun h ↦
    mem_intGL.2 ((mem_intGL.1 ⟨a, e⟩).imp (· · · ⟨_, h⟩ ⟨⟩) (· · · ⟨_, h⟩ ⟨⟩))
```
