Suppose we have multiple polynimial models order 1 to 5. We assume that a Gaussian noisy data is generated from the cubic model $( y = 2+3x+6x^2+5x^3)$ for $x \in [x_{lo},x_{hi}]$ with a gaussian noise of standard deviation $\beta$ and mean zero as shown below:

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Evidence_1.png)

For a constant prior distribution standard deviation $\alpha$, we can try to evaluate the maximum likelihood estimate, which is the maximum posterior estimate for each of these polynomial models of varying complexity or order. Hessian matrix or covariance matrix for each model is computed as $A_{order}$. For maximum likelihood estimates Hessian and Covariance are similar in the MLE vicinity.

$$A = \alpha \mathcal{I} + \beta \Phi^T \Phi  $$

The weight vector that maximizes the negative log likelihood indicated as $w_{ML,order}$

$$ w_{ML,order} = \beta A^{-1} \Phi^T \bar{t}$$

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Evidence_2.png)

When the error function is expanded quadratically in the vicinity of the MAP estimate in terms of the weight:

 $$ E(\bar{w})= E(\bar{w}_{ML})+ \frac{1}{2} (\bar{w}-\bar{w}_{ML})^T A  (\bar{w}-\bar{w}_{ML})  $$

Evidence function can be approximated as weight marginalized likelihood function. After the quadratic expansion of the likelihood function around MAP, and integrating over weight parameter:

$$ p(\mathcal{D} | \alpha, \beta) = \bigg( \frac{\beta}{2 \pi} \bigg)^{N/2}\bigg( \frac{\alpha}{2 \pi} \bigg)^{M/2} exp\bigg(-E(\bar{w}_{ML}) \bigg) \frac{(2 \pi)^{M/2}} {|A|^{1/2}} $$

Logorithm of evidence is:

$$ \text{log} \Bigg[p(\mathcal{D} | \alpha, \beta) \Bigg] = \frac{M}{2} \text{log} \alpha +\frac{N}{2} \text{log} \beta - E(\bar{w}_{ML}) - \frac{ \text{log} |A|} {2} - \frac{N}{2} \text{log} (2 \pi) $$

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Evidence_3.png)