---
type: lemma
title: "Restriction of a root choice to subgroups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_root_choice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRootChoice.restrict_subgroup"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "138-140"
  statement_hash: "26c99a621202"
  proof_hash: "7c0abb92b911"
---

## Statement

Let $`E`$, $`\Gamma`$, and $`G`$ be groups, let $`\pi\colon E\to\Gamma`$ and $`j\colon G\to E`$ be group homomorphisms, let $`\sigma\in\Gamma`$, and let $`r\colon G\to E`$ be a function. Write $`n=\mathrm{ord}(\sigma)`$, with $`n=0`$ if $`\sigma`$ has infinite order. Assume that $`r`$ is a [root choice](../definitions/grh_is_root_choice.md) for $`(\pi,\sigma,j)`$, that is, $`j`$ is injective and

- for every $`\gamma\in G`$, one has $`\pi(r(\gamma))=\sigma`$ and $`r(\gamma)^n=j(\gamma)`$;
- for every $`v,\gamma\in G`$, one has $`r(v\gamma v^{-1})=j(v)r(\gamma)j(v)^{-1}`$;
- for every $`x\in E`$ and $`\gamma,\delta\in G`$, if $`\pi(x)=1`$ and $`xr(\delta)x^{-1}=r(\gamma)`$, then $`x\in j(G)`$.

Let $`H\le E`$ and $`H_0\le G`$ satisfy $`j^{-1}(H)=H_0`$, and assume that $`r(\gamma)\in H`$ for every $`\gamma\in H_0`$. Write $`\pi_H\colon H\to\Gamma`$, $`j_H\colon H_0\to H`$, and $`r_H\colon H_0\to H`$ for the resulting restrictions. Then $`j_H`$ is injective and the following hold, so that $`r_H`$ is a root choice for $`(\pi_H,\sigma,j_H)`$.

- For every $`\gamma\in H_0`$, one has $`\pi_H(r_H(\gamma))=\sigma`$ and $`r_H(\gamma)^n=j_H(\gamma)`$.
- For every $`v,\gamma\in H_0`$, one has $`r_H(v\gamma v^{-1})=j_H(v)r_H(\gamma)j_H(v)^{-1}`$.
- For every $`x\in H`$ and $`\gamma,\delta\in H_0`$, if $`\pi_H(x)=1`$ and $`xr_H(\delta)x^{-1}=r_H(\gamma)`$, then $`x\in j_H(H_0)`$.

## Proof

Injectivity of $`j_H`$ and the first two conditions are the corresponding conditions for $`r`$, read in the ambient groups. For the third, the original condition gives $`x=j(\gamma')`$ with $`\gamma'\in G`$, and $`\gamma'\in j^{-1}(H)=H_0`$ because $`x\in H`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L138-L140)

```lean
lemma IsRootChoice.restrict_subgroup H {H₀} (c : comap j H = H₀) (m : ∀ γ ∈ H₀, r γ ∈ H) :
  IsRootChoice (G := H₀) (π.comp H.subtype) σ (j.restrict c.ge) (⟨_, m _ ·.2⟩) := by constructor <;>
  simp [Injective, ← c, ← SetLike.coe_eq_coe, MonoidHom.restrict] <;> grind [j.mem_range]
```
