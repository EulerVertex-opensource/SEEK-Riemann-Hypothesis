---
type: definition
title: "Filter of most Frobenius data tending to g"
status: draft
depends_on: [grh_most_frobenii, grh_embedded_number_field, grh_frobenius_datum]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "mostFrobeniiAt"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "58-59"
  statement_hash: "7a1e196c1b69"
  proof_hash: "772c39ec7de7"
uses_definitions: []
---

## Statement

**Description.** We write $`\mathcal F_{E,g}`$ for the filter on Frobenius data of $`E`$ obtained by taking the infimum of the [filter of most Frobenius data](grh_most_frobenii.md) $`\mathcal F_E`$ and the pullback of the neighbourhood filter of $`g`$ under the Frobenius-element projection.

**Setting.** $`E`$ is an [embedded number field](grh_embedded_number_field.md): $`E`$ is a number field with an $`E`$-algebra structure on the fixed ambient field $`\Omega`$. Write $`\Gamma=\mathrm{Gal}(\Omega/E)`$ with its Krull topology. The open sets defining $`\mathcal F_E`$ and the neighbourhood filter $`\mathcal N(g)`$ are taken in this topology, as are the open sets in the [Chebotarev density theorem](../assets/grh_chebotarev.md). Let $`\mathcal D=\mathsf{Frob}(E)`$ be the set of [Frobenius data](grh_frobenius_datum.md) of $`E`$. Its elements are triples $`(w,A,s)`$ with:

- $`w\in\Sigma_f`$ a finite place of $`E`$;
- $`A\in\mathrm{Spv}(\Omega)`$ a valuation subring of $`\Omega`$;
- $`s\in\Gamma`$, the Frobenius element of the datum;

and it is required that the absolute norm $`q_w`$ is prime, that $`A`$ lies over $`w`$, and that $`s^{-1}`$ is a $`q_w`$-Frobenius at $`A`$.

**The filter $`\mathcal F_E`$.** A set $`X\subseteq\mathcal D`$ is in it if and only if

```math
\forall V\subseteq\Gamma\ \text{open, nonempty},\ \exists O\subseteq V\ \text{open, nonempty such that}
```

```math
\forall^{\infty} w\ (\text{cofinite filter on }\Sigma_f),\ \forall A,s \text{ with } (w,A,s)\in\mathcal D:\ s\in O\Rightarrow (w,A,s)\in X.
```

**Definition.**

```math
\mathcal F_{E,g}=\mathcal F_E\ \sqcap\ \mathrm{comap}(\pi)\,\mathcal N(g),
```

where $`\mathcal N(g)`$ is the neighbourhood filter of $`g\in\Gamma`$ and $`\pi\colon\mathcal D\to\Gamma`$ is the Frobenius-element projection $`\pi(w,A,s)=s`$. Equivalently, $`Z`$ is in the filter if and only if there exist $`X\in\mathcal F_E`$ and a neighbourhood $`N`$ of $`g`$ with $`X\cap\pi^{-1}(N)\subseteq Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L58-L59)

```lean
noncomputable abbrev mostFrobeniiAt (E : Type) [Field E] [EmbeddedNumberField E] g :=
  mostFrobenii E ⊓ (𝓝 g).comap (·.frob)
```
