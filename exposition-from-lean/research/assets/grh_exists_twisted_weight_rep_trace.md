---
type: lemma
title: "Twisted trace of a base-changed weight representation"
status: draft
source:
  kind: note
depends_on: [grh_std_space_weight_rep_apply, grh_schur_apply_eq_prod, grh_fits_ranks_refl]
uses_definitions: [grh_cm_type_2, grh_cm_over, grh_weight_2, grh_std_space_2, grh_weight_base_change, grh_twisted_norm, grh_weyl_index, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_twisted_weightRep_trace"
  module: "Lib.GaloisRep.BaseChange.BaseChangeWeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeWeight.lean"
  lines: "129-161"
  statement_hash: "10878b89a34a"
  proof_hash: "5e3e709d798e"
---

## Statement

Let $`E'/E`$ be Galois, let $`n`$ be a finite matrix index set, and let $`\sigma\in\mathrm{Gal}(E'/E)`$ with $`\sigma\ne 1`$. Suppose that $`p=[E':E]`$ is prime. Equip $`E`$ with a CM type and $`E'`$ with a compatible CM type. Thus both fields are CM number fields, with a chosen complex embedding $`\Phi_K(v)`$ inducing each infinite place $`v`$ of $`K=E,E'`$. Compatibility means that an embedding $`\iota:E'\hookrightarrow\mathbb C`$ inducing $`u`$ equals $`\Phi_{E'}(u)`$ if and only if its restriction to $`E`$ equals $`\Phi_E(u|_E)`$.

Let $`V_K^\infty`$ be the set of infinite places of $`K`$. Fix a [weight](../definitions/grh_weight_2.md) $`\kappa=(a,b)`$ on $`E`$, where $`a:V_E^\infty\to(\mathbb N\to\mathbb N)`$ gives column multiplicities by height and $`b:V_E^\infty\to\mathbb Z`$ gives determinant exponents. Write $`\kappa_{E'}=(a',b')`$ for its [base change](../definitions/grh_weight_base_change.md), with $`a'(u)=a(u|_E)`$ and $`b'(u)=b(u|_E)`$. For $`K=E,E'`$, let $`U_K=\{g\in\mathrm{GL}_n(K):g^*g=1\}`$, where $`g^*`$ is conjugate transpose for the CM involution. Let $`j:U_E\to U_{E'}`$ be the entrywise map induced by the field inclusion and $`\sigma_U:U_{E'}\to U_{E'}`$ by applying $`\sigma`$ to entries.

For a weight $`\lambda=(c,d)`$ on $`K`$, write $`r_{K,\lambda}`$ for the standard-space weight representation of $`U_K`$ on $`V_{K,\lambda}=\mathbb C^{I_{n,c}}`$. The [index set](../definitions/grh_weyl_index.md) $`I_{n,c}`$ consists of families over $`v\in V_K^\infty`$ of the chosen standard fillings with row set $`n`$, column heights below $`|n|`$, and multiplicities $`c(v)`$. The action of $`g`$ has the Schur matrix of the family obtained by applying $`\Phi_K(v)\circ *_K`$ entrywise to $`g`$, multiplied by the product of the corresponding determinants to powers $`d(v)`$. Here $`*_K`$ denotes the CM involution on $`K`$. Put $`\pi=r_{E',\kappa_{E'}}`$.

There exists a complex-linear endomorphism $`s`$ of $`V_{E',\kappa_{E'}}`$ such that for every $`\delta\in U_{E'}`$,

```math
s\pi(\delta)=\pi(\sigma_U(\delta))s,
```

and for every $`\delta\in U_{E'}`$ and every $`\gamma\in U_E`$ satisfying the ordered product identity $`\delta\,\sigma_U(\delta)\cdots\sigma_U^{p-1}(\delta)=j(\gamma)`$, one has

```math
\mathrm{tr}_{V_{E',\kappa_{E'}}}\bigl(s\pi(\delta)\bigr)=\mathrm{tr}_{V_{E,\kappa}}\bigl(r_{E,\kappa}(\gamma)\bigr).
```

## Proof

Let $`P=\{0,\ldots,p-1\}`$, with cyclic indexing modulo $`p`$. By the result on powers of a nonidentity automorphism in a prime-degree Galois extension, the automorphisms $`\sigma^l`$ for $`l\in P`$ enumerate $`\mathrm{Gal}(E'/E)`$. This group has order $`p`$ by the Galois cardinality formula, so $`\sigma^p=1`$.

For each $`v\in V_E^\infty`$, put $`\eta_v=\Phi_E(v)\circ *_E`$ and choose an embedding $`\psi_v:E'\hookrightarrow\mathbb C`$ extending $`\eta_v`$. Such an extension is obtained by sending a primitive element for $`E'/E`$ to a root of its minimal polynomial transported along $`\eta_v`$. Every embedding $`\xi:E'\hookrightarrow\mathbb C`$ extending $`\eta_v`$ is of the form $`\psi_v\circ\sigma^l`$ for a unique $`l\in P`$. Indeed, by normality the minimal polynomial over $`E`$ of every $`x\in E'`$ splits in $`E'`$. Its image under $`\eta_v`$ therefore has all its roots in $`\psi_v(E')`$, including $`\xi(x)`$. It follows that $`\psi_v^{-1}\circ\xi`$ is an injective $`E`$-linear field endomorphism of the finite-dimensional space $`E'`$, hence an $`E`$-automorphism. The enumeration of the Galois group gives the claimed existence and uniqueness of $`l`$.

The embeddings extending $`\eta_v`$ are in bijection with the places $`u\in V_{E'}^\infty`$ over $`v`$, via $`u\mapsto\Phi_{E'}(u)\circ *_{E'}`$. In fact, since ring homomorphisms of CM number fields commute with complex conjugation, restriction commutes with the CM involutions, and since complex embeddings preserve CM conjugation, precomposition with a CM involution is identified with complex conjugation on the values of an embedding. Consequently $`\Phi_{E'}(u)\circ *_{E'}`$ extends $`\eta_v`$ by CM-type compatibility and induces $`u`$ because $`\Phi_{E'}(u)`$ induces $`u`$ and by invariance of the complex absolute value under conjugation. Conversely, if $`\xi`$ extends $`\eta_v`$ and induces $`u`$, then $`u|_E=v`$. Its complex conjugate induces the same $`u`$ and restricts to $`\Phi_E(v)`$, so the compatibility condition of the CM types identifies it with $`\Phi_{E'}(u)`$. Conjugating again gives $`\xi=\Phi_{E'}(u)\circ *_{E'}`$. Thus $`V_{E'}^\infty`$ is indexed by $`(l,v)\in P\times V_E^\infty`$, with the conjugated embedding at $`(l,v)`$ equal to $`\psi_v\circ\sigma^l`$.

Put $`B=I_{n,a}`$. At the place $`(l,v)`$ the column multiplicities are $`a(v)`$, so its set of chosen standard fillings is the same as at $`v`$. Grouping the filling indices for each $`l`$ identifies $`I_{n,a'}`$ with $`B^P`$. Write $`H=\rho_{a,b}`$ for the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), the matrix-valued monoid homomorphism on $`\prod_{v\in V_E^\infty}\mathrm{GL}_n(\mathbb C)`$. Define the monoid homomorphism $`G_l`$ on $`U_{E'}`$ by applying $`H`$ to the family of matrices obtained from $`\delta`$ by applying $`\psi_v\circ\sigma^l`$ entrywise for each $`v\in V_E^\infty`$. Entrywise application of field embeddings respects matrix multiplication, and $`\rho_{a,b}`$ is multiplicative. In particular,

