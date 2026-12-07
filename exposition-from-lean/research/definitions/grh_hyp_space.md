---
type: definition
title: "Hyperbolic Hermitian space with an explicit adelic frame"
status: draft
depends_on: [grh_space_2, grh_hyp_signs, grh_norm_neg_one, grh_trace_one_adele, grh_mk_adelic_gl, grh_weil_data, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hypSpace"
  module: "Lib.Weil.MixedModel.HyperbolicSpace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/HyperbolicSpace.lean"
  lines: "23-28"
  statement_hash: "82ad59df8778"
  proof_hash: "0becc96d23c3"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`p`$ be any finite index set, including the empty set, and put $`P=p\sqcup p`$. The sign function $`s=s_p^{\pm}\colon P\to\mathbb Z^\times`$ of [hyperbolic signs](grh_hyp_signs.md) is $`+1`$ on the first copy and $`-1`$ on the second. Write $`I`$ for the identity matrix indexed by $`p`$ and $`I_P`$ for the identity indexed by $`P`$.

Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Let $`c\in\mathbb A_{E,f}`$ be the underlying finite adele of the [chosen integral finite adele unit of norm](grh_norm_neg_one.md) $`-1`$, the chosen unit of the subring of finite adeles integral at every finite place with $`\bar c c=-1`$. This choice uses the stable unramifiedness supplied by the Weil data. Let $`\tau_{\mathcal W}\in\mathbb A_{E,f}`$ be the [image](grh_trace_one_adele.md) of the algebraic integer $`(1-j^{-1})/2`$, where $`j\in E`$ is the element of the Weil data. Thus $`\tau_{\mathcal W}+\bar\tau_{\mathcal W}=1`$. The bar denotes the involution induced by CM conjugation on finite adeles and ordinary complex conjugation on complex entries.

We write $`\mathbb H_p`$ for the hyperbolic Hermitian space, the [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,P,s)`$ defined as follows. Its matrix over $`E`$ is

```math
J=\begin{pmatrix}0&I\\ I&0\end{pmatrix}.
```

Its frame $`x=((x_w)_w,x_f)\in\mathrm{GL}_P(\mathbb A_E)`$ is [assembled](grh_mk_adelic_gl.md) entrywise from the following components and their inverses. At every infinite place $`w`$ the component and its inverse are

```math
x_w=\frac{1}{\sqrt2}\begin{pmatrix}I&-I\\ I&I\end{pmatrix},\qquad
x_w^{-1}=\frac{1}{\sqrt2}\begin{pmatrix}I&I\\ -I&I\end{pmatrix},
```

where $`\sqrt2`$ is the positive real square root viewed in $`\mathbb C`$. The finite component and its inverse are

```math
x_f=\begin{pmatrix}I&-cI\\ \tau_{\mathcal W} I&c\bar\tau_{\mathcal W} I\end{pmatrix},\qquad
x_f^{-1}=\begin{pmatrix}\bar\tau_{\mathcal W} I&I\\ \bar c\,\tau_{\mathcal W} I&-\bar c I\end{pmatrix}.
```

The required Gram condition is the identity

```math
x^\dagger J_{\mathbb A_E}x=J_{s,\mathbb A},
```

where $`\dagger`$ is conjugate transpose and $`J_{\mathbb A_E}`$ is obtained by mapping the entries of $`J`$ via the chosen embeddings at infinity and the canonical map to the finite adeles. The right-hand side is the [standard form](grh_std_form_2.md), with component $`\mathrm{diag}(I,-I)`$ at every infinite place and component $`I_P`$ over the finite adeles.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/HyperbolicSpace.lean#L23-L28)

```lean
/-- Hyperbolic space of rank 2p: Gram matrix with blocks (0, 1; 1, 0), signs +1 on the first p
and −1 on the last p coordinates, with an explicit adelic frame. -/
@[simps J] noncomputable def hypSpace :
  Space E _ (hypSigns p) := let c := Weil.normNegOne.1.1; let ϵ : 𝔸f E := traceOneAdele
    by refine ⟨fromBlocks 0 1 1 0, mkAdelicGL (fun _ ↦ ⟨(√2 : ℂ)⁻¹ • fromBlocks 1 (-1) 1 1,
      (√2 : ℂ)⁻¹ • fromBlocks 1 1 (-1) 1, ?_, ?_⟩, ⟨fromBlocks 1 (-c • 1) (ϵ • 1)
      ((c * star ϵ) • 1), fromBlocks (star ϵ • 1) 1 ((star c * ϵ) • 1) (-star c • 1), ?_, ?_⟩),
      gram_mkAdelicGL ?_ ?_⟩ <;> simp [signMatrix] <;> grind [star_normNegOne_mul_self]
```
