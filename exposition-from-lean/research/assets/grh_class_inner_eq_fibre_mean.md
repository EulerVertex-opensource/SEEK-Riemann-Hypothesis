---
type: lemma
title: "Conjugacy coverage of the fibre and the class inner product formula"
status: draft
source:
  kind: note
depends_on: [grh_apply_emb_eq_one]
uses_definitions: [grh_descends_on_coset, grh_class_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRootChoice.classInner_eq_fibre_mean"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "120-135"
  statement_hash: "f7bce8c8318a"
  proof_hash: "a25843f4b8c0"
---

## Statement

Let $`E`$, $`\Gamma`$, and $`G`$ be finite groups, let $`\pi\colon E\to\Gamma`$ and $`j\colon G\to E`$ be group homomorphisms, and let $`\sigma\in\Gamma`$ and $`r\colon G\to E`$. Write $`d=\mathrm{ord}(\sigma)`$ and $`K=\ker\pi`$. Assume that $`j`$ is injective, that $`\pi(r(\gamma))=\sigma`$ and $`r(\gamma)^d=j(\gamma)`$ for every $`\gamma\in G`$, and that for all $`v,\gamma\in G`$,
```math
r(v\gamma v^{-1})=j(v)r(\gamma)j(v)^{-1}.
```
Assume also that for every $`x\in E`$ and every $`\gamma,\delta\in G`$, if $`\pi(x)=1`$ and $`xr(\delta)x^{-1}=r(\gamma)`$, then $`x\in j(G)`$.

The following two assertions hold jointly.

1. For every $`s\in E`$ with $`\pi(s)=\sigma`$, there exist $`x\in E`$ and $`\gamma\in G`$ such that $`\pi(x)=1`$ and $`xr(\gamma)x^{-1}=s`$.
2. For every $`h\colon E\to\mathbb C`$, $`f\colon G\to\mathbb C`$, $`g\colon E\to\mathbb C`$, and $`f'\colon G\to\mathbb C`$, assume that for every $`s\in E`$ and $`\gamma\in G`$ with $`\pi(s)=\sigma`$ and $`s^d=j(\gamma)`$, one has $`h(s)=f(\gamma)`$ and $`g(s)=f'(\gamma)`$. Assume further that for all $`s,x\in E`$ with $`\pi(x)=1`$, one has $`h(xsx^{-1})=h(s)`$ and $`g(xsx^{-1})=g(s)`$. Then

   $`\displaystyle [E:K]\,\frac{1}{|E|}\sum_{s\in E} \begin{cases} \overline{h(s)}\,g(s),&\pi(s)=\sigma,\\ 0,&\pi(s)\ne\sigma \end{cases} =\frac{1}{|G|}\sum_{\gamma\in G}\overline{f(\gamma)}\,f'(\gamma).`$

## Proof

Put $`F=\{s\in E:\pi(s)=\sigma\}`$ and $`H=j(G)`$. For every $`\gamma\in G`$, applying $`\pi`$ to $`r(\gamma)^d=j(\gamma)`$ gives $`\pi(j(\gamma))=\sigma^d=1`$. Thus $`H`$ is a subgroup of $`K`$, and injectivity of $`j`$ gives $`|H|=|G|`$. With $`a=r(1_G)`$, the map $`k\mapsto ka`$ is a bijection $`K\to F`$. Indeed, $`\pi(a)=\sigma`$, and for $`s\in F`$ the inverse sends $`s`$ to $`sa^{-1}\in K`$. Hence $`|F|=|K|`$.

Choose a representative $`t_C\in K`$ for each left coset $`C`$ of $`H`$ in $`K`$. The map
```math
\Phi\colon (K/H)\times G\longrightarrow F,\qquad \Phi(C,\gamma)=t_Cr(\gamma)t_C^{-1},
```
where $`K/H`$ denotes the set of left cosets, takes values in $`F`$ because $`\pi(t_C)=1`$ and $`\pi(r(\gamma))=\sigma`$. If $`\Phi(C,\gamma)=\Phi(D,\delta)`$, then $`x=t_C^{-1}t_D\in K`$ satisfies $`xr(\delta)x^{-1}=r(\gamma)`$. The conjugator hypothesis gives $`x\in H`$, so $`C=D`$ and the chosen representatives coincide. Cancelling the conjugation gives $`r(\gamma)=r(\delta)`$. Taking $`d`$-th powers gives $`j(\gamma)=j(\delta)`$, so $`\gamma=\delta`$. This proves injectivity. The cosets partition $`K`$ into sets of size $`|H|`$, so the domain has size $`[K:H]|G|=[K:H]|H|=|K|=|F|`$. An injection between finite sets of equal size is surjective. Each $`s\in F`$ therefore has a preimage $`(C,\gamma)`$, and $`x=t_C`$ gives the first assertion.

Now fix the four functions satisfying the hypotheses of the second assertion. The descent hypotheses at $`r(\gamma)`$ give $`h(r(\gamma))=f(\gamma)`$ and $`g(r(\gamma))=f'(\gamma)`$, since $`r(\gamma)\in F`$ and $`r(\gamma)^d=j(\gamma)`$. Invariance under conjugation by $`t_C\in K`$ gives $`h(\Phi(C,\gamma))=f(\gamma)`$ and $`g(\Phi(C,\gamma))=f'(\gamma)`$. Reindexing by the bijection yields
```math
\sum_{s\in F}\overline{h(s)}\,g(s)
=\sum_{C\in K/H}\sum_{\gamma\in G}\overline{f(\gamma)}\,f'(\gamma)
=[K:H]\sum_{\gamma\in G}\overline{f(\gamma)}\,f'(\gamma).
```
The sum over $`E`$ in the statement equals the sum over $`F`$ because each term outside $`F`$ is zero. The coset identities $`|E|=[E:K]|K|`$ and $`|K|=[K:H]|G|`$ give
```math
\frac{[E:K]}{|E|}[K:H]=\frac{1}{|G|}.
```
All cardinalities and indices cancelled here are positive, since the groups contain their identities and the coset sets contain the identity cosets. Applying this factor to the reindexed sum proves the second assertion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L120-L135)

