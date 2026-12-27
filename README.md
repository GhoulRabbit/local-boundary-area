# A sharp local boundary area theorem under scalar and mean curvature bounds

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 27 December 2026

[Paper](paper.pdf) · [Source](paper.tex) · [Checksums](SHA256SUMS)

We prove the boundary area conjecture of Xiaodong Wang near the Euclidean ball in every dimension n ≥ 3. Nonnegative scalar curvature and boundary mean curvature at least n − 1 suffice, with equality only for the unit ball.



## Verification

Compile paper.tex with XeLaTeX until the references stabilize. The fonts are Times New Roman and TeX Gyre Termes Math. The paper gives mathematical proofs. This version does not include a Lean formalization.

The [verification notes](VERIFICATION.md) identify the original questions, the earlier conformal result and the checks on the gauge and optimal constants.

## Problem and version links

[Hui-Hsien Wang, Remark 3, p. 397 (1999)](https://msp.org/pjm/1999/191-2/pjm-v191-n2-p10-p.pdf#page=7) · [Xiaodong Wang, Conjecture 2, p. 5](https://arxiv.org/pdf/1908.03069#page=5) · [Li and Zhao, Theorem 1.3, version 1](https://arxiv.org/pdf/2608.25391v1#page=3) · [Paper page](https://ghoulrabbit.github.io/local-boundary-area/) · [Version 1.0](https://github.com/GhoulRabbit/local-boundary-area/tree/v1.0) · [Citation](CITATION.cff)

Does a compact manifold with nonnegative Ricci curvature and boundary principal curvatures at least one have boundary area at most that of the unit sphere? Hui-Hsien Wang asked the scale-invariant question in 1999. Xiaodong Wang stated the normalized bound in Conjecture 2 and proved the global three-dimensional case. Li and Zhao obtained a first-order obstruction to conformal counterexamples. Theorem 1.1 treats all smooth metrics in a sufficiently small Hölder neighborhood of the Euclidean metric on the closed ball, for any fixed exponent between zero and one. The induced boundary metric may vary. Mean curvature is the trace of the outward second fundamental form. The quantitative inequality for twice the area deficit has optimal leading coefficients 1 for the integrated curvature excess and 1/4 for the metric energy in the specified gauge. Corollary 1.2 gives the scale-invariant bound and rigidity.

黎曼流形的里奇曲率非负、边界各主曲率至少为 1 时，边界面积是否至多等于单位球面的面积？本文在每个维数 n ≥ 3 下给出欧氏单位球附近的局部解答。对任意固定 0 < α < 1，光滑度量只须在指数为 α 的 Hölder 范数下充分接近欧氏度量。曲率条件可放宽至标量曲率非负、边界平均曲率按外法向取迹至少为 n − 1。等号恰对应欧氏单位球。定理 1.1 还给出面积亏损的定量下界，两个首项系数均最优。推论 1.2 给出相应的局部尺度不变形式。

Zirun Nie. A sharp local boundary area theorem under scalar and mean curvature bounds. Preprint, version 1.0, 27 December 2026. https://github.com/GhoulRabbit/local-boundary-area/tree/v1.0
