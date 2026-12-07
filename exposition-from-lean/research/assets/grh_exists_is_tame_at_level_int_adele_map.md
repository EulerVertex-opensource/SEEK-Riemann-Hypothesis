---
type: lemma
title: "A uniform integral-adelic tameness criterion from residue vanishing"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_tame_at_level, grh_is_step, grh_reduce_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isTameAtLevel_intAdeleMap"
  module: "Lib.GaloisRep.BaseChange.BaseChangeLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeLevel.lean"
  lines: "37-52"
  statement_hash: "9588ef888d1a"
  proof_hash: "16b350625f1c"
---

## Statement

Let $`E`$ and $`E'`$ be CM number fields, each equipped with a CM type given by a choice of complex embedding inducing each infinite place. Fix an embedding $`E\hookrightarrow E'`$ and a nonidentity element $`\sigma\in G=\mathrm{Gal}(E'/E)`$. Let $`\mu\colon (\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a multiplicative homomorphism such that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Explicitly, $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree $`p=[E':E]`$, and some $`c\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(c)=1`$. The kernel of $`\mu`$ is open, $`\mu`$ is trivial on principal finite ideles, and for every $`z\in(\mathbb A_{E,f})^\times`$ one has $`\mu(z\bar z)=1`$ if and only if $`z`$ is the product of a principal finite idele and the norm of a finite idele of $`E'`$.

Write $`R=\widehat{\mathcal O}_{E'}`$ for the ring of finite adeles of $`E'`$ integral at every finite place, and let $`T=\widehat\sigma`$ be the endomorphism of $`R`$ induced by $`\sigma`$. For a finite place $`u`$ of $`E'`$, let $`\mathfrak p_u\subset\mathcal O_{E'}`$ be its nonzero prime ideal, let $`I_u\subseteq G`$ be its inertia subgroup, and let $`\mathrm{red}_u\colon R\to k(u)`$ be the reduction, evaluation at $`u`$ followed by reduction to the residue field of the completion.

There exists a natural number $`C\ne 0`$ with the following property. For every $`m\in R`$ with $`T(m)=m`$, assume that for every finite place $`u`$ of $`E'`$, if the image of $`C`$ in $`\mathcal O_{E'}`$ belongs to $`\mathfrak p_u`$ and every $`g\in G`$ belongs to $`I_u`$, then $`\mathrm{red}_u(m)=0`$. Under this assumption $`T`$ is [tame of order](../definitions/grh_is_tame_at_level.md) $`p`$ at level $`m`$. This means that $`T(m)=m`$, there exists $`e\in R`$ such that $`m`$ divides $`\bigl(\sum_{i=0}^{p-1}T^i(e)\bigr)-1`$ in $`R`$, $`T^p=\mathrm{id}_R`$, and $`p>0`$. It also means that for every natural number $`i`$ with $`0< i< p`$ and every prime ideal $`P`$ of $`R`$, if $`T^i(x)-x\in P`$ for every $`x\in R`$, then $`m\in P`$. The powers of $`T`$ denote composition.

## Proof

Put $`A=\mathcal O_{E'}`$ and let $`\iota\colon A\to R`$ be the diagonal map. The action of $`G`$ on $`A`$ is faithful. Since $`\sigma\ne 1`$, choose $`a\in A`$ with $`d=\sigma(a)-a\ne 0`$. Take $`C`$ to be the absolute ideal norm of $`(d)`$. The quotient $`A/(d)`$ is finite and has cardinality $`C`$, so $`C`$ is a positive natural number. Its additive group is annihilated by $`C`$. Applying this to the class of $`1`$ shows that the image of $`C`$ in $`A`$ belongs to $`(d)`$.

Fix $`m\in R`$ satisfying both hypotheses. Take $`c\in A`$ with trace one, supplied by the step hypothesis, and set $`e=\iota(c)`$. The map $`j\mapsto\sigma^j`$ for $`0\le j< p`$ is a bijection onto $`G`$ by the result on powers of a nonidentity automorphism in a prime-degree Galois extension. Since the induced map on finite adeles agrees with $`\sigma`$ on the diagonal image of $`E'`$, restriction to integral adeles gives $`T^j(\iota(b))=\iota(\sigma^j(b))`$ for $`b\in A`$ by iteration. Since the trace of a Galois extension is the sum of the Galois conjugates, we get

```math
\sum_{j=0}^{p-1}T^j(e)=\iota\!\left(\sum_{g\in G}g(c)\right)=1.
```

Indeed, the sum inside $`\iota`$ equals $`1`$ in $`E'`$ by the trace formula, and hence in $`A`$ by injectivity of $`A\hookrightarrow E'`$. The required divisibility follows with quotient zero. By the extension-degree power of a Galois automorphism on finite adeles, the induced map is the identity on finite adeles after $`p`$ iterations, and its restriction gives $`T^p=\mathrm{id}_R`$. The prime degree gives $`p>0`$, and $`T(m)=m`$ is assumed.

Now fix $`0< i< p`$ and a prime ideal $`P\subset R`$ such that $`T^i(x)-x\in P`$ for all $`x\in R`$. Put $`\mathfrak q=\iota^{-1}(P)`$. Applying the hypothesis to $`x=\iota(b)`$ shows that $`\sigma^i(b)-b\in\mathfrak q`$ for every $`b\in A`$. By injectivity of the power parametrization on $`0,\ldots,p-1`$, we have $`\sigma^i\ne 1`$. By the same result on powers applied to $`\sigma^i`$, every $`g\in G`$ is a nonnegative power of $`\sigma^i`$. For $`g=(\sigma^i)^k`$ and $`b\in A`$, the difference $`g(b)-b`$ is the sum of the successive differences $`\sigma^i((\sigma^i)^r(b))-(\sigma^i)^r(b)`$ for $`0\le r< k`$. Each lies in $`\mathfrak q`$, so $`g(b)-b\in\mathfrak q`$ for all $`g`$ and $`b`$.

In particular $`d\in\mathfrak q`$. The contraction $`\mathfrak q`$ is prime and contains the nonzero element $`d`$, so it defines a finite place $`u`$ of $`E'`$ with $`\mathfrak p_u=\mathfrak q`$. The congruences just proved show that each $`g`$ preserves $`\mathfrak q`$ and acts trivially on the residue field. Indeed, $`g`$ and $`g^{-1}`$ both carry $`\mathfrak q`$ into itself, and $`g(b)`$ and $`b`$ have the same class modulo $`\mathfrak q`$ for every $`b\in A`$. Hence every $`g\in G`$ lies in $`I_u`$. Also $`C`$ maps into $`(d)\subseteq\mathfrak q`$, so the assumed residue vanishing gives $`\mathrm{red}_u(m)=0`$.

Let $`J=\ker(\mathrm{red}_u)\subset R`$. For each finite place $`w`$ of $`E'`$, write $`v_w`$ for the canonical multiplicative $`w`$-adic valuation on the completion $`E'_w`$, with valuation ring $`\mathcal O_w=\{z\in E'_w : v_w(z)\le 1\}`$ and maximal ideal $`\mathfrak m_w=\{z\in\mathcal O_w : v_w(z)<1\}`$, and identify elements of $`E'`$ (and in particular of $`A`$) with their images in $`E'_w`$. The composite $`\mathrm{red}_u\circ\iota`$ is the canonical map $`A\to\mathcal O_u/\mathfrak m_u=k(u)`$; an element $`b\in A`$ maps to zero in $`k(u)`$ if and only if $`v_u(b)<1`$, that is, $`b\in\mathfrak p_u=\mathfrak q`$. Thus the contraction $`\iota^{-1}(J)`$ equals $`\mathfrak q`$. In particular, $`\iota(d)\in J`$.

We next show that $`J`$ equals the ideal $`\iota(\mathfrak q)R`$ of $`R`$ generated by $`\iota(\mathfrak q)`$ (more generally, any ideal of $`R`$ containing $`\iota(d)`$ with $`d\ne 0`$ is generated by its contraction to $`A`$). The inclusion $`\iota(\mathfrak q)R\subseteq J`$ is immediate from $`\iota^{-1}(J)=\mathfrak q`$. For the reverse inclusion, fix $`x\in J`$, with local components $`x_w\in\mathcal O_w`$. We first find $`b\in A`$ such that $`\iota(d)`$ divides $`\iota(b)-x`$ in $`R`$. Since $`d\ne 0`$ and $`A`$ is a Dedekind domain, the set $`S`$ of finite places $`w`$ of $`E'`$ with $`d\in\mathfrak p_w`$ is finite; for each $`w\in S`$, let $`n_w\ge 1`$ be the multiplicity of $`\mathfrak p_w`$ in $`(d)`$, so that $`v_w(d)>0`$ and an element $`z\in A`$ lies in $`\mathfrak p_w^{n_w}`$ if and only if $`v_w(z)\le v_w(d)`$. For each $`w\in S`$, because $`E'`$ is dense in $`E'_w`$ and $`\{z\in\mathcal O_w : v_w(z-x_w)< v_w(d)\}`$ is an open neighborhood of $`x_w`$ in $`E'_w`$, there exists $`\alpha_w\in E'`$ with $`v_w(\alpha_w)\le 1`$ and $`v_w(\alpha_w-x_w)< v_w(d)`$. Since $`\{z\in E' : v_w(z)\le 1\}`$ is the localization $`A_{\mathfrak p_w}`$, we can write $`\alpha_w=r_w/s_w`$ with $`r_w\in A`$ and $`s_w\in A\setminus\mathfrak p_w`$. Because $`\mathfrak p_w`$ is maximal and $`s_w\notin\mathfrak p_w`$, we have $`(s_w)+\mathfrak p_w^{n_w}=A`$, so $`s_wt_w+z_w=1`$ for some $`t_w\in A`$ and $`z_w\in\mathfrak p_w^{n_w}`$. Setting $`\beta_w=r_wt_w\in A`$ gives $`\beta_w-\alpha_w=-r_wz_w/s_w`$, whence $`v_w(\beta_w-\alpha_w)=v_w(r_w)v_w(z_w)v_w(s_w)^{-1}\le v_w(z_w)\le v_w(d)`$ (as $`v_w(r_w)\le 1`$ and $`v_w(s_w)=1`$), and by the ultrametric inequality $`v_w(\beta_w-x_w)\le v_w(d)`$.

The prime ideals $`\mathfrak p_w`$ for $`w\in S`$ are pairwise distinct maximal ideals of $`A`$, so the ideals $`\mathfrak p_w^{n_w}`$ ($`w\in S`$) are pairwise coprime. By the Chinese remainder theorem for $`A`$, there exists $`b\in A`$ such that $`b-\beta_w\in\mathfrak p_w^{n_w}`$ for every $`w\in S`$. For $`w\in S`$, we have $`v_w(b-\beta_w)\le v_w(d)`$ and $`v_w(\beta_w-x_w)\le v_w(d)`$, so the ultrametric inequality yields $`v_w(b-x_w)\le v_w(d)`$. For $`w\notin S`$, we have $`d\notin\mathfrak p_w`$, hence $`v_w(d)=1`$, while $`b\in A`$ and $`x_w\in\mathcal O_w`$ give $`v_w(b-x_w)\le 1=v_w(d)`$. Thus $`v_w(b-x_w)\le v_w(d)`$ at every finite place $`w`$ of $`E'`$. Since $`d\ne 0`$ has nonzero image in each $`E'_w`$, the element $`y_w=d^{-1}(b-x_w)\in E'_w`$ satisfies $`v_w(y_w)\le 1`$, i.e., $`y_w\in\mathcal O_w`$, for every $`w`$. Assembling these components produces $`y=(y_w)_w\in R`$ with $`\iota(b)-x=\iota(d)y`$. Since $`x\in J`$ and $`\iota(d)\in J`$, it follows that $`\iota(b)=x+\iota(d)y\in J`$, so $`b\in\iota^{-1}(J)=\mathfrak q`$. As $`b,d\in\mathfrak q`$, the relation $`x=\iota(b)-\iota(d)y`$ shows that $`x\in\iota(\mathfrak q)R`$. Hence $`J=\iota(\mathfrak q)R`$.

Since $`\mathfrak q=\iota^{-1}(P)`$, we have $`\iota(\mathfrak q)\subseteq P`$, so $`J=\iota(\mathfrak q)R\subseteq P`$. Because $`\mathrm{red}_u(m)=0`$, we obtain $`m\in J\subseteq P`$. This proves the prime-ideal condition for all $`i`$ and $`P`$, completing the tameness assertion for the chosen $`C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeLevel.lean#L37-L52)

```lean
lemma exists_isTameAtLevel_intAdeleMap : ∃ C ≠ 0, ∀ m : Ô E', intAdeleMap σ m = m →
  (∀ u, C.cast ∈ u.1 → (∀ g, g ∈ u.1.inertia Gal(E'/E)) → reduceAt u m = 0) →
  IsTameAtLevel (intAdeleMap σ) (finrank E E') m := by
  obtain ⟨⟨e, _⟩, b, x, _⟩ := hμ.exists_trace_eq_one, bijective_pow_gal hσ,
    not_forall.1 (hσ ∘ IsGaloisGroup.faithful (𝓞 E) (B := 𝓞 E').1)
  refine ⟨(span {σ • x - x}).absNorm, by simpa, fun m a h ↦ ⟨a, ⟨algebraMap _ _ e, 0, val_injective
    (by simp [b.sum_comp (· e), *, Finset.sum_range, ← map_sum, ← trace_eq_sum_automorphisms,
    -AlgEquiv.coe_pow])⟩, by ext; simp [↓adeleMap_pow_finrank_eq_one], finrank_pos,
    fun i l P _ hP ↦ ?_⟩⟩
  have H : ∀ g, g ∈ (P.under (𝓞 E')).inertia _ := (bijective_pow_gal ((@b.1 ⟨i, l.2⟩ 0).mt (by
    grind))).2.forall.2 (pow_mem (fun _ ↦ by simp; convert hP _; simp [← coe_inj, algebraMap.smul'])
      ·)
  exact map_le_of_le_comap (fun _ ↦ algebraMap_ResField_eq_zero.1) ((map_under_Ô (by simpa) (I :=
    RingHom.ker (reduceAt ⟨_, inferInstance, by simpa ∘ (·.le (H ..))⟩))
    (algebraMap_ResField_eq_zero.2
    (H ..))).ge (h _ ((span_singleton_le_iff_mem _).2 (H ..) (absNorm_mem _)) H))
```
