---
type: lemma
title: "Hecke polynomials in the local representation at a split place"
status: draft
source:
  kind: note
depends_on: [grh_has_hecke_poly_at_iff]
uses_definitions: [grh_has_hecke_poly_at, grh_hecke_poly_2, grh_hecke_gl, grh_reindex_gl, lib_spherical_hecke_operators_gln, grh_space_2, grh_space_forms, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hasHeckePolyAt_iff_localFormRep"
  module: "Lib.GaloisRep.LocalGlobal.LocalTranslates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/LocalTranslates.lean"
  lines: "102-110"
  statement_hash: "14141f292eb3"
  proof_hash: "4f3545f556b6"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`I`$ be a finite index set, put $`N=|I|`$, and write $`[N]=\{0,\ldots,N-1\}`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signature parameter $`1`$ indexed by $`I`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic change of basis carrying $`J`$ to the identity Gram matrix at every place. Let $`\kappa=(m,d)`$ be a weight, where $`m`$ assigns to every infinite place a function $`\mathbb N\to\mathbb N`$ of column multiplicities and $`d`$ assigns to every infinite place an integer determinant exponent. Write $`W=\mathcal A_\kappa(V)`$ for the complex [space of algebraic modular forms](../definitions/grh_space_forms.md) of this weight and $`\pi`$ for the right-translation action of the finite adelic unitary group $`G_f`$ on $`W`$.

Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$. Write $`E_w`$ for its completion, $`\mathcal O_w`$ for the local ring of integers, and $`q_w`$ for the residue-field cardinality. Let $`\iota_w\colon\mathrm{GL}_I(E_w)\to G_f`$ be the split-place homomorphism, whose component at $`w`$ is the given matrix and whose components away from $`w`$ and $`\bar w`$ are the identity. Let $`a\colon\mathrm{GL}_I(E_w)\to\mathrm{GL}_{[N]}(E_w)`$ be the [isomorphism](../definitions/grh_reindex_gl.md) obtained by relabelling rows and columns using a chosen bijection $`I\simeq[N]`$. The local representation on $`W`$ is $`\rho=\pi\circ\iota_w\circ a^{-1}`$, the local form representation $`\pi_w`$.

Put $`K=\mathrm{GL}_{[N]}(\mathcal O_w)`$. For each $`j\in\mathbb N`$, let $`T_j^\rho=\rho(T_j)`$ be the [local Hecke operator](../definitions/grh_hecke_gl.md) for $`\rho`$ and $`K`$ attached to the indicator of the set of matrices $`g`$ such that $`g`$ and $`\varpi g^{-1}`$ have integral entries and $`\mathrm{ord}_w(\det g)=j`$, where $`\varpi`$ is a uniformizer and $`\mathrm{ord}_w(\varpi)=1`$.

For every $`x\in W`$ and $`P\in\mathbb C[X]`$, the underlying function of $`x`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`P`$ at $`w`$ if and only if $`\rho(k)x=x`$ for every $`k\in K`$ and there exists a sequence $`t\colon\mathbb N\to\mathbb C`$ such that

```math
P(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t(j)X^{N-j}
\qquad\text{and}\qquad
T_j^\rho x=t(j)x\quad\text{for every }j\in\mathbb N.
```

In the Hecke polynomial condition, the fixedness condition uses right translation by the maximal compact subgroup at $`w`$, and the scalar equations use the split Hecke operators on the ambient space of functions. The polynomial identity is the one displayed above.

## Proof

By [the equivalence for the representation on forms](grh_has_hecke_poly_at_iff.md), the underlying function of $`x`$ has Hecke polynomial $`P`$ at $`w`$ if and only if $`x`$ is fixed under $`\pi`$ by the subgroup $`K_w^{\mathrm{ad}}=K_0\cap G_{f,\{w\}}`$ of elements of $`G_f\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ whose components outside $`\{w,\bar w\}`$ are the identity, and there exists $`t\colon\mathbb N\to\mathbb C`$ satisfying the displayed polynomial identity and $`T_{w,j}^\pi x=t(j)x`$ for every $`j\in\mathbb N`$, where $`T_{w,j}^\pi=(\pi\circ\iota_w)(T_j)`$ is the local Hecke operator for $`\pi\circ\iota_w`$ and $`K_I=\mathrm{GL}_I(\mathcal O_w)`$.

We first identify $`K_w^{\mathrm{ad}}`$ with $`\iota_w(K_I)`$. Every element of the image of $`\iota_w`$ has component $`1`$ away from $`\{w,\bar w\}`$, so $`\iota_w(\mathrm{GL}_I(E_w))\subseteq G_{f,\{w\}}`$. Conversely, let $`h\in G_{f,\{w\}}`$. Because $`h`$ lies in the unitary group $`G_f`$ for the identity form, $`h^{-1}=h^*`$, so its component at $`\bar w`$ is $`h_{\bar w}=(\overline{h_w^{-1}})^{\mathsf T}`$, where the overline denotes entrywise application of the CM-conjugation isomorphism $`E_w\xrightarrow{\sim}E_{\bar w}`$. The element $`\iota_w(h_w)\in G_{f,\{w\}}`$ has the same component $`h_w`$ at $`w`$, hence the same component at $`\bar w`$, and both have component $`1`$ at every other finite place; thus $`h=\iota_w(h_w)`$ and $`\iota_w(\mathrm{GL}_I(E_w))=G_{f,\{w\}}`$. Moreover, an element of $`G_f`$ lies in $`K_0`$ if and only if its component at every finite place is integral with integral inverse. For $`h=\iota_w(g)`$, all components outside $`\{w,\bar w\}`$ are $`1`$, while CM conjugation carries $`\mathcal O_w`$ onto $`\mathcal O_{\bar w}`$, so $`h_{\bar w}=(\overline{g^{-1}})^{\mathsf T}`$ and $`h_{\bar w}^{-1}=(\overline{g})^{\mathsf T}`$ have entries in $`\mathcal O_{\bar w}`$ if and only if $`g`$ and $`g^{-1}`$ have entries in $`\mathcal O_w`$. Hence $`\iota_w(g)\in K_0`$ if and only if $`g\in K_I`$, which gives $`K_w^{\mathrm{ad}}=\iota_w(K_I)`$. Consequently, $`x`$ is fixed under $`\pi`$ by $`K_w^{\mathrm{ad}}`$ if and only if $`x`$ is fixed under $`\pi\circ\iota_w`$ by $`K_I`$.

Next, the relabelling isomorphism $`a\colon\mathrm{GL}_I(E_w)\xrightarrow{\sim}\mathrm{GL}_{[N]}(E_w)`$ permutes the entries of a matrix and of its inverse without changing their values and preserves determinants. It therefore maps $`K_I`$ bijectively onto $`K`$, and since $`\rho=\pi\circ\iota_w\circ a^{-1}`$, the vector $`x`$ is fixed under $`\pi\circ\iota_w`$ by $`K_I`$ if and only if it is fixed under $`\rho`$ by $`K`$.

Assume now that this common fixedness condition holds. For each $`j\in\mathbb N`$, let $`D_{I,j}\subseteq\mathrm{GL}_I(E_w)`$ and $`D_{[N],j}\subseteq\mathrm{GL}_{[N]}(E_w)`$ be the sets of matrices $`g`$ such that $`g`$ and $`\varpi g^{-1}`$ have integral entries and $`\mathrm{ord}_w(\det g)=j`$. Since $`a`$ permutes entries of $`g`$ and $`g^{-1}`$ and preserves determinants, $`g\in D_{I,j}`$ if and only if $`a(g)\in D_{[N],j}`$. Moreover, $`D_{[N],j}`$ is right $`K`$-invariant (multiplying on the right by an integral matrix with integral inverse preserves integrality of $`g`$ and $`\varpi g^{-1}`$ and preserves $`\mathrm{ord}_w(\det g)`$). Because $`a`$ is an isomorphism carrying $`K_I`$ onto $`K`$, it induces a bijection $`\bar a\colon\mathrm{GL}_I(E_w)/K_I\xrightarrow{\sim}\mathrm{GL}_{[N]}(E_w)/K`$ sending $`gK_I`$ to $`a(g)K`$. For each coset $`q\in\mathrm{GL}_I(E_w)/K_I`$, let $`\tilde q\in q`$ and $`\widetilde{\bar a(q)}\in\bar a(q)`$ be the chosen representatives in the definitions of $`(\pi\circ\iota_w)(T_j)`$ and $`T_j^\rho`$. Then $`\widetilde{\bar a(q)}=a(\tilde q)k`$ for some $`k\in K`$. By right $`K`$-invariance of $`D_{[N],j}`$, the indicator values agree: $`\mathbf 1_{D_{[N],j}}(\widetilde{\bar a(q)})=\mathbf 1_{D_{[N],j}}(a(\tilde q))=\mathbf 1_{D_{I,j}}(\tilde q)`$. Since $`x`$ is fixed by $`K`$ under $`\rho`$, the translated vectors also agree:

```math
\rho\bigl(\widetilde{\bar a(q)}\bigr)x=\rho\bigl(a(\tilde q)\bigr)\rho(k)x=\rho\bigl(a(\tilde q)\bigr)x=(\pi\circ\iota_w)(\tilde q)x.
```

Thus the defining finitary sums for $`T_{w,j}^\pi x=(\pi\circ\iota_w)(T_j)x`$ and $`T_j^\rho x`$ match term by term under the bijection $`\bar a`$, so $`T_{w,j}^\pi x=T_j^\rho x`$ for every $`j\in\mathbb N`$. Under the fixedness condition, the scalar equations $`T_{w,j}^\pi x=t(j)x`$ and $`T_j^\rho x=t(j)x`$ are therefore equivalent for the same sequence $`t\colon\mathbb N\to\mathbb C`$ and the same polynomial identity for $`P(X)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/LocalTranslates.lean#L102-L110)

```lean
/-- At a split place w, a form x has Hecke polynomial P if and only if, in the local
representation of GL_n(E_w) on forms, GL_n(O_w) fixes x, the j-th Hecke operator scales x by
t_j, and P = Σ (−1)^j q_w^{j(j−1)/2} t_j X^{n−j}. -/
lemma hasHeckePolyAt_iff_localFormRep {P} : HasHeckePolyAt x.1 w hw P ↔
  x ∈ levelSpace (localFormRep V κ hw).ρ (Kw ..) ∧
  ∃ t, P = heckePoly w.q (card n) t ∧ ∀ j, heckeGL (localFormRep V κ hw).ρ j x = t j • x := by
  rw [hasHeckePolyAt_iff, mem_sphericalAt_iff, and_congr_left', and_congr_right]
  congr! 5
  apply heckeFun_comp (reindexGL (equivFin n)).toMonoidHom _ ‹_›
  all_goals clear * -; simp_all [reindex_equiv (reindexGL (equivFin _)), indicator,
    basicDoubleCoset,
    Function.Surjective, reindex_equiv (equivFin n).symm, ↓isBiInvariant_basicDoubleCoset]
```
