---
type: lemma
title: "Local matching of inflated Shintani functions at principal congruence level"
status: draft
source:
  kind: note
depends_on: [grh_exists_base_change_level, grh_is_local_retraction_at_split]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_descends_to, grh_is_local_matching, grh_twisted_norm, grh_is_step, grh_inflate_conj, grh_local_level, grh_is_matching_pair_above, grh_is_step_unramified_at, grh_cocycles_split, grh_is_norm_root, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isLocalMatching_shintani"
  module: "Lib.GaloisRep.BaseChange.BaseChangeLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeLabel.lean"
  lines: "58-88"
  statement_hash: "b82040972135"
  proof_hash: "a622854e2921"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`E'`$ be a field with a specified $`E`$-algebra structure, and let $`n`$ be a finite matrix index set. Fix a finite place $`w`$ of $`E`$. Assume that $`E'`$ has a CM type over the given CM type of $`E`$. This means that $`E'`$ is a CM number field with a chosen embedding at each infinite place, and an embedding $`E'\to\mathbb C`$ is the chosen one at its place if and only if its restriction to $`E`$ is the chosen one at the place below.

Fix a finite place $`u`$ of $`E'`$ and a homomorphism $`\mu\colon\mathbb A_{E,f}^{\times}\to\mathbb C^{\times}`$. Assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Explicitly, $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree $`d`$, and some $`c\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(c)=1`$. The kernel of $`\mu`$ is open, $`\mu`$ is trivial on principal ideles, and for each finite idele $`z`$ of $`E`$,

```math
\mu(z\bar z)=1\quad\Longleftrightarrow\quad z\in E^\times N_{E'/E}(\mathbb A_{E',f}^{\times}),
```

where $`E^\times`$ is embedded by principal ideles and $`N_{E'/E}`$ is the finite idele norm. Assume $`\bar w\ne w`$, $`\bar u\ne u`$, and, for every finite place $`v`$ of $`E'`$, that $`v`$ lies above $`w`$ if and only if $`v=u`$. Assume also that $`\mu([x]_w)=1`$ for every $`x\in E_w^\times`$, where the finite idele $`[x]_w`$ has component $`x`$ at $`w`$ and $`1`$ elsewhere.

Write $`k_w,k_u`$ for the residue fields of the local rings of integers at $`w,u`$. Equip $`k_u`$ with a specified $`k_w`$-algebra structure $`\iota\colon k_w\to k_u`$. Assume that for every $`x\in\mathcal O_E`$, reducing $`x`$ to $`k_w`$ and applying $`\iota`$ gives the same element of $`k_u`$ as mapping $`x`$ to $`\mathcal O_{E'}`$ and reducing there. Assume $`[k_u:k_w]=d`$.

Let $`\Xi`$ be a complex-valued function on similarity classes of square matrices of all finite sizes over $`k_w`$. Write $`\Xi(b)`$ for its value on the similarity class of a matrix $`b\in\mathrm{GL}_n(k_w)`$. Let $`S`$ be a complex class function on the semidirect product $`\mathrm{GL}_n(k_u)\rtimes\mathrm{Gal}(k_u/k_w)`$, with the Galois group acting entrywise. Assume that $`S`$ [descends to](../definitions/grh_descends_to.md) $`\Xi`$ over $`k_w`$. That is, for every $`\psi\in\mathrm{Gal}(k_u/k_w)`$ whose fixed field is $`\iota(k_w)`$, every $`s`$ in the semidirect product projecting to $`\psi`$, and every $`b\in\mathrm{GL}_n(k_w)`$, the equality $`s^{\mathrm{ord}(\psi)}=(\iota_*(b),1)`$ implies $`S(s)=\Xi(b)`$.

