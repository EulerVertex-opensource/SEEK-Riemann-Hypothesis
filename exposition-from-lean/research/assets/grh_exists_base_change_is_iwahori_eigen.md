---
type: lemma
title: "Weak base change with norm pullback of pro-Iwahori eigencharacters"
status: draft
source:
  kind: note
depends_on: [grh_exists_iwahori_hecke_hom_injective, grh_iwahori_operator_mul, grh_exists_is_weak_base_change_of_matching, grh_is_local_matching_pro_iwahori, grh_norm_local_norm, lib_iwahori_factorization_pro_p_iwahori, lib_iwahori_factorization_double_coset_degree]
uses_definitions: [grh_stably_unram, grh_is_iwahori_eigen, grh_std_space_2, grh_is_weak_base_change, grh_is_step, grh_space_forms, grh_weight_rep, grh_compact_mean, grh_has_hecke_poly_at, grh_is_step_unramified_at, grh_is_matched_2, grh_torus_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_baseChange_isIwahoriEigen"
  module: "Lib.GaloisRep.BaseChange.BaseChangeEigenchar"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean"
  lines: "305-325"
  statement_hash: "04b0cb762a6a"
  proof_hash: "a35ab8cdeb39"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Let $`E'`$ be a field extension equipped with a CM type compatible with that of $`E`$: an embedding $`E'\hookrightarrow\mathbb C`$ is the chosen embedding at its place if and only if its restriction to $`E`$ is the chosen embedding at the place below. Let $`\mu:\mathbb A_{E,f}^{\times}\to\mathbb C^{\times}`$ be a multiplicative character, and assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Thus $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree, and some $`c\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(c)=1`$. The character $`\mu`$ has open kernel, is trivial on principal finite ideles, and for every $`z\in\mathbb A_{E,f}^{\times}`$ one has $`\mu(z\bar z)=1`$ if and only if $`z`$ is a principal finite idele times the adelic norm of a finite idele of $`E'`$.

Let $`u`$ be a finite place of $`E'`$ and put $`w=u|_E`$, the place below. Assume $`w\ne\bar w`$ and $`u\ne\bar u`$. Suppose that for every finite place $`u'`$ of $`E'`$, one has $`u'|_E=w`$ if and only if $`u'=u`$. Suppose also that $`\mu([x]_w)=1`$ for every $`x\in E_w^\times`$, where the finite idele $`[x]_w`$ has component $`x`$ at $`w`$ and $`1`$ elsewhere. Let $`m`$ be a finite index set, put $`N=|m|`$, and assume that $`E'`$ contains a primitive $`5040`$th root of unity.

Let $`\kappa`$ be a weight on $`E`$, given at each infinite place by a function $`\mathbb N\to\mathbb N`$ of column multiplicities and an integer determinant exponent. Let $`f`$ be an algebraic modular form of weight $`\kappa`$ on the [standard definite unitary space](../definitions/grh_std_space_2.md) $`I_m`$ indexed by $`m`$, with Gram matrix and adelic point both equal to the identity. The form space is the [space of algebraic modular forms](../definitions/grh_space_forms.md) $`\mathcal A_\kappa(I_m)`$: its elements have open right stabilizer and transform on the left under the rational unitary group by the [weight representation](../definitions/grh_weight_rep.md) $`\rho^{I_m}_{\kappa}`$ of weight $`\kappa`$. At a split finite place $`v`$ of either field, use the right-translation action $`\pi_v`$ of $`\mathrm{GL}_N`$ of the local field on the corresponding form space, through the chosen numbering of $`m`$ and the split-place embedding $`\iota_v`$. Write $`I_v(1)`$ for the subgroup of integral invertible matrices whose reduction is upper unitriangular. For a tuple $`t`$ of nonzero local elements put $`U_{v,t}=e_{I_v(1)}\pi_v(\mathrm{diag}(t))`$, where $`e_{I_v(1)}`$ is the [mean over the compact subgroup](../definitions/grh_compact_mean.md) $`I_v(1)`$. A tuple is dominant if its normalized local absolute values are nondecreasing in the index.

Let $`(\theta_i)_{0\le i< N}`$ be a family of multiplicative characters $`E_w^\times\to\mathbb C^\times`$. Suppose $`f\ne0`$, $`f`$ is fixed by $`I_w(1)`$, and for every dominant $`t\in(E_w^\times)^N`$ one has
```math
U_{w,t}f=\left(\prod_{i=0}^{N-1}\theta_i(t_i)|t_i|_w^{N-1-i}\right)f.
```
Then there exist an algebraic modular form $`f'`$ on the standard definite unitary space over $`E'`$ indexed by the same $`m`$, of weight $`\kappa^{\mathrm{bc}}`$ obtained by pulling back both weight components along restriction of infinite places, and a family $`P(v)\in\mathbb C[X]`$ indexed by the finite places $`v`$ of $`E'`$, with all of the following properties.

- The form $`f'`$ is an eigenform for the Hecke polynomials $`P`$. It is nonzero, and outside a finite set, every finite place $`v`$ of $`E'`$ of prime residue-field cardinality is split and $`f'`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`P(v)`$ at $`v`$. At a split place this requires spherical invariance and scalars $`b_j`$ for the split spherical Hecke operators $`T_{v,j}`$ for all $`j\in\mathbb N`$, with polynomial $`\sum_{j=0}^N(-1)^j q_v^{\binom j2}b_jX^{N-j}`$, where $`q_v`$ is the residue-field cardinality.
- The underlying function of $`f'`$ is a [weak base change](../definitions/grh_is_weak_base_change.md) of that of $`f`$ for $`\mu`$ outside the exceptional set $`\{w\}`$. For every finite place $`a\notin\{w,\bar w\}`$ of $`E`$ and every finite place $`b`$ of $`E'`$ above $`a`$, sphericity of $`f`$ at $`a`$ implies sphericity of $`f'`$ at $`b`$ whenever the [step is unramified](../definitions/grh_is_step_unramified_at.md) at $`a`$. Whenever $`a`$ is [matched](../definitions/grh_is_matched_2.md), each Hecke polynomial of $`f`$ at the split place $`a`$ is also a Hecke polynomial of $`f'`$ at $`b`$, with $`b`$ split. Here the step being unramified at $`a`$ requires, at every place over $`a`$, a Galois element outside inertia and triviality of $`\mu`$ on the local norms of the local units inserted at $`a`$. The place $`a`$ being matched requires triviality of $`\mu`$ on the local multiplicative group inserted at $`a`$, and that every place over $`a`$ have the same residue-field cardinality as $`a`$ and be moved by every nonidentity Galois element.
- The form $`f'`$ is nonzero, is fixed by $`I_u(1)`$, and for every dominant $`t\in(E'_u{}^\times)^N`$ one has

  $`\displaystyle U_{u,t}f'=\left(\prod_{i=0}^{N-1}\theta_i(\mathrm{N}(t_i))|t_i|_u^{N-1-i}\right)f',`$

  where $`\mathrm{N}=\mathrm{N}_{E'_u/E_w}:E'_u{}^\times\to E_w^\times`$ is the local norm, the $`w`$-component of the adelic norm of the idele inserted at $`u`$.

## Proof

Use the local form representations at $`w`$ and $`u`$ and denote their pro-Iwahori fixed spaces by $`V_w`$ and $`V_u`$. Put $`J=T^{+}`$, the dominant part of the diagonal torus over $`E'_u`$, and let $`S\subseteq J`$ be the set of tuples with strictly increasing valuations in the multiplicative valuation convention. Write $`\mathrm{N}t`$ for componentwise application of $`\mathrm{N}`$. Since [the local norm preserves the absolute value at finite places](grh_norm_local_norm.md), $`|\mathrm{N}(x)|_w=|x|_u`$ for each $`x\in E'_u{}^\times`$. At either place the normalized absolute value is a strictly increasing function of the multiplicative valuation on nonzero elements. Thus $`\mathrm{N}t`$ is dominant if and only if $`t`$ is dominant.

For $`t\in J`$, let $`A_w(t)`$ and $`A_u(t)`$ be the Hecke operators attached to the indicators of the double cosets of $`\mathrm{diag}(\mathrm{N}t)`$ and $`\mathrm{diag}(t)`$ at the respective pro-Iwahori levels. For a local tuple $`r`$ at $`v`$ set $`d_v(r)=\prod_{i< j}|r_j/r_i|_v`$. With $`r_w(t)=\mathrm{N}t`$ and $`r_u(t)=t`$, we verify that on $`V_v`$
```math
A_v(t)=d_v(r_v(t))U_{v,r_v(t)}.
```
Fix $`v\in\{w,u\}`$, put $`r=r_v(t)`$, $`I=I_v(1)`$, and $`D=\mathrm{diag}(r)`$, and write $`F_v`$ for the completion at $`v`$, $`\mathcal O_v`$ for its valuation ring, and $`\mathfrak p_v`$ for its maximal ideal. When $`N=0`$, the group $`\mathrm{GL}_N(F_v)`$ is trivial, $`d_v(r)=1`$ as an empty product, and $`A_v(t)=U_{v,r}=\mathrm{id}`$. Assume $`N\ge 1`$. Let $`P=TU\le\mathrm{GL}_N(F_v)`$ be the upper triangular Borel subgroup, with diagonal torus $`T`$, upper unitriangular unipotent radical $`U`$, and opposite lower unitriangular radical $`U^-`$. By [the Iwahori factorization](../library/iwahori_bruhat_decomposition/assets/lib_iwahori_factorization_pro_p_iwahori.md) of the pro-$`p`$ Iwahori subgroup, multiplication is a bijection $`(I\cap B^-)\times(I\cap U)\to I`$, where $`B^-`$ is the lower triangular Borel subgroup. Every $`\ell\in I\cap B^-`$ has diagonal entries in $`1+\mathfrak p_v\subseteq\mathcal O_v^\times`$ and strictly lower entries in $`\mathfrak p_v`$, so setting $`d=\mathrm{diag}(\ell_{00},\dots,\ell_{N-1,N-1})\in I\cap T`$ and $`\ell^-=\ell d^{-1}\in I\cap U^-`$ gives a unique factorization $`\ell=\ell^-d`$ (as $`U^-\cap T=\{1\}`$). Thus $`I`$ is a compact open subgroup of $`\mathrm{GL}_N(F_v)`$ (for the nonarchimedean local field $`F_v`$) with an Iwahori factorization $`(I\cap U^-)\times(I\cap T)\times(I\cap U)\to I`$. Since $`r`$ is dominant, $`|r_i|_v\le|r_j|_v`$ for $`i\le j`$. Conjugation by $`D`$ multiplies the $`(i,j)`$-entry of a matrix by $`r_i/r_j`$, and conjugation by $`D^{-1}`$ multiplies it by $`r_j/r_i`$; hence $`D(I\cap U)D^{-1}\subseteq I\cap U`$ (as $`|r_i/r_j|_v\le 1`$ for $`i< j`$) and $`D^{-1}(I\cap U^-)D\subseteq I\cap U^-`$ (as $`|r_j/r_i|_v\le 1`$ for $`i>j`$). Thus $`D`$ lies in the contracting submonoid $`A^-`$. Moreover, $`\mathrm{Ad}(D)`$ scales the $`(i,j)`$-coordinate of $`\mathrm{Lie}U`$ ($`i< j`$) by $`r_i/r_j`$, so the modulus character satisfies $`\delta_P(D)=|\det(\mathrm{Ad}(D)|_{\mathrm{Lie}U})|_v=\prod_{i< j}|r_i/r_j|_v=d_v(r)^{-1}`$. Applying [the degree of the double coset of a contracting element](../library/casselman_admissible_representations/assets/lib_iwahori_factorization_double_coset_degree.md) gives, with $`H=I\cap DID^{-1}`$,
```math
[IDI:I]=[I:H]=\delta_P(D)^{-1}=d_v(r).
```
Now let $`x\in V_v`$ and put $`y=\pi_v(D)x`$. Because $`x`$ is $`I`$-fixed, the double-coset Hecke operator in [weak base change of eigenforms from matching local Hecke data](grh_exists_is_weak_base_change_of_matching.md) acts by $`A_v(t)x=\sum_{gI\subseteq IDI}\pi_v(g)x`$. The map $`hH\mapsto hDI`$ is a bijection from $`I/H`$ onto the left $`I`$-cosets in $`IDI`$, since $`hDI=h'DI`$ if and only if $`h^{-1}h'\in I\cap DID^{-1}=H`$. Fixing coset representatives for $`I/H`$, we get $`A_v(t)x=\sum_{hH\in I/H}\pi_v(h)y`$. Since $`x`$ is $`I`$-fixed and $`D^{-1}hD\in I`$ for $`h\in H`$, the vector $`y`$ is fixed by $`H`$. Let $`K'=\bigcap_{hH\in I/H}hHh^{-1}`$ be the normal core of $`H`$ in $`I`$. Since $`H`$ is open and of finite index in $`I`$, $`K'`$ is an open normal subgroup of $`I`$ contained in $`H`$. For any $`a,b\in I`$ and $`k_1,k_2\in K'`$, the element $`(a^{-1}b)^{-1}k_1^{-1}(a^{-1}b)k_2`$ lies in $`K'\le H`$ and therefore fixes $`y`$, so $`\pi_v((ak_1)^{-1}(bk_2))y=\pi_v(a^{-1}b)y`$. Thus $`K'\times K'`$ lies in the right stabilizer $`S_y\le I\times I`$ of $`(a,b)\mapsto\pi_v(a^{-1}b)y`$. By the definition of the [mean over the compact subgroup](../definitions/grh_compact_mean.md) $`I`$, averaging over $`(I\times I)/S_y`$ agrees with averaging over $`(I\times I)/(K'\times K')`$: for each $`aK'\in I/K'`$, as $`bK'`$ runs through $`I/K'`$ so does $`a^{-1}bK'`$, and each coset $`hH`$ is a union of $`[H:K']`$ cosets of $`K'`$ on which $`\pi_v(\cdot)y`$ takes the constant value $`\pi_v(h)y`$. Hence
```math
U_{v,r}x=e_I(y)=[I:K']^{-1}\sum_{cK'\in I/K'}\pi_v(c)y=[I:H]^{-1}\sum_{hH\in I/H}\pi_v(h)y=d_v(r)^{-1}A_v(t)x,
```
which establishes $`A_v(t)=d_v(r_v(t))U_{v,r_v(t)}`$ on $`V_v`$.
These operators preserve $`V_v`$ because the compact mean takes values in the subspace of fixed vectors. The norm identity gives $`d_w(\mathrm{N}t)=d_u(t)`$, since $`\mathrm{N}`$ also preserves quotients. The degree factors are nonzero and multiplicative in the tuple, by multiplicativity of the normalized absolute value. By [multiplicativity of dominant](grh_iwahori_operator_mul.md) pro-$`p`$ Iwahori operators, the averaged operators multiply on the fixed space by multiplying their dominant torus arguments. Combining these facts gives, for $`a,t\in J`$ and $`v=w,u`$,
```math
A_v(a)A_v(t)=A_v(at)\qquad\text{on }V_v.
```
In particular the operators commute on each fixed space. If $`a\in J`$ and $`t\in S`$, then $`at\in S`$. Indeed for $`i< j`$, $`|a_i|_u\le |a_j|_u`$ and $`0<|t_i|_u<|t_j|_u`$, so $`|a_it_i|_u\le|a_jt_i|_u<|a_jt_j|_u`$. The same product index $`at`$ therefore realizes the required operator product on both sides whenever the second index is in $`S`$.

The uniqueness of $`u`$ above $`w`$ and the triviality of the local restriction of $`\mu`$ give the [local matching](grh_is_local_matching_pro_iwahori.md) of pro-$`p`$ Iwahori double cosets at a unique place above a split place. Its index set is $`J`$, its matching subset is $`S`$, and its operators are the two double-coset operators just described. Choose $`s\in S`$ using [the injective strictly dominant Hecke operator](grh_exists_iwahori_hecke_hom_injective.md) on pro-$`p`$ Iwahori invariants for the local form representation over $`E'`$, together with the valuation of the chosen uniformizer at $`u`$. The local form representation is smooth and the local integer ring is compact, as required by that result. Its conclusion supplies a strictly increasing tuple, which is the property of $`s`$ needed here.

Let $`\xi_w=\chi_\theta`$ be the [torus character](../definitions/grh_torus_char_2.md) in the hypothesis. For $`a\in J`$ define $`\lambda_a=d_u(a)\xi_w(\mathrm{N}a)`$. The hypothesis on $`f`$, the degree formula, and equality of the two degrees give $`A_w(a)f=\lambda_a f`$ for every $`a\in J`$. Each $`\lambda_a`$ is nonzero because all local entries are nonzero and the characters take values in $`\mathbb C^\times`$.

Apply [weak base change of eigenforms from matching local Hecke data](grh_exists_is_weak_base_change_of_matching.md) to $`f`$ and these matching data, with the identity map from the eigenvalue index set $`J`$ to the operator index set $`J`$, eigenvalues $`(\lambda_a)_{a\in J}`$, and distinguished matching index $`s`$. Commutation and the common product index were established above. For its trace condition, let $`W`$ be any source local subrepresentation containing $`f`$ and set
```math
B=V_w\cap W\cap\bigcap_{a\in J}\ker(A_w(a)-\lambda_a)^{\infty},
```
where $`\ker(A-\lambda)^{\infty}`$ denotes the maximal generalized eigenspace, as in the transfer theorem. Whenever $`B`$ is finite dimensional and the restriction of $`A_w(s)`$ to $`B`$ is defined as an endomorphism, it has nonzero trace. Indeed $`f`$ lies in $`V_w`$ and $`W`$, and the first power of each $`A_w(a)-\lambda_a\mathrm{id}`$ kills $`f`$, so $`f\in B`$. Thus $`B\ne0`$. Since $`s\in J`$, the space $`B`$ lies in the maximal generalized $`\lambda_s`$-eigenspace of $`A_w(s)`$. On $`B`$ the difference $`A_w(s)-\lambda_s\mathrm{id}`$ is nilpotent, since it is locally nilpotent and $`B`$ is finite dimensional. Consequently the trace is $`\lambda_s\dim_{\mathbb C} B\ne0`$, which is the nonzero trace on an invariant subspace of a maximal generalized eigenspace in this setting.

The transfer theorem now supplies $`f'`$ and $`P`$ such that $`f'`$ is an eigenform for $`P`$ and a weak base change of $`f`$ outside $`\{w\}`$, with $`f'\in V_u`$, and with $`A_u(a)f'=\lambda_a f'`$ for every $`a\in J`$. The eigenform condition makes the underlying function of $`f'`$ nonzero, hence $`f'`$ is a nonzero vector in the form space. For each $`a\in J`$, divide the target Hecke equation by $`d_u(a)\ne0`$ to obtain $`U_{u,a}f'=\xi_w(\mathrm{N}a)f'`$. Finally, the definition of $`\chi_\theta`$ and the norm identity give
```math
\xi_w(\mathrm{N}a)=\prod_{i=0}^{N-1}\theta_i(\mathrm{N}(a_i))|\mathrm{N}(a_i)|_w^{N-1-i}
=\prod_{i=0}^{N-1}\theta_i(\mathrm{N}(a_i))|a_i|_u^{N-1-i}.
```
This is the required pro-Iwahori eigencharacter equation at $`u`$. The products are empty when the indexing set is empty, and all order conditions on the empty tuple are vacuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean#L305-L325)

```lean
/-- Base change along a step E'/E with compatible CM types, at a split w with μ_w = 1 and one
split place u above: if f has eigencharacter ξ at w, some eigenform f' over E' matches f off
w (`IsWeakBaseChange`) with eigencharacter ξ∘Nm at u.

Known result: Cyclic base change of prime degree for definite unitary groups (weak lift, local
matching). -/
lemma exists_baseChange_isIwahoriEigen (h : ∀ u', .below E u' = u.below E ↔ u' = u)
    (hD : ∀ x, μ (locIdele (u.below E) x) = 1) {m} [Fintype m] [StablyUnram E'] {κ f θ}
    (H : IsIwahoriEigen (localFormRep (stdSpace E m) κ hw) (torusChar θ) f) : ∃ f' :
  (stdSpace ..).forms κ.baseChange, ∃ P, IsEigenform f'.1 P ∧
  IsWeakBaseChange μ {u.below E} f.1 f'.1 ∧ IsIwahoriEigen (localFormRep _ _ hu) (torusChar fun i ↦
  (θ i).comp (localNorm E u)) f' := have ⟨_, s, _⟩ :=
    exists_iwahoriHeckeHom_injective (localFormRep (stdSpace _ m) κ.baseChange hu) (v_uniformizer u)
  by refine have dN n (t : Fin n → _) : localNorm E u ∘ t ∈ dominantTorus ↔ t ∈ dominantTorus :=
      (by simp [dominantTorus, Monotone, ←
      toNormedField.norm_le_iff]); have M a t := (by constructor <;> intros <;> simp only [*,
        SetLike.coe_mem, hecke_dominant_eq_iwahoriDegree_smul, map_smul, compactMean_mem_levelSpace,
        iwahori_operator_mul (ρ := localFormRep ..), smul_smul] <;> simp
        <;> ring_nf); (exists_isWeakBaseChange_of_matching f (isLocalMatching_proIwahori hu h hD)
        (·) (fun a ↦ iwahoriDegree a.1 * torusChar θ (localNorm E u ∘ a)) ⟨_, s.monotone⟩ s (by
        simp +contextual [M, mul_comm, -hecke_dominant_eq_iwahoriDegree_smul]) (fun a t ht ↦ ⟨a *
        t, by simpa using! a.2.mul_strictMono ht (by simp [zero_lt_iff]) (by simp), M a t⟩) fun _ y
        _ ↦ trace_restrict_ne_zero (by simp [prod_ne_zero_iff]) (H.1 <| ·.le
        ⟨⟨H.2.1, by simpa using fun a h ↦ ⟨1, by simp [*, H.2, mul_smul]⟩⟩, y⟩) fun _ h ↦
        (Submodule.mem_iInf _).1 h.1.2 _).imp fun _ ⟨_, e, o, k, _, L⟩ ↦
        ⟨_, e, o, ne_of_apply_ne _ e.1, k, by simpa [*, mul_smul, prod_eq_zero_iff, torusChar,
        Pi.monoidHomMulEquiv, MonoidHom.comp_apply, coe_normAbsChar_locField] using L⟩
```
