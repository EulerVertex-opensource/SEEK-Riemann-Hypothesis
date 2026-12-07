---
type: lemma
title: "The rational-coordinate matrix map is a topological embedding"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_coord_matrix, grh_std_form_2, grh_g_mat, grh_to_unitary]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isEmbedding_ratCoordMatrix"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "89-90"
  statement_hash: "8d648984c263"
  proof_hash: "29d726674977"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ be a sign function, and let $`V=(J,x)`$ be a Hermitian space with a chosen adelic point for $`(E,\iota,\varepsilon)`$. Thus $`J\in\mathrm{Mat}_{\iota}(E)`$ and $`x\in\mathrm{GL}_{\iota}(\mathbb A_E)`$ satisfy $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise image of $`J`$ in the adeles, $`*`$ denotes conjugate transpose, and the [standard form](../definitions/grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ has component $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at the finite adeles. Write

```math
G(E,\varepsilon)=\left(\prod_{w\mid\infty} U(\mathrm{diag}(\varepsilon))(\mathbb C)\right)\times U(I)(\mathbb A_{E,f}),
```

where $`U(H)`$ consists of the invertible matrices $`u`$ satisfying $`u^*Hu=H`$. Assemble the components of $`g\in G(E,\varepsilon)`$ into the [adelic matrix](../definitions/grh_g_mat.md) $`\widetilde g`$. The [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md)

```math
M_V\colon G(E,\varepsilon)\longrightarrow\mathrm{Mat}_{\iota}(\mathbb A_E),\qquad g\longmapsto x\,\widetilde g\,x^{-1},
```

is a topological embedding for the product topology on $`G(E,\varepsilon)`$ and the entrywise adelic topology on the matrix space.

## Proof

The map $`M_V`$ is the composite of the assembly map $`g\mapsto\widetilde g`$ from $`G(E,\varepsilon)`$ to $`\mathrm{Mat}_{\iota}(\mathbb A_E)`$ with conjugation $`A\mapsto xAx^{-1}`$ on $`\mathrm{Mat}_{\iota}(\mathbb A_E)`$. Conjugation by $`x\in\mathrm{GL}_{\iota}(\mathbb A_E)`$ is a homeomorphism of $`\mathrm{Mat}_{\iota}(\mathbb A_E)`$ with inverse $`A\mapsto x^{-1}Ax`$, because matrix multiplication over the topological ring $`\mathbb A_E`$ is continuous; in particular, conjugation by $`x`$ is a topological embedding. Since a composite of topological embeddings is a topological embedding, it suffices to show that $`g\mapsto\widetilde g`$ is a closed embedding.

Factor $`g\mapsto\widetilde g`$ as the [group isomorphism](../definitions/grh_to_unitary.md) $`\Phi\colon G(E,\varepsilon)\xrightarrow{\sim}U(J_{\varepsilon,\mathbb A})`$ followed by the underlying-matrix map $`\iota_{\mathrm{mat}}\colon U(J_{\varepsilon,\mathbb A})\to\mathrm{Mat}_{\iota}(\mathbb A_E)`$. We show that $`\iota_{\mathrm{mat}}`$ is a closed embedding and that $`\Phi`$ is a homeomorphism.

First, $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ is a Hausdorff topological commutative ring with continuous involution (complex conjugation at each infinite place and the continuous involution induced from complex conjugation on $`E`$ at the finite adeles), and $`J_{\varepsilon,\mathbb A}`$ is invertible because $`J_{\varepsilon,\mathbb A}^2=I`$ (each $`\varepsilon(i)^2=1`$ at the infinite places and $`1^2=1`$ at the finite adeles). By definition, $`U(J_{\varepsilon,\mathbb A})`$ has the subspace topology from $`\mathrm{GL}_{\iota}(\mathbb A_E)`$, and $`\mathrm{GL}_{\iota}(\mathbb A_E)`$ has the topology induced by $`u\mapsto(u,u^{-1})`$ into $`\mathrm{Mat}_{\iota}(\mathbb A_E)\times\mathrm{Mat}_{\iota}(\mathbb A_E)`$. Because $`\mathrm{Mat}_{\iota}(\mathbb A_E)`$ is Hausdorff and matrix multiplication is continuous, the image $`\{(A,B):AB=I,\;BA=I\}`$ of $`\mathrm{GL}_{\iota}(\mathbb A_E)`$ is closed, so $`u\mapsto(u,u^{-1})`$ is a closed embedding of $`\mathrm{GL}_{\iota}(\mathbb A_E)`$. Moreover, $`U(J_{\varepsilon,\mathbb A})`$ is cut out in $`\mathrm{GL}_{\iota}(\mathbb A_E)`$ by the equation $`u^*J_{\varepsilon,\mathbb A}u=J_{\varepsilon,\mathbb A}`$, which is closed by continuity of the ring operations and involution and Hausdorffness of $`\mathrm{Mat}_{\iota}(\mathbb A_E)`$. Hence $`u\mapsto(u,u^{-1})`$ is a closed embedding on $`U(J_{\varepsilon,\mathbb A})`$. For every $`u\in U(J_{\varepsilon,\mathbb A})`$, multiplying $`u^*J_{\varepsilon,\mathbb A}u=J_{\varepsilon,\mathbb A}`$ on the left by $`J_{\varepsilon,\mathbb A}^{-1}`$ gives $`u^{-1}=J_{\varepsilon,\mathbb A}^{-1}u^*J_{\varepsilon,\mathbb A}`$, so this closed embedding factors as $`\iota_{\mathrm{mat}}`$ followed by the graph map

```math
\Gamma\colon\mathrm{Mat}_{\iota}(\mathbb A_E)\longrightarrow\mathrm{Mat}_{\iota}(\mathbb A_E)\times\mathrm{Mat}_{\iota}(\mathbb A_E),\qquad M\longmapsto\bigl(M,\;J_{\varepsilon,\mathbb A}^{-1}M^*J_{\varepsilon,\mathbb A}\bigr).
```

Since $`M\mapsto J_{\varepsilon,\mathbb A}^{-1}M^*J_{\varepsilon,\mathbb A}`$ is continuous, its graph $`\Gamma`$ is a topological embedding (with continuous left inverse given by the first projection). Because $`\Gamma\circ\iota_{\mathrm{mat}}`$ is a closed embedding and $`\Gamma`$ is a topological embedding, $`\iota_{\mathrm{mat}}`$ is a topological embedding with closed image $`\Gamma^{-1}\bigl((\Gamma\circ\iota_{\mathrm{mat}})(U(J_{\varepsilon,\mathbb A}))\bigr)`$, hence a closed embedding.

Second, the composite $`\iota_{\mathrm{mat}}\circ\Phi`$ sends $`g=((g_w)_{w\mid\infty},g_f)`$ to $`\widetilde g`$, whose $`(i,j)`$ entry is $`\bigl(((g_w)_{ij})_{w\mid\infty},\,(g_f)_{ij}\bigr)`$. Each coordinate of every entry depends continuously on $`g`$ for the product topology on $`G(E,\varepsilon)`$, so $`\iota_{\mathrm{mat}}\circ\Phi`$ is continuous; since $`\iota_{\mathrm{mat}}`$ is a topological embedding, $`\Phi`$ is continuous. Conversely, $`\Phi^{-1}`$ applies entrywise the continuous $`*`$-ring homomorphisms $`\mathbb A_E\to\mathbb C`$ (projection to the $`w`$-th infinite coordinate for each $`w\mid\infty`$) and $`\mathbb A_E\to\mathbb A_{E,f}`$ (finite projection). Each such ring homomorphism preserves matrix inverses and is continuous, so it induces a continuous map on the general linear groups and hence on their unitary subgroups with the subspace topologies. Therefore $`\Phi^{-1}`$ is continuous, so $`\Phi`$ is a homeomorphism. Composing $`\Phi`$ with $`\iota_{\mathrm{mat}}`$ shows that $`g\mapsto\widetilde g`$ is a closed embedding, completing the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L89-L90)

```lean
@[fun_prop] lemma Space.isEmbedding_ratCoordMatrix : Topology.IsEmbedding V.ratCoordMatrix :=
    (isHomeomorph_smul (ConjAct.toConjAct V.x)).isEmbedding.comp G.isClosedEmbedding_mat.1
```