For $`v=w,u`$, let $`K_v=\mathrm{GL}_n(\mathcal O_v)`$ inside the general linear group of the completion, let $`\mathrm{red}_v`$ be entrywise reduction on $`K_v`$, and let $`L_v=\ker(\mathrm{red}_v)=K_v(\mathfrak p_v)`$, the principal congruence subgroup modulo the maximal ideal. For a function $`H`$ on $`\mathrm{GL}_n(k_v)`$, define the [inflation](../definitions/grh_inflate_conj.md) $`\mathrm{Inf}_v\overline H`$ on the general linear group of the completion to have value $`\overline{H(\mathrm{red}_v(g))}`$ at $`g\in K_v`$ and value $`0`$ elsewhere. Set $`F=\mathrm{Inf}_w\overline\Xi`$. Then there exists $`\phi\in\mathrm{Gal}(k_u/k_w)`$ such that $`F`$ and $`F'_\phi=\mathrm{Inf}_u\overline{S(\cdot,\phi)}`$ form a [local matching](../definitions/grh_is_local_matching.md) for $`\mu`$, the place set $`Z=\{w\}`$, the split-place embeddings at $`w,u`$, the levels $`L_w,L_u`$, and the singleton index set $`\{()\}`$ with constant families $`F,F'_\phi`$.

In this conclusion, $`G=G_f(E,n)`$ and $`G'=G_f(E',n)`$ are the finite adelic unitary groups for the identity Hermitian form. Write $`j\colon G\to G'`$ for base change and $`Z'=\{v\in\Sigma_f(E'):v\text{ lies above }w\text{ or }\bar w\}`$, with $`\Sigma_f(E')`$ the finite places of $`E'`$. The split-place embedding at $`v`$ has the prescribed component at $`v`$, its conjugate inverse transpose at $`\bar v`$, and identity components elsewhere. The matching condition requires a $`\sigma\ne1`$ in $`\mathrm{Gal}(E'/E)`$ and homomorphisms $`r\colon G\to\mathrm{GL}_n(E_w)`$ and $`r'\colon G'\to\mathrm{GL}_n(E'_u)`$ with the following properties.

- Each function is left and right invariant by its stated level and supported on finitely many cosets of the form $`gL_v`$.
- The two homomorphisms are left inverses of the respective split-place embeddings. The embeddings have identity components outside $`Z\cup\bar Z`$ and $`Z'\cup\bar Z'`$, respectively. The kernels of the homomorphisms consist of the elements with identity components throughout $`Z`$ and $`Z'`$, respectively, and $`Z`$ is finite.
- With $`\tau`$ the action $`g\mapsto{}^{\sigma}g`$ of $`\sigma`$ on $`G'`$ and $`M=(r')^{-1}(L_u)`$, one has $`\tau(k)\in M`$ if and only if $`k\in M`$ for every $`k\in G'`$. The subgroup $`M`$ is open and $`j^{-1}(M)=r^{-1}(L_w)`$.
- There is a subgroup $`B`$ of $`G'`$ with $`M\subseteq B\subseteq K_{Z'}`$, where the upper group, the [local level](../definitions/grh_local_level.md) at $`Z'`$, requires integral invertible components at the places in $`Z'`$. Let $`e`$ be the finite adele of $`E'`$ equal to $`1`$ on $`Z'`$ and $`0`$ elsewhere, and write $`\mathrm{N}_{\tau,m}(a)=a\tau(a)\cdots\tau^{m-1}(a)`$ for the [twisted norm](../definitions/grh_twisted_norm.md), with $`\mathrm{N}_{\tau,0}(a)=1`$. For every $`s\in B`$ with $`\mathrm{N}_{\tau,d}(s)=1`$, there is $`t\in B`$ with $`(1-e)t=(1-e)I`$ and $`e(t^{-1}s\tau(t))=eI`$ as matrix equations. At this same subgroup $`B`$, the pair $`f=F\circ r`$ and $`f'=F'_\phi\circ r'`$ is a [matching pair above](../definitions/grh_is_matching_pair_above.md) $`Z`$ for $`\sigma,\mu`$.

