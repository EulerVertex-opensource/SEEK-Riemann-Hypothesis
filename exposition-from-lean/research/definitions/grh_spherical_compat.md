---
type: definition
title: "Spherical local–global compatibility for the standard definite unitary space"
status: draft
depends_on: [grh_std_space_2, grh_attached, grh_is_good_at, grh_has_jumps_at, grh_jumps, grh_has_hecke_poly_at, grh_poly_kills_at, grh_space_forms, grh_weyl_index, grh_most_frobenii, grh_jump, grh_is_killed_by, grh_linear_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SphericalCompat"
  module: "Lib.GaloisRep.Main.AttachedDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDefs.lean"
  lines: "25-29"
  statement_hash: "d3728971f89f"
  proof_hash: "0014140444df"
uses_definitions: [grh_is_frob_2, grh_is_place_over_2]
---

## Statement

Fix a prime $`\ell`$ and a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E`$ be a CM number field equipped with an embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$ and, for each infinite place $`v`$, a chosen complex embedding $`\Phi(v)`$ inducing $`v`$. Let $`n`$ be a finite matrix index set, put $`d=|n|`$, take $`N\in\mathbb N`$ independently of $`d`$, and fix a finite place $`w`$ of $`E`$. Write $`q_v`$ for the residue-field cardinality at a finite place $`v`$ and $`\Gamma=G_E=\mathrm{Gal}(\Omega/E)`$.

Let $`I_n`$ be the [standard definite hermitian space](grh_std_space_2.md) with identity Gram matrix and standard lattice, let $`G_f`$ be its finite adelic unitary group, and let $`K_w`$ be the subgroup of the standard lattice stabilizer whose components outside $`\{w,\bar w\}`$ are the identity. A weight $`\kappa=(a,b)`$ assigns to each infinite place $`v`$ a function $`a_v\colon\mathbb N\to\mathbb N`$ of column multiplicities and a determinant exponent $`b_v\in\mathbb Z`$. The space $`\mathcal A_\kappa(I_n)`$ of [forms of weight](grh_space_forms.md) $`\kappa`$ on $`I_n`$ consists of functions $`f`$ on $`G_f`$ with values in the complex coordinate space indexed by $`I_{n,a}`$, the [set of families of chosen standard tableaux](grh_weyl_index.md), with open right stabilizer and satisfying $`f(\gamma g)=\rho_\kappa(\gamma)f(g)`$ for rational unitary $`\gamma`$ acting through its finite component on the argument. Here $`\rho_\kappa`$ is the standard weight representation obtained through the infinite components. Right $`K_w`$-invariance means $`f(gk)=f(g)`$ for all $`g\in G_f`$ and $`k\in K_w`$, that is, $`f`$ is fixed by $`K_w`$ under the right regular representation.

For any finite place $`v`$ with $`\bar v\ne v`$, $`f`$ [has Hecke polynomial](grh_has_hecke_poly_at.md) $`Q\in\mathbb C[X]`$ at $`v`$ if $`f`$ is right $`K_v`$-invariant and there is a sequence $`(t_j)_{j\in\mathbb N}`$ in $`\mathbb C`$ such that the split Hecke operator $`T_{v,j}`$ acts on $`f`$ by $`t_j`$ for every $`j\in\mathbb N`$, and

```math
Q(X)=\sum_{j=0}^{d}(-1)^j q_v^{\binom j2}t_jX^{d-j}.
```

A polynomial system is a function $`P\colon\Sigma_f\to\mathbb C[X]`$ on the set $`\Sigma_f`$ of finite places of $`E`$. The form $`f`$ is an eigenform for $`P`$ if $`f\ne0`$ and, outside a finite set of finite places $`v`$, whenever $`q_v`$ is prime one has $`\bar v\ne v`$ and $`f`$ has Hecke polynomial $`P(v)`$ at $`v`$.

A representation here is a group homomorphism $`r\colon\Gamma\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$, an element of $`\mathrm{Hom}(G_E,\mathrm{GL}_n(\overline{\mathbb Q}_\ell))`$. It is attached to $`P`$ if it is continuous, the trace pairing on the $`\overline{\mathbb Q}_\ell`$-linear span of the matrices $`r(g)`$ is nondegenerate, and for every real $`\eta>0`$ the set of Frobenius data $`(v,A,s)`$ satisfying

```math
\bigl|[X^i]\bigl(\det(XI-r(s))-\iota_\ell(P(v))\bigr)\bigr|_\ell\le\eta\qquad\text{for every }i\in\mathbb N
```

belongs to the [filter](grh_most_frobenii.md) $`\mathcal F_E`$ of most Frobenius data. The map to $`\Gamma`$ in the [attachment condition](grh_attached.md) $`\mathrm{Attached}_{\ell,\iota_\ell}`$ is the identity, so its open-map condition holds. In this filter, a set of data qualifies if every nonempty open subset of $`\Gamma`$ contains a nonempty open subset $`O`$ such that, outside a finite set of finite places $`v`$, all data $`(v,A,s)`$ of prime $`q_v`$ with $`s\in O`$ belong to that set. Such a datum has $`A`$ a valuation subring of $`\Omega`$ above $`v`$ and $`s`$ a geometric Frobenius at $`A`$. Being above $`v`$ means that for every $`x\in\mathcal O_E`$, its image has valuation strictly less than $`1`$ in $`A`$ exactly when $`x\in v`$. A geometric Frobenius is an element whose inverse is a $`q_v`$-Frobenius at $`A`$: it stabilizes $`A`$ and induces $`x\mapsto x^{q_v}`$ on its residue field. Applying $`\iota_\ell`$ to a polynomial means applying it coefficientwise.

We say that spherical local–global compatibility holds for $`I_n`$ at $`w`$ (with parameter $`N`$) if, for every $`P`$, every weight $`\kappa`$, and every $`f\in\mathcal A_\kappa(I_n)`$ that is an eigenform for $`P`$, both of the following hold.

1. There exists a representation $`r`$ attached to $`P`$.
2. For every representation $`r`$ attached to $`P`$, if $`f`$ is right $`K_w`$-invariant, then for every valuation subring $`A`$ of $`\Omega`$ above $`w`$, all three conditions hold:
   - The representation $`r`$ [is good](grh_is_good_at.md) at $`A`$: if $`\ell`$ is a unit in $`A`$, then $`r`$ is trivial on the inertia group at $`A`$. For every $`L\in\mathrm{Emb}_\ell(A)`$, the set of $`\ell`$-adic embeddings inducing $`A`$, the restriction $`r_A`$ to the decomposition group, acting on column vectors, is crystalline with respect to $`L`$.
   - The representation $`r`$ [has Hodge–Tate jumps](grh_has_jumps_at.md) $`J`$ at $`A`$, for the multiset function $`J=\mathrm{jumps}(\kappa,N)`$ of [jumps attached to the weight](grh_jumps.md). Explicitly, for a complex embedding $`\sigma`$ inducing $`v`$, let

     $`\displaystyle u_j=b_v+\sum_{j< h< N}a_v(h)+(N-1-j),\qquad 0\le j< N.`$

     The multiset $`J(\sigma)`$ has one entry for each such $`j`$, equal to $`N-1-u_j`$ if $`\sigma=\Phi(v)`$ and to $`u_j`$ otherwise. For $`N=0`$ it is empty. For every $`L=(e_L,j_L)\in\mathrm{Emb}_\ell(A)`$, every coefficient embedding $`\gamma\colon\overline{\mathbb Q}_\ell\to\mathbb C_\ell`$ in the definition of the [jump multiplicity](grh_jump.md), and every $`g\in\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ with $`\gamma(x)=g(x)`$ in $`\mathbb C_\ell`$ for all $`x`$, the multiplicity of each $`u\in\mathbb Z`$ in $`J(\iota_\ell^{-1}\circ g^{-1}\circ e_L|_E)`$ equals $`\mathrm{jump}(r_A,\gamma,u)`$. Here $`e_L|_E`$ uses the specified embedding $`E\hookrightarrow\Omega`$, and $`j_L`$ is the compatible map from the decomposition group into the local Galois group supplied by $`L`$.
   - If $`\bar w\ne w`$, then for every $`Q\in\mathbb C[X]`$ such that $`f`$ has Hecke polynomial $`Q`$ at $`w`$, and for every geometric Frobenius $`s\in\Gamma`$ at $`A`$, the polynomial $`S=\iota_\ell(Q)`$ [annihilates](grh_poly_kills_at.md) $`r`$ at $`(A,s)`$. This means that if $`\ell`$ is a unit in $`A`$ then $`S(r(s))=0`$ by matrix polynomial evaluation. It also means that for every $`L\in\mathrm{Emb}_\ell(A)`$, provided $`s`$ lies in the decomposition group at $`A`$, and for every $`k\in\mathbb N`$ such that $`j_L(s)^{-1}`$ induces $`x\mapsto x^{\ell^k}`$ on the residue field of the integers of $`\overline{\mathbb Q}_\ell`$, the polynomial $`S`$ [kills](grh_is_killed_by.md) $`\beta_{s,k}`$ on $`r_A`$. This requires $`r_A`$ to be potentially crystalline and $`S`$ to annihilate the [linear Frobenius](grh_linear_frob.md) $`\beta_{s,k}`$ for $`(r_A,s,k)`$ on $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}\overline{\mathbb Q}_\ell^{\,n}`$, with coefficients acting through the representation factor.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDefs.lean#L25-L29)

```lean
/-- Every eigenform f on the standard space has an attached r; if K_w fixes f, every attached r is
unramified or crystalline at w, with the jumps of κ in rank N, and ιQ kills geometric Frobenius when
f has Hecke polynomial Q at w. -/
def SphericalCompat N w := ∀ ⦃P κ f⦄, f ∈ (stdSpace ..).forms κ → IsEigenform f P →
  (∃ r : GalRep ℓ E n, Attached P r) ∧ ∀ ⦃r : GalRep ℓ E n⦄, Attached P r → f ∈ levelSpace
  (rightRegular ℂ ..) (maxCompactAt n w) 1 → ∀ A, IsPlaceOver A w → IsGoodAt r A ∧
  HasJumpsAt r A (jumps κ N) ∧ ∀ hw Q,
  HasHeckePolyAt f w hw Q → ∀ s, IsFrob A w.q s⁻¹ → PolyKillsAt r A s (Q.map ιℓ.toRingHom)
```
