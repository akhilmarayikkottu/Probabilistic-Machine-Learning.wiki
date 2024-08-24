Linear regression models are linear in weight space $\{ \vec{w} \}$ and can or may be non-linear in the input parameter space $\vec{x}$. Given that the output or target $\vec{t}$ follows a **unimodal**, **Gaussian** noise model, the conditional probability of a target $t_i$ given input $x_i$ is given as:

$$ p(t_i| x_i) = \mathcal{N}(t_i| y (x_i,\vec{W}), \beta^{-1})$$

Here $y(x_i, \vec{w})$ is the least square fit or prediction and $\beta$ is the precision of the Gaussian noise model for the target data. For N **iid** observed data points, the likelihood expression is given as:

$$p(\mathcal{D}|\vec{w}) = \prod_{i=1}^N p(t_i| x_i) $$

The parametric value for the underlying Gaussian noise model for the target can be deduced from the observed data by maximizing the Likelihood function or minimizing the negative log-likelihood:

$$ Min_{\vec{w},\beta} ~~\Bigg[ - \text{log} \bigg( p(\mathcal{D}|\vec{w}) \bigg) \Bigg] = {Min}_{\vec{w},\beta}  \Bigg[ \beta E_D - \text{log} \bigg(\frac{\beta}{2 \pi} \bigg) \Bigg]$$

where $E_D = \sum (y(x_i,\vec{w}) - t_i)^2$ is the least-square error function. The optimal weight space $\vec{w}_{MLE}$ gives the OLS estimate for the given data.

Assume a true data generator $t = 10 x +2$ as indicated by blue line in the figure below. A Gaussian noisy generator is used to sample 100 datapoints (Red Cross) for the true generator with a standard deviation $\sigma = 10.0$. 

![Raw data](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Raw_data.png)
![Raw data](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/MLE_out.png)
