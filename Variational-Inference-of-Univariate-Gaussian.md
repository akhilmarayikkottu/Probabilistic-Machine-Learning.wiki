Consider $N_p$ points ($x_i$) are observed from a univariate Gaussian distribution $\mathcal{N}(x| \mu, \sigma)$. If the mean $\mu$ and $\sigma$ are unknown, the actual posterior distribution of $Z = \{ \mu, \sigma \}$ has a Gaussian-Gamma distribution. That is, the actual posterior $p(Z|X)$ is Gaussian-Gamma distribution. 

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/Observed_data.png)

For variational inference of this problem, we assume that the latent parameters $Z$ are parametrized such that the variational distribution is factorized as:

$$q(Z) = q_\mu (\mu) q_\sigma(\sigma)$$

where $q_\mu$ and $q_\sigma$ are assumed to be Gaussian and Gamma respectively.

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/univariatemodel.png)

The guide or the variational distribution is graphical represented as:

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/unigausguide.png)

Stochastic Variational Inference (SVI) algorithm with Pyro drives down the ELBO loss and provides an **approximate** posterior distribution for the latent space.

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/unigauss_conv.png)

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/posterior_unigauss.png)

Since the considered factor distributions of the guide (variational distribution) are independent of each other, we get a product of a Gaussian and a Gamma distribution. ADD THE ACTUAL GAUSSIAN-GAMMA DISTRIBUTION TO THE SAMPLED MAP.