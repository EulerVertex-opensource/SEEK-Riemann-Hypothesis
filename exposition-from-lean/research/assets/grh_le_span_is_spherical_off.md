---
type: lemma
title: "Spanning by Hecke eigenforms at split places off a finite set"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_unitary_form_translation, grh_hecke_split_adjoint, grh_hecke_split_comm, grh_exists_eigenvector_of_commute, grh_has_hecke_poly_at_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_hecke_split, grh_is_spherical_off, grh_space_2, grh_space_forms, grh_weyl_index, grh_weight_rep, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "le_span_isSphericalOff"
  module: "Lib.GaloisRep.LocalGlobal.LocalTranslates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/LocalTranslates.lean"
  lines: "46-53"
  statement_hash: "2d0b2020aef3"
  proof_hash: "de8387d3690a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set and put $`N=|n|`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signature identically $`+1`$, with $`J`$ an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*Jx=I_n`$ over the adeles. Let $`\kappa=(\kappa_1,\kappa_2)`$ be a weight, where $`\kappa_1`$ assigns a function $`\mathbb N\to\mathbb N`$ to each infinite place and $`\kappa_2`$ assigns an integer to each infinite place. Write $`W=\mathcal A_\kappa(V)`$ for the complex [space of algebraic modular forms](../definitions/grh_space_forms.md) and $`\pi=R_{V,\kappa}`$ for its right-translation representation of $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$. A form is a function on $`G_f`$ with values in $`I_{n,\kappa_1}\to\mathbb C`$, where $`I_{n,\kappa_1}`$ is the [index set of standard fillings](../definitions/grh_weyl_index.md), with open right stabilizer and the left equivariance prescribed by the [weight representation](../definitions/grh_weight_rep.md) $`\rho^{V}_{\kappa_1,\kappa_2}`$ via the finite component of $`\gamma\mapsto x^{-1}\gamma x`$ for $`\gamma\in U(J)(E)`$.

Let $`S`$ be a finite set of finite places of $`E`$, write $`\bar w`$ for the conjugate of $`w`$, and let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Write $`K(S)=K_0\cap G_f^{S}`$ for the subgroup of $`K_0`$ whose elements have component $`1`$ at every place in $`S`$, where $`G_f^{S}`$ is the subgroup of elements trivial at $`S`$. For a split finite place $`w`$, meaning $`\bar w\ne w`$, let $`T_{w,j}`$ be the [Hecke operator](../definitions/grh_hecke_split.md) at $`w`$ on $`W`$ for $`j\in\mathbb N`$. Let $`K_w`$ be the subgroup of $`K_0`$ whose elements have component $`1`$ at every place outside $`\{w,\bar w\}`$.

Let $`M\subseteq W`$ be a complex subspace fixed pointwise by $`K(S)`$. Assume that $`M`$ is finite-dimensional and that for every split finite place $`w`$ with $`w,\bar w\notin S`$, every $`j\in\mathbb N`$, and every $`f\in M`$, one has $`T_{w,j}f\in M`$.

Then $`M`$ is contained in the complex span of the nonzero forms $`f\in M`$ fixed by $`K(S)`$ for which there exists a family $`P\colon\Sigma_f\to\mathbb C[X]`$, where $`\Sigma_f`$ is the set of finite places of $`E`$, with the following property. For every split finite place $`w`$ with $`w,\bar w\notin S`$, the form $`f`$ is fixed by $`K_w`$ and there exists a sequence $`t\colon\mathbb N\to\mathbb C`$ such that

```math
P(w)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t(j)X^{N-j},
\qquad T_{w,j}f=t(j)f\quad\text{for every }j\in\mathbb N,
```

where $`q_w`$ is the cardinality of the residue field at $`w`$. The family $`P`$ is defined at every finite place, with unrestricted values at places outside the stated split-place condition.

## Proof

Throughout, $`T_{w,j}=T^{\pi}_{w,j}`$ is the Hecke operator of $`\pi=R_{V,\kappa}`$ on $`W`$. Let

```math
I=\{(w,j): w\text{ a finite place with }\bar w\ne w,\ w\notin S,\ \bar w\notin S,\ j\in\mathbb N\}.
```

If $`(w,j)\in I`$, then $`(\bar w,j)\in I`$: the conjugate of $`\bar w`$ is $`w\ne\bar w`$, so $`\bar w`$ is split, and the two conditions $`w\notin S`$, $`\bar w\notin S`$ are symmetric in $`w`$ and $`\bar w`$. For $`i=(w,j)\in I`$ write $`T_i=T_{w,j}`$.