The last condition requires $`f'(k^{-1}\delta\tau(k))=f'(\delta)`$ for every $`k\in B`$ and $`\delta\in G'`$. For each characteristic polynomial $`P`$ arising from $`j(g)`$ with $`f(g)\ne0`$ or from $`\mathrm{N}_{\tau,d}(\delta)`$ with $`f'(\delta)\ne0`$, if $`P`$ is fixed coefficientwise by $`\sigma`$, there must exist $`z\in R[X]`$, where $`R=\mathbb A_{E',f}`$, satisfying the following conditions. Write $`D=\ker(\mu\circ N_{E'/E})\subset R^\times`$ and $`Z_d(z)=\prod_{i=0}^{d-1}\sigma^i(z)`$, with coefficientwise action on polynomials.

- $`(1-e)z=1-e`$. For every $`\gamma\in G'`$ with characteristic polynomial $`P`$, every $`m\in\mathbb N`$, and every $`A\in M_m(R)`$ with $`P(A)=0`$, the determinant $`\det(z(A))`$ lies in the image of $`D`$ in $`R`$. For every such $`\gamma`$ one also has

  $`\displaystyle \bigl(I+e(\gamma-I)\bigr) Z_d(z)(\gamma)^*=Z_d(z)(\gamma),`$

  where $`*`$ denotes conjugate transpose.

- For every $`\gamma,a\in G'`$ with $`\gamma`$ of characteristic polynomial $`P`$ and $`a((ez)(\gamma))^*=(ez)(\gamma)`$, one has $`f(g)=f'(a)`$ for every $`g\in G`$ satisfying $`j(g)=\gamma=\mathrm{N}_{\tau,d}(a)`$. Also, every $`\delta\in G'`$ with $`\mathrm{N}_{\tau,d}(\delta)=\gamma`$ and $`f'(\delta)\ne0`$ satisfies $`a^{-1}\delta\in B`$.

## Proof

Put $`q=|k_w|`$ and take $`\phi`$ to be the arithmetic Frobenius $`x\mapsto x^q`$ of $`k_u/k_w`$. The residue fields are finite, and the Frobenius of an extension of finite fields has order equal to the degree, so $`\mathrm{ord}(\phi)=[k_u:k_w]=d`$. Since $`d`$ is prime, $`\phi\ne1`$. Its fixed field is the image of $`k_w`$, by the description of the fixed points of an automorphism of a prime-degree field extension.

Every element of $`\mathrm{Gal}(E'/E)`$ fixes $`u`$. Indeed, since contraction of a finite place is invariant under base-field automorphisms, the conjugate prime still lies above $`w`$, and there is only one prime above $`w`$. Apply the existence of arithmetic Frobenius elements to the prime of $`\mathcal O_{E'}`$ corresponding to $`u`$ and the Galois action on the rings of integers. It supplies a $`\sigma\in\mathrm{Gal}(E'/E)`$ whose action on $`\mathcal O_{E'}`$ satisfies

```math
\mathrm{red}_u(\sigma x)=\phi(\mathrm{red}_u(x))\qquad(x\in\mathcal O_{E'}),
```

where here the reduction is on scalars. The exponent in the arithmetic Frobenius congruence is the norm of the prime $`w`$, which equals $`q`$ by the cardinality of the residue field at a finite place. Reduction $`\mathcal O_{E'}\to k_u`$ is surjective by surjectivity of reduction from the ring of integers to the local residue field. Since $`\phi\ne1`$, the displayed congruence implies $`\sigma\ne1`$ and shows that $`\sigma`$ lies outside the inertia group at $`u`$. An inertia element acts trivially on the quotient by the prime $`u`$, hence trivially on these reductions.

Take $`r`$ and $`r'`$ to be component evaluation $`g\mapsto g_w`$ and $`g\mapsto g_u`$. The result on [local retractions and the integral level at a split place with a unique place above it](grh_is_local_retraction_at_split.md) applies by the two split-place hypotheses and the uniqueness of $`u`$ above $`w`$. It supplies both retraction properties, including the support and kernel conditions, and identifies $`K_{Z'}`$ with $`B=(r')^{-1}(K_u)`$. Also, $`Z`$ is a finite singleton.

