---
type: lemma
title: "Orthonormalization of unimodular Hermitian matrices over the integral finite adeles"
status: draft
source:
  kind: note
depends_on: [lib_unimodular_hermitian_unramified_orthonormal, lib_cyclotomic_cm_extension_unramified, grh_exists_fixed_orthonormal_frame]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_orthonormal_Ô"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "83-87"
  statement_hash: "b3bf783c9af8"
  proof_hash: "80029731859a"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity, and let $`I`$ be a finite index set. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`O=\widehat{\mathcal O}_E\subseteq A`$ for the subring of adeles integral at every finite place. For a matrix $`M`$, let $`M^*`$ denote conjugate transpose for the involution induced by complex conjugation on $`E`$.

Let $`b\in M_I(A)`$. Suppose that $`b^*=b`$, that $`b`$ is invertible over $`A`$, and that every entry of both $`b`$ and $`b^{-1}`$ lies in $`O`$; that is, $`b`$ is Hermitian unimodular over $`O`$. Then there exists $`k\in\mathrm{GL}_I(A)`$ such that every entry of both $`k`$ and $`k^{-1}`$ lies in $`O`$ and

```math
k^* b k=1
```

in $`M_I(A)`$.

## Proof

Let $`F`$ be the maximal real subfield of $`E`$. First, $`E/F`$ is unramified at every finite prime. If $`\zeta\in E`$ is a primitive $`5040`$th root of unity, then $`\zeta+\zeta^{-1}\in F`$ and $`E=F(\zeta)`$, since $`[E:F]=2`$ and $`\zeta`$ is not real. Thus $`E/F`$ is the base change of $`\mathbb Q(\zeta)/\mathbb Q(\zeta)^+`$, which is unramified at all finite primes by [the cyclotomic CM extension at a level that is not a prime power](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_cm_extension_unramified.md), because $`4\mid5040`$ and $`5040`$ is not a prime power. Unramifiedness is preserved under base change.

Hence every finite place $`v`$ of $`F`$ is either inert or split in $`E`$. If $`v`$ is inert, there is one place $`w=\overline w`$ above it, $`E_w/F_v`$ is an unramified quadratic extension, and the involution acts on the component at $`w`$ by the nontrivial automorphism of $`E_w/F_v`$. If $`v`$ splits, there are two places $`w\ne\overline w`$ above it, $`E_w=E_{\overline w}=F_v`$, and the involution swaps the two components: $`(\overline a)_w=a_{\overline w}`$ and $`(\overline a)_{\overline w}=a_w`$. In both cases the involution of $`\mathbb A_{E,f}`$ is computed place by place over $`F`$.

We construct $`k`$ one place of $`F`$ at a time and then assemble. Writing $`b_w`$ for the component of $`b`$ at $`w`$, the condition $`b^*=b`$ says $`b_w^*=b_w`$ at an inert place and $`b_{\overline w}=b_w^{\mathsf T}`$ at a split pair. The components $`b_w`$ and $`b_w^{-1}`$ have entries in $`\mathcal O_w`$.

If $`v`$ is inert, $`b_w`$ is the Gram matrix of a unimodular Hermitian form on the free $`\mathcal O_w`$-module $`\mathcal O_w^I`$ for the unramified quadratic extension $`E_w/F_v`$ of local fields of characteristic $`0`$. By [orthonormal bases of unimodular Hermitian lattices](../library/jacobowitz_hermitian_forms_local/assets/lib_unimodular_hermitian_unramified_orthonormal.md), it has an orthonormal basis. If $`k_w\in\mathrm{GL}_I(\mathcal O_w)`$ is the matrix of that basis, then $`k_w^*b_wk_w=1`$; this holds also at dyadic places. If $`v`$ splits, put $`k_w=b_w^{-1}`$ and $`k_{\overline w}=1`$. Then
```math
(k^*bk)_w=k_{\overline w}^{\mathsf T}\,b_w\,k_w=b_wb_w^{-1}=1,\qquad
(k^*bk)_{\overline w}=k_w^{\mathsf T}\,b_{\overline w}\,k_{\overline w}=(b_w^{-1})^{\mathsf T}b_w^{\mathsf T}=1.
```

The components $`k_w`$ all lie in $`\mathrm{GL}_I(\mathcal O_w)`$, so $`k=(k_w)_w`$ is an element of $`\mathrm{GL}_I(A)`$ with $`k`$ and $`k^{-1}`$ having all entries in $`O`$. The identity $`k^*bk=1`$ holds at every finite place, hence in $`M_I(A)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L83-L87)

```lean
/-- For stably unramified CM E, a hermitian square matrix b with entries in Ô and a left inverse
over Ô satisfies kᴴ b k = 1 for some k in GL_n(Ô). -/
lemma exists_orthonormal_Ô {b} : IsUnimodular (Ô E) b → ∃ k ∈ intGL n (Ô E), k.1ᴴ * b * k.1 = 1
  | ⟨h, _, ⟨x, rfl⟩, c⟩ => c ▸ (exists_fixed_orthonormal_frame isProfiniteRing_intAdeles
    isTameAtLevel_one rfl exists_isUnit_sub_star_Ohat.choose_spec (by
    simp) x.isUnit (by ext; simp_all [← ext_iff]) rfl).elim fun _ ⟨_, _, _, e⟩ ↦ ⟨_, ⟨
    (.mkOfMulEqOne _ _ e)⁻¹, rfl⟩, by erw [← map_conjTranspose_mul_mul, e] <;> simp⟩
```
