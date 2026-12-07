---
type: lemma
title: "A crystalline duality bound for the relative length of relation-obeying cocycles"
status: draft
source:
  kind: note
depends_on: [grh_comp_mem_obeying, grh_exists_graph_subrepresentation, grh_gap_rel_index_dvd_of_orthogonal, grh_in_class_is_pot_crys, grh_in_class_dual, grh_in_class_of_jointly_injective]
uses_definitions: [lib_amax_bmax, grh_the_prime, grh_over_gp, grh_in_class, grh_obeying_cocycles, grh_obeying, grh_relations_on, grh_crys_cocycles, grh_cup_orthogonal, grh_is_killed_by, grh_hodge_tate_maps, grh_linear_frob, grh_zmod_pow_to_units, grh_lift_pairing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "relLength_obeyingCocycles_le"
  module: "New.Selmer.RowBalanced"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RowBalanced.lean"
  lines: "73-115"
  statement_hash: "9055e45596b2"
  proof_hash: "c505223b8df1"
---

## Statement

Let $`\ell`$ be a prime, and let $`R`$ be a commutative discrete valuation ring of characteristic zero with a specified $`\mathbb Z_\ell`$-algebra structure. Assume that $`R`$ is finite and free over $`\mathbb Z_\ell`$ and that its quotients by nonzero ideals are finite. Let $`X,n,d`$ be finite index sets, $`\Gamma`$ a topological group, and $`G`$ a group. Let $`j:\Gamma\to G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ be a group homomorphism with open image, and assume that $`j`$ is a topological open embedding. Let $`\eta:\Gamma\to G`$ be a group homomorphism. Fix identity- and multiplication-preserving maps $`u_x:G\to\mathrm{Mat}_{n\times n}(R)`$ for $`x\in X`$ and $`\rho:G\to\mathrm{Mat}_{d\times d}(R)`$, with matrices acting on column vectors.

Let $`F`$ be a filter on $`\Gamma`$, let $`K(s,Q)`$ be a predicate on $`\Gamma\times R[T]`$, and let $`U`$ assign a finite subset of $`\mathbb Z`$ to each $`\mathbb Z_\ell`$-algebra homomorphism $`\sigma:R\to\mathbb C_\ell`$. Write $`\mathcal C`$ for the predicate, on finite free $`R`$-lattices with $`R`$-linear $`\Gamma`$-action, of [lying in the class](../definitions/grh_in_class.md) $`(F,K,U)`$. A lattice $`Y`$ satisfies this predicate when the periods in $`B\otimes_{\mathbb Z_\ell}Y`$ fixed eventually along $`\mathcal N_\Gamma\vee F`$ span that tensor product over $`B`$, where $`\mathcal N_\Gamma`$ is the pullback along $`j`$ of the neighborhood filter at the identity in $`G_\ell`$, every integer with nonzero Hodge–Tate jump multiplicity at $`\sigma`$ belongs to $`U(\sigma)`$, and $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`Y`$ whenever $`K(s,Q)`$ holds and $`j(s)`$ is in inertia. Here $`B`$ is [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$. The jump multiplicity at weight $`u\in\mathbb Z`$ is the dimension over $`\overline{\mathbb Q}_\ell`$ of the space $`\mathrm{HT}_u(Y,\sigma)`$ of [Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md), valued at zero for infinite dimension. The killing condition requires potential crystallinity and the vanishing of $`Q`$ on the [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,0}`$ on $`B\otimes_{\mathbb Z_\ell}Y`$, with coefficients acting through $`Y`$.

For a lattice $`T`$ write $`Z_f(T)`$ for the submodule of functions $`a:\Gamma\to T`$ for which there is a period $`v\in B\otimes_{\mathbb Z_\ell}T`$ satisfying $`1\otimes a(g)=gv-v`$ for every $`g\in\Gamma`$. The action on the tensor product uses $`j`$ on $`B`$ and the given action on $`T`$. Write $`T^\vee(1)=\mathrm{Hom}_R(T,R(1))`$, where $`\Gamma`$ acts on $`R(1)`$ through the cyclotomic character pulled back along $`j`$.

Assume that for every $`x\in X`$ the lattice $`R^n`$ with action $`u_x\circ\eta`$ belongs to $`\mathcal C`$. For any $`m\in\mathbb N`$, let $`L=R^d`$ with action $`\rho\circ\eta`$ and put $`V=(R/\ell^mR)^d`$. Assume that $`L`$ belongs to $`\mathcal C`$. Let $`S_G`$ be the submodule of functions $`c:G\to V`$ satisfying the cocycle identity $`c(gh)=c(g)+\rho(g)c(h)`$ and the following condition. For every finitely supported $`\theta:G\to R`$ such that $`\sum_{g\in G}\theta(g)(u_x(g)-I)=0`$ for every $`x\in X`$, one has $`\sum_{g\in G}\theta(g)c(g)=0`$. There is no continuity condition on these functions. Let $`E\subseteq (\Gamma\to V)`$ consist of the functions $`v`$ such that $`\sum_{g\in\Gamma} A(g)v(g)=0`$ for every finitely supported $`A:\Gamma\to\mathrm{Mat}_{d\times d}(R)`$ satisfying $`\sum_{g\in\Gamma}A(g)z(g)=0`$ for every $`z\in Z_f(L)`$.

For a lattice $`T`$, write $`T^{\perp_{\mathcal C}}`$ for the [cup-orthogonal submodule](../definitions/grh_cup_orthogonal.md) of functions $`b:\Gamma\to T`$ defined by the following test. For every $`Y`$ in $`\mathcal C`$ and every pairing datum consisting of an exponent $`r\in\mathbb N`$, an $`R`$-linear form $`\psi:Y\otimes_R T\to R(1)`$, a $`\mathbb Z_\ell`$-linear map $`f:R\to\mathbb Z_\ell`$, and $`w\in Z_f((Y\otimes_R T)^\vee(1))`$ with $`\ell^r w(g)=g\psi-\psi`$ for every $`g`$, require that for every $`a\in Z_f(Y)`$ the map

```math
(g,h)\longmapsto \iota_r\!\left(f\bigl(\psi(a(g)\otimes g b(h))\bigr)\bmod\ell^r\right)
```

be a continuous-cochain $`2`$-coboundary. Here $`\iota_r(a)=\zeta_{\ell^r}^{a}`$ is the [chosen embedding](../definitions/grh_zmod_pow_to_units.md) of $`\mathbb Z_\ell/\ell^r\mathbb Z_\ell`$ into the discrete group $`\overline{\mathbb Q}_\ell^{\times}`$, written additively and acted on through $`j`$. In this notation a $`2`$-coboundary has the form $`g e(h)-e(gh)+e(g)`$ for a continuous $`e:\Gamma\to\overline{\mathbb Q}_\ell^{\times}`$.

Let $`\eta^*c=c\circ\eta`$. For submodules $`S,T`$ in a common $`R`$-module, the relative length $`\mathrm{length}_R(S/(S\cap T))`$ takes values in $`\mathbb N\cup\{\infty\}`$. Then

```math
\mathrm{length}_R\bigl(S_G/(S_G\cap(\eta^*)^{-1}E)\bigr)
\leq \mathrm{length}_R\bigl(Z_f(L^\vee(1))/(Z_f(L^\vee(1))\cap(L^\vee(1))^{\perp_{\mathcal C}})\bigr).
```

## Proof

Set $`L'=L^\vee(1)`$ and $`H=(L')^{\perp_{\mathcal C}}`$. Give $`V`$ the discrete topology and let $`\tau:L\to V`$ be coordinatewise reduction. This map is surjective with kernel $`\ell^m L`$, since an element of $`L`$ reduces to zero exactly when each coordinate is a multiple of $`\ell^m`$. Reduction commutes with the finite matrix sums defining the action, so $`\tau`$ is $`\Gamma`$-equivariant. The module $`V`$ is finite because $`\ell^m`$ is nonzero in $`R`$ and $`d`$ is finite, and it is killed by $`\ell^m`$.

Put $`S=\eta^*S_G`$ and $`A=\tau_*Z_f(L)`$, where $`\tau_*`$ denotes pointwise reduction. Every relation on $`Z_f(L)`$ still vanishes on its reduction, since reduction commutes with the finitely supported matrix sum. This is [the preservation of relations under reduction modulo a principal ideal](grh_comp_mem_obeying.md) and gives $`A\subseteq E`$. Pullback of submodules under $`\eta^*`$ identifies the quotient $`S_G/(S_G\cap(\eta^*)^{-1}E)`$ with $`S/(S\cap E)`$ by the behaviour of relative length under inverse and direct image. Since $`S\cap A\subseteq S\cap E`$, the monotonicity of relative length then gives

```math
\mathrm{length}_R\bigl(S_G/(S_G\cap(\eta^*)^{-1}E)\bigr)\leq \mathrm{length}_R\bigl(S/(S\cap A)\bigr).
```

The class hypothesis on $`L`$ gives potential crystallinity by [the potential crystallinity of a lattice in the class](grh_in_class_is_pot_crys.md). [Class membership under Tate duality](grh_in_class_dual.md) puts $`L'`$ in the class with polynomial predicates $`K(s^{-1},Q)`$ and jump sets $`\{-u-1:u\in U(\sigma)\}`$, with the same filter $`F`$. In particular, $`L'`$ is potentially crystalline. By the existence of a linear form inducing a bijection of lattice duals there is a $`\mathbb Z_\ell`$-linear functional $`f:R\to\mathbb Z_\ell`$ for which

```math
b:L'\xrightarrow{\sim}\mathrm{Hom}_{\mathbb Z_\ell}(L,\mathbb Z_\ell),\qquad b(\lambda)(v)=f(\lambda(v))
```

is a $`\mathbb Z_\ell`$-linear isomorphism. Evaluation uses the underlying $`R`$-module of $`R(1)`$. The twisted dual action gives $`b(g\lambda)(gv)=\chi(g)b(\lambda)(v)`$, since $`\chi(g)\in\mathbb Z_\ell^\times`$ and $`f`$ is $`\mathbb Z_\ell`$-linear.

The action on the discrete module $`V`$ is continuous. For each $`x\in L`$, since coboundaries belong to the crystalline cocycle submodule, $`g\mapsto gx-x`$ lies in $`Z_f(L)`$. By the continuity of crystalline cocycles after composition with an additive map killed by a power of $`\ell`$, its composite with $`\tau`$ is continuous, using the open embedding $`j`$, potential crystallinity of $`L`$, and $`\ell^m V=0`$. Thus the orbit map of $`\tau x`$ is continuous, since it is the sum of this reduced coboundary and the constant $`\tau x`$. Surjectivity of $`\tau`$ gives continuous orbit maps for every point of $`V`$. Since $`V`$ is discrete, continuity on each slice $`\Gamma\times\{v\}`$ gives continuity on $`\Gamma\times V`$.

We next show that each $`s\in A\cup S`$ can be written as $`s=t\circ a`$ with $`Y\in\mathcal C`$, a $`\Gamma`$-equivariant $`R`$-linear map $`t:Y\to V`$, and $`a\in Z_f(Y)`$. For $`s\in A`$, take $`Y=L`$, take $`t=\tau`$, and choose $`a`$ from the definition of $`A`$. For $`s\in S`$, write $`s=c\circ\eta`$ with $`c\in S_G`$. Put $`\alpha=(\ell:R)^m`$ and $`M=\prod_{x\in X}\mathrm{Mat}_{n\times n}(R)`$. [The Artin–Rees graph subrepresentation for a cocycle](grh_exists_graph_subrepresentation.md) applies since a discrete valuation ring is Noetherian and $`X`$ is finite. It gives an exponent $`k\in\mathbb N`$ and a $`G`$-subrepresentation $`Y\subseteq M\times V`$ on which the first projection is injective. The action on $`M`$ is left multiplication by $`u_x`$ in the $`x`$-component and the action on $`V`$ is through $`\rho`$. The result gives

```math
\bigl((u_x(g)-I)_{x\in X}+\alpha^k v,\ c(g)\bigr)\in Y
\qquad(g\in G,\ v\in M).
```

Via the first projection, $`Y`$ is isomorphic to a submodule of a finite free module over the discrete valuation ring $`R`$, hence is finite free. Restrict its action along $`\eta`$. Each column of each matrix in the first projection gives an equivariant map to the lattice with action $`u_x\circ\eta`$. These maps are jointly injective, since their joint kernel has zero first projection. The index set of maps is $`X\times n`$, so [the closure of the lattice class under finite jointly injective families](grh_in_class_of_jointly_injective.md) and the hypotheses on the $`u_x`$ put $`Y`$ in $`\mathcal C`$.

Take $`t`$ to be the second projection on $`Y`$, and take $`a(g)=((u_x(\eta(g))-I)_x,c(\eta(g)))`$. The graph inclusion with $`v=0`$ ensures that $`a`$ takes values in $`Y`$. Since the cocycle identity gives $`c(1)=0`$, the graph inclusion at $`1`$ with $`v=(I)_x`$ gives $`y_0=((\alpha^k I)_x,0)\in Y`$. The first projections of $`g y_0-y_0`$ and $`\alpha^k a(g)`$ agree, so injectivity of that projection gives their equality in $`Y`$. The scalar $`\alpha^k`$ is the image of the nonzero scalar $`\ell^{mk}\in\mathbb Z_\ell`$. Since coboundaries belong to the crystalline cocycle submodule, and by the saturation of the crystalline cocycle submodule over $`\mathbb Z_\ell`$, $`a`$ belongs to $`Z_f(Y)`$. The definition of $`t`$ gives $`t\circ a=s`$.

For either representation $`s=t\circ a`$, the identity for $`a(gh)`$ from the cocycle identity for crystalline cocycles passes through the equivariant map $`t`$. Continuity of $`s`$ follows from the continuity of crystalline cocycles after composition, applied to the additive map $`t`$, whose image is killed by $`\ell^m`$. Here $`Y`$ is potentially crystalline by its class membership and is finite free over $`\mathbb Z_\ell`$ because it is finite free over $`R`$. Thus $`A\cup S`$ consists of continuous $`1`$-cocycles in $`V`$.

Fix $`s\in A\cup S`$ with such a factorization. Freeness of $`Y`$ and surjectivity of $`\tau`$ give an $`R`$-linear lift $`p:Y\to L`$ of $`t`$ by the lifting property of projective modules. The function $`p\circ a`$ lifts $`s`$. Define the integral form $`\psi:Y\otimes_R L'\to R(1)`$ by $`\psi(y\otimes\lambda)=\lambda(p(y))`$. For $`g\in\Gamma`$, the image of the linear map $`D_g:y\mapsto g p(g^{-1}y)-p(y)`$ lies in $`\ker\tau=\ell^m L`$, because $`\tau p=t`$ is equivariant. Multiplication by $`\ell^m`$ on the free $`R`$-module $`L`$ is injective. Its inverse on its image gives a unique $`R`$-linear map $`D'_g:Y\to L`$ with $`\ell^m D'_g=D_g`$. The action on the dual and the twist imply

```math
(g\psi-\psi)(y\otimes\lambda)=\lambda(D_g y)=\ell^m\lambda(D'_g y).
```

Let $`w(g)`$ be the form defined by $`w(g)(y\otimes\lambda)=\lambda(D'_g y)`$. In the twisted dual of $`Y\otimes_R L'`$, the function $`g\mapsto\ell^m w(g)`$ is the coboundary of $`\psi`$ and belongs to its crystalline cocycle submodule since coboundaries do. The saturation of the crystalline cocycle submodule gives $`w\in Z_f((Y\otimes_R L')^\vee(1))`$. Therefore $`(m,\psi,f,w)`$ is a [pairing](../definitions/grh_lift_pairing.md) for $`Y`$ and $`L'`$.

For every $`c'\in H`$, apply the defining cup-orthogonality test with this pairing and $`a`$. It says that the following function is a $`2`$-coboundary in the discrete units representation:

```math
(g,h)\longmapsto \iota_m\!\left(b(g c'(h))\bigl((p\circ a)(g)\bigr)\bmod\ell^m\right).
```

Indeed, before reduction the pairing in the orthogonality test evaluates to $`f((g c'(h))(p(a(g))))`$. This supplies the cup condition for the single lift $`p\circ a`$ against every $`c'\in H`$, as required by [the relative index divisibility for orthogonal cocycles of potentially crystalline lattices](grh_gap_rel_index_dvd_of_orthogonal.md).

Apply that theorem with $`L,L'`$, the perfect pairing $`b`$, the reduction $`\tau`$, and the additive subgroups underlying $`S`$ and $`H`$. Its cocycle condition on $`A\cup S`$ and its cup condition have both been verified. It gives divisibility of the relative index $`[S:S\cap A]`$ into $`[Z_f(L'):Z_f(L')\cap H]`$, using the natural-valued index, with the convention that it is zero for an infinite quotient. The divisibility case of the comparison of module lengths by cardinality or divisibility bounds the $`R`$-module length of $`S/(S\cap A)`$ by that of $`Z_f(L')/(Z_f(L')\cap H)`$. Combining this with the first length comparison proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RowBalanced.lean#L73-L115)

```lean
/-- Let j be an open embedding and the lattices u_x∘η, L = ρ∘η lie in `Lift.InClass` F K U. The
cocycles `obeyingCocycles` mod ℓ^m, modulo those obeying along η the relations of Z_f(L), are
no longer than Z_f(L^∨(1)) modulo `Lift.cupOrthogonal` of this class. -/
lemma relLength_obeyingCocycles_le {ℓ} [ThePrime ℓ] {X n R Γ G d : Type} [Fintype X] [Fintype n]
  [CommRing R] [PadicIntegerRing R ℓ] [Group Γ] [TopologicalSpace Γ] [IsTopologicalGroup Γ]
  [Group G] [Fintype d] [𝒥 : OverGp Γ ℓ] (hj : Topology.IsOpenEmbedding 𝒥.toGp) {η : Γ →* _} {u :
  X → G →* Matrix n n R} {ρ : G →* Matrix d d R} {F K U} (hZ : ∀ x, InClass F K U (matrixLattice ((u
  x).comp η))) m : let L := matrixLattice (ρ.comp η); InClass F K U L → relLength (obeyingCocycles u
    ρ (ℓ ^ m)) ((obeying (relationsOn (crysCocycles L.ρ)) _).comap (.funLeft R _ η)) ≤
    relLength (crysCocycles L.tateDual.ρ) (cupOrthogonal (InClass F K U) _) := by
  intro L H
  let τ := (mkQ (R ∙ (ℓ : R) ^ m)).compLeft d
  obtain ⟨⟨f, b⟩, o : Function.Surjective τ, ⟨⟩⟩ := exists_perfect_pairing (L := L),
    mk_surjective.comp_left, PSigma.mk _ (discreteTopology_bot (QuotSpan (ℓ ^ m : R)))
  have hτ : τ.toAddMonoidHom.ker = pPowMultiples L m := by ext; simp [τ, L, Algebra.smul_def,
              funext_iff, eq_zero_iff_mem, mem_span_singleton, Classical.skolem, mul_comm]
  have e g x : τ (L.ρ g x) = ρ (η g) • τ x := by ext; apply map_sum (mkQ _)
  have C y := _root_.funext (nsmul_quot_eq_zero dvd_rfl <| τ y ·)
  grw [relLength_comap, relLength_mono le_rfl (Submodule.map_le_iff_le_comap (f := τ.compLeft Γ).2
    (comp_mem_obeying ·))]
  refine (length_le_of_card_dvd_or_le ℓ ∘ .inl : (toAddSubgroup _).relIndex (toAddSubgroup _) ∣
    (toAddSubgroup _).relIndex (toAddSubgroup _) → relLength .. ≤
    relLength ..) (H.isPotCrys.relIndex_dvd_of_orthogonal hj H.dual.isPotCrys
    (.ofBijective _ b) (by simp) ⟨by simp, by simp⟩ e o hτ (V := .of (actionRep _ _ (ρ.comp η))
    (by simpa [o.forall, e, continuous_prod_of_discrete_right] using fun x ↦ (continuous_comp hj
    H.isPotCrys τ C (coboundary_mem x)).add_const (τ x))) |> (forall₂_and.1 fun s hs ↦ ?_).elim)
  choose y hY t q a ha E using show ∃ y, InClass F K U y ∧ ∃ t : y →ₗ[R] _, (∀ g x, t (y.ρ g x) =
    ρ (η g) • t x) ∧ s ∈ (crysCocycles y.ρ).map (t.compLeft Γ) from hs.elim (by tauto) fun ⟨w, hw,
    s⟩ ↦ by
    choose k Y i hx using obeyingCocycles.exists_graph_subrepresentation _ _ hw
    have := i.moduleIsTorsionFree (R := R) _ (by simp)
    use ⟨_, Y.toRepresentation.comp η⟩, .of_jointly_injective (hZ <| Prod.fst ·) (fun a ↦ ⟨⟨(·.1.1
      a.1 · a.2), by tauto⟩, by tauto⟩) (by tauto) fun _ h ↦ i (by ext; apply congrFun (h (_, _))),
      domRestrict (snd ..) _, by tauto, (⟨_, hx · 0⟩) ∘ η, of_smul (a := (ℓ ^ m) ^ k) out
      ((_root_.funext fun _ ↦ i (by ext; simp [mul_sub, Subrepresentation.toRepresentation,
      ← algebraMap_smul R])).subst (coboundary_mem ⟨_, hx 1 1⟩)), s
  -- the form given by a lift `p` of the map to `L / ℓ^m`, and its coboundary divided by `ℓ^m`
  choose p P using Module.projective_lifting_property τ t o; subst P E
  simp at q
  let ψ p : (y.tensor L.tateDual).tateDual := TensorProduct.lift (dualMap p).flip
  have E g : (?_ : ℤ_[ℓ]) • ψ ?_ = GalLattice.ρ _ g (ψ p) - ψ p := by
    ext x l; simpa [ψ] using congr(l $((y.ρ.linHom L.ρ g p - p).codRestrictOfInjective_comp_apply
      (toLinearMap ..) (smul_right_injective _ out) (fun _ ↦ hτ.le (by simp [e, ← q])) x))
  exact ⟨⟨continuous_comp hj hY.isPotCrys (τ ∘ₗ p).toAddMonoidHom (C <| p ·) ha, by simp [*,
    apply_mul ha]⟩, _, rfl, fun _ ↦ (· y ⟨m, ψ p, f,
    ⟨_, of_smul out (_root_.funext E ▸ coboundary_mem _)⟩, mod_cast E⟩ hY a ha)⟩
```