**Claim 1.** If $`w,\bar w\notin S`$, then $`K_w\subseteq K(S)`$. In particular every $`f\in M`$ is fixed by $`\pi(k)`$ for every $`k\in K_w`$.

*Proof.* Let $`k\in K_w`$. Then $`k\in K_0`$. Each place $`v\in S`$ lies outside $`\{w,\bar w\}`$, because $`w,\bar w\notin S`$, so $`k_v=1`$. Hence $`k\in K_0\cap G_f^S=K(S)`$. The second assertion holds because $`M`$ is fixed pointwise by $`K(S)`$. $`\square`$

**Claim 2.** For all $`i\in I`$ and $`f\in M`$ we have $`T_if\in M`$. For all $`i,i'\in I`$ and $`f\in M`$ we have $`T_i(T_{i'}f)=T_{i'}(T_if)`$.

*Proof.* The first assertion is the stability hypothesis on $`M`$. For the second, write $`i=(w,a)`$ and $`i'=(u,b)`$. Both $`w`$ and $`u`$ are split. By Claim 1, $`f`$ is fixed by $`K_w`$ and by $`K_u`$. So [commutativity of split-place Hecke operators on spherical vectors](grh_hecke_split_comm.md), applied with $`A=\mathbb C`$ and the representation $`\pi`$, gives $`T_{w,a}(T_{u,b}f)=T_{u,b}(T_{w,a}f)`$. $`\square`$

By [unitarity of right translation on forms](grh_exists_is_unitary_form_translation.md), which applies because $`V`$ has signature identically $`+1`$, fix a map $`B\colon W\times W\to\mathbb C`$ with these properties: $`B`$ is conjugate-linear in the first variable and linear in the second; $`B(\phi,\phi)>0`$ for every $`\phi\ne0`$; and $`B(\pi(a)\phi,\pi(a)\phi')=B(\phi,\phi')`$ for all $`a\in G_f`$.

**Claim 3.** For $`(w,j)\in I`$ and $`f,g\in M`$,

```math
B(T_{\bar w,j}f,g)=B(f,T_{w,j}g).
```

*Proof.* Apply [adjointness of split Hecke operators](grh_hecke_split_adjoint.md) with $`A=Z=\mathbb C`$, $`\sigma`$ the complex conjugation, $`W=W'`$, $`\pi=\pi'=R_{V,\kappa}`$ and the invariant form $`B`$, at the place $`\bar w`$ in place of $`w`$. The place $`\bar w`$ is split, since its conjugate is $`w\ne\bar w`$. The subgroup attached to $`\bar w`$ consists of the elements of $`K_0`$ that are trivial outside $`\{\bar w,w\}`$, so it equals $`K_w`$; by Claim 1 both $`f`$ and $`g`$ are fixed by it. The lemma gives $`B(T_{\bar w,j}f,g)=B(f,T_{\bar{\bar w},j}g)`$, and $`\bar{\bar w}=w`$. $`\square`$

**Claim 4.** Let $`\mathcal E`$ be the set of $`f\in M`$ for which there exists $`c\colon I\to\mathbb C`$ with $`T_if=c(i)f`$ for every $`i\in I`$, and let $`U\subseteq M`$ be the complex span of $`\mathcal E`$. Then $`U=M`$.

*Proof.* Put $`U^\perp=\{y\in M: B(u,y)=0\text{ for all }u\in U\}`$, a subspace of $`M`$.

(a) *If $`U\ne M`$, then $`U^\perp\ne0`$.* The map $`y\mapsto(u\mapsto B(u,y))`$ is complex-linear from $`M`$ to the space of conjugate-linear functionals on $`U`$. That space has dimension $`\dim U`$, and the kernel of the map is $`U^\perp`$. Since $`M`$ is finite-dimensional, $`\dim U^\perp\ge\dim M-\dim U>0`$.

(b) *$`U^\perp`$ is stable under every $`T_i`$, $`i\in I`$.* Let $`y\in U^\perp`$ and $`i=(w,j)\in I`$. Then $`T_{w,j}y\in M`$ by Claim 2. Let $`u\in\mathcal E`$ with eigenvalue function $`c`$. Since $`(\bar w,j)\in I`$, we have $`T_{\bar w,j}u=c(\bar w,j)u`$. Claim 3 and conjugate-linearity give

```math
B(u,T_{w,j}y)=B(T_{\bar w,j}u,y)=\overline{c(\bar w,j)}\,B(u,y)=0.
```

