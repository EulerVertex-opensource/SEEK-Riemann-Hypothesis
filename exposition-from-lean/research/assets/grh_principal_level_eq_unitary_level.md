---
type: lemma
title: "The principal level defined by reduction equals the unitary congruence subgroup"
status: draft
source:
  kind: note
depends_on: [grh_inv_g_idele_smul_mem_iff, grh_int_gl_map_reduce_above_g]
uses_definitions: [grh_g_idele, grh_lat_middle, grh_split_gram, grh_reduce_above_g, grh_id_or_inv_adjoint]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.principalLevel_eq_unitaryLevel"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "154-157"
  statement_hash: "ac792136afe7"
  proof_hash: "67d75b44237c"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place of $`E`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$.

Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles and $`O=\widehat{\mathcal O}_E`$ for its subring of elements integral at every finite place. Put $`B=\{0,\dots,\varrho-1\}\sqcup((\kappa\sqcup\{*\})\sqcup\{0,\dots,\varrho-1\})`$. Let $`T=T^{\mathrm{lat}}_{S,A}`$ be the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) and let $`J=J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$, so in the displayed order of the three blocks,

```math
J=\begin{pmatrix}0&0&I_{\varrho}\\0&T&0\\I_{\varrho}&0&0\end{pmatrix}.
```

Let $`U(J)=\{h\in\mathrm{GL}_B(A):h^*Jh=J\}`$, where $`h^*`$ is the conjugate transpose for the CM involution on $`A`$. Set $`K^{\mathrm{lat}}=U(J)\cap\mathrm{GL}_B(O)`$, viewing $`\mathrm{GL}_B(O)`$ inside $`\mathrm{GL}_B(A)`$. For $`i\in\{0,1\}`$, let $`g_i`$ be the $`i`$-th level prime of $`S`$ and $`\mathcal P_i`$ the set of chosen places over it. For $`w\in\mathcal P_i`$, let $`k_w`$ be the residue field of the completion $`E_w`$. Let

```math
\mathrm{red}:K^{\mathrm{lat}}\longrightarrow\prod_{i\in\{0,1\}}\prod_{w\in\mathcal P_i}\mathrm{GL}_B(k_w)
```

be entrywise reduction at the chosen places, and let $`\iota:K^{\mathrm{lat}}\hookrightarrow U(J)`$ be inclusion. With $`g`$ the [finite idele](../definitions/grh_g_idele.md) given by the image of $`g_0g_1`$ as a unit of $`A`$, the following equality holds as subgroups of $`U(J)`$:

```math
\iota(\ker\mathrm{red})=\{h\in U(J):h\in\mathrm{GL}_B(O)\text{ and }g^{-1}(h-I_B)\in\mathrm{Mat}_B(O)\}.
```

The left subgroup is the principal congruence subgroup $`K(g)`$ of $`S`$ and the right subgroup is the principal congruence subgroup of $`U(J)`$ modulo $`g`$ $`\Gamma_J(g)`$, taken with respect to the subring $`O`$.

## Proof

For each $`i\in\{0,1\}`$, $`w\in\mathcal P_i`$, and Boolean $`b`$, let $`\mathrm{red}^{b}_w:O\to k_w`$ be the [reduction with optional conjugation](../definitions/grh_reduce_above_g.md). For $`b=\mathrm{false}`$ it is evaluation at $`w`$ followed by residue reduction. For $`b=\mathrm{true}`$ it first applies the CM involution on $`O`$. The [criterion for integrality after scaling by the inverse level idele](grh_inv_g_idele_smul_mem_iff.md) gives, for every $`r\in O`$,

```math
g^{-1}r\in O\quad\Longleftrightarrow\quad \mathrm{red}^{b}_w(r)=0\ \text{for every }i\in\{0,1\},\ w\in\mathcal P_i,\ b\in\{\mathrm{false},\mathrm{true}\}.
```

For $`h\in K^{\mathrm{lat}}`$, denote by $`\mathrm{red}^{b}_w(h)`$ the matrix obtained by applying the map to each entry. It is invertible because applying the same ring map to the integral inverse of $`h`$ gives an inverse. By the entrywise criterion for a matrix to map to the identity, the equality $`\mathrm{red}^{b}_w(h)=I_B`$ is equivalent to $`\mathrm{red}^{b}_w((h-I_B)_{ac})=0`$ for every $`a,c\in B`$.

Write $`\mathrm{red}(h)_{i,w}`$ for the $`(i,w)`$ component of $`\mathrm{red}(h)`$. The [reduction of conjugated integral stabilizer elements](grh_int_gl_map_reduce_above_g.md) identifies $`\mathrm{red}^{b}_w(h)`$ with $`\alpha_{J_w}^{\,b}(\mathrm{red}(h)_{i,w})`$, where $`\alpha_{J_w}^{\,b}`$ is the [identity or twisted inverse transpose](../definitions/grh_id_or_inv_adjoint.md) over $`k_w`$. For $`b=\mathrm{false}`$ this is the identity automorphism. For $`b=\mathrm{true}`$ it sends $`u`$ to $`J_w^{-1}(u^{-1})^{\mathsf T}J_w`$, where $`J_w=J_{T^{\mathrm{lat}}_{S,k_w}}`$. Both maps fix $`I_B`$.

Take an element of $`\iota(\ker\mathrm{red})`$ and represent it by $`h\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(h)=1`$. Every component $`\mathrm{red}(h)_{i,w}`$ is the identity. The reduction identity therefore gives $`\mathrm{red}^{b}_w(h)=I_B`$ for both Boolean values at every chosen place. For each $`a,c\in B`$, the entry $`r=(h-I_B)_{ac}`$ lies in $`O`$ since $`h`$ is integral. The matrix identity criterion shows that every $`\mathrm{red}^{b}_w`$ sends $`r`$ to zero. The scalar equivalence then gives $`g^{-1}r\in O`$. Thus $`g^{-1}(h-I_B)`$ has integral entries, as required for $`\Gamma_J(g)`$.

Conversely, an element $`h`$ of $`\Gamma_J(g)`$ belongs to $`K^{\mathrm{lat}}`$ by its integral invertibility and satisfies $`g^{-1}(h-I_B)_{ac}\in O`$ for every $`a,c\in B`$. Since $`(h-I_B)_{ac}\in O`$, the scalar equivalence implies that each such entry reduces to zero for every $`(i,w,b)`$. Taking $`b=\mathrm{false}`$, the matrix identity criterion gives $`\mathrm{red}^{\mathrm{false}}_w(h)=I_B`$ for every $`(i,w)`$. These are exactly the components of $`\mathrm{red}(h)`$, so $`\mathrm{red}(h)=1`$ in the product. Hence $`h`$ is the image under $`\iota`$ of an element of $`\ker\mathrm{red}`$. The two inclusions prove equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L154-L157)

```lean
lemma principalLevel_eq_unitaryLevel : S.principalLevel = unitaryLevel (Ô E) S.gIdele _ :=
  le_antisymm (fun _ ⟨k, h, e⟩ ↦ e ▸ ⟨k.2, ((S.inv_gIdele_smul_mem_iff ⟨_, _⟩).2 fun _ ↦
  map_eq_one.1 ((intGL_map_reduceAboveG ..).trans (by aesop)) · ·)⟩) fun k ⟨m, h⟩ ↦ ⟨⟨k, m⟩,
  funext₂ (map_eq_one.2 fun _ _ ↦ (inv_gIdele_smul_mem_iff ..).1 (by apply h) ⟨⟨·, ·⟩, false⟩), rfl⟩
```
