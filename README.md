# Sharp Rates for Replicable Distribution Estimation

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/sharp-rates-for-replicable-distribution-estimation.html) | [DOI](https://doi.org/10.5281/zenodo.25622181)

How many samples are needed to estimate a discrete distribution when two runs with shared randomness must agree exactly with high probability?

The paper gives matching total variation bounds without logarithmic slack and proves the lower bound even near the uniform distribution. It also separates the cost of confidence from the cost of replicability for several losses. For a sufficiently large alphabet of k symbols, expected total variation error α and disagreement probability ρ, the optimal sample size is Θ(k²/(α²ρ²)) for small α and ρ. The upper bound combines smoothing of empirical square roots with correlated sampling. The lower bound uses a partition argument that controls average distortion rather than requiring high accuracy on every output cell.

Keywords: replicable learning, discrete distribution estimation, total variation, sample complexity, correlated sampling