```math
G_l(\sigma_U(\delta))=G_{l+1}(\delta),
```

where the index wraps around by $`\sigma^p=1`$.

In the coordinates $`B^P`$, the matrix $`M(\delta)`$ of $`\pi(\delta)`$ satisfies

```math
M(\delta)_{x,y}=\prod_{l\in P}G_l(\delta)_{x_l,y_l}.
```

Indeed, the formula for [the weight representation for the standard Hermitian space](grh_std_space_weight_rep_apply.md) gives the Weyl matrix formed with the conjugated embeddings. By the [factorization of Schur matrix entries over the places](grh_schur_apply_eq_prod.md), with the [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md), its Schur entry is the product of the single-place Schur entries. The determinant scalar in $`\rho_{a,b}`$ is also a product over places. Reindexing both products by $`(l,v)`$ and grouping the factors with fixed $`l`$ gives precisely the indicated entry of $`G_l(\delta)`$ for each $`l`$.

For $`x\in B^P`$ define $`(Rx)_l=x_{l-1}`$. Take $`s`$ to act on coordinate functions by $`(sf)(x)=f(Rx)`$. Its matrix $`S`$ has $`S_{x,y}=1`$ for $`y=Rx`$ and $`0`$ otherwise. Matrix multiplication gives

```math
\begin{aligned}
(SM(\delta))_{x,y}
&=M(\delta)_{Rx,y}
 =\prod_{l\in P}G_l(\delta)_{x_{l-1},y_l},\\
(M(\sigma_U(\delta))S)_{x,y}
&=M(\sigma_U(\delta))_{x,R^{-1}y}
 =\prod_{l\in P}G_{l+1}(\delta)_{x_l,y_{l+1}}.
\end{aligned}
```

Reindexing the second product by $`l\mapsto l+1`$ proves the intertwining identity.

Taking the sum of diagonal entries gives

```math
\begin{aligned}
\mathrm{tr}(SM(\delta))
&=\sum_{x\in B^P}\prod_{l=0}^{p-1}G_l(\delta)_{x_{l-1},x_l}\\
&=\mathrm{tr}\bigl(G_0(\delta)G_1(\delta)\cdots G_{p-1}(\delta)\bigr).
\end{aligned}
```

For the last equality, expand the trace of the matrix product as a sum over $`(t_0,\ldots,t_{p-1})\in B^P`$, with the $`l`$-th matrix entry indexed by $`(t_l,t_{l+1})`$ and $`t_p=t_0`$. The substitution $`t_l=x_{l-1}`$ is a bijection of the summation indices and gives the displayed summand. This finite-sum argument also applies when $`B`$ is empty.

