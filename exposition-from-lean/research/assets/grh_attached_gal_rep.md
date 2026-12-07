---
type: lemma
title: "Galois representation attached to a nonzero isotypic space"
status: draft
source:
  kind: note
depends_on: [lib_galois_rep_conjugate_self_dual_gln, grh_isotypic_is_eigenform, grh_spherical_compat_std, grh_charpoly_eq_mul_of_trace_pow_add, grh_exists_length_sha_odd_le, grh_is_finite_type_at_char, grh_is_good_at_iff]
uses_definitions: [grh_space_is_std, grh_weil_data, grh_attached, grh_hecke_poly_at, grh_isotypic_gal_rep, grh_space_2, grh_space_forms, grh_isotypic_2, grh_hecke_eigenvalues, grh_std_space_2, grh_fin_place, grh_stably_unram, grh_is_eigenform, grh_is_tame_for]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Isotypic.attached_galRep"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "115-117"
  statement_hash: "8056ec40a494"
  proof_hash: "970df4d0c974"
---

## Statement

Let $`\ell`$ be a prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`V`$ be a definite hermitian space with a chosen adelic point for $`(E,n)`$ with all signs $`+1`$, and let $`\kappa`$ be a weight. The weight consists of a map from the infinite places to $`\mathbb N^{\mathbb N}`$ and a map from the infinite places to $`\mathbb Z`$. Let $`f`$ belong to the complex space of algebraic modular forms $`\mathcal A_\kappa(V)`$, and let $`x`$ be an isotypic subspace of that space.

Here isotypic means that there is a system $`t=(t_{w,j})`$, indexed by finite places $`w`$ of $`E`$ and $`j\in\mathbb N`$, such that a form belongs to $`x`$ if and only if, at all but finitely many finite places, it satisfies the following condition. If $`w\ne\bar w`$, it is fixed by the local maximal compact subgroup and each split Hecke operator $`T_{w,j}`$ acts on it by $`t_{w,j}`$. At $`w=\bar w`$ the condition is vacuous. Use the chosen system of Hecke eigenvalues of $`x`$, so $`t_{w,j}=t_{x,w}(j)`$ for every finite place $`w`$ and every $`j\in\mathbb N`$. With $`N=|n|`$ and $`q_w`$ the residue-field cardinality at $`w`$, set

```math
P_w(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom j2}t_{w,j}X^{N-j}.
```

Give $`\Omega=\overline{\mathbb Q}`$ an $`E`$-algebra structure, equivalently fix an embedding $`E\hookrightarrow\Omega`$. Assume that $`n`$ is nonempty, that $`V`$ is standard (all signs are $`+1`$ and its adelic point is the identity), and that $`E`$ is equipped with a Weil datum $`\mathcal W_E`$. If $`f\in x`$ and $`f\ne0`$, the homomorphism

```math
\rho_x\colon\mathrm{Gal}(\Omega/E)\longrightarrow\mathrm{GL}_n(\overline{\mathbb Q}_\ell)
```

is attached to $`(P_w)_w`$. By definition, $`\rho_x`$ is the selected homomorphism satisfying the attachment predicate when one exists, and is arbitrary otherwise.

In this statement, attachment means that $`\rho_x`$ is continuous, the identity map of $`G=\mathrm{Gal}(\Omega/E)`$ is open, and the trace pairing is nondegenerate in the following sense. If a matrix $`B`$ is in the $`\overline{\mathbb Q}_\ell`$-linear span of $`\{\rho_x(g):g\in G\}`$ and $`\mathrm{tr}(B\rho_x(g))=0`$ for every $`g\in G`$, then $`B=0`$. It also means that for every real $`\eta>0`$ and every nonempty open subset $`U\subseteq G`$, there is a nonempty open subset $`O\subseteq U`$ such that, for all but finitely many finite places $`w`$ of prime norm, for every valuation subring $`A`$ of $`\Omega`$ lying above $`w`$, every geometric Frobenius lift $`s\in O`$ at $`A`$, and every $`i\in\mathbb N`$,

```math
\left\|[X^i]\left(\det(XI-\rho_x(s))-\iota_{\ell,*}P_w(X)\right)\right\|_\ell\leq\eta.
```

Here $`\iota_{\ell,*}`$ applies $`\iota_\ell`$ to the coefficients. A geometric Frobenius lift has inverse stabilizing $`A`$ and inducing the $`q_w`$-power map on its residue field.

## Proof

Write $`F`$ for the underlying function of $`f`$. The Weil datum $`\mathcal W_E`$ supplies a primitive $`5040`$th root of unity in $`E`$ by [Definition A.85](../definitions/grh_weil_data.md), so $`E`$ is stably unramified by [Definition A.111](../definitions/grh_stably_unram.md). Since $`f\in x`$ and $`f\ne0`$, [Lemma A.190](grh_isotypic_is_eigenform.md) gives $`F\ne0`$ and shows that, outside a finite set, every finite place $`w`$ of prime norm is split and $`F`$ has Hecke polynomial $`P_w`$ there. This includes both the local fixed-vector condition and the Hecke eigenvalue equations. The polynomial in the lemma uses the same chosen sequence $`t_{x,w}`$ and the same defining sum as $`P_w`$.

