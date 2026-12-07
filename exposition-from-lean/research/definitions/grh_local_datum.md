---
type: definition
title: "Local datum in the adelic Weil model of a Hom space"
status: draft
depends_on: [grh_reads_at_2, grh_integrated, grh_named_vector, grh_weil_data, grh_semilocal_field, grh_is_valuation_pair, grh_schrodinger_comb, grh_name, grh_proj_on, grh_fin_vec_2, grh_adelic_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localDatum"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "85-85"
  statement_hash: "66558df28798"
  proof_hash: "fb112e6064bf"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with signs $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$. Let $`F`$ be a [semilocal field](grh_semilocal_field.md). Thus $`F`$ is a locally compact Polish commutative topological ring with a Borel additive Haar measure, a compact open subring $`O_F`$ of measure one, and a topologically nilpotent unit $`\varpi\in O_F`$ such that $`O_F\subseteq F`$ is a [valuation pair](grh_is_valuation_pair.md).

Let $`A\subseteq\Sigma_f`$ be a set of finite places of $`E`$ and let $`\pi\colon\mathbb A_{E,f}\to F`$ be a unital ring homomorphism. Let $`S`$ and $`T`$ be pointed Hermitian spaces over $`E`$ of types $`(n,s)`$ and $`(n',s')`$, respectively. Such a space consists of a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is diagonal with the specified signs at each infinite place and is the identity at each finite place. Put $`V=\mathrm{Hom}(S,T)`$, with index set $`N=n'\times n`$, signs $`\epsilon_{ij}=s'(i)s(j)`$, Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$, and adelic frame $`x_T\otimes x_S^{-\mathsf T}`$.

Put $`N_\infty=V_E^\infty\times N`$ and $`W_\infty=\mathbb C^{N_\infty}`$. Let $`D`$ be diagonal with entry $`\epsilon_{ij}`$ at $`(w,i,j)`$. The real vacuum model uses the bicharacter $`\beta_\infty(x,y)=\exp((y^*Dx-x^*Dy)/2)`$, the Gaussian $`e_\infty(x)=\exp(-\lVert x\rVert^2/2)`$, and the measure $`\mu_\infty`$ given by Lebesgue measure divided by the circle constant raised to the power $`|N_\infty|`$. Take $`v`$ in this model, so $`v`$ is $`\mu_\infty`$-integrable and satisfies, for every $`x\in W_\infty`$,

```math
v(x)=\int_{W_\infty}v(y)\,\beta_\infty(y,x)\,e_\infty(x-y)\,d\mu_\infty(y).
```

Take any function $`\Psi\colon\mathrm{Mat}_{n',n}(F)\to\mathbb C`$, and assume that $`\pi`$ [reads the components](grh_reads_at_2.md) at $`A`$. Write $`\mathbf 1_A\in\mathbb A_{E,f}`$ for the idempotent with component one on $`A`$ and zero elsewhere, and write $`\widehat O_E`$ for the subring of finite adeles integral at every finite place. This assumption asserts that $`A\cap\overline A=\varnothing`$, that $`\pi(x)\in O_F`$ if and only if $`\mathbf 1_Ax\in\widehat O_E`$ for every finite adele $`x`$, and that $`\pi`$ is continuous and admits a continuous additive section $`\sigma\colon F\to\mathbb A_{E,f}`$ with $`\pi(\sigma(y))=y`$ for every $`y\in F`$ and $`\sigma(\pi(x))=\mathbf 1_Ax`$ for every $`x\in\mathbb A_{E,f}`$.

Write $`X_f=(\mathbb A_{E,f})^N`$ and define $`g\colon X_f\to\mathbb C`$ by $`g(x)=\Psi((\pi(x_{ij}))_{i\in n',\,j\in n})`$. Let $`C^{\mathrm{Sch}}_A`$ be the [Schrödinger combination map](grh_schrodinger_comb.md), the linear map that takes finitely supported coefficients on $`X_f`$ to the corresponding linear combination of Schrödinger translates at $`A`$ of the indicator of vectors integral on $`A`$. Let $`G_A`$ be the fixed linear generalized inverse of $`C^{\mathrm{Sch}}_A`$ chosen in the [naming map](grh_name.md) $`\mathcal N_A`$, so $`C^{\mathrm{Sch}}_AG_AC^{\mathrm{Sch}}_A=C^{\mathrm{Sch}}_A`$. Set $`c=G_Ag`$. If $`g`$ lies in the image of $`C^{\mathrm{Sch}}_A`$, then $`C^{\mathrm{Sch}}_Ac=g`$. For every $`g`$, including those outside that image, the definition uses the same fixed $`G_A`$.

Let $`\varphi^\circ_V`$ be the adelic vacuum vector in $`\mathcal S(V)`$, the $`L^1`$ vacuum model for the adelic Heisenberg datum of $`V`$. Let $`\varrho_V`$ be its Heisenberg representation and let $`P^A_V`$ be the [finite-place averaging operator](grh_proj_on.md) at $`A`$. Applying the naming operator at $`A`$ to the vacuum gives the [named vector](grh_named_vector.md)

```math
\varphi_\Psi=\sum_{t\in\mathrm{supp}(c)}c(t)\,\varrho_V\!\left(\lambda_f\bigl(\mathbf 1_{A\cup\overline A}t\bigr)\right)P^A_V\varphi^\circ_V.
```

Here the idempotent acts coordinatewise, and $`\lambda_f`$ is the model's [finite-coordinate inclusion](grh_fin_vec_2.md), with zero archimedean part and finite part scaled by the finite idele $`\alpha`$ from the Weil data. With $`\Sigma_\epsilon`$ the coordinate isomorphism of the [orthogonal sum decomposition](grh_adelic_sum.md) for $`V`$, we write $`\varphi_{v,\Psi}`$ for the local datum

```math
\varphi_{v,\Psi}
=\int_{W_\infty} v(y)\,\varrho_V\bigl(\Sigma_\epsilon(y,0)\bigr)\varphi_\Psi\,d\mu_\infty(y)
\quad\in\mathcal S(V).
```

This is the Banach-space integral defining the [integrated archimedean action](grh_integrated.md) $`I_V`$, so $`\varphi_{v,\Psi}=I_V(v)\varphi_\Psi`$. The assumption that $`\pi`$ reads the components at $`A`$ supplies the reading conditions, while the defining formula uses $`A`$ and $`\pi`$ directly.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L85-L85)

```lean
/-- The datum in 𝒮(Hom(S,T)) with real part v, the function Ψ of the components at A, read
through π, and the vacuum at the other finite places. -/
abbrev localDatum (r : ReadsAt A π) := integrated _ v (delta% namedVector S T Ψ r)
```