Since $`G_l(\delta)=G_0(\sigma_U^l(\delta))`$ and $`G_0`$ is multiplicative, the matrix inside the last trace is $`G_0(\delta\,\sigma_U(\delta)\cdots\sigma_U^{p-1}(\delta))`$. Under the norm hypothesis this is $`G_0(j(\gamma))`$. The restriction $`\psi_v|_E=\eta_v`$ means that the $`v`$-th matrix used to compute $`G_0(j(\gamma))`$ is obtained by applying $`\Phi_E(v)\circ *_E`$ to $`\gamma`$. By the same [formula for the weight representation](grh_std_space_weight_rep_apply.md) over $`E`$, this is exactly the family giving the matrix of $`r_{E,\kappa}(\gamma)`$. Taking its trace proves the required equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeWeight.lean#L129-L161)

```lean
/-- For E'/E Galois of prime degree p, σ ≠ 1, compatible CM types and ρ the pulled-back weight
representation, some s has sρ(δ) = ρ(σδ)s, and tr(ρ(δ)s) is the character of weight κ at γ
whenever δσ(δ)⋯σ^{p−1}(δ) = γ. -/
lemma exists_twisted_weightRep_trace (hσ : σ ≠ 1) [hp : Fact (finrank E E').Prime] [CMType E] [c :
  CMOver E E'] (κ : Weight E) : let j := U.map (J := 1) (algebraMap E E') (map_star_CM _)
  let ω := U.mapEnd (map_star_CM σ)
  let ρ := (stdSpace _ n).weightRep κ.baseChange.1 κ.baseChange.2
  ∃ s, (∀ δ, s * ρ δ = ρ (ω δ) * s) ∧ ∀ δ γ, twistedNorm ω (finrank E E') δ = j γ →
    (s * ρ δ).trace ℂ _ =
  ((stdSpace ..).weightRep κ.1 κ.2 γ).trace ℂ _ := (Nat.exists_eq_add_one.2 hp.1.pos).elim (by
  intro k hE j ω ρ
  choose i hi using fun u ↦ (AlgEquiv.symm_bijective.comp (hE ▸ bijective_pow_gal hσ)).2.exists.1
    (exists_comp_symm_eq_of_comp_eq (lift _ ((Φ (u.comap (algebraMap E _))).comp conj)) ((Φ u).comp
    conj) (RingHom.ext (by simp [@starRingEnd_apply E, @starRingEnd_apply E', by
    simpa [RingHom.ext_iff] using c.2 (Φ u)])))
  let e := ofBijective _ ((Nat.bijective_iff_injective_and_card fun u ↦ (⟨i u, u.comap (algebraMap E
    _)⟩ : Σ _, _)).2 ⟨fun _ ↦ by grind [mk_Φ, cancel_right, surjective], by simp [mul_comm, *, (⟨by
    simp [InfinitePlace.IsUnramified]⟩ : IsUnramifiedAtInfinitePlaces E E').card_infinitePlace]⟩)
  let A : WeylIndex n κ.baseChange.1 ≃ (_ → WeylIndex ..) :=
    .trans (.symm (e.symm.piCongrLeft' _)) (piCurry _)
  let G l := (weylRep κ.1 κ.2).comp (.pi fun v ↦ GeneralLinearGroup.map (n := n)
    ((lift _ ((Φ v).comp conj)).comp (σ ^ l).toRingHom))
  use (submatrix 1 (A.trans ((finRotate _).piCongrLeft' _)) A).toLin'
  simp_rw [fun δ ↦ ((LinearMap.ext (stdSpace_weightRep_apply δ)).trans (congrArg _ (Matrix.ext
    (by simp [reindex_equiv A.symm, ← hi, G, weylRep, @schur_apply_eq_prod (InfinitePlace _),
    prod_smul, ← Fintype.prod_sigma', reindex_equiv e]; tauto))) : ρ δ = (of fun a b ↦ ∏ l, G l.1 δ
    (A a l) (A b l)).toLin'), End.mul_eq_comp, ← toLin'_mul, mul_submatrix_one, one_submatrix_mul]
  use fun δ ↦ congrArg _ (Matrix.ext fun i _ ↦ .trans (.symm (Equiv.prod_comp (finRotate _) _)) (by
    simp [G, val_add, ← hE, ← IsGalois.card_aut_eq_finrank]; rfl)), fun δ γ h ↦ .symm ?_
  simp [trace, reindex_equiv A.symm, prod_univ_succ, ← cycleRange_last]
  trans (G 0 (j γ)).trace
  simp [LinearMap.ext (g := toLin' _) (stdSpace_weightRep_apply γ), G, j, U.map, weylRep,
    Units.smul_def, comp_def]
  simp [*, twistedNorm, ← h]
  refine k.rec ?_ ?_ δ (G 0 δ) <;> intros <;> simp [reindex_equiv (consEquiv _), ← mul_assoc,
    mul_apply, sum_mul, Fintype.sum_prod_type_right, prod_univ_succ, *, univ_eq_empty] <;> rfl)
```