The vectors $`u\in\mathcal E`$ span $`U`$ and $`B`$ is conjugate-linear in the first variable, so $`B(u',T_{w,j}y)=0`$ for all $`u'\in U`$, that is, $`T_{w,j}y\in U^\perp`$.

(c) Suppose $`U\ne M`$. Apply [the common eigenvector lemma](grh_exists_eigenvector_of_commute.md) with the algebraically closed field $`\mathbb C`$, the vector space $`W`$, the index set $`I`$, the endomorphisms $`T_i`$, and the subspace $`U^\perp`$. This subspace is finite-dimensional (it lies in $`M`$), invariant under every $`T_i`$ by (b), and the $`T_i`$ commute on it by Claim 2. By (a), $`\{0\}`$ is a proper subspace of $`U^\perp`$. The lemma yields $`\chi\colon I\to\mathbb C`$ and $`x\in U^\perp\setminus\{0\}`$ with $`T_ix=\chi(i)x`$ for all $`i\in I`$. Then $`x\in\mathcal E\subseteq U`$. Since also $`x\in U^\perp`$, we get $`B(x,x)=0`$, which contradicts $`B(x,x)>0`$. Hence $`U=M`$. $`\square`$

**Claim 5.** Every nonzero $`f\in\mathcal E`$ belongs to the set $`\mathcal T`$ of nonzero forms $`f\in M`$ fixed by $`K(S)`$ that admit a family $`P`$ as in the statement.

*Proof.* Let $`f\in\mathcal E\setminus\{0\}`$ with eigenvalue function $`c`$. Then $`f\in M`$, so $`f`$ is fixed by $`K(S)`$. Define $`P\colon\Sigma_f\to\mathbb C[X]`$ by

```math
P(w)=\sum_{j=0}^{N}(-1)^j q_w^{\binom j2}c(w,j)X^{N-j}
```

if $`w`$ is split with $`w,\bar w\notin S`$, and $`P(w)=0`$ for every other finite place. Let $`w`$ be a split finite place with $`w,\bar w\notin S`$. Then $`f`$ is fixed by $`K_w`$ by Claim 1. Put $`t(j)=c(w,j)`$ for $`j\in\mathbb N`$, so $`P(w)`$ has the required form by definition. Since $`(w,j)\in I`$ for every $`j`$, $`T_{w,j}f=c(w,j)f=t(j)f`$ for every $`j\in\mathbb N`$. Hence $`f\in\mathcal T`$. $`\square`$

**Conclusion.** Since $`0`$ lies in every span, Claim 5 gives $`U=\mathrm{span}_{\mathbb C}\mathcal E=\mathrm{span}_{\mathbb C}(\mathcal E\setminus\{0\})\subseteq\mathrm{span}_{\mathbb C}\mathcal T`$. By Claim 4, $`M=U`$, so $`M\subseteq\mathrm{span}_{\mathbb C}\mathcal T`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/LocalTranslates.lean#L46-L53)

```lean
/-- A finite-dimensional space M of forms fixed by the integral points trivial at S, and stable
under all T_{w,j} at split w with w, w̄ ∉ S, is spanned by its elements that are Hecke
eigenvectors off S (`IsSphericalOff`). -/
lemma le_span_isSphericalOff {S : Finset _} M (h : M ≤ levelSpace (V.formTranslation κ) (Kf .. ⊓
  Gf.trivialOn n S)) [Module.Finite ℂ M] (T : ∀ w hw, w ∉ S → star w ∉ S → ∀ j, ∀ f ∈ M, heckeSplit
  (V.formTranslation κ) (w := w) hw j f ∈ M) : M ≤ .span ℂ {f ∈ M | ∃ P, IsSphericalOff S f.1 P} :=
  ((V.exists_isUnitary_formTranslation κ).choose_spec.le_span_hecke_eigenvectors (by grind
  [star_star]) (fun w (o : w.IsSplit ∧ _) ↦ h.trans (And.elim levelSpace_le_sphericalAt o.2)) (by
  tauto)).trans (Submodule.span_le.2 fun _ ⟨m, c, _⟩ ↦ by_cases (by aesop) (Submodule.subset_span
  ⟨m, _, ·, by simpa [Subtype.ext_iff] using h m, fun w _ a b ↦ (hasHeckePolyAt_iff _).2
  ⟨levelSpace_le_sphericalAt a b (h m), dite _ (c ⟨⟨w, ·⟩, ·⟩) default, rfl, by aesop⟩⟩))
```