```lean
lemma IsRootChoice.classInner_eq_fibre_mean : (∀ s, π s = σ → ∃ x γ, π x = 1 ∧ x * r γ * x⁻¹ = s) ∧
  ∀ {h f g f'}, DescendsOnCoset π σ j h f → DescendsOnCoset π σ j g f' →
  (∀ s x, π x = 1 → h (x * s * x⁻¹) = h s ∧ g (x * s * x⁻¹) = g s) →
  π.ker.index * finMean (fun s ↦ ite (π s = σ) (conj (h s) * g s) 0) = classInner f f' := by
  let i := (j.codRestrict π.ker R.apply_emb_eq_one).range
  obtain ⟨n, o⟩ := (R.pow_eq 1).1 ▸ Nat.card_congr (π.fiberEquivKer _), fun x : π.ker ↦
    π.mem_ker.1 x.2
  have b := @Injective.bijective_of_nat_card_le ((_ ⧸ i) × G) (π ⁻¹' {σ}) _ (fun (x, γ) ↦ ⟨x.out *
    r γ * x.out.1⁻¹, by simp [*, R.pow_eq]⟩) (fun ⟨_, δ⟩ ⟨x, γ⟩ h ↦ by simp_all [
       x.out_equiv_out.1 (QuotientGroup.leftRel_apply.2 ((R.mem_range_of_conj _ γ _ (o _)
    (by simpa [mul_assoc] using congr(x.out⁻¹ * $h.1 * x.out))).imp fun _ ↦ Subtype.ext))]; grind)
    (n ▸ i.index_mul_card ▸ Nat.card_prod _ G ▸ mul_le_mul_right (Finite.card_range_le _) _)
  use (by grind [b.2 ⟨·, ·⟩]); intros
  erw [finMean, finsum_eq_sum_of_fintype, ← sum_filter, sum_subtype _ mem_filter_univ,
    ← b.sum_comp, ← π.ker.index_mul_card, ← n]
  simp [← Fintype.card_of_bijective b, *, finMean, field]; grind [DescendsOnCoset]
```
