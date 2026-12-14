# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Clear two-by-two matrix rings without 2-goodness over Dedekind domains with nontrivial ideal class group

## Original statement

    Does there exist a Dedekind domain $R$ with nontrivial ideal class group $\operatorname{Cl}(R)$ such that the full matrix ring $M_2(R)$ is clear and fails to be 2-good?
    
    Romaniv mentions $\mathbb{Z}[\sqrt{-5}]$ as an example of a Dedekind domain with nontrivial ideal class group.

## Source or original work

    Oleh Romaniv, Clear Rings, Unit-Regular Stable Range One, and Peirce–Schur Decompositions, arXiv:2612.09557v1, 6 December 2026. Printed p. 13, §6(2), Dedekind domains with non-trivial class group.

## Definitions and assumptions

    Write $S=M_2(R)$ and let $S^\times$ denote its group of units. A matrix $H\in S$ is unit-regular if there is a $V\in S^\times$ with $H=HVH$.
    
    The ring $S$ is clear if every $A\in S$ has a decomposition $A=U+H$ with $U\in S^\times$ and $H$ unit-regular. The ring $S$ is 2-good if every $A\in S$ has a decomposition $A=X+Y$ with $X,Y\in S^\times$. Failure of 2-goodness means that some matrix in $S$ has no such two-unit decomposition.

## Source attribution

Authors: Oleh Romaniv

Location: Printed p. 13, §6(2), Dedekind domains with non-trivial class group.

Oleh Romaniv posed the existence question. Trureturing supplies a Lean refutation. Its finite-character theorem forces a clear two-by-two matrix ring over a Dedekind domain to be 2-good for every ideal class group.

Previous manuscript commit: `1d7e2daff40b4fe133dad7a5624b7a73c7444cdb`

## 中文题名

具非平凡理想类群的 Dedekind 整环上的清晰且非 2-good 二阶矩阵环

## 中文题面

是否存在一个 Dedekind 整环 $R$，其理想类群 $\operatorname{Cl}(R)$ 非平凡，且整个矩阵环 $M_2(R)$ 是清晰环但不是 2-good 环？

Romaniv 举 $\mathbb{Z}[\sqrt{-5}]$ 为理想类群非平凡的 Dedekind 整环的例子。
