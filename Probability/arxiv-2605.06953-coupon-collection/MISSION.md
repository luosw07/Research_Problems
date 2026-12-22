# Collecting coupons in batches

Fix an integer $s\ge 2$. On each draw choose one of the $s$-element subsets of $\{1,\dots,n\}$ uniformly, independently of earlier draws. Let $T_{n,s}$ be the first draw by which every element has appeared at least once. Put $H_n=\sum_{j=1}^n 1/j$.

## Question

Does a real number $b_s$ exist for which

$$
\mathbb E[T_{n,s}]=\frac ns H_n+b_s H_n+O_s(1)
$$

as $n\to\infty$? If it does, determine $b_s$ and prove the bounded error estimate. Otherwise prove nonexistence.

Give a self-contained argument. State any results you invoke precisely. Separate proved claims from unresolved steps and computational observations.
