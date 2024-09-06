Let us assume that we have a noisy data sampled from a tru generator $t = 10x+2$ as shown in the figure below and previously used in the un-regularized linear regression. In this section, we try to give this MLE prediction a probabilistic overtone. We can assume that the output generated from the noisy generator follows a Gaussian conditional distribution $\mathcal{N} (t| \mu , \sigma)$, here the mean of the distribution is some function of the form $\mu = Ax+B$ where $A$ and $B$ are learning parameters and together the model form a class of functions. $\sigma$ is a learnable parameter which describes the spread of the datapoints with respect to the mean $\mu$.

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/Raw_data.png)

We have to define a probabilistic model of the form $p(t|x) = \mathcal{N}(t| Ax+B, \sigma)$. Using regular numpy libraries, as shown before, the fucntion can be casta s a least-square optimization problem wby taking logrithm of the distribution and maximizing the hence obtained convex function. Here (fortunately !) we cast this problem as a fully-probabilistic model using the Pyro-ppl package (a probabilistic layer over pytorch). The formulation shown below as a graphical model generates or samples data points from the above mentioned distribution. Here, the parameters are deterministic and the graph represents an MLE approximation for the model.

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/MLEgraph.png)

To convert the model to incorporate the uncertainty in the latent parameters $Z = \{ A,B, \sigma \}$ we convert these parameters to (parametric) distributions which can capture their uncertainities. Given the output is $t = \mathcal{N}(t|Ax+B, \sigma)$,  $\sigma \in (0, \infty)$ while $A$ and $B$ $\in (- \infty, \infty)$. To build in this constraints, $A$ and $B$ distributions are assumed to be Gaussians while $\sigma$ is assumed to be a uniform distribution $(0, \infty)$. The graphical model for this bayesian model is : 

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/Bayesiangraph.png)

For simplicity, we infer a guide (variational distribution) $q(Z)$ as non-correlated distributions generating the latent space $Z$ or the weight space. As shown below, $A$, $B$ and $\sigma$ are uncorrelated. This {\it guide} is not too flexible to capture the correlations between the parameters iteself (Not a bad approximation though !!!).
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/guide.png)

In the inference stage, the variational distribution $q(Z)$ parameters (parameters for the factorized distributions building the ${\it guide}$ ) through varitional inference (Here stochastic varaitional inference). SVI is a power house and the usp of Pyro-ppl !!
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/ELBO.png)

The trained ${\it guide}$, can be used to see the variation in the weight space. It could also indicate the correlations between these parameters. Since I was super lazy, I went with a diagonal covariance matrix in the ${\it guide}$ imposing all three parameters to be independent of each other. Joint probability will just give a product contour of these individual distributions!

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/UncertaintyInParameters.png)

VOILA!!! We have a generative model. Ancestral sampling is the way to go. sampling generates distributions of the form $\tilde{t} = \mathcal{N}(\tilde{t}| \tilde{\mu}, \tilde{\sigma})$. where, $\tilde{\mu}$ and $\tilde{\sigma}$ are inturn random variables generated from parents.


![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/Ancestral_sampling.png)


![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/GeneratedData.png)

