---
type: lemma
title: "Subalgebra-preserving root choices in a Galois semidirect product"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_root_choice]
uses_definitions: [grh_is_root_choice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isRootChoice_GL"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "254-260"
  statement_hash: "4c591184723a"
  proof_hash: "117fbc60d56f"
---

## Statement

Let $`k,k',k_0`$ be fields with specified $`k`$- and $`k_0`$-algebra structures on $`k'`$. Assume that $`k_0`$ and $`k'`$ are finite, and let $`n`$ be a finite index set. Let $`\sigma\in\mathrm{Gal}(k'/k)`$, and assume that the image of the structure map $`\iota:k_0\to k'`$ is exactly the fixed field of $`\sigma`$.

Write $`M_n(k')`$ for the matrices with row and column index set $`n`$. Set $`G=\mathrm{GL}_n(k_0)`$ and let $`E=\mathrm{GL}_n(k')\rtimes\mathrm{Gal}(k'/k)`$ be the semidirect product, where the action applies field automorphisms entrywise. Write $`\pi:E\to\mathrm{Gal}(k'/k)`$ for the second projection and $`\mathrm{pr}_1`$ for the first-coordinate map. For $`\gamma\in G`$, let $`\gamma'`$ be its entrywise image under $`\iota`$, and set $`j(\gamma)=(\gamma',1)`$. Then there exists a function $`r:G\to E`$ satisfying the following conditions; the first four say that $`r`$ is a [root choice](../definitions/grh_is_root_choice.md) for $`(\pi,\sigma,j)`$.

- The homomorphism $`j`$ is injective.
- For every $`\gamma\in G`$, one has $`\pi(r(\gamma))=\sigma`$ and $`r(\gamma)^{\mathrm{ord}(\sigma)}=j(\gamma)`$.
- For every $`v,\gamma\in G`$, one has $`r(v\gamma v^{-1})=j(v)r(\gamma)j(v)^{-1}`$.
- For every $`x\in E`$ and $`\gamma,\delta\in G`$, if $`\pi(x)=1`$ and $`xr(\delta)x^{-1}=r(\gamma)`$, then $`x\in j(G)`$.
- For every $`k'`$-subalgebra $`B\subseteq M_n(k')`$ and every $`\gamma\in G`$, if the underlying matrix of $`\gamma'`$ belongs to $`B`$, then the underlying matrix of $`\mathrm{pr}_1(r(\gamma))`$ belongs to $`B`$.

## Proof

Apply the [existence of conjugation-equivariant root choices for fixed units](grh_exists_is_root_choice.md) with $`S=M_n(k')`$, identifying $`S^\times`$ with $`\mathrm{GL}_n(k')`$. Take $`\beta`$ to be the Galois action on $`S^\times`$ given by $`\beta(\rho)(u)={}^{\rho}\!u`$, for every $`\rho\in\mathrm{Gal}(k'/k)`$, where $`{}^{\rho}\!u`$ is obtained by applying $`\rho`$ to each entry of $`u`$. Take $`\tau:S\to S`$ to be the entrywise ring homomorphism induced by $`\sigma`$, and $`j_0:G\to S^\times`$ to send $`\gamma`$ to $`\gamma'`$. The group $`G`$ is finite because it is identified with the subset of invertible matrices in the finite set of all $`n\times n`$ matrices over $`k_0`$. The finiteness of $`k'`$ is assumed.

By the definition of the entrywise Galois action, the underlying matrix of $`\beta(\sigma)(u)={}^{\sigma}\!u`$ is $`\tau`$ applied to the underlying matrix of $`u`$, for every $`u\in S^\times`$. The scalar map $`k'\to S`$ sends $`a`$ to $`aI`$. Since $`\sigma`$ fixes $`0`$ and $`1`$, applying $`\tau`$ to $`aI`$ gives $`\sigma(a)I`$. This is the scalar semiconjugacy required there.

The field homomorphism $`\iota`$ is injective, as every homomorphism of fields is. If $`j_0(\gamma)=j_0(\delta)`$, their underlying matrices agree, so injectivity of $`\iota`$ gives equality of the original matrices entry by entry. Equality of the underlying matrices gives equality in $`G`$. Thus $`j_0`$ is injective.

If $`u=j_0(\gamma)`$, every entry of $`u`$ lies in the image of $`\iota`$ and is therefore fixed by $`\sigma`$. Hence $`\beta(\sigma)(u)=u`$. Conversely, suppose $`\beta(\sigma)(u)=u`$. Since $`\beta(\sigma)`$ is a group automorphism of $`\mathrm{GL}_n(k')`$, it also fixes $`u^{-1}`$. Thus every entry of the underlying matrices of $`u`$ and $`u^{-1}`$ is fixed by $`\sigma`$, and hence lies in the image of $`\iota`$ by the fixed-field hypothesis. Choose matrices $`A,B\in M_n(k_0)`$ whose entrywise images under $`\iota`$ are the underlying matrices of $`u`$ and $`u^{-1}`$, respectively. Because $`\iota`$ is a unital ring homomorphism, entrywise application of $`\iota`$ is a unital ring homomorphism $`M_n(k_0)\to M_n(k')`$. It therefore sends both $`AB`$ and $`BA`$ to the identity matrix $`I`$ of $`M_n(k')`$ (the underlying matrix of $`uu^{-1}`$ and $`u^{-1}u`$), which is also the entrywise image of the identity matrix $`I`$ of $`M_n(k_0)`$. By the injectivity of $`\iota`$, entrywise application of $`\iota`$ is injective, so $`AB=I`$ and $`BA=I`$. Therefore $`A`$ is invertible in $`M_n(k_0)`$ with inverse $`B`$, defining an element $`\gamma\in G`$ with underlying matrix $`A`$. By construction, $`j_0(\gamma)`$ and $`u`$ have the same underlying matrix, so $`j_0(\gamma)=u`$. This proves the required equivalence between membership in the image of $`j_0`$ and being fixed by $`\beta(\sigma)`$.

The resulting semidirect product is $`E`$, its right projection is $`\pi`$, and the composition of $`j_0`$ with the left inclusion is $`j`$. The four conditions defining the resulting root choice give the first four conditions. The accompanying subalgebra implication gives the last condition, since the left coordinate of $`r(\gamma)`$ is $`\mathrm{pr}_1(r(\gamma))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L254-L260)

```lean
lemma exists_isRootChoice_GL [Finite k']
    (s : HasFixedField k₀ σ) : ∃ r : GL n k₀ → GalSemidirect ..,
  IsRootChoice rightHom σ (inl.comp (GeneralLinearGroup.map (algebraMap ..))) r ∧
  ∀ (B : Subalgebra k' _) γ,
  (γ.map (algebraMap ..)).1 ∈ B → (r γ).1.1 ∈ B := exists_isRootChoice (.mapMatrix σ) (by tauto)
  (by simp [algebraMap, Semiconj]) (by simp [Injective, GeneralLinearGroup.ext_iff]) fun _ ↦ ⟨(·.rec
  (by bound [s.le])), exists_gl_map_eq_of_fixed (σ := σ.toRingHom) (RingHom.injective _) s.ge⟩
```