Let $`\sigma_u`$ denote the automorphism of $`E'_u`$ induced by $`\sigma`$, and let $`i_w\colon E_w\to E'_u`$ be the map induced by the specified inclusion $`E\to E'`$. Both act entrywise on matrices. By the localization of the Galois action on finite adelic unitary matrices and the componentwise definition of base change,

```math
r'(\tau(a))=(\sigma_u)_*r'(a),\qquad r'(j(g))=(i_w)_*r(g)\qquad(a\in G',\ g\in G).
```

Since local base change preserves and reflects integral general linear group membership, each of these local maps preserves and reflects membership in the corresponding integral general linear group. On integral matrices, reduction commutes with the map of completions, for both maps, with induced residue maps $`\phi`$ and $`\iota`$, respectively. Its compatibility on global integers is the Frobenius congruence above for $`\sigma_u`$ and the stated reduction hypothesis for $`i_w`$. Consequently $`r'(\tau(a))\in L_u`$ if and only if $`r'(a)\in L_u`$, since $`\phi`$ acts by an automorphism on matrices. Likewise $`r'(j(g))\in L_u`$ if and only if $`r(g)\in L_w`$, since entrywise application of the field embedding $`\iota`$ reflects equality with the identity matrix. Thus $`M`$ has the required invariance, $`j^{-1}(M)=r^{-1}(L_w)`$, and $`M\subseteq B`$. The continuity of the component map $`r'`$ and openness of the principal congruence subgroup $`L_u`$ make $`M`$ open.

Each inflated function vanishes off its integral subgroup. Multiplication on either side by an element of $`L_v`$ preserves membership in $`K_v`$ and leaves the reduction of an element of $`K_v`$ unchanged. This proves both invariances for each function. The image of $`K_v`$ in the space of cosets $`gL_v`$ is finite because a compact set meets only finitely many cosets of an open subgroup, since $`K_v`$ is compact and $`L_v`$ is open. The cosets on which the function has a nonzero value therefore form a finite set.

