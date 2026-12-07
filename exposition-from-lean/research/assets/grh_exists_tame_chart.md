---
type: lemma
title: "Existence of a tame Kummer chart with prescribed ramification index"
status: draft
source:
  kind: note
depends_on: [grh_exists_chart_of_pow_mul_eq_neg, lib_witt_vectors_char_p_components, lib_cyclotomic_unramified_frobenius]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_tame_chart, grh_is_local_galois, grh_is_pro_galois, grh_eps_tilt, grh_fixes_lambda, grh_fixes_theta_z, grh_is_chart_of, grh_int_qp_bar, lib_tilt_oc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.exists_tameChart"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "124-159"
  statement_hash: "2c1277a699d6"
  proof_hash: "0792cd027dd6"
---

## Statement

Let $`p,e\in\mathbb N`$ with $`p`$ prime, and let $`\Gamma`$ be a group equipped with a homomorphism of open image $`j\colon\Gamma\to G_p`$, where $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Assume that $`j`$ is surjective. Let $`f\in\mathbb N_{>0}`$ satisfy $`p\nmid f`$ and $`e\mid p^f-1`$. Then there exists a [tame Kummer chart](../definitions/grh_tame_chart.md) $`d`$ on $`\Gamma`$ whose ramification index is $`e`$. The subtraction is in $`\mathbb N`$ and agrees with ordinary subtraction since $`p^f\ge 2`$.

## Proof

Put $`N=p^f-1`$, let $`I\subseteq G_p`$ be inertia, and put $`\Lambda=W(\mathbb F_{p^f})`$, where $`\mathbb F_{p^f}`$ is the subfield of $`\mathcal O^\flat`$ cut out by $`x^{p^f}=x`$. Write $`[x]`$ for the Teichmüller lift and $`x^\sharp=\theta([x])`$ for the untilt of $`x\in\mathcal O^\flat`$. The integer $`N`$ is positive and $`p\nmid N`$. Since $`e\mid N`$, we have $`e>0`$ and $`p\nmid e`$.

Since $`\overline{\mathbb Q}_p`$ is algebraically closed, choose $`\varpi\in\overline{\mathbb Q}_p`$ with $`\varpi^e=p`$. It is nonzero, and $`\lVert\varpi\rVert^e=\lVert p\rVert<1`$ because the prime has norm less than one, so its image in $`\mathbb C_p`$ lies in $`\mathcal O_C`$. Apply [the existence of a chart from a factorization](grh_exists_chart_of_pow_mul_eq_neg.md) of $`-p`$ to this image and the unit $`-1`$ of $`\mathcal O_C`$. Its input equation is $`\varpi^e(-1)=-p`$. The constant power series $`-1`$ is a unit and its image under the evaluation map followed by $`\theta`$ is $`-1`$, so the chart existence lemma gives a chart $`c`$ with degree parameter $`f`$, ramification index $`e`$, and chart pseudo-uniformizer $`\varpi^\flat\in\mathcal O^\flat`$ satisfying $`(\varpi^\flat)^\sharp=\varpi`$ in $`\mathcal O_C`$. Write $`z`$ for the chart coordinate; by the chart condition, $`z=[\varpi^\flat]`$ in $`A_{\inf}`$. In particular, $`\theta(z)=\varpi`$. Since $`\mathbb F_{p^f}`$ has enough $`N`$-th roots of unity and $`e\mid N`$, there is a primitive $`e`$-th root $`a\in\mathbb F_{p^f}`$.

