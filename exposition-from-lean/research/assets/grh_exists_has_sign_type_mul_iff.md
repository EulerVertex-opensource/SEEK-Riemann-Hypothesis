---
type: lemma
title: "Change of signs: an orbit permutation (q,y,μ) ↦ (U_{y,μ}q, y, μ) that turns sign type εη_μ into sign type ε"
status: draft
source:
  kind: note
depends_on: [grh_adjoin_root_cm_presentation, grh_exists_eq_principal_idele_mul_norm, grh_exists_eigenbasis_diag_form]
uses_definitions: [grh_marked_triple, grh_has_sign_type, grh_is_elliptic_similitude, grh_numbered_roots, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_hasSignType_mul_iff"
  module: "Lib.LocalGL.TraceFormula.ChangingSigns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/ChangingSigns.lean"
  lines: "105-145"
  statement_hash: "3ab290b7056e"
  proof_hash: "5e5553f2514f"
---

## Statement

Setting. $`E`$ is a CM number field with a CM type. For each infinite place $`w`$ there is a chosen embedding $`\Phi_w\colon E\to\mathbb C`$ that induces $`w`$. Write $`^*`$ for complex conjugation on $`E`$. The same symbol denotes the induced involution on the ring of finite adeles $`\mathbb A_{E,f}`$; it is the continuous extension of conjugation. $`A^{\mathsf H}`$ denotes the conjugate transpose of a matrix $`A`$. $`n`$ is a finite index type, $`Z`$ is a type and $`K\le\mathrm{GL}_n(\mathbb A_{E,f})`$ is a subgroup. $`\iota_f\colon\mathrm{GL}_n(E)\to\mathrm{GL}_n(\mathbb A_{E,f})`$ is the diagonal embedding. $`\mathrm{GL}_n(E)`$ acts on [marked triples](../definitions/grh_marked_triple.md) $`(q,y,\mu)\in(\mathrm{GL}_n(\mathbb A_{E,f})/K)\times\mathrm{GL}_n(E)\times Z`$ by $`g\cdot(q,y,\mu)=(\iota_f(g)q,\,gyg^{-1},\,\mu)`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$.

Numbered roots. Let $`t\colon E\to\mathbb C`$ be an embedding and $`P\in E[X]`$. The [chosen numbering](../definitions/grh_numbered_roots.md) $`\alpha_{t,P}\colon n\hookrightarrow\mathbb C`$ is a fixed injection. If some injection $`r\colon n\hookrightarrow\mathbb C`$ has $`\mathrm{roots}(P^t)=\{r(i):i\in n\}`$ as multisets, it is chosen among those injections. This happens exactly when $`P^t`$ has $`|n|`$ roots counted with multiplicity and all of them are distinct. Otherwise it is an arbitrary fixed injection. For $`y\in\mathrm{GL}_n(E)`$ with characteristic polynomial $`P_y`$, put $`r_{w,i}=\alpha_{\Phi_w,P_y}(i)`$. These nodes are always pairwise distinct. For a sign family $`\varepsilon\colon V_E^\infty\to(n\to\{\pm1\})`$, let $`p^\varepsilon_w\in\mathbb C[X]`$ be the Lagrange interpolant on these nodes with $`p^\varepsilon_w(r_{w,i})=\varepsilon_w(i)`$.

For $`\nu\in\mathbb Q`$ and $`\beta\in M_n(E)`$, the statement that $`y`$ [is an elliptic similitude](../definitions/grh_is_elliptic_similitude.md) of $`\beta`$ with multiplier $`\nu`$ means all of the following:

- $`P_y`$ is irreducible;
- $`\nu\ne0`$;
- $`y^{\mathsf H}\beta y=\nu\beta`$;
- for every $`w`$, every root $`r`$ of $`P_y^{\Phi_w}`$ satisfies $`r\bar r=\nu`$.

For $`F\subseteq M_n(\mathbb A_{E,f})`$ and $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$, the statement that $`y`$ [has sign type](../definitions/grh_has_sign_type.md) $`\varepsilon`$ (multiplier $`\nu`$, Gram set $`F`$, at $`x`$) means that there is $`\beta\in M_n(E)`$ with all of the following:

- $`y`$ is an elliptic similitude of $`\beta`$ with multiplier $`\nu`$;
- $`x^{\mathsf H}\beta x\in F`$, where $`\beta`$ is viewed in $`M_n(\mathbb A_{E,f})`$;
- for every $`w`$, $`\beta^{\Phi_w}\,p^\varepsilon_w(y^{\Phi_w})`$ is a positive definite Hermitian complex matrix.

Theorem. Let $`\eta\colon Z\to(V_E^\infty\to(n\to\{\pm1\}))`$ satisfy $`\prod_w\prod_i\eta_\mu(w,i)=1`$ for every $`\mu`$. Then for every $`K`$ there is a permutation $`e`$ of the set of $`\mathrm{GL}_n(E)`$-orbits of marked triples with the following property. For every $`y\in\mathrm{GL}_n(E)`$ and $`\mu\in Z`$ there is $`U\in\mathrm{GL}_n(\mathbb A_{E,f})`$ such that:

1. for all $`\nu\in\mathbb Q`$, all $`\varepsilon`$, all $`F\subseteq M_n(\mathbb A_{E,f})`$ and all $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$: $`y`$ has sign type $`\varepsilon\eta_\mu`$ (multiplier $`\nu`$, Gram set $`F`$, at $`x`$) if and only if $`y`$ has sign type $`\varepsilon`$ (multiplier $`\nu`$, Gram set $`F`$, at $`Ux`$), where $`\varepsilon\eta_\mu`$ is the pointwise product;
2. for every $`z\in\mathrm{GL}_n(E)`$ with $`yz=zy`$, $`\iota_f(z)`$ commutes with $`U`$;
3. for every $`q\in\mathrm{GL}_n(\mathbb A_{E,f})/K`$, $`e[(q,y,\mu)]=[(Uq,y,\mu)]`$.

## Proof

Notation. $`Y=\iota_f(y)`$ is $`y`$ viewed in $`M_n(\mathbb A_{E,f})`$. For brevity, write $`S(\varepsilon,\nu,y,F,x)`$ for the statement that $`y`$ has sign type $`\varepsilon`$ (multiplier $`\nu`$, Gram set $`F`$, at $`x`$), and $`\mathcal E(\nu,y,\beta)`$ for the statement that $`y`$ is an elliptic similitude of $`\beta`$ with multiplier $`\nu`$.

Key lemma. Fix $`P\in E[X]`$ and $`\mu\in Z`$. There is $`\upsilon\in\mathbb A_{E,f}[X]`$ with the following property. For every $`y`$ with $`P_y=P`$, the matrix $`\upsilon(Y)`$ is invertible, and for all $`\nu,\varepsilon,F,x`$ we have $`S(\varepsilon\eta_\mu,\nu,y,F,x)\Leftrightarrow S(\varepsilon,\nu,y,F,\upsilon(Y)x)`$.

Proof of the key lemma. Suppose no $`\upsilon`$ works. In particular $`\upsilon=1`$ fails. $`U=1`$ is the only unit with $`U=1(Y)`$, so some $`z`$ with $`P_z=P`$ and some $`\nu_0,\varepsilon,F,x`$ make exactly one side of $`S(\varepsilon\eta_\mu,\nu_0,z,F,x)\Leftrightarrow S(\varepsilon,\nu_0,z,F,x)`$ true. The true side gives $`\beta_0`$ with $`\mathcal E(\nu_0,z,\beta_0)`$. Hence:

- $`P`$ is irreducible;
- $`P`$ is separable, since $`\mathrm{char}E=0`$;
- $`\deg P=|n|\ge1`$;
- $`\nu_0\ne0`$.

So $`P^{\Phi_w}`$ has $`|n|`$ distinct roots. The numbering $`\alpha_{\Phi_w,P}`$ therefore enumerates them, and $`r_{w,i}`$ is a genuine root, by the numbered roots of the characteristic polynomial after base change. The nodes depend only on $`(w,P)`$, so they are the same for every $`y`$ with $`P_y=P`$.

Every root of $`P^{\Phi_w}`$ satisfies $`r\bar r=\nu_0`$. Let $`\sigma\colon E\to\mathbb C`$ be any embedding, and write $`v_\sigma`$ for the infinite place it induces. Since the chosen embedding of an infinite place agrees up to complex conjugation, $`\sigma`$ is $`\Phi_{v_\sigma}`$ or its conjugate. In the second case the roots of $`P^\sigma`$ are the conjugates of those of $`P^{\Phi_{v_\sigma}}`$, so $`r\bar r=\nu_0`$ still holds.

Let $`L=E[X]/(P)`$, write $`[q]_P`$ for the class of $`q\in E[X]`$ in $`L`$, and let $`\theta=[X]_P`$ be the root. The [finite-adele presentation of a CM extension generated by a root](grh_adjoin_root_cm_presentation.md) gives:

- $`L`$ is CM;
- $`\theta\theta^*=\nu_0`$;
- the $`\mathbb A_{E,f}`$-algebra map $`\varepsilon_L\colon\mathbb A_{E,f}[X]\to\mathbb A_{L,f}`$, $`X\mapsto\theta`$, is surjective with kernel $`(P)`$;
- $`\varepsilon_L(q)`$ is the image of $`[q]_P`$ for $`q\in E[X]`$;
- if $`[c]_P=\theta^*`$, then $`\varepsilon_L(q^*\circ c)=\varepsilon_L(q)^*`$.

Embeddings of $`L`$. Let $`\varphi_{w,i}\colon L\to\mathbb C`$ be the embedding extending $`\Phi_w`$ with $`\theta\mapsto r_{w,i}`$. This is legitimate because $`r_{w,i}`$ is a root of $`P^{\Phi_w}`$. The map $`(w,i)\mapsto v_{\varphi_{w,i}}`$ is injective. Suppose $`v_{\varphi_{w',i'}}=v_{\varphi_{w,i}}`$. Since two embeddings induce the same infinite place exactly when they are equal or complex conjugate, $`\varphi_{w',i'}=\varphi_{w,i}`$ or $`\varphi_{w',i'}=\overline{\varphi_{w,i}}`$.

- Restricting to $`E`$ gives $`\Phi_{w'}=\Phi_w`$ or $`\overline{\Phi_w}`$. Taking induced places, and using that $`\Phi_w`$ induces $`w`$, gives $`w'=w`$.
- The conjugate case would give $`\overline{\Phi_w}=\Phi_w`$, which is impossible because $`E`$ is totally complex.
- So $`\varphi_{w,i'}=\varphi_{w,i}`$. Hence $`r_{w,i'}=r_{w,i}`$, and $`i'=i`$ by injectivity of the numbered roots.

For $`v`$ an infinite place of $`L`$, set $`s(v)=\prod_{(w,i):\,v_{\varphi_{w,i}}=v}\eta_\mu(w,i)`$. By the fiberwise product and the hypothesis on $`\eta`$, $`\prod_v s(v)=\prod_{w,i}\eta_\mu(w,i)=1`$.

Apply part 1 of the [finite idele norm factorization for CM fields](grh_exists_eq_principal_idele_mul_norm.md) to $`L`$, with its default CM type and $`t=1`$ (note $`1^*=1`$). This gives $`a\in L^\times`$ and $`\zeta\in\mathbb A_{L,f}^\times`$ with:

- (i) $`0< s(v_\varphi)\,\varphi(a)`$ in the complex order, for every $`\varphi\colon L\to\mathbb C`$;
- (ii) $`1=a\zeta\zeta^*`$.

Write $`a=[\delta]_P`$ with $`\delta\in E[X]`$, and choose $`c\in E[X]`$ with $`[c]_P=\theta^*`$. By injectivity, $`s(v_{\varphi_{w,i}})=\eta_\mu(w,i)`$. Also $`\varphi_{w,i}(a)=\delta^{\Phi_w}(r_{w,i})`$. So (i) says that $`\eta_\mu(w,i)\,\delta^{\Phi_w}(r_{w,i})`$ is real and positive. By surjectivity of $`\varepsilon_L`$, pick $`g\in\mathbb A_{E,f}[X]`$ with $`\varepsilon_L(g)=\zeta^{-1}`$. We show $`\upsilon=g`$ works, which contradicts the assumption.

Fix $`y`$ with $`P_y=P`$.

(a) The lift $`\psi`$. By Cayley–Hamilton, $`P(Y)=0`$, so $`\ker\varepsilon_L\subseteq\ker(\mathrm{ev}_Y)`$. Hence there is a ring map $`\psi\colon\mathbb A_{L,f}\to M_n(\mathbb A_{E,f})`$ with $`\psi\circ\varepsilon_L=\mathrm{ev}_Y`$. Put $`U=\psi(\zeta^{-1})`$. It is a unit, $`U=g(Y)`$, and $`\psi(a)=\delta(Y)`$.

(b) The matrix $`D`$. Let $`D=\delta(y)\in M_n(E)`$. Since $`[\delta]_P\ne0`$, $`P\nmid\delta`$. As $`P`$ is irreducible, $`P`$ and $`\delta`$ are coprime, so $`D`$ is invertible by invertibility of a polynomial in a matrix via coprimality. Also $`D`$ commutes with $`y`$.

(c) Matching witnesses. $`\beta\mapsto\beta D`$ is a bijection of $`M_n(E)`$. For each $`\beta`$ we show that the conditions for $`S(\varepsilon,\nu,y,F,Ux)`$ with witness $`\beta`$ are equivalent to the conditions for $`S(\varepsilon\eta_\mu,\nu,y,F,x)`$ with witness $`\beta D`$. The two existentials then agree.

- Elliptic condition. Irreducibility and the root condition do not involve $`\beta`$. Because $`D`$ commutes with $`y`$, $`y^{\mathsf H}(\beta D)y=(y^{\mathsf H}\beta y)D`$, and $`D`$ is invertible. So $`\mathcal E(\nu,y,\beta)\Leftrightarrow\mathcal E(\nu,y,\beta D)`$. Assume this from now on.
  Then $`\nu=\nu_0`$: $`P`$ has a root $`r`$ under $`\Phi_w`$, and $`r\bar r`$ equals both $`\nu`$ and $`\nu_0`$. Alternatively, apply the [presentation](grh_adjoin_root_cm_presentation.md) again with $`\nu`$, which gives $`\theta\theta^*=\nu`$.

- $`F`$-condition. Since $`[\nu-Xc]_P=\nu-\theta\theta^*=0`$, the relation $`\psi\circ\varepsilon_L=\mathrm{ev}_Y`$ gives $`\nu\cdot1=Y\,c(Y)`$. Combined with $`y^{\mathsf H}\beta y=\nu\beta`$ and $`\nu\ne0`$, this gives $`y^{\mathsf H}\beta=\beta\,c(y)`$. Transport $`\beta`$ to $`M_n(\mathbb A_{E,f})`$; this step is compatible with $`^*`$, since the diagonal embedding commutes with conjugation and entrywise ring maps commute with the congruence $`z^{\mathsf H}Bz`$.
  Let $`q\in\mathbb A_{E,f}[X]`$. By the star of a polynomial evaluated in an algebra, $`q(Y)^{\mathsf H}=q^*(Y^{\mathsf H})`$. Since polynomial evaluation preserves matrix intertwining, applied to $`\beta\,c(Y)=Y^{\mathsf H}\beta`$, we get $`q(Y)^{\mathsf H}\beta=\beta\,(q^*\circ c)(Y)`$. By the last clause of the presentation, $`\psi(u)^{\mathsf H}\beta=\beta\,\psi(u^*)`$ for every $`u\in\mathbb A_{L,f}`$.
  Hence $`U^{\mathsf H}\beta U=\beta\,\psi((\zeta^{-1})^*\zeta^{-1})=\beta\,\psi((\zeta\zeta^*)^{-1})`$. By (ii) this equals $`\beta\,\psi(a)=\beta D`$.
  By the Gram matrix identity for a product, $`(Ux)^{\mathsf H}\beta(Ux)=x^{\mathsf H}(\beta D)x`$. So the two $`F`$-memberships coincide.

- Positivity at $`w`$. Put $`B=\beta^{\Phi_w}`$ and $`G=y^{\Phi_w}`$. The [diagonal Gram form in an eigenbasis of an elliptic similitude](grh_exists_eigenbasis_diag_form.md), applied with $`\sigma=\mathrm{id}`$ (it needs the elliptic condition), gives $`d\in\mathbb C^n`$ such that for every $`q`$, $`B\,q(G)`$ is positive definite $`\Leftrightarrow`$ $`0< d_i\,q(r_{w,i})`$ for all $`i`$.
  Now $`(\beta D)^{\Phi_w}\,p^{\varepsilon\eta_\mu}_w(G)=B\,(\delta^{\Phi_w}p^{\varepsilon\eta_\mu}_w)(G)`$. By the evaluation of the Lagrange interpolant at a node, this is positive definite $`\Leftrightarrow`$ $`0<(d_i\varepsilon_w(i))\cdot(\eta_\mu(w,i)\,\delta^{\Phi_w}(r_{w,i}))`$ for all $`i`$.
  The second factor is $`>0`$, so this is $`\Leftrightarrow`$ $`0< d_i\varepsilon_w(i)`$ for all $`i`$. That is exactly positive definiteness of $`B\,p^\varepsilon_w(G)`$.

This contradicts the assumption, so the key lemma holds. $`\square`$

Conclusion. For each $`(P,\mu)`$ choose $`\upsilon_{P,\mu}`$ by the key lemma, and set $`U(y,\mu)=\upsilon_{P_y,\mu}(Y)\in\mathrm{GL}_n(\mathbb A_{E,f})`$.

(1) This is the key lemma applied with $`P=P_y`$.

Equivariance. Let $`g\in\mathrm{GL}_n(E)`$. Then $`P_{gyg^{-1}}=P_y`$, so both $`U`$'s come from the same polynomial $`\upsilon`$. Polynomial evaluation preserves matrix intertwining, applied to $`\iota_f(g)Y=\iota_f(gyg^{-1})\iota_f(g)`$, gives $`\iota_f(g)\,U(y,\mu)=U(gyg^{-1},\mu)\,\iota_f(g)`$.

(2) If $`zy=yz`$, then $`zyz^{-1}=y`$, and equivariance gives $`\iota_f(z)U=U\iota_f(z)`$.

(3) Define $`f(q,y,\mu)=(U(y,\mu)q,y,\mu)`$ on marked triples. It is a bijection, with inverse given by $`U(y,\mu)^{-1}`$. Equivariance gives $`f(g\cdot t)=g\cdot f(t)`$. Since $`f`$ is injective, $`g\cdot t=t'\Leftrightarrow g\cdot f(t)=f(t')`$. So $`f`$ preserves the orbit relation in both directions. It descends to a permutation $`e`$ of the orbits with $`e[t]=[f(t)]`$, which is (3). $`\square`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/ChangingSigns.lean#L105-L145)

```lean
/-- Change of signs. If each η_μ has product 1, some permutation of the GL_n(E)-orbits of
triples has the form (q, y, μ) ↦ (Uq, y, μ), where U ∈ GL_n(𝔸_f) depends on y, μ only,
commutes with the centraliser of y in GL_n(E), and (x, y) has type εη_μ iff (Ux, y) has type
ε. -/
lemma exists_hasSignType_mul_iff (η : Z → InfinitePlace E → n → _) (hη : ∀ μ, ∏ w, ∏ i,
  η μ w i = 1) K : ∃ e : Perm (orbitRel.Quotient (GL n E) (MarkedTriple K Z)), ∀ y μ, ∃ U,
  (∀ ν ε F x, HasSignType (ε * η μ) ν y F x ↔ HasSignType ε ν y F (U * x)) ∧
  (∀ z, Commute y z → Commute (toFinGL z) U) ∧ ∀ q, e ⟦(q, y, μ)⟧ = ⟦(U • q, y, μ)⟧ := by
  have h P μ : ∃ υ : (𝔸f E)[X], ∀ y, y.1.charpoly = P → ∃ U, U.1 = υ.aeval (y.1.map (↑)) ∧
    ∀ ν ε F x, HasSignType (ε * η μ) ν y F x ↔ HasSignType ε ν y F (U * x)
  by_contra H
  obtain ⟨z, rfl, ν, _⟩ := by simpa using (H ⟨1, ·⟩)
  have hP : Fact (Irreducible z.1.charpoly) := ⟨by grind⟩
  obtain ⟨_, -, sj, ker, hev, _⟩ :=
    adjoinRoot_cm_presentation z.1.charpoly_monic ν (by grind [Φ_eq_or ·]) rfl rfl
  let φ w i := lift _ _ (by simpa using isRoot_numberedRoots hP.1.separable (Φ w) i)
  obtain ⟨⟨c, _⟩, ⟨⟨δ⟩, _, a⟩, υ, hs, hυ⟩ := (star (root z.1.charpoly)).mk_surjective,
    @(@exists_eq_principalIdele_mul_norm _ _ ⟨⟩).1 1 (by simp) (∏ (w) (i) with InfinitePlace.mk
    (φ w i) = ·, η μ w i) (by rw [prod_fiberwise, prod_product, hη])
  refine H ((sj ↑υ⁻¹).imp fun g hg y e ↦ ?_)
  obtain ⟨d, ψ, K⟩ := isUnit_aeval_iff_isCoprime.2 (e ▸ hP.1.coprime_iff_not_dvd.2
    (left_ne_zero_of_mul_eq_one a ∘ mk_eq_zero.2)), (liftOfSurjective _ sj).3.surjective ⟨(aeval
    (toFinGL y).1).1, by simp [LE.le, ker, dvd_def, ← e, ← charpoly_map, aeval_self_charpoly]⟩
  simp [liftOfRightInverse, RingHom.ext_iff] at K
  use υ⁻¹.map ψ, by simp [← K, *], fun ν ε F x ↦ .symm (d.unit.mulRight.exists_congr
    fun β ↦ .trans (and_congr_right fun h ↦ congr($(gram_mul_of_gram_eq ?_ rfl) ∈ F).to_iff.and ?_)
    (and_congr_left'
    (by rw [IsEllipticSimilitude, IsEllipticSimilitude, ← d.mul_left_inj]; simp [aeval_semiconj])))
  have a := congr((toFinGL y).1ᴴ * β.map (algebraMap ..) * $(hev (C ν.cast - X * c) ▸ K _))
  simp [mul_sub, ← mul_assoc, @algebraMap_eq_smul_one (𝔸f E), eq_sub_iff_add_eq, h.2, *,
    ← map_conjTranspose_mul_mul, -aeval_map_algebraMap,
    (adjoinRoot_cm_presentation z.1.charpoly_monic ν (by grind [Φ_eq_or ·]) ..).2] at a
  simp [← hg, K, ← star_eq_conjTranspose, star_aeval, ← aeval_comp,
    ← aeval_semiconj (y := star _) a, -aeval_map_algebraMap]
  simpa [← K, *, -hυ] using! congr(_ * ψ $(div_eq_of_eq_mul'' hυ))
  choose _ _ _ K using (exists_eigenbasis_diag_form h · 1)
  simp [*, ← map_mul, -interpolate_apply, eval_interpolate_univ_node]; peel with w i
  erw [← mul_pos_iff_of_pos_right (hs rfl (φ w i)), prod_eq_single (w, i), lift_mk] <;>
    simp [AdjoinRoot.ringHom_ext_iff, φ] <;> grind [InfinitePlace.mk_eq_iff, mk_Φ]
  choose υ U hU h using h
  have hz z y μ : SemiconjBy (toFinGL z) (U _ μ y rfl) (U _ μ (z * y * z⁻¹) rfl) :=
    .units_of_val (by simpa [hU, -mul_assoc] using! aeval_semiconj (by simp) _)
  use Quotient.congr (prodCongrLeft fun (y, μ) ↦ toPerm (U _ μ y rfl)) fun _ _ ↦ exists_congr
    fun _ ↦ (apply_eq_iff_eq _).symm.trans (Eq.congr_left congr(($((hz ..).map (toPermHom ..)) _,
    _)).symm), fun _ _ ↦ ⟨_, h _ _ _ rfl, by grind [Commute, mul_inv_cancel_right], by tauto⟩
```
