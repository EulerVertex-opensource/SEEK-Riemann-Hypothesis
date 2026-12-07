---
type: lemma
title: "Archimedean action of the adelic Weil representation on integrated vectors"
status: draft
source:
  kind: note
depends_on: [grh_det_snd, grh_omega_integrated]
uses_definitions: [grh_has_weight, grh_pair_weil, grh_integrated, grh_real_pair_weil, grh_weil_data, grh_space_2, grh_space_hom, grh_pair_fock, grh_space_omega, grh_to_unitary, grh_real_weil]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_integrated"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "97-99"
  statement_hash: "bd22b771dde2"
  proof_hash: "b945cb823978"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place, and write $`V_E^\infty`$ for its set of infinite places. Let $`N,N'`$ be finite index sets, let $`s\colon N\to\mathbb Z^\times`$ and $`s'\colon N'\to\mathbb Z^\times`$ be sign vectors, and let $`\gamma,\gamma'\colon V_E^\infty\to\mathbb Z`$. Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of types $`(N,s)`$ and $`(N',s')`$, respectively. Thus each frame carries the space's Gram matrix to the diagonal sign matrix at every infinite place and to the identity matrix at the finite places.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the diagonal norm-one elements of $`E`$. Let $`\psi,\psi'`$ be families of complex multiplicative characters of the residue fields, one character per finite place. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame residue characters $`\psi`$ and that $`b`$ has weight $`\gamma'`$ with tame residue characters $`\psi'`$. These conditions require each tame family to be trivial at all but finitely many places and give the character on every norm-one adele with integral finite component by the product of its archimedean powers and the finite-support product of its tame values on the reductions of the finite component.

Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md). Let $`\mathcal F_{s,s'}`$ be the $`L^1`$ Fock vacuum model, the [Fock space of the pair](../definitions/grh_pair_fock.md), on $`\mathbb C^{V_E^\infty\times(N'\times N)}`$, with sign $`\varepsilon(w,(i,j))=s'(i)s(j)`$ on coordinate $`(w,(i,j))`$. Let $`\mathcal S(V)`$ be the adelic vacuum model of $`V`$, and write $`I_V(v)f`$ for the [integrated Heisenberg action](../definitions/grh_integrated.md) along the archimedean Fock coordinates. Write $`\omega_{a,b}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$ and $`\omega^\infty_{\gamma,\gamma'}`$ for the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md).

For every $`x\in\prod_{w\in V_E^\infty}U(\mathrm{diag}s)`$, every $`y\in\prod_{w\in V_E^\infty}U(\mathrm{diag}s')`$, every $`v\in\mathcal F_{s,s'}`$, and every $`f\in\mathcal S(V)`$, one has

```math
\omega_{a,b}\bigl((x,1),(y,1)\bigr) I_V(v)f
=I_V\bigl(\omega^\infty_{\gamma,\gamma'}(x,y)v\bigr)f.
```

Here each $`1`$ is the identity of the corresponding finite adelic unitary group.

## Proof

Set $`g=(x,1)`$, $`h=(y,1)`$, and $`k=\rho_{\mathrm{Hom}}(g,h)`$, where $`\rho_{\mathrm{Hom}}`$ is the action on the Hom space. By the definition of $`\omega_{a,b}`$, the left-hand side is

```math
a(\det h)\,b(\det g)^{-1}\,\omega_V(k)I_V(v)f,
```

where $`\omega_V`$ denotes the [adelic Weil representation](../definitions/grh_space_omega.md) of $`V`$ and the character values are viewed in $`\mathbb C`$. By the [finite component of the adelic unitary determinant](grh_det_snd.md), the finite component of each determinant is the determinant of an identity matrix, hence is the integral finite adele $`1`$. The infinite components are $`\det x_w`$ for $`g`$ and $`\det y_w`$ for $`h`$. Apply the weight conditions to the two determinants. Each reduction map $`\mathrm{red}_w`$ sends $`1`$ to $`1`$, and every residue character takes the value $`1`$ there, so both tame products are $`1`$. Since all $`x_w`$ and $`y_w`$ are invertible matrices, their determinants are nonzero. Inverting the product for $`b`$ and combining the two products therefore gives

```math
 a(\det h)\,b(\det g)^{-1}
 =\prod_{w\in V_E^\infty}(\det y_w)^{\gamma(w)}(\det x_w)^{-\gamma'(w)}.
```

Denote this scalar by $`c`$. To identify $`k`$, use the [identification](../definitions/grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$ to view $`g`$ and $`h`$ as matrices over the adeles. Its inverse recovers their infinite and finite components by projection. In these matrix coordinates, $`\rho_{\mathrm{Hom}}`$ uses the Kronecker product homomorphism, which sends a pair of matrices $`(A,B)`$ to $`B\otimes(A^{-1})^{\mathsf T}`$. Projection to each infinite place or to the finite adeles commutes with the Kronecker product, transpose, and inversion because it is induced by a ring homomorphism. Thus the finite component of $`k`$ is the identity, and its matrix at $`w`$ is $`y_w\otimes(x_w^{-1})^{\mathsf T}`$. The latter is also the $`w`$-component used by the Kronecker pair homomorphism $`\rho^{\mathbb C}_{\mathrm{Hom}}`$ in the archimedean pair homomorphism $`\rho_{\mathrm{Hom},\infty}`$. Consequently, if $`k_\infty`$ is the infinite component of $`k`$, then its block-diagonal sum satisfies $`\bigoplus_{w}(k_\infty)_w=\rho_{\mathrm{Hom},\infty}(x,y)`$, since both are the block diagonal matrix with those same blocks. Call this matrix $`B`$.

Now the [equivariance of the integrated Fock action under the adelic Weil representation](grh_omega_integrated.md) gives

```math
\omega_V(k)I_V(v)f=I_V\bigl(\omega^\infty_\varepsilon(B)v\bigr)\bigl(\omega_V(1,1)f\bigr),
```

where $`\omega^\infty_\varepsilon`$ is the [Fock-model Weil representation](../definitions/grh_real_weil.md). The monoid homomorphism $`\omega_V`$ sends $`(1,1)`$ to the identity operator. By complex linearity of $`I_V`$ in its Fock argument, multiplying this equality by $`c`$ yields $`I_V(c\,\omega^\infty_\varepsilon(B)v)f`$ on the right. The definition of $`\omega^\infty_{\gamma,\gamma'}`$ identifies $`c\,\omega^\infty_\varepsilon(B)v`$ with $`\omega^\infty_{\gamma,\gamma'}(x,y)v`$, proving the identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L97-L99)

```lean
/-- If a has weight γ and b has weight γ' (with tame parts ψ, ψ'), then for real points x, y,
ω_{a,b}(x,y)(v⊗f) = (Ω(x,y)v)⊗f, where Ω is the real Weil representation of the pair for the
weights γ, γ'. -/
lemma pairWeil_integrated [HasWeight a γ ψ] [HasWeight b γ' ψ'] x y v f :
  pairWeil S T a b ((x, 1), y, 1) (integrated _ v f) =
  integrated _ (realPairWeil γ γ' (x, y) v) f := by simp [← Submonoid.one_def]
```