Apply the [existence of matching congruence levels for unitary base change](grh_exists_base_change_level.md) to $`\sigma\ne1`$ and the open standard [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0`$ of $`G`$. Its condition that the [step is unramified](../definitions/grh_is_step_unramified_at.md) at $`w`$ holds. For any place over $`w`$, uniqueness identifies it with $`u`$, where $`\sigma`$ lies outside inertia. For every local unit at that place, the norm followed by local idele insertion is killed by $`\mu`$, by the hypothesis on all $`x\in E_w^\times`$. Also the integral subgroup supported at $`w`$ and its conjugate is contained in $`K_0`$ by its definition as an intersection with $`K_0`$. The resulting family of levels therefore equals $`K_v`$ at each $`v\in Z'`$, by the last clause of that existence result applied at $`w`$. The subgroup obtained by imposing that family at $`Z'`$ is exactly $`K_{Z'}=B`$. The same result now shows that the [twisted cocycles split](../definitions/grh_cocycles_split.md) in $`B`$ for $`d,e,\tau`$, and supplies the matching pair above $`Z`$ at $`B`$ given by

```math
f_0=\mathbf 1_B\circ j,\qquad f'_0=\mathbf 1_B.
```

To verify twisted invariance of $`f'`$, fix $`k\in B`$ and $`\delta\in G'`$. Both $`r'(k)`$ and $`r'(\tau(k))`$ are integral invertible. Thus $`r'(k^{-1}\delta\tau(k))`$ belongs to $`K_u`$ exactly when $`r'(\delta)`$ does. If neither belongs, both function values are zero. Otherwise put $`x=\mathrm{red}_u(r'(k))`$ and $`y=\mathrm{red}_u(r'(\delta))`$. The reduction of the twisted conjugate is $`x^{-1}y\phi(x)`$. In the semidirect product, the element $`(x^{-1}y\phi(x),\phi)`$ is the conjugate of $`(y,\phi)`$ by $`(x^{-1},1)`$. The class function property of $`S`$ gives equality of the values, which remains true after complex conjugation.

For $`a\in B`$, all $`r'(\mathrm{N}_{\tau,m}(a))`$ are integral invertible, and for every $`m\in\mathbb N`$ one has

```math
(\mathrm{red}_u(r'(a)),\phi)^m
=\bigl(\mathrm{red}_u(r'(\mathrm{N}_{\tau,m}(a))),\phi^m\bigr).
```

Both assertions follow by induction. For $`m=0`$ both components are identities. The successor formula for the twisted norm is $`\mathrm{N}_{\tau,m+1}(a)=a\tau(\mathrm{N}_{\tau,m}(a))`$. The second factor on the right still has integral invertible component by preservation under $`\sigma_u`$. Its reduction is obtained by applying $`\phi`$ to the reduction at stage $`m`$. Multiplying by $`\mathrm{red}_u(r'(a))`$ on the left gives the first component of the semidirect product recursion, and its second component is $`\phi\phi^m`$.

It remains to verify the polynomial clauses for $`f,f'`$. If $`f(g)\ne0`$, then $`r(g)\in K_w`$, so $`j(g)\in B`$ by integral membership compatibility. If $`f'(\delta)\ne0`$, then $`\delta\in B`$ by definition. Thus the polynomials tested for $`f,f'`$ are among those tested for $`f_0,f'_0`$. For any tested $`\sigma`$-fixed $`P`$, choose the polynomial $`z`$ supplied by matching for $`f_0,f'_0`$. The conditions for $`z`$ to be a [norm root](../definitions/grh_is_norm_root.md) of $`P`$ depend only on the fixed data and $`P`$, so they apply unchanged. For every $`\gamma,a`$ satisfying the characteristic polynomial and root quotient conditions, the coset clause also transfers directly. If $`\mathrm{N}_{\tau,d}(\delta)=\gamma`$ and $`f'(\delta)\ne0`$, then $`f'_0(\delta)=1`$, and the indicator matching gives $`a^{-1}\delta\in B`$.

For the value clause, suppose $`j(g)=\gamma=\mathrm{N}_{\tau,d}(a)`$ for the same $`\gamma,a`$. The indicator matching gives $`\mathbf 1_B(j(g))=\mathbf 1_B(a)`$. If this common value is $`0`$, the membership compatibility for $`i_w`$ and the definition of $`B`$ give $`f(g)=f'(a)=0`$. If it is $`1`$, then $`r(g)\in K_w`$ and $`a\in B`$. The power identity at $`m=d`$, the equality $`\phi^d=1`$, and the reduction formula for base change give

```math
(\mathrm{red}_u(r'(a)),\phi)^d
=\bigl(\mathrm{red}_u(r'(j(g))),1\bigr)
=\bigl(\iota_*(\mathrm{red}_w(r(g))),1\bigr).
```

Since $`\phi`$ has order $`d`$ and fixed field $`\iota(k_w)`$, descent of $`S`$ to $`\Xi`$ gives $`S(\mathrm{red}_u(r'(a)),\phi)=\Xi(\mathrm{red}_w(r(g)))`$. Complex conjugation yields $`f(g)=f'(a)`$. This gives all the matching conditions at $`B`$. Together with the retractions, level conditions, and cocycle splitting already established, they give the claimed local matching for the chosen $`\phi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeLabel.lean#L58-L88)

```lean
/-- For a step E'/E inert at a split w, μ_w = 1, u split above w, and a class function S on
GL_n(k_u) ⋊ Gal(k_u/k_w) that is a Shintani lift of Ξ: for some σ ≠ 1 and φ, the inflated Ξ
and S(·, φ) match at principal level (`IsLocalMatching`). -/
lemma isLocalMatching_shintani {S : GalSemidirect (ResField w) _ n → ℂ} (c : IsClassFunction S) (L :
  DescendsTo S Ξ) : ∃ φ, IsLocalMatching μ {w} (atSplit hw) (atSplit hu) (localCongruence n w 0)
  (localCongruence n u 0) {()} (fun _ ↦ inflateConj Ξ.evalGL) fun _ ↦ inflateConj (S ⟨·, φ⟩) := by
  let φ := frobeniusAlgEquivOfAlgebraic (ResField w) (ResField u)
  obtain ⟨o : orderOf φ = _, ⟨⟩, σ, hσ⟩ := hq ▸ orderOf_frobeniusAlgEquivOfAlgebraic ..,
    (h u).2 rfl, IsArithFrobAt.exists_of_isInvariant (𝓞 E) Gal(E'/E) u.1
  have hφ := (o ▸ hμ.out).ne_one ∘ orderOf_eq_one_iff.2
  replace hσ (x : 𝓞 E') : φ x = ↑(σ • x) := .symm (by
    simpa [φ, card_ResField, ← Nat.card_eq_fintype_card] using! hσ x)
  have := by simpa [hσ, AlgEquiv.ext_iff, (algebraMap_ResField_surjective u).forall] using hφ
  obtain ⟨⟨m, -, l, -, m₁⟩, hs, R⟩ := exists_baseChange_level (n := n) (σ := σ) (by bound)
    isOpen_Kf, (h _).1 (below_comap σ u), isLocalRetraction_atSplit n h hu hw
  obtain ⟨-, -, coh, -, H⟩ := l _ _ (R.2.2.symm.trans (by ext; exact forall₂_congr (m₁ _
    (h · |>.1 · ▸ ⟨⟨σ, by simpa⟩, by simp [hD]⟩) (by simp) · · ▸ .rfl)))
  have N a ha m : ∃ h, (⟨reduceGL ⟨a.atPlace u, ha⟩, φ⟩ : GalSemidirect _ _ n) ^ m =
    ⟨reduceGL ⟨(twistedNorm (galoisGf σ) m a).atPlace u,
    h⟩, φ ^ m⟩ := m.rec (by simp [twistedNorm, ← OneMemClass.one_def]; rfl) fun m ⟨h, e⟩ ↦ by
    simp [pow_succ', twistedNorm_succ', *, reduceGL_map_locMap hs φ hσ]; rfl
  refine ⟨φ, σ, by bound, Gf.atPlace _, Gf.atPlace u, ⟨fun _ ↦ by constructor <;> exact
    ⟨(finite_quotient_image_of_isCompact isOpen_localCongruence (isCompact_Kw _)).subset fun q _ ↦
    ⟨_, by aesop, q.out_eq⟩, by simp +contextual⟩, ?_⟩, ?_,
    isOpen_localCongruence.preimage_of_continuous, _, ⟨fun _ ↦ (·.1), R.2.2.ge⟩, coh, fun _ _ ↦
    ⟨show ∀ k ∈ _, ∀ δ, (_ : _ → ℂ) (k⁻¹ * δ * galoisGf σ k) = _ from ?_, fun P c ↦ by
    peel 7 H P (by revert c; gcongr <;> simp +contextual); exact this.imp (fun C _ i e ↦ dite_congr
    (by simpa using congr($(C _ i e) ≠ 0))
      (fun _ ↦ congr(conj $(L _ ((fixed_eq_range_iff_ne_one (hq ▸ hμ.out)).2 hφ) _ _ rfl
      ((N ..).2.trans (by simp [o ▸ i ▸ e, reduceGL_map_locMap _ _ hR]; rfl)))).symm) (by simp)) (by
    simp; tauto)⟩⟩ <;> simp +contextual [EmbeddingLike.map_eq_one_iff, *, SetLike.ext_iff,
    reduceGL_map_locMap hs φ hσ, reduceGL_map_locMap _ _ hR, eq_ite_iff,
    Matrix.GeneralLinearGroup.ext_iff, fun δ x ↦ show S ⟨x⁻¹ * δ * x.map φ, φ⟩ = _ from c ⟨δ,
    φ⟩ (inl _), fun a h ↦ show reduceGL ⟨_, inv_mem h⟩ = _ from reduceGL.map_inv ⟨a, h⟩]
```