For any $`v\in\mathcal O^\flat`$ with $`(v^\sharp)^e=((\varpi^\flat)^\sharp)^e`$, there exists $`t\in\Gamma`$ such that $`j(t)\in I`$ and $`j(t)\cdot z=[v]`$. To see this, note first that $`G_p`$ is a [local Galois group](../definitions/grh_is_local_galois.md) for $`\overline{\mathbb Q}_p/\mathbb Q_p`$ at the [valuation ring](../definitions/grh_int_qp_bar.md) $`\mathcal O_{\overline{\mathbb Q}_p}`$: it is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\overline{\mathbb Q}_p/\mathbb Q_p`$, every $`g\in G_p`$ preserves the $`p`$-adic norm $`\lVert\cdot\rVert`$ and hence stabilizes $`\mathcal O_{\overline{\mathbb Q}_p}`$, and $`\mathcal O_{\overline{\mathbb Q}_p}\cap\mathbb Q_p=\mathbb Z_p`$ is a discrete valuation ring with uniformizer $`p`$ and finite residue field $`\mathbb F_p`$. Since every $`x\in\overline{\mathbb Q}_p`$ has open stabilizer in $`G_p`$, the map $`g\mapsto g(x)`$ is locally constant for the discrete topology on $`\overline{\mathbb Q}_p`$, so for any condition on $`g(x)`$ the set of $`g\in G_p`$ satisfying it is closed. In particular, $`I=\{g\in G_p : \forall x\in\mathcal O_{\overline{\mathbb Q}_p},\ \lVert g(x)-x\rVert<1\}`$ is an intersection of closed sets, hence closed in the compact group $`G_p`$.

Next, for every positive integer $`m`$, inertia $`I`$ acts transitively on the $`m`$-th roots of $`p`$ in $`\overline{\mathbb Q}_p`$. Indeed, let $`x,y\in\overline{\mathbb Q}_p`$ satisfy $`x^m=y^m=p`$, and put $`T=\{w\in\overline{\mathbb Q}_p : w^m=p\}`$, so $`|T|\le m`$. Because $`I`$ fixes $`p`$, the orbit $`I\cdot x`$ lies in $`T`$; since $`\mathrm{Stab}_I(x)=I\cap\mathrm{Stab}_{G_p}(x)`$ is open in the compact group $`I`$, this orbit is finite and nonempty of size $`k=|I\cdot x|=[I:\mathrm{Stab}_I(x)]\ge 1`$. The product $`P=\prod_{w\in I\cdot x} w\in\overline{\mathbb Q}_p^\times`$ is fixed by $`I`$, so $`V=\mathrm{Stab}_{G_p}(P)`$ is an open subgroup of $`G_p`$ containing $`I`$, and $`P`$ lies in the finite extension $`K'=\overline{\mathbb Q}_p^V`$ of $`\mathbb Q_p`$. If $`f'`$ is the residue degree of $`K'/\mathbb Q_p`$ and $`\varphi\in G_p`$ is an arithmetic Frobenius, then $`\varphi^{f'}`$ differs from a Frobenius of $`K'`$ by an element of $`I\le V`$, so $`\varphi^{f'}\in V`$; since $`\{\varphi^r h : r\in\mathbb N,\ h\in I\}`$ is dense in $`G_p`$ and $`V`$ is open with $`I\le V`$, the cosets $`\varphi^r V`$ for $`0\le r< f'`$ cover $`G_p/V`$, giving $`e(K'/\mathbb Q_p)f'=[G_p:V]\le f'`$ and hence $`e(K'/\mathbb Q_p)=1`$. Thus $`p`$ remains a uniformizer of $`K'`$, so $`\lVert P\rVert=\lVert p\rVert^d`$ for some $`d\in\mathbb Z`$. As every element of $`I`$ preserves $`\lVert\cdot\rVert`$, we obtain $`\lVert x\rVert^k=\lVert P\rVert=\lVert p\rVert^d=\lVert x\rVert^{md}`$. Since $`\lVert x\rVert^m=\lVert p\rVert\in(0,1)`$, we have $`0<\lVert x\rVert<1`$, forcing $`k=md`$ and hence $`m\mid k`$. Combining this with $`1\le k\le |T|\le m`$ gives $`k=m=|T|`$, so $`I\cdot x=T`$ and in particular $`y\in I\cdot x`$.

Now fix $`v\in\mathcal O^\flat`$ with $`(v^\sharp)^e=((\varpi^\flat)^\sharp)^e`$, and for each $`n\in\mathbb N`$ set $`x_n=((\varpi^\flat)^{1/p^n})^\sharp`$ and $`y_n=(v^{1/p^n})^\sharp`$ in $`\mathcal O_C`$. By multiplicativity of untilting, $`x_{n+1}^p=x_n`$, $`y_{n+1}^p=y_n`$, and

```math
x_n^{p^n e}=((\varpi^\flat)^\sharp)^e=\varpi^e=p=(v^\sharp)^e=y_n^{p^n e}
```

in $`\mathbb C_p`$. Since $`X^{p^n e}-p\in\overline{\mathbb Q}_p[X]`$ is monic and $`\overline{\mathbb Q}_p`$ is algebraically closed, it splits completely over $`\overline{\mathbb Q}_p`$, so $`x_n`$ and $`y_n`$ lie in the image of the embedding $`\overline{\mathbb Q}_p\hookrightarrow\mathbb C_p`$; write $`u_n,v_n\in\overline{\mathbb Q}_p`$ for their unique preimages, which satisfy $`u_n^{p^n e}=v_n^{p^n e}=p`$, $`u_{n+1}^p=u_n`$, and $`v_{n+1}^p=v_n`$. For each $`n\in\mathbb N`$, put $`S_n=\{g\in I : g(u_n)=v_n\}`$. Each $`S_n`$ is closed in the compact group $`G_p`$ (hence compact), being the intersection of the closed subgroup $`I`$ with the closed set $`\{g\in G_p : g(u_n)=v_n\}`$. The sets $`S_n`$ are nested ($`S_{n+1}\subseteq S_n`$) because $`g(u_{n+1})=v_{n+1}`$ implies $`g(u_n)=g(u_{n+1}^p)=g(u_{n+1})^p=v_{n+1}^p=v_n`$, and each $`S_n`$ is nonempty by the inertia transitivity above applied with $`m=p^n e>0`$. By compactness of $`S_0`$, the intersection $`\bigcap_{n\in\mathbb N} S_n`$ is nonempty; pick $`g\in\bigcap_{n\in\mathbb N} S_n`$. Then $`g\in I`$, and compatibility of the $`G_p`$-action on $`\mathbb C_p`$ with $`\overline{\mathbb Q}_p\hookrightarrow\mathbb C_p`$ gives $`g\cdot x_n=y_n`$ in $`\mathcal O_C`$ for all $`n\in\mathbb N`$. In $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$, the $`n`$-th coordinate of any $`w\in\mathcal O^\flat`$ is the reduction of $`(w^{1/p^n})^\sharp`$ modulo $`p\mathcal O_C`$, and $`G_p`$ acts coordinatewise modulo $`p\mathcal O_C`$; thus $`g\cdot\varpi^\flat`$ and $`v`$ have the same $`n`$-th coordinate for every $`n\in\mathbb N`$, so $`g\cdot\varpi^\flat=v`$ in $`\mathcal O^\flat`$. Since the action of $`G_p`$ on $`A_{\inf}=W(\mathcal O^\flat)`$ commutes with Teichmüller lifts, we get $`g\cdot z=g\cdot[\varpi^\flat]=[g\cdot\varpi^\flat]=[v]`$. Surjectivity of $`j`$ yields $`t\in\Gamma`$ with $`j(t)=g`$, so $`j(t)\in I`$ and $`j(t)\cdot z=[v]`$.

Let $`\mu_N`$ be the $`N`$-th roots of unity in $`\overline{\mathbb Q}_p`$. In the [compatible-sequence description of the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), an element $`a`$ corresponds to the sequence $`a_n=(a^{1/p^n})^\sharp`$, with $`a_{n+1}^p=a_n`$. The condition $`a\in\mathbb F_{p^f}^{\times}`$ is equivalent to $`a^N=1`$, so it corresponds exactly to sequences with every $`a_n\in\mu_N`$: multiplication is coordinatewise, and $`X^N-1`$ already splits over $`\overline{\mathbb Q}_p`$. Since $`p\nmid N`$, raising to the $`p`$-th power permutes $`\mu_N`$. Thus each $`\zeta\in\mu_N`$ occurs as $`a_0`$ in exactly one such sequence. The action of $`G_p`$ is coordinatewise, so $`a\mapsto a_0=a^\sharp`$ is a $`G_p`$-equivariant bijection $`\mathbb F_{p^f}^{\times}\to\mu_N`$.

For any $`g\in G_p`$, fixing $`\mu_N`$ pointwise is therefore equivalent to fixing $`\mathbb F_{p^f}`$ pointwise, since $`g`$ also fixes zero. If $`g`$ fixes this field, [Witt functoriality, part 2](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md) applied to $`\mathbb F_{p^f}\hookrightarrow\mathcal O^\flat`$ and to the action of $`g`$ shows that $`g`$ fixes every Witt coordinate of every element of the [coefficient image](../definitions/grh_fixes_lambda.md). Conversely, if $`g`$ fixes that image, it fixes $`[a]`$ for each $`a\in\mathbb F_{p^f}`$. Taking zeroth Witt coordinates in $`[g(a)]=g\cdot[a]=[a]`$ gives $`g(a)=a`$. Finally, since $`N>0`$ and $`p\nmid N`$, the prime-to-$`p`$ [cyclotomic extension](../library/serre_local_fields/assets/lib_cyclotomic_unramified_frobenius.md) $`\mathbb Q_p(\mu_N)/\mathbb Q_p`$ is unramified. Hence every element of $`I`$ fixes $`\mu_N`$ and thus the image of $`\Lambda`$.

Let $`K=\ker\bar\chi_N`$, the kernel of the cyclotomic character modulo $`N`$, which is the subgroup of $`G_p`$ fixing all $`N`$-th roots of unity by the characterization of $`\bar\chi_N`$ by its action on roots of unity, and set $`U=K\cap\mathrm{Stab}_{G_p}(\varpi)`$. Both subgroups are open: the kernel of $`\bar\chi_N`$ is open, and stabilizers are open in a [profinite Galois group](../definitions/grh_is_pro_galois.md). By the coefficient-fixing criterion and $`\theta(z)=\varpi`$, an element $`g`$ of $`G_p`$ lies in $`U`$ exactly when $`g`$ [fixes](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$.

For every $`g\in G_p`$, the ratio $`g(\varpi)/\varpi`$ has $`e`$-th power $`1`$, since $`g`$ fixes $`p`$. It therefore has $`N`$-th power $`1`$. To see that $`U`$ is normal, take $`h\in U`$ and $`g\in G_p`$. The element $`h`$ fixes both $`\varpi`$ and the ratio $`g^{-1}(\varpi)/\varpi`$, so it fixes $`g^{-1}(\varpi)`$. Consequently $`ghg^{-1}`$ fixes $`\varpi`$. It also belongs to $`K`$, since $`K`$ is a kernel. This proves normality.

For $`h\in K`$, put $`r=h(\varpi)/\varpi`$. Since $`r^N=1`$, the element $`h`$ fixes $`r`$. Induction gives $`h^m(\varpi)=r^m\varpi`$ for every $`m\in\mathbb N`$. Thus $`h^N`$ fixes $`\varpi`$ and belongs to $`K`$, so $`h^N\in U`$. On the other hand, for every $`g\in G_p`$ and every $`N`$-th root of unity $`\zeta`$, the description of Galois conjugates of prime-to-$`p`$ roots of unity gives an integer $`b\in\mathbb N`$ with $`g(\zeta)=\zeta^{p^b}`$. Since $`g`$ respects powers, $`g^f(\zeta)=\zeta^{p^{bf}}`$. The congruence $`p^f\equiv 1\pmod N`$ implies $`\zeta^{p^{bf}}=\zeta`$, so $`g^f\in K`$. It follows that $`g^{fN}\in U`$ for all $`g\in G_p`$. The quotient $`G_p/U`$ is finite, since its open cosets cover the compact group $`G_p`$. Each quotient element has order dividing $`fN`$. As $`p\nmid fN`$, Cauchy's theorem rules out $`p`$ dividing the order of $`G_p/U`$.

Set $`\Gamma'=j^{-1}(U)`$. This subgroup is normal and, by surjectivity, has index $`[G_p:U]`$, which is prime to $`p`$. Its image is exactly $`U`$, so it satisfies both the fixing condition and the condition that $`c`$ [is a chart](../definitions/grh_is_chart_of.md) for $`j|_{\Gamma'}`$. Since $`U`$ is an open neighborhood of the identity, membership in $`\Gamma'`$ holds eventually in the pullback along $`j`$ of the neighborhood filter of $`1`$. This is the required condition that this pullback filter is finer than the principal filter of $`\Gamma'`$.

Let $`\varepsilon`$ be the [distinguished element of the tilt](../definitions/grh_eps_tilt.md). For each $`\ell\in\mathbb N`$, use $`v=\varepsilon^\ell\varpi^\flat`$ in the inertia lifting assertion above. Multiplicativity of untilting and $`\varepsilon^\sharp=1`$ give $`v^\sharp=(\varpi^\flat)^\sharp`$. The resulting $`t`$ satisfies $`j(t)\cdot z=[\varepsilon]^\ell z`$. Its image is in inertia and hence fixes the coefficient image. Applying $`\theta`$ to the action equation, using the Galois equivariance of $`\theta`$ and $`\theta([\varepsilon])=1`$, shows that $`j(t)`$ also fixes $`\theta(z)`$. Therefore $`t\in\Gamma'`$. This supplies the coordinate-action condition for each $`\ell`$ and completes the Kummer chart data.

