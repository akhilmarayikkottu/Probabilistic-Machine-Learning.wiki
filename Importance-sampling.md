
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Sampling_methods/Images/Importance_sampling_config.png)

Importance sampling tries to compute the expectation of a function $f(z)$ subjected to a probability distribution over the random variable $p(z)$. Computation of the complicated $p(z)$ can be very difficult. To approximate the expectation $\int f(z)p(z) dz$, introduce a simpler distribution over the same random variable $q(z)$. Then the expectation of the function over $z$ can be written as:

$$ \mathrm{E} (f(z)) = \int f(z) \frac{p(z)}{q(z)} q(z) dz$$

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Sampling_methods/Images/Importance_sampling_expectation.png)

The expectation through importance sampling depends on the number of elements used for numerical integration as shown in the above figure.