# Matching with independent arrivals

An online algorithm knows a finite set $L$, a positive horizon $m$, and a probability law on subsets of $L$. At each of $m$ steps a new right vertex arrives. Its neighbors in $L$ are sampled independently from that same law and then revealed.

Immediately match it to one unused neighbor or discard it permanently. The algorithm may randomize. Let $M$ be its final matching size and $M^*$ the maximum matching size if all arrivals were visible in advance. Consider only inputs with $\mathbb E[M^*]>0$.

## Question

Decide whether every algorithm and every $\varepsilon>0$ admit an input $(L,m,\text{law})$ such that

$$
\frac{\mathbb E[M]}{\mathbb E[M^*]}\le 1-e^{1-e}+\varepsilon.
$$

Expectations include the arrivals and any algorithmic randomness. Prove your answer.

Give a self-contained argument. State any results you invoke precisely. Separate proved claims from unresolved steps and computational observations.
