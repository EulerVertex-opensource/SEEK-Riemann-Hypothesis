---
type: lemma
title: "Induction preserves descent on a coset"
status: draft
source:
  kind: note
depends_on: [grh_class_inner_eq_fibre_mean, grh_descends_on_coset_comp, grh_apply_emb_eq_one, grh_conj_count_conj]
uses_definitions: [grh_is_root_choice, grh_descends_on_coset, grh_class_inner, grh_conj_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DescendsOnCoset.induce"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "149-163"
  statement_hash: "5472812a0c53"
  proof_hash: "9473512b38b7"
---

## Statement

Let $`E,E',\Gamma,G,G'`$ be finite groups, let $`\pi:E\to\Gamma`$, $`j:G\to E`$, and $`\rho:E'\to E`$ be homomorphisms, and let $`\sigma\in\Gamma`$, $`r:G\to E`$, and $`h:E'\to\mathbb C`$. Write $`m=\mathrm{ord}(\sigma)`$. For a homomorphism $`p:H\to\Gamma`$, a homomorphism $`i:L\to H`$, and a map $`u:L\to H`$, a root choice for $`(p,\sigma,i)`$ means that $`i`$ is injective, that $`p(u(\gamma))=\sigma`$ and $`u(\gamma)^m=i(\gamma)`$ for every $`\gamma\in L`$, and that $`u(v\gamma v^{-1})=i(v)u(\gamma)i(v)^{-1}`$ for every $`v,\gamma\in L`$. It also requires that for every $`x\in\ker p`$ and $`\gamma,\delta\in L`$, the equality $`xu(\delta)x^{-1}=u(\gamma)`$ implies $`x\in i(L)`$.

Assume that $`r`$ is a root choice for $`(\pi,\sigma,j)`$ and that $`h`$ is a class function. Let $`\rho_0:G'\to G`$ be a map and $`j':G'\to E'`$ a homomorphism such that $`\rho(j'(\delta))=j(\rho_0(\delta))`$ for every $`\delta\in G'`$. Let $`f:G'\to\mathbb C`$ and $`r':G'\to E'`$ satisfy the following conditions: $`r'`$ is a root choice for $`(\pi\circ\rho,\sigma,j')`$, and for every $`t\in E'`$ and $`\delta\in G'`$, if $`(\pi\circ\rho)(t)=\sigma`$ and $`t^m=j'(\delta)`$, then $`h(t)=f(\delta)`$.

Let $`F:G\to\mathbb C`$ be a class function. Assume that for every complex-valued class function $`\chi`$ on $`G`$,

```math
\langle F,\chi\rangle_G=\langle f,\chi\circ\rho_0\rangle_{G'},
```

where $`\langle a,b\rangle_L=|L|^{-1}\sum_{y\in L}\overline{a(y)}b(y)`$. For $`s,t\in E`$, put $`C(s,t)=\#\{x\in\ker\pi:xtx^{-1}=s\}`$, viewed as a complex number, and define

```math
I(s)=[E':\ker(\pi\circ\rho)]\,\langle C(s,\rho(\cdot)),h\rangle_{E'}.
```

Then for every $`s\in E`$ and $`\gamma\in G`$, if $`\pi(s)=\sigma`$ and $`s^m=j(\gamma)`$, then $`I(s)=F(\gamma)`$.

## Proof

Fix $`s\in E`$ and $`\gamma\in G`$ with $`\pi(s)=\sigma`$ and $`s^m=j(\gamma)`$. Set $`p=\pi\circ\rho`$, $`A(t)=C(s,\rho(t))`$ for $`t\in E'`$, and $`\chi(\delta)=C(s,r(\delta))`$ for $`\delta\in G`$. By the [invariance of the kernel conjugator count under conjugation](grh_conj_count_conj.md), conjugation by an element of $`\ker\pi`$ preserves $`C`$ in either argument separately, by taking the conjugator in the other argument to be the identity. Hence $`A`$ is invariant under conjugation by $`\ker p`$, since $`\rho(\ker p)\subseteq\ker\pi`$. The function $`h`$ has this invariance because it is a class function. If $`p(t)\ne\sigma`$, then $`A(t)=0`$, since $`x\rho(t)x^{-1}=s`$ with $`x\in\ker\pi`$ would imply $`p(t)=\pi(s)`$.

For $`t\in E'`$ and $`\delta\in G'`$ with $`p(t)=\sigma`$ and $`t^m=j'(\delta)`$, one has $`\pi(\rho(t))=\sigma`$ and $`\rho(t)^m=j(\rho_0(\delta))`$. Apply the [descent of a kernel-conjugation-invariant function along a root choice](grh_descends_on_coset_comp.md) for $`r`$ to the function $`C(s,\cdot)`$, using its invariance in the second argument. This gives $`A(t)=\chi(\rho_0(\delta))`$. Thus $`A`$ descends to $`\chi\circ\rho_0`$, and $`h`$ descends to $`f`$ by hypothesis. The second part of the [class inner product formula over the fibre](grh_class_inner_eq_fibre_mean.md) for $`r'`$ now identifies the index times the mean of $`\overline{A(t)}h(t)`$ restricted to $`p(t)=\sigma`$ with $`\langle\chi\circ\rho_0,f\rangle_{G'}`$. The vanishing of $`A`$ off that fibre gives

```math
I(s)=\langle\chi\circ\rho_0,f\rangle_{G'}.
```

The root choice for $`r`$ gives $`\pi(j(v))=1`$ for every $`v\in G`$, since [the root-choice embedding has image in the kernel](grh_apply_emb_eq_one.md). Its conjugation equivariance, together with the invariance of $`C`$ in the second argument, gives $`\chi(v\delta v^{-1})=\chi(\delta)`$ for every $`v,\delta\in G`$. Taking complex conjugates in the assumed identity for this class function and using conjugate symmetry of the two inner products gives $`I(s)=\langle\chi,F\rangle_G`$.

For each $`\delta\in G`$, apply the [descent along a root choice](grh_descends_on_coset_comp.md) to the function $`C(\cdot,r(\delta))`$, using invariance in the first argument and the hypotheses on $`s`$. This gives $`\chi(\delta)=C(r(\gamma),r(\delta))`$. Every $`x\in\ker\pi`$ with $`xr(\delta)x^{-1}=r(\gamma)`$ lies in $`j(G)`$ by the root-choice condition and has a unique preimage $`v\in G`$ by injectivity of $`j`$. For $`x=j(v)`$, equivariance gives $`xr(\delta)x^{-1}=r(v\delta v^{-1})`$. Equality with $`r(\gamma)`$ implies $`v\delta v^{-1}=\gamma`$ upon raising both sides to the $`m`$-th power and using injectivity of $`j`$. Conversely, if $`v\delta v^{-1}=\gamma`$, equivariance and $`j(v)\in\ker\pi`$ show that $`j(v)`$ is counted. Consequently $`\chi(\delta)`$ is the number of $`v\in G`$ with $`\delta=v^{-1}\gamma v`$. This count is real. Summing over $`\delta`$ and then over the unique value $`\delta=v^{-1}\gamma v`$ for each $`v`$ gives

```math
\langle\chi,F\rangle_G
=\frac{1}{|G|}\sum_{v\in G}F(v^{-1}\gamma v)
=F(\gamma),
```

where the last equality uses that $`F`$ is a class function. Thus $`I(s)=F(\gamma)`$ as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L149-L163)

