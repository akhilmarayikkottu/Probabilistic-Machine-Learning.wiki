![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Sampling_methods/Images/config.png)

Given that we are given a complex distribution $p(z)$ (whose structure we might not know!), we want to generate couple of sampled points from this distribution. We assume a simpler distribution $q(z)$ called the proposal distribution. 

Step 1: Sample a point $z_0$ from $q(z)$

Step 2: Scale the $q$ pdf for $z_0$ with a factor $k$ such that $k q(z)$ encloses desired $p(z)$ 

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Sampling_methods/Images/Rejection_sampling.png)

Step 3: Sample a uniform point $u_0$ from $[0, k q(z_0)]$

Step 4: Accept $z_0$ if $u_0 < p(z)$