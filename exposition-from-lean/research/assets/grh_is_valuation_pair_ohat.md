---
type: lemma
title: "The everywhere-integral finite adeles form a valuation pair"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_valuation_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isValuationPair_Ohat"
  module: "Lib.Adelic.Adeles.AdelicModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdelicModulus.lean"
  lines: "27-28"
  statement_hash: "f9a4ea315106"
  proof_hash: "a110d96a5ad1"
---

## Statement

Let $`E`$ be a number field, let $`A=\mathbb A_{E,f}`$ be its ring of finite adeles, and let $`R=\widehat{\mathcal O}_E\subseteq A`$ be the subring of finite adeles integral at every finite place. Then $`R\subseteq A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md): for every $`a,b\in A`$ there exists $`e\in R`$ with $`e^2=e`$ such that, as $`R`$-submodules of $`A`$,

```math
Ra+Rb\subseteq R\bigl(a-e(a-b)\bigr).
```

## Proof

For each finite place $`w`$ of $`E`$, let $`v_w`$ be the canonical multiplicative valuation on the completion $`E_w`$ of $`E`$ at $`w`$, with [valuation ring](../definitions/grh_loc_int_2.md) $`\mathcal O_w`$. Let $`S=\{w: v_w(a_w)\le v_w(b_w)\}`$ and $`e=e_S`$, the idempotent with components $`1`$ on $`S`$ and $`0`$ elsewhere, which lies in $`R`$. Then $`c=a-e(a-b)`$ has $`c_w=b_w`$ for $`w\in S`$ and $`c_w=a_w`$ for $`w\notin S`$, so at every place $`v_w(a_w)`$ and $`v_w(b_w)`$ are at most $`v_w(c_w)`$. Hence $`a_w=c_wr_w`$ and $`b_w=c_ws_w`$ with $`r_w,s_w\in\mathcal O_w`$ (take $`0`$ when $`c_w=0`$), and the families $`(r_w)_w`$ and $`(s_w)_w`$ lie in $`R`$, giving $`a,b\in Rc`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdelicModulus.lean#L27-L28)

```lean
lemma isValuationPair_Ohat : IsValuationPair (Ô E) := fun a b ↦ ⟨⟨_, idem_mem_Ô {w | v (a w) ≤
  v (b w)}⟩, by aesop (add simp [exists_eq_mul_iff_v_le, idem_apply, le_of_lt])⟩
```
