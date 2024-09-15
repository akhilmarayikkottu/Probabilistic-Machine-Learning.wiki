
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/ThreeCluster.png)

Given that we have an observed data set which is incomplete (unknown mapping between $x_i$ and $z_i$), and observed parameters $\theta$ , we want to see the probability distribution of the latent variable $z_i$. That is, the most we can do with this information is to compute the posterior distribution of the latent variable $p(Z|X,\theta)$.

From Bayes' theorem, posterior probability can be computed as,

$$ p(Z|X,\theta) = \frac{p(Z) p(X|Z, \theta)}{\sum_z p(Z) p(X|Z, \theta)}$$

If we assume that the mixture is generated from Gaussians, $\theta = \{ \mu, \Sigma, \pi \}$. The probabilities $p(Z)$ and $p(X|Z)$ can be (or should be) functions of the parameters $\theta$. In Gaussian mixture models, the latent variable is a $K$ dimensional binary vector corresponding to each datapoint $x_i$, $z_i = \{ z_1, z_2, . . . . z_k \}$. The vector can be in $K$ states corresponding to its assignment to each cluster (center). 

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/IncompleteData.png)

BUT, we can only give (approximate) probabilities for each of these states. The probability of each datapoint $x_i$ being in one of the $K$ states in a Gaussian mixture model is given by the corresponding mixing ratio $\pi_k$ (simple !!!). For a given mixing ratio $z_k$, $p(X|Z, \theta)$ is a Gaussian.

$$p(z_k) = \pi_k$$

$$p(x_i|z_k,\theta) = \mathcal{N}(x_i| \mu_k, \Sigma_k)$$


Therefore 

$$p(z_k|x_i, \theta) = \frac{\pi_k \mathcal{N}(x_i|z_k,\Sigma_k)}{\sum_k \pi_k \mathcal{N}(x_i|z_k,\Sigma_k)}$$

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/LatentVarPosteriors.png)