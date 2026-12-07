---
type: lemma
title: "Commuting Hecke operators at a common level and their representing functions"
status: draft
source:
  kind: note
depends_on: [grh_hecke_split_comm, grh_mem_kf_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_hecke_split, grh_is_local_retraction, grh_supported_on, grh_kf, grh_trivial_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_commuting_hecke_family"
  module: "Lib.GaloisRep.BaseChange.TwistedTraceSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/TwistedTraceSum.lean"
  lines: "28-60"
  statement_hash: "93f13563b3ac"
  proof_hash: "1106e235c7bc"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. Write $`G=G_f(E,n)`$ for the unitary group of the identity form over the finite adeles of $`E`$, and put $`K_0=G\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the ring of everywhere integral finite adeles. Write $`g_w`$ for the component of $`g\in G`$ at the finite place $`w`$ and $`\bar w`$ for its complex conjugate. For a set $`S`$ of finite places, let $`S^+=S\cup\bar S`$ be its conjugation closure. Write $`G_{f,S}`$ for the [subgroup](../definitions/grh_supported_on.md) with components equal to $`1`$ outside $`S^+`$, and $`G_f^{S}`$ for the subgroup with components equal to $`1`$ at every place in $`S`$. Let $`K_w=K_0\cap G_{f,\{w\}}`$ be the integral subgroup supported at $`w`$ and its conjugate.

Let $`\pi`$ be a representation of $`G`$ on a complex vector space $`M`$. Fix a set $`S`$ of finite places, a group $`A`$, homomorphisms $`a\colon A\to G`$ and $`r\colon G\to A`$, and subgroups $`L,B,C\le G`$ and $`L_0\le A`$. Assume $`L\le K_0`$. Let $`J`$ and $`X`$ be arbitrary index sets. For each $`j\in J`$, let $`F_j\colon A\to\mathbb C`$ be left and right $`L_0`$-invariant and nonzero on only finitely many cosets of the form $`hL_0`$. Let $`u\colon X\to\Sigma_f(E)`$, where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, satisfy, for every $`y\in X`$, $`\overline{u(y)}\ne u(y)`$, $`u(y)\notin S^+`$ and $`K_{u(y)}\le L`$.

For a representation $`\sigma`$ and a subgroup $`Z`$ of its group, write $`\mathrm{Fix}_\sigma(Z)`$ for its $`Z`$-fixed subspace, the level space of $`\sigma`$ for $`Z`$ and the trivial character. For a function $`f`$ on a group $`H`$ with finite support on the chosen representatives of $`H/Z`$, write $`\mathcal H_{\sigma,Z}(f)=\sum_{q\in H/Z} f(h_q)\sigma(h_q)`$ for the Hecke operator attached to $`f`$, using the chosen representative $`h_q`$ of each coset and summing the finitely many nonzero terms. For $`x=(y,m)\in X\times\mathbb N`$, set $`w=u(y)`$ and let $`\iota_w\colon\mathrm{GL}_n(E_w)\to G`$ be the split-place homomorphism with component equal to its input at $`w`$ and equal to $`1`$ away from $`w,\bar w`$. Let $`\mathcal T_x^\sigma`$ be the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`w`$, namely $`\mathcal H_{\sigma\circ\iota_w,\mathrm{GL}_n(\mathcal O_w)}(\mathbf1_{\mathcal D_{w,m}})`$, where $`E_w`$ is the completion at $`w`$, $`\mathcal O_w`$ its ring of integers, and $`\mathcal D_{w,m}`$ consists of the invertible matrices $`b`$ such that $`b`$ and $`\varpi_w b^{-1}`$ have integral entries and $`\mathrm{ord}_w(\det b)=m`$. Here $`\varpi_w`$ is a uniformizer and $`\mathrm{ord}_w(\varpi_w)=1`$. The index $`m`$ ranges over all natural numbers, including zero.

Put $`\rho=\pi\circ a`$, $`V=\mathrm{Fix}_\rho(L_0)`$, $`W_0=\mathrm{Fix}_\pi(G_f^{S}\cap L)`$ and $`D_j=\mathcal H_{\rho,L_0}(F_j)`$. Index the operators $`T`$ by $`I=J\sqcup(X\times\mathbb N)`$, with $`T_j=D_j`$ for $`j\in J`$ and $`T_x=\mathcal T_x^\pi`$ for $`x\in X\times\mathbb N`$. Assume that $`a(h)\in G_{f,S}`$ and $`r(a(h))=h`$ for every $`h\in A`$, and that $`\ker r=G_f^{S}`$. Assume also that $`L=r^{-1}(L_0)\cap(B\cap C)`$, that $`a(h)\in B\cap C`$ for every $`h\in A`$, and that $`D_iD_j`$ and $`D_jD_i`$ agree on $`V`$ for every $`i,j\in J`$.

Then $`M_L:=\mathrm{Fix}_\pi(L)=V\cap W_0`$. For every $`h\in A`$, the operator $`\rho(h)`$ preserves $`W_0`$ and commutes on $`M`$ with every $`\mathcal T_x^\pi`$. Every $`T_\alpha`$ preserves $`M_L`$, and the restrictions $`A_\alpha=T_\alpha|_{M_L}`$ commute pairwise. Write $`P_j=A_j`$ for $`j\in J`$ and $`Q_x=A_x`$ for $`x\in X\times\mathbb N`$. There exists a family $`R_k`$, indexed by $`k\in J`$, of relations between $`t\in\mathrm{End}_{\mathbb C}(M_L)`$ and functions $`\phi\colon G\to\mathbb C`$. For every $`k\in J`$, the relation contains $`(P_k,\mathbf1_B)`$. For every $`t,\phi`$ with $`R_k(t,\phi)`$, all of the following hold.

- The function $`(F_k\circ r)\,\phi\,\mathbf1_C`$ realizes the operator $`t`$ for $`\pi`$ and $`L`$. This means that the displayed function is right $`L`$-invariant and nonzero on finitely many cosets $`gL`$, and that its coset sum against $`\pi`$ on $`M_L`$ equals $`t`$. Function products are pointwise.
- For every $`i,j\in J`$, if $`D_iD_k`$ and $`D_j`$ agree on $`V`$, then $`R_j(P_it,\phi)`$ holds.
- For every $`x=(y,m)\in X\times\mathbb N`$, if $`G_{f,\{u(y)\}}\le C`$, then $`R_k(Q_xt,\mathcal T_x^{\lambda_{\mathrm{reg}}}\phi)`$ holds, where $`\lambda_{\mathrm{reg}}`$ is the left regular representation on all functions $`G\to\mathbb C`$, given by $`(\lambda_{\mathrm{reg}}(e)f)(g)=f(e^{-1}g)`$.

## Proof

For $`h\in L_0`$, the hypotheses $`r(a(h))=h`$ and $`a(h)\in B\cap C`$ give $`a(h)\in L`$. Hence every $`L`$-fixed vector lies in both $`V`$ and $`W_0`$. Conversely, take $`v\in V\cap W_0`$ and $`g\in L`$. Then $`r(g)\in L_0`$, so $`a(r(g))\in L`$ and $`\pi(a(r(g)))v=v`$. The element $`g a(r(g))^{-1}`$ belongs to $`L`$ and has trivial image under $`r`$, so it belongs to $`G_f^{S}\cap L`$ and fixes $`v`$. The factorization $`g=(g a(r(g))^{-1})a(r(g))`$ now gives $`\pi(g)v=v`$. This proves the fixed-space equality.

For each $`h\in A`$, the element $`a(h)`$ lies in $`G_{f,S}`$ and therefore commutes with every element of $`G_f^{S}`$ by the commutation of finite adelic unitary elements with complementary local conditions. Its action preserves the vectors fixed by $`G_f^{S}\cap L`$. Also, if $`x=(y,m)`$ and $`w=u(y)`$, then $`a(h)_w=1`$ because $`w\notin S^+`$. Thus the membership criterion for the subgroup trivial at a set of places and the fact that the split-place Hecke operator commutes with elements trivial at that place give commutation of $`\rho(h)`$ and $`\mathcal T_x^\pi`$ on the entire space $`M`$.

In general, if a function $`f\colon H\to\mathbb C`$ is left and right $`Z`$-invariant and nonzero on only finitely many cosets $`q\in H/Z`$ with chosen representatives $`h_q`$, then $`\mathcal H_{\sigma,Z}(f)`$ preserves $`\mathrm{Fix}_\sigma(Z)`$: for any $`k\in Z`$ and $`v\in\mathrm{Fix}_\sigma(Z)`$, left multiplication $`q\mapsto kq`$ permutes $`H/Z`$ and $`h_{kq}=kh_qz`$ for some $`z\in Z`$, so $`f(h_{kq})=f(kh_q)=f(h_q)`$ by right and left $`Z`$-invariance and $`\sigma(h_{kq})v=\sigma(k)\sigma(h_q)\sigma(z)v=\sigma(k)\sigma(h_q)v`$ since $`v`$ is $`Z`$-fixed; thus $`q\mapsto kq`$ restricts to a bijection of the finite support of $`q\mapsto f(h_q)`$, and reindexing the coset sum gives $`\sigma(k)\mathcal H_{\sigma,Z}(f)v=\mathcal H_{\sigma,Z}(f)v`$. Applied to $`F_j`$ and $`\rho`$, this shows that each $`D_j`$ preserves $`V`$. The finite coset sum for $`D_j`$ is a linear combination of the $`\rho(h)`$, so it preserves $`W_0`$ as well and hence preserves $`M_L=V\cap W_0`$.

Now fix $`x=(y,m)`$, put $`w=u(y)`$ and $`U_w=\mathrm{GL}_n(\mathcal O_w)`$, and take $`v\in M_L`$. Since $`K_w\le L`$, $`v`$ is fixed by $`K_w`$, i.e., $`v`$ is spherical at $`w`$. For any $`k\in U_w`$, the element $`\iota_w(k)\in G_{f,\{w\}}`$ has component $`k\in U_w`$ at $`w`$, component $`1`$ outside $`\{w,\bar w\}`$, and by unitarity its $`\bar w`$-component is the conjugate inverse-transpose of $`k`$, which lies in $`\mathrm{GL}_n(\mathcal O_{\bar w})`$; hence [place-by-place membership](grh_mem_kf_iff.md) in $`K_0`$ gives $`\iota_w(k)\in K_0\cap G_{f,\{w\}}=K_w\le L`$. Thus $`v\in\mathrm{Fix}_{\pi\circ\iota_w}(U_w)`$. Moreover, $`\mathbf1_{\mathcal D_{w,m}}`$ is $`U_w`$-bi-invariant because elements of $`U_w`$ and their inverses have integral entries and valuation-zero determinant, and it has finite coset support on $`\mathrm{GL}_n(E_w)/U_w`$ because, as in the [definition of the split-place Hecke operator](../definitions/grh_hecke_split.md), $`\mathcal D_{w,m}`$ is either empty or a single double coset $`U_w b U_w`$ of the compact open subgroup $`U_w`$, hence compact and covered by finitely many left cosets in the discrete quotient $`\mathrm{GL}_n(E_w)/U_w`$. By the general invariance argument above applied to $`\pi\circ\iota_w`$ and $`U_w`$, the vector $`\mathcal T_x^\pi v`$ is fixed by $`(\pi\circ\iota_w)(U_w)`$.

To see that $`\mathcal T_x^\pi v\in M_L`$, take any $`\ell\in L`$. Since $`L\le K_0`$, [place-by-place membership](grh_mem_kf_iff.md) in $`K_0`$ gives $`\ell_w\in U_w`$. Write $`\ell=\ell'\ell_1`$ with $`\ell_1=\iota_w(\ell_w)`$ and $`\ell'=\ell\ell_1^{-1}`$. Since $`\ell_w\in U_w`$, we have $`\ell_1\in K_w\le L`$, so $`\pi(\ell_1)(\mathcal T_x^\pi v)=\mathcal T_x^\pi v`$ by the $`(\pi\circ\iota_w)(U_w)`$-invariance just shown, while $`\ell'=\ell\ell_1^{-1}\in L`$ fixes $`v`$. Furthermore, $`(\ell')_w=\ell_w\ell_w^{-1}=1`$, so by unitarity $`(\ell')_{\bar w}=1`$ as well. Because every $`\iota_w(b)`$ ($`b\in\mathrm{GL}_n(E_w)`$) has component $`1`$ outside $`\{w,\bar w\}`$, the element $`\ell'`$ commutes with $`\iota_w(b)`$ at every finite place and hence in $`G`$; therefore $`\pi(\ell')`$ commutes with each summand of the finite coset sum $`\mathcal T_x^\pi`$. It follows that

```math
\pi(\ell)(\mathcal T_x^\pi v)=\pi(\ell')\,\pi(\ell_1)(\mathcal T_x^\pi v)=\pi(\ell')(\mathcal T_x^\pi v)=\mathcal T_x^\pi(\pi(\ell')v)=\mathcal T_x^\pi v,
```

so $`\mathcal T_x^\pi v\in M_L`$.

The commutation hypothesis on $`V`$ gives $`P_iP_j=P_jP_i`$ on $`M_L`$. Each $`\mathcal T_x^\pi`$ commutes with $`D_j`$ on $`M`$ by commuting with every summand of $`D_j`$. This gives $`Q_xP_j=P_jQ_x`$ on $`M_L`$. Finally, for any two split indices $`x,x'`$, every $`v\in M_L`$ is spherical at both associated places. Apply the [commutativity of split-place Hecke operators on spherical vectors](grh_hecke_split_comm.md) to $`v`$ to get $`Q_xQ_{x'}v=Q_{x'}Q_xv`$. The lemma applies also when the associated places coincide or are conjugate. This proves pairwise commutation.

We use the coset interpretation of realizing an operator. The coset-sum function attached to a complex group algebra element sums its coefficients over each coset $`gL`$. On a vector of $`M_L`$, all elements in a given coset act alike, so the action of the group algebra element is the corresponding coset sum. Conversely, any finitely supported function on $`G/L`$ lifts to a group algebra element by putting its coefficient for each coset at the chosen representative. This gives the stated interpretation in both directions.

We will use the following composition rule. Suppose $`f`$ represents an endomorphism $`U`$ on $`M_L`$ and $`D=\sum_e c_e\pi(e)`$ is a finite sum preserving $`M_L`$. Then $`D|_{M_L}U`$ is represented by $`\sum_e c_e\lambda_{\mathrm{reg}}(e)f`$. Indeed, left multiplication by $`e`$ permutes $`G/L`$, so $`\lambda_{\mathrm{reg}}(e)f`$ is again right $`L`$-invariant and supported on finitely many cosets. Reindexing its coset sum by $`gL\mapsto egL`$ shows that its action on $`v\in M_L`$ is $`\pi(e)Uv`$. In this reindexing the chosen representative of $`egL`$ differs from $`e`$ times the representative of $`gL`$ by right multiplication by an element of $`L`$, which fixes $`v`$. Summing with the coefficients $`c_e`$ gives the rule.

For any function $`\phi\colon G\to\mathbb C`$ put $`f_i(\phi)=(F_i\circ r)\phi\mathbf1_C`$. Define $`R_k(t,\phi)`$ to hold if there is an endomorphism $`U`$ of $`M_L`$ such that $`t=P_kU`$ and, for every $`i\in J`$, $`P_iU`$ is represented by $`f_i(\phi)`$. The witness condition at $`i=k`$ immediately gives the required operator for any pair in $`R_k`$.

For the initial pair take $`U=\mathrm{id}_{M_L}`$, represented by $`\mathbf1_L`$. To apply the composition rule to $`P_i`$, write $`h_q`$ for the chosen representatives of $`A/L_0`$. The resulting function at $`g\in G`$ is

```math
\sum_{q\in A/L_0} F_i(h_q)\,\mathbf1_L(a(h_q)^{-1}g).
```

Because $`a(h_q)\in B\cap C`$, the condition $`a(h_q)^{-1}g\in B\cap C`$ is equivalent to $`g\in B\cap C`$. The remaining condition for membership in $`L`$ is $`h_q^{-1}r(g)\in L_0`$, since $`r(a(h_q))=h_q`$. Thus for $`g\in B\cap C`$ only the coset $`q=r(g)L_0`$ can contribute, and right $`L_0`$-invariance gives $`F_i(h_q)=F_i(r(g))`$ there. For $`g\notin B\cap C`$ the sum vanishes. It follows that the function is $`f_i(\mathbf1_B)`$ for every $`i`$, proving $`R_k(P_k,\mathbf1_B)`$.

Suppose $`U`$ witnesses $`R_k(t,\phi)`$ and $`D_iD_k=D_j`$ on $`V`$. Since $`M_L\subseteq V`$ and both factors preserve $`M_L`$, we have $`P_iP_k=P_j`$. Hence $`P_it=P_jU`$, and the same witness $`U`$ gives $`R_j(P_it,\phi)`$.

For the split-place step, let $`x=(y,m)`$, write $`w=u(y)`$, and suppose $`G_{f,\{w\}}\le C`$. Since $`w\notin S^+`$, neither $`w`$ nor $`\bar w`$ belongs to $`S`$. An element $`e\in G_{f,\{w\}}`$ therefore lies in $`G_f^{S}=\ker r`$, and it also lies in $`C`$. For all $`g\in G`$ we have $`r(e^{-1}g)=r(g)`$ and $`\mathbf1_C(e^{-1}g)=\mathbf1_C(g)`$. Substitution in the definition of left translation gives

```math
\lambda_{\mathrm{reg}}(e)f_i(\phi)=f_i(\lambda_{\mathrm{reg}}(e)\phi).
```

The operator $`\mathcal T_x^{\lambda_{\mathrm{reg}}}`$ is a finite linear combination of such translations. In fact, the bi-invariance and finite coset support of the basic double coset indicator gives finite support on the local cosets for the indicator of $`\mathcal D_{w,m}`$, and each local representative maps under $`\iota_w`$ into $`G_{f,\{w\}}`$. Summing the preceding identity over the local coset representatives gives

```math
\mathcal T_x^{\lambda_{\mathrm{reg}}} f_i(\phi)=f_i(\mathcal T_x^{\lambda_{\mathrm{reg}}}\phi).
```

Now take $`U`$ witnessing $`R_k(t,\phi)`$. Apply the composition rule to the finite coset expression for $`\mathcal T_x^\pi`$ and the representing function $`f_i(\phi)`$ for $`P_iU`$. It shows that $`Q_xP_iU`$ is represented by $`\mathcal T_x^{\lambda_{\mathrm{reg}}} f_i(\phi)`$, which is $`f_i(\mathcal T_x^{\lambda_{\mathrm{reg}}}\phi)`$. Commutation gives $`Q_xP_iU=P_iQ_xU`$ for all $`i`$, and $`Q_xt=P_kQ_xU`$. Thus $`Q_xU`$ is a witness for $`R_k(Q_xt,\mathcal T_x^{\lambda_{\mathrm{reg}}}\phi)`$, completing the proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/TwistedTraceSum.lean#L28-L60)

```lean
/-- At a level L ≤ K_0 given by L₀ at S and B ∩ C elsewhere, commuting Hecke operators D_j at S
and the T_{u,i} at spherical split u off S ∪ S̄ preserve π^L and commute; suitable products
with D_k come from explicit functions (`IsOperatorOf`). -/
lemma exists_commuting_hecke_family L {L₀ B C} (hK : L ≤ Kf ..) {J X} {F : J → _} (hF : ∀ j,
  IsBiInvariant L₀ (F j)) {u : X → _} (hu : ∀ x, (u x).IsSplit) (hX : ∀ x, u x ∉ S.conjClosure ∧
  maxCompactAt n (u x) ≤ L) : let ρ := π.comp a
  let V :=
    levelSpace ρ L₀; let D j := heckeFun ρ L₀ (F j); let W := levelSpace π (trivialOn n S ⊓ L)
      let T := Sum.elim D fun x ↦ heckeSplit π (hu (Prod.fst x)) x.2; IsLocalRetraction a r S → L =
        .comap r L₀ ⊓ (B ⊓ C) → (∀ g, a g ∈ B ⊓ C) → (∀ i j, EqOn (D i * D j) (D j * D i) V) →
        levelSpace π L = V ⊓ W ∧ (∀ g, (∀ v ∈ W, ρ g v ∈ W) ∧ ∀ x, Commute (T (.inr x)) (ρ g)) ∧
        ∃ s : ∀ _, _, let A i := (T i).restrict (s i); (∀ i j, Commute (A i) (A j)) ∧ ∃ R : J → _ →
          _ → _, ∀ k, R k (A (.inl k)) (indicator B 1) ∧ ∀ {t φ},
      R k t φ → IsOperatorOf π L t (F k ∘ r * (φ * indicator C 1)) ∧ (∀ {i j},
          EqOn (D i * D k) (D j) V → R j (A (.inl i) * t) φ) ∧ ∀ x, supportedOn n {u x.1} ≤ C →
          R k (A (.inr x) * t) (heckeSplit leftTranslation (hu x.1) x.2 φ) := by
  rintro ρ V D W T ⟨p, q, o⟩ rfl hN c; simp at hN
  refine (fun E w ↦ ⟨E, w, Sum.rec (E ▸ fun j v h ↦ ⟨(hF j).heckeFun_mem h.1, by simp [T, D, hF,
    sum_mem, W.smul_mem, (w _).1 _ h.2]⟩) fun _ _ h ↦ heckeSplit_mem_levelSpace _ _ (levelSpace_anti
    (hX _).2 h) hK h, ?_⟩) ?_ fun g ↦
    ⟨fun _ h ↦ map_mem_levelSpace_of_commute h (commute_supportedOn_trivialOn (p g) ·.2.1
    |>.symm.map _), fun x ↦ LinearMap.ext (by simp_all [T, ρ, heckeSplit_comm_of_trivialOn])⟩
  simp +contextual +zetaDelta [iff_def, ← o, q, hN]; intro _ _ h k _ _ _
  simpa [*, mul_mem, -map_inv] using h (k * a (r k)⁻¹)
  intro Z; refine ⟨?m, fun k t φ ↦ ∃ T, t = Z _ * T ∧ ∀ i, IsOperatorOf π _ (Z (.inl i) * T)
    (F i ∘ r * (φ * _)), fun k ↦ ⟨⟨1, rfl, fun i ↦ .heckeFun_mul (hF i).1 ?_ ⟨1, rfl, by simp⟩⟩,
    @fun | _, _, ⟨T, rfl, h⟩ => ⟨h k, fun H ↦ ⟨T, by ext; exact H (E.le (by simp)).1, h⟩,
    fun x H ↦ ⟨_, (?m _ _).left_comm _, fun i ↦
    (?m _ _).left_comm _ ▸ (h i).heckeFun_mul (isBiInvariant_basicDoubleCoset _).1 (map_heckeSplit _
    _ (mulLeft ℂ (F i ∘ r) * mulRight ..) fun g e ↦ by simp [indicator_subgroup_mul_left, H e,
    r.mem_ker.1 (o ▸ supportedOn_compl.le (supportedOn_mono (by grind) e))])⟩⟩⟩⟩
  rintro ⟨⟩ ⟨⟩ <;> ext ⟨_, v⟩ <;> solve_by_elim [heckeSplit_comm, symm, (E.le v).1, map_heckeFun _
    (hF _).1 fun g ↦ congr($((w g).2 _) _), levelSpace_anti (hX _).2]
  choose _ _ using QuotientGroup.mk_out_eq_mul L₀
  simp [cosetFn, Finsupp.single_apply, QuotientGroup.eq, *, indicator, mul_mem_cancel_left, ite_and,
    ← @QuotientGroup.eq A]; lia
```
