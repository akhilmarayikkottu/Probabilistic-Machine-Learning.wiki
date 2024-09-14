The deterministic clustering algorithm tries to determine clusters based on some distance based parametric. Assume $N$ points $\vec{x}$ are observed in a $D$ dimensional space $\mathrm{R}^D$. Given that we know there are $K$ clusters $\in \mathrm{R}^D$. These clusters are identified using mean $\mu_k \in \mathrm{R}^D$. The objective of the algorithm is to minimize the distortion function $J$ which gives the total distance of each point to its correspondingly assigned cluster:

$$ J = \sum_{i=1}^N \sum_{k=1}^K r_{nk} | x_i - \mu_k |$$


Since the cluster mean $\mu_k$ and the assignment $r_{nk}$ has to be simultaneously optimized, we optimize these parameters separately.
In step 1 or Expectation $\textbf{E}$ step, based on an initial guess for $\mu_k$, points are assigned to $\mu_k$s that minimize the distance.

$$ r_{nk} = 1$$ 

for $|x_n - \mu_k|$ is minimum.


![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/InitialDataSet.png)


In the second step or Maximization $\textbf{M}$, cluster means $\mu_k$ are updated based on the assignment:

$$\mu_k = \frac{\sum_k r_{nk} x_n}{\sum_k r_{nk}}

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/Cluster_at0.png)
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/Cluster_at1.png)
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/Cluster_at9.png)


The distortion function or error $J$ always reduces with increasing iterations. Although the converged solution may not be the global minimum !!!

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/KMeansLoss.png)