Finally, let $`\zeta_E=[a]\in\Lambda`$. Its zeroth Witt coordinate is the primitive $`e`$-th root $`a`$. Use $`v=a\varpi^\flat`$ in the same inertia lifting assertion. Since $`a^e=1`$, multiplicativity of untilting gives $`((a\varpi^\flat)^\sharp)^e=((\varpi^\flat)^\sharp)^e`$. We obtain $`s\in\Gamma`$ with $`j(s)\in I`$ and

```math
j(s)\cdot z=[a\varpi^\flat]=\iota(\zeta_E)z,
```

where $`\iota\colon\Lambda\to A_{\inf}`$ is the coefficient map. The last equality uses Teichmüller multiplicativity and its compatibility with the Witt-vector map induced by $`\mathbb F_{p^f}\hookrightarrow\mathcal O^\flat`$. Every power of $`j(s)`$ lies in inertia and fixes the coefficient image. Induction on $`m`$ in the displayed equation thus gives $`j(s^m)\cdot z=\iota(\zeta_E^m)z`$ for every $`m\in\mathbb N`$. That $`(j(s),0)`$ is a Weil pair follows from the description of Weil pairs of exponent zero. Every element of $`j(\Gamma')=U`$ fixes $`\varpi`$, and we already have $`\varpi^e=p`$, $`p\nmid e`$, and normality of $`\Gamma'`$. These are all the additional conditions of a tame Kummer chart. The resulting chart has ramification index $`e`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/SparseThickLetters.lean#L124-L159)

