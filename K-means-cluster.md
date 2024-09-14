The deterministic clustering algorithm tries to determine clusters based on some distance based parametric. Assume $N$ points $\vec{x}$ are observed in a $D$ dimensional space $\mathrm{R}^D$. Given that we know there are $K$ clusters $\in \mathrm{R}^D$. These clusters are identified using mean $\mu_k \in \mathcal{R}^D$. The objective of the algorithm is to minimize the distortion function $J$ which gives the total distance of each point to its correspondingly assigned cluster:

$$ J = \sum_{i=1}^N \sum_{k=1}^K r_{nk} || x_i - \mu_k ||$$


![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/InitialDataSet.png)



![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/Cluster_at0.png)
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/Cluster_at1.png)
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/Cluster_at9.png)



![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Mixture_Models/Images/KMeansLoss.png)
