---
type: definition
title: "The standard additive character of the finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "ψf"
  module: "Lib.Adelic.Adeles.AdditiveCharDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdditiveCharDefs.lean"
  lines: "25-28"
---

## Statement

Let $`E`$ be a number field, let $`\mathbb{A}_{E,f}`$ be its [ring of finite adeles](../definitions/grh_af.md), and let $`\widehat{\mathcal{O}}_E \subseteq \mathbb{A}_{E,f}`$ be the subring of everywhere-integral finite adeles. By [approximation modulo](../assets/grh_exists_sub_mem_ud4.md) $`\widehat{\mathcal{O}}_E`$, every $`x \in \mathbb{A}_{E,f}`$ admits $`a \in E`$ with $`x - a \in \widehat{\mathcal{O}}_E`$, so the composite additive homomorphism $`E \to \mathbb{A}_{E,f} \to \mathbb{A}_{E,f}/\widehat{\mathcal{O}}_E`$ is surjective. Its kernel consists of elements of $`E`$ integral at all finite places, i.e., $`\mathcal{O}_E`$, on which the additive homomorphism $`a \mapsto \mathbf{e}(\mathrm{Tr}_{E/\mathbb{Q}}(a))`$ (where $`\mathbf{e}(t) = \exp(2\pi i t) \in \mathbb{T}`$) takes the value $`1`$ because $`\mathrm{Tr}_{E/\mathbb{Q}}(a) \in \mathbb{Z}`$ for $`a \in \mathcal{O}_E`$. Descending to $`\mathbb{A}_{E,f}/\widehat{\mathcal{O}}_E`$ and precomposing with the quotient map defines the additive character

```math
\psi_f \colon \mathbb{A}_{E,f} \longrightarrow \mathbb{T}, \qquad \psi_f(x) = \mathbf{e}\!\left(\mathrm{Tr}_{E/\mathbb{Q}}(a)\right) \quad \text{for any } a \in E \text{ with } x - a \in \widehat{\mathcal{O}}_E.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdditiveCharDefs.lean#L25-L28)

```lean
def ψf : AddChar (𝔸f E) Circle := toAddMonoidHomEquiv.symm (.comp (((mk' _).comp (algebraMap E
  (𝔸f E))).liftOfSurjective (Quot.ind (exists_sub_mem_Ô · |>.imp fun _ ↦ .symm ∘ eq_iff_sub_mem.2))
  ⟨.mk' (𝐞 <| trace ℚ E ·) (by aesop (add simp map_add_eq_mul)), fun a _ ↦ fourierChar_eq_one.2 ⟨_,
  mod_cast (coe_trace_int ⟨a, by aesop⟩).symm⟩⟩) (mk' (Ô E).toAddSubgroup))
```