With the identity adelic point and all signs $`+1`$, the Gram equation in [Definition A.120](../definitions/grh_space_2.md) gives $`J_{\mathbb A_E}=I_n`$ for the adelic image of the Gram matrix $`J`$. The diagonal embedding $`\iota_{\mathbb A_E/E}\colon E\to\mathbb A_E`$ is an injective unital ring map (see *Diagonal embedding $`\iota_{\mathbb A_E/E}`$ of a number field $`E`$ into its adele ring $`\mathbb A_E`$, using chosen complex embeddings at infinite places*), so $`J=I_n`$. By [Definition A.121](../definitions/grh_std_space_2.md), $`I_{\bullet}(E,n)`$ has the same signs, Gram matrix and adelic point as $`V`$. The matrix and the point determine the pointed space for these fixed data by [Definition A.120](../definitions/grh_space_2.md), so $`V=I_{\bullet}(E,n)`$.

Transport the membership of $`F`$ in $`\mathcal A_\kappa(V)`$ along this equality. By the description of *Algebraic modular forms of weight $`\kappa`$ on a definite unitary space*, both form spaces use the same ambient function space, so the transported form has underlying function $`F`$. The eigenform condition in [Definition A.289](../definitions/grh_is_eigenform.md) is a predicate on $`F`$ and $`(P_w)_w`$, so it still holds.

The number-field structure and the given embedding $`E\hookrightarrow\Omega`$ make $`E`$ an embedded number field in the sense of *Number field with a chosen embedding into a fixed algebraic closure of the rationals*. Choose any finite place $`w_0`$ of $`E`$, for instance the place corresponding to a maximal ideal containing $`2\mathcal O_E`$ by [Definition A.97](../definitions/grh_fin_place.md). Such an ideal exists since $`1/2`$ is a rational number outside the ring of algebraic integers, and the ideal is nonzero since it contains $`2`$.

Put $`K=\overline{\mathbb Q}_\ell`$ and $`G=\mathrm{Gal}(\Omega/E)`$. Apply the theorem *Spherical local–global compatibility for Galois representations of definite unitary groups in every positive rank* at $`w_0`$ in positive rank $`N`$ to $`F`$ on the standard space and the eigenform property just established. The existence assertion applies at any $`w_0`$ without a local condition there. It gives a continuous homomorphism $`r\colon G\to\mathrm{GL}_n(K)`$ with nondegenerate trace pairing on $`S=\mathrm{span}_K r(G)`$ and the stated Frobenius coefficient bounds for $`(P_w)_w`$.

To check the trace condition in [Definition A.191](../definitions/grh_isotypic_gal_rep.md), take $`B\in S`$ with $`\mathrm{tr}(Br(g))=0`$ for all $`g\in G`$. For any $`C\in S`$, write $`C=\sum_{k=1}^m c_k r(g_k)`$ with $`c_k\in K`$ and $`g_k\in G`$. Then

```math
\mathrm{tr}(BC)=\sum_{k=1}^m c_k\mathrm{tr}(Br(g_k))=0.
```

Nondegeneracy on $`S`$ now gives $`B=0`$.

The comparison map $`j=\mathrm{id}_G`$ is open. Fix $`\eta>0`$ and a nonempty open $`U\subseteq G`$, and take the nonempty open $`O\subseteq U`$ and the finite exceptional set of places supplied by compatibility. For each Frobenius datum $`(w,A,s)`$ with $`w`$ outside that set and $`s\in O`$, the condition $`j(g)=s`$ forces $`g=s`$. Hence for every $`i\in\mathbb N`$ the compatibility bound gives

```math
\left\|[X^i]\left(\det(XI_n-r(g))-\iota_{\ell,*}P_w(X)\right)\right\|_\ell\le\eta .
```

In both predicates the datum has $`q_w`$ prime, $`A`$ lying over $`w`$, and $`s^{-1}`$ stabilizing $`A`$ and acting by the $`q_w`$-power map on its residue field. This proves the Frobenius condition with the same $`O`$ and exceptional set. Together with continuity and the trace calculation, this shows that $`r`$ satisfies the selection predicate in [Definition A.191](../definitions/grh_isotypic_gal_rep.md).

By that definition, Hilbert epsilon selects a homomorphism $`\rho_x`$ satisfying this predicate because $`r`$ witnesses its existence. Unfolding the predicate for $`\rho_x`$ with $`j=\mathrm{id}_G`$ gives continuity, openness of the identity map, the stated trace test, and the asserted coefficient bound evaluated at $`s`$ itself.

*Results from the literature on which this result depends:* Galois representations attached to regular algebraic conjugate self-dual cuspidal representations [Chenevier and Harris, *Construction of automorphic Galois representations, II*, cf. Theorem 3.2.3, §3.2, pp. 66–67, and the Theorem of the Introduction, pp. 53–54] (Note: Misprint in Chenevier–Harris, *Construction of automorphic Galois representations II*, Cambridge J. Math. 1 (2013), p. 58, highest weight of $`W_\sigma`$ (found 2026-12-01): the text prints “a pair of non-increasing $`n`$-tuples of non-negative integers”; it should read “… of integers”.).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L115-L117)

```lean
lemma Isotypic.attached_galRep [Algebra E Ω] [Nonempty n] [V.IsStd] [WeilData E] (h : f ∈ x.1) (h0 :
  f ≠ 0) : Attached x.heckePolyAt x.galRep :=
  epsilon_spec (sphericalCompat_std ofNonempty (‹V.IsStd›.eq_stdSpace ▸ f.2) (isEigenform h h0)).1
```