```lean
/-- If j: Γ → G_p is surjective, e divides p^f − 1 and p does not divide f, then there is a tame
Kummer chart `Lift.TameChart` for j with ramification index e. -/
lemma Lift.exists_tameChart {p e} [hp : ThePrime p] [Γ : GroupOverGp p] (hj : Function.Surjective
  Γ.overGp.toGp) (f : ℕ+) (hf : ¬p ∣ f) (he : e ∣ p ^ f.val - 1) : ∃ d : TameChart Γ, d.e = e := by
  obtain n := @not_dvd_pow_sub_one p _ f, NeZero.mk (ne_zero_of_dvd_ne_zero NeZero.out he)
  obtain ⟨⟨ϖ, hϖ⟩, a, Z⟩ := IsSepClosed.exists_pow_nat_eq (p : PadicAlgCl p) e,
    (HasEnoughRootsOfUnity.of_dvd (flatFq f) he).1
  obtain ⟨c, rfl, _, _, ⟨⟨⟩⟩⟩ := (@exists_chart_of_pow_mul_eq_neg p _ f ⟨ϖ, by
    simp [le_of_pow_le_pow_left₀ (NeZero.ne e), ← norm_pow, *, norm_p_lt_one.le]⟩ e (-1)
    (Subtype.ext (by simp [PadicComplex.coe_eq, ← map_pow, *]))).choose_spec.2 (-1) (by simp)
  set N := _ - 1
  obtain ⟨T, q, K⟩ := (hj.exists.1 <| exists_smul_teichmuller_eq _
    (isLocalGalois_padic.exists_inertia_smul_eq_of_pow_eq isUniformiser_ell) c.varpiFlat · c.e (by
    simp [PadicComplex.coe_eq, ← map_pow, *]) ·), (he.rec (by simp_all [pow_mul, div_pow,
    ← map_pow]) : ∀ g : Gp p, (g ϖ / ϖ) ^ N = 1), fun {g} ↦ by simpa using (@cycCharMod_eq_iff
    (Gp p) (PadicAlgCl p) _ _ _ N g _ _ _ 1), (fixes_roots_iff_fixesLambda · |>.1 <|
    apply_eq_self_of_mem_inertiaGroup n ·), ne_zero_pow NeZero.out (hϖ.trans_ne NeZero.out)
  let U : OpenSubgroup _ :=
    ⟨(cycCharMod _ N).ker, isOpen_ker_cycCharMod.1⟩ ⊓ ⟨_, isLocalGalois_padic.1.6 ϖ⟩
  have M {g} : g ∈ U ↔ c.FixesThetaZ g :=
    (K.trans (fixes_roots_iff_fixesLambda g)).and (by simp [*, c.z_eq_teichmuller, Subtype.ext_iff])
  have Pe {g} h : g ^ N ∈ U := ⟨pow_mem h _, by
    simp [*, @Function.Commute.iterate_eq_of_map_eq _ g (g ϖ / ϖ * ·) fun _ ↦ by aesop]⟩
  have : U.Normal := ⟨fun n c g ↦ by have := K.1 c.1 _ (q g⁻¹); simp_all [U, -K]⟩
  exact (T (a * c.varpiFlat) (by simp [mul_pow, ← map_pow, ← Subring.coe_pow, Z.1])).rec fun s i ↦
    ⟨@.mk _ _
    _ ⟨c, .comap toGp U, U.index_comap_of_surjective hj ▸ .of_dvd_left (IsPGroup.exists_card_dvd_pow
    (⟨1, ·.ind' fun g ↦ by simpa [← QuotientGroup.mk_pow, pow_mul] using Pe (K.2 fun
    _ e ↦ by simp [Function.Commute.iterate_eq_of_map_eq (map_pow g · _) _ (exists_apply_eq_pow n e
    g).choose_spec, pow_right_comm, pow_eq_pow_of_modEq ((Nat.modEq_sub NeZero.one_le).pow _)
    e])⟩)).choose_spec (.pow_left _ (hp.out.coprime_iff_not_dvd.2 (hp.out.not_dvd_mul hf n)).symm),
    by simp [M], hj.forall.2 (⟨⟨·, M.2 ·⟩, rfl⟩), by simpa using ⟨_, U.mem_nhds_one, .rfl⟩, fun l ↦
    by simpa using (T (epsTilt ^ l * c.varpiFlat) (by simp)).imp (by simp_all [↓← theta_smul,
    FixesLambda, c.z_eq_teichmuller, Chart.FixesThetaZ])⟩ _ s Z (by
    induction · <;> simp_all [pow_succ', mul_smul, c.z_eq_teichmuller]
    erw [WittVector.map_teichmuller]; ring!)
    (isWeilPair_zero_iff.2 i.1) (by simp [FixesLambda, *, pow_mem]) ϖ (·.2.2)
    hϖ (n ∘ (.trans · he)) (this.comap _), rfl⟩
```
