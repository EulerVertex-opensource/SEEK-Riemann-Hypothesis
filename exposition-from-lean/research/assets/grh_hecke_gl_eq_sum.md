---
type: lemma
title: "The local Hecke operator as a sum over residue-field subspaces"
status: draft
source:
  kind: note
depends_on: [lib_hecke_double_coset_lattices]
uses_definitions: [lib_spherical_hecke_operators_gln, grh_hecke_gl, grh_basic_coset_rep]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "heckeGL_eq_sum"
  module: "Lib.Weil.Unramified.HeckeGL"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeGL.lean"
  lines: "181-185"
  statement_hash: "70413701dece"
  proof_hash: "9997115af7a0"
---

## Statement

Let $`E`$ be a number field, $`w`$ a finite place of $`E`$, and $`n`$ a finite index set. Write $`E_w`$ for the completion, $`\mathcal O_w`$ for its ring of integers, and $`k_w`$ for its residue field. Set $`G=\mathrm{GL}_n(E_w)`$ and $`K_w=\mathrm{GL}_n(\mathcal O_w)`$. Let $`A`$ be a commutative ring, $`W`$ an $`A`$-module, and $`\pi`$ an $`A`$-linear representation of $`G`$ on $`W`$. For $`j\in\mathbb N`$, let $`C_j=K_w\varpi^{(j)}K_w`$ be the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) of level $`j`$. It consists of the matrices $`g\in G`$ for which $`g`$ and $`\varpi g^{-1}`$ have entries in $`\mathcal O_w`$ and $`\mathrm{ord}_w(\det g)=j`$, where $`\varpi`$ is a uniformizer and $`\mathrm{ord}_w(\varpi)=1`$. Write $`\pi(T_j)`$ for the [local Hecke operator](../definitions/grh_hecke_gl.md), the action of the $`A`$-valued indicator of $`C_j`$, summed over chosen representatives of the cosets $`gK_w`$, with the sum defined as zero if infinitely many terms are nonzero. For each subspace $`U\le k_w^n`$, let $`g_U`$ be the [basic coset representative](../definitions/grh_basic_coset_rep.md), the element of $`C_{\dim_{k_w}U}`$ whose reduction acts on column vectors with kernel $`U`$.

For every $`j\in\mathbb N`$ and every $`v\in W`$ satisfying $`\pi(k)v=v`$ for all $`k\in K_w`$, one has
```math
\pi(T_j)v=\sum_{\substack{U\le k_w^n\\\dim_{k_w}U=j}}\pi(g_U^{\mathsf T})v.
```
The sum is finite and is zero when the indexing set is empty.

## Proof

We first show that $`U\mapsto g_U^{\mathsf T}K_w`$ is a bijection from the $`j`$-dimensional subspaces of $`k_w^n`$ onto the set of left cosets $`yK_w`$ contained in $`C_j`$. The cited result, [cosets in a basic double coset and lattices](../library/macdonald_symmetric_functions/assets/lib_hecke_double_coset_lattices.md), is stated for $`\mathrm{GL}_n`$ of a local field with its normalized valuation; its description of $`K_w\varpi^{(j)}K_w`$ in part 1 is exactly the set $`C_j`$ of the statement, under the same additive valuation normalization. By parts 2 and 3, $`yK_w\mapsto y\mathcal O_w^n/\varpi\mathcal O_w^n`$ is a bijection from the cosets in $`C_j`$ onto the $`(|n|-j)`$-dimensional subspaces of $`k_w^n`$. Now $`g_U\in C_j`$ when $`\dim U=j`$, hence $`g_U^{\mathsf T}\in C_j`$ by transpose invariance of the basic double coset, and $`g_U^{\mathsf T}K_w\subseteq C_j`$ because $`C_j`$ is right $`K_w`$-invariant. The subspace attached to $`g_U^{\mathsf T}`$ is the image of the reduction $`\bar g_U^{\mathsf T}`$, which is the annihilator $`U^\perp`$ of $`\ker\bar g_U=U`$ for the standard bilinear pairing on $`k_w^n`$. Since $`U\mapsto U^\perp`$ is a bijection from the $`j`$-dimensional onto the $`(|n|-j)`$-dimensional subspaces, the claim follows. The cited result assumes $`n`$ nonempty and $`j\le|n|`$; the remaining cases are trivial. If $`n`$ is empty, $`G`$ is trivial, $`C_0=G`$, $`C_j=\varnothing`$ for $`j>0`$, and the zero space is the only subspace. If $`j>|n|`$, there are no $`j`$-dimensional subspaces and $`C_j=\varnothing`$, because every element of $`C_j`$ has a $`j`$-dimensional reduction kernel by the dimension of the residue kernel.

The indicator $`\mathbf 1_{C_j}`$ is right $`K_w`$-invariant and $`v`$ is $`K_w`$-fixed. By the bijection just proved, the family $`r(U)=g_U^{\mathsf T}`$, for $`\dim U=j`$, has distinct cosets and meets every coset $`gK_w`$ with $`\mathbf 1_{C_j}(g)\ne0`$. So the evaluation of a Hecke operator on a fixed vector by coset representatives applies: the support of the defining sum is finite, so the finite-sum convention plays no role, and

```math
\pi(T_j)v=\sum_{\dim U=j}\mathbf 1_{C_j}(g_U^{\mathsf T})\,\pi(g_U^{\mathsf T})v=\sum_{\dim U=j}\pi(g_U^{\mathsf T})v.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeGL.lean#L181-L185)

```lean
/-- For v fixed by GL_n(O_w) in a representation π of GL_n(E_w), the j-th Hecke operator sends v
to ∑_U π(γ_Uᵀ)v, over the j-dimensional subspaces U of k_w^n, with k_w the residue field and
γ_U = `basicCosetRep` U. -/
lemma heckeGL_eq_sum : heckeGL π j v = ∑ U with finrank (ResField w) (SubmoduleElem U) = j,
  π (transposeGL (basicCosetRep U)) v := by refine' (heckeFun_basicDoubleCoset_inv (π :=
  π.comp invTransposeGL.toMonoidHom) _).subst (heckeFun_comp invTransposeGL.toMonoidHom
  _ _ _ invTransposeGL.surjective _ (by tauto) fun _ ↦
  if_congr transposeGL_mem_basicDoubleCoset.symm _ _) <;> simp_all
```