```lean
lemma DescendsOnCoset.induce (c : IsClassFunction h) ρ₀ {j' : G' →* E'} (e : ∀ γ, ρ (j' γ) =
  j (ρ₀ γ)) {f r'} (S : IsRootChoice (π.comp ρ) σ j' r') (l : DescendsOnCoset (π.comp ρ) σ j' h f)
  {F} (C : IsClassFunction F) (hF : ∀ χ, IsClassFunction χ → classInner F χ =
  classInner f (χ ∘ ρ₀)) : DescendsOnCoset π σ j (induceClassFn π ρ h) F := fun s γ a b ↦ by
  have q t x (m : π x = π 1) :=
    And.intro (conjCount_conj m s t) (conjCount_conj m.symm t); simp [forall_and] at q
  refine .trans congr(_ * finMean $(by simp +contextual [funext_iff, conjCount,
    ne_of_apply_ne π, *])) ((S.classInner_eq_fibre_mean.2 (fun _ δ a _ ↦
    R.descendsOnCoset_comp q.1 _ (ρ₀ δ) a (by grind)) l (by aesop)).trans ?_)
  simpa [fun δ ↦ (R.descendsOnCoset_comp (g := (conjCount π · (r δ))) (by grind) s γ a b).trans
    (Fintype.sum_of_injective j R.injective (fun v ↦ ite (δ = (MulAut.conj v)⁻¹ • γ) 1 0) _
    (by grind [j.mem_range]) (by
    simp [R.apply_emb_eq_one, ← R.map_conj, ↓eq_inv_smul_iff]; grind)).symm, finMean,
    apply_ite conj, -sum_boole, @sum_comm G, ← map_inv, C, -inv_inv] using
    congr(conj $(hF (conjCount π s ∘ r) (by grind [R.apply_emb_eq_one]))).symm
```
