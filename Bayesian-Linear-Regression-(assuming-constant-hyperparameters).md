Consider a model (Linear regression model) of the form :
    
  $$y = w_0 + w_1. x$$
  
  
  Here,  $\vec{w}$ = {$w_0, w_1$} is the parametric space for the model, $x$ is the input argument and $y$ is the target or the output. Assume that the parameters are close to $\sim [-1,1]$ range and independent of each other and both with a precision of $\alpha$ = 2.0 and mean around 0. Therefore, the joint probability distribution of the parameters $\vec{w}$ or thre prior knowledge $P(\vec{w})$ is the product of their individual marginal distirbutions:
  
  $$P (\vec{w}) = P(w_0,w_1) = P(w_0). P(w_1)$$
  
  Now assume that bothe these parameters follow a Gaussian:
  
  $$P (\vec{w}) = \mathcal{N}(w_0|0,\alpha).\mathcal{N}(w_1|0,\alpha)$$

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Stage0.png)
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Stage1.png)

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Stage2.png)
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Linear_Models/Regression/Images/Stage3.png)