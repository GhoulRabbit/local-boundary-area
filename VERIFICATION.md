# Verification notes for version 1.0

The result is local in every dimension at least three. Its input is a smooth metric on the closed ball sufficiently close to the Euclidean metric in a fixed Hölder norm with exponent in (0,1). The neighborhood may depend on the dimension and exponent.

## Sources

- Hui-Hsien Wang posed the scale-invariant question in [Remark 3, p. 397](https://msp.org/pjm/1999/191-2/pjm-v191-n2-p10-p.pdf#page=7).
- Xiaodong Wang stated the normalized bound in [Conjecture 2, p. 5](https://arxiv.org/pdf/1908.03069#page=5) and proved the three-dimensional case under the original curvature assumptions in [Theorem 7, p. 11](https://arxiv.org/pdf/1908.03069#page=11).
- The first-order conformal result of Li and Zhao appears in [version 1, Theorem 1.3](https://arxiv.org/pdf/2608.25391v1#page=3). The subsequent version has a different scope. Neither version is a mathematical input to the proof here.

## Mathematical checks

The proof is analytic. A separate AI review checked the calculations and the coordinate argument. No proof assistant was used.

1. The flux of the scalar curvature divergence cancels all boundary normal derivatives in twice the mean curvature density, also for the trace test.
2. Direct expansion of the densities agrees with differentiation of the Einstein–Hilbert first variation with boundary terms. The mixed derivative integral cancels the tangential tensor norm.
3. The constant and trace tests together with the first Steklov eigenvalue control the positive trace term.
4. Orthogonal projection removes rotations. Boundary rescaling subtracts the affine jet and constant traction before reflection of the homogeneous limiting system. Inverse coordinates avoid metric derivatives in the Hölder estimate.
5. Smaller round balls test the curvature excess coefficient. An even, compactly supported, trace-free and divergence-free variation corrected by the conformal Robin problem tests the energy coefficient. Optimality of the latter refers to the scalar and mean curvature hypotheses and the specified gauge.

Compile paper.tex with XeLaTeX three times using Times New Roman and TeX Gyre Termes Math. No external data or figures are required.
