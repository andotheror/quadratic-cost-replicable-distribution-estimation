# Sharp Rates for Replicable Distribution Estimation

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/sharp-rates-for-replicable-distribution-estimation.html) | [DOI](https://doi.org/10.5281/zenodo.25686975)

How many samples let two independent data sets produce exactly the same estimated distribution using a shared random seed?

For k symbols, expected total variation error α and disagreement probability ρ, the sharp fixed sample size is Θ(k²/(α²ρ²)). Even distributions in a small neighborhood of the uniform law require this many observations. If the two runs may stop after different sample counts, the optimal worst-case expected number drops to Θ(k²/(α²ρ)). The estimator uses a shared Poisson process and stops when the winning candidate has a large enough lead. The paper also gives sharp confidence bounds for Kullback–Leibler divergence and fixed Rényi orders above one.

Keywords: replicable learning, discrete distribution estimation, total variation, sample complexity, correlated sampling, sequential estimation

[First release](main_old_2026-08-13.pdf)
