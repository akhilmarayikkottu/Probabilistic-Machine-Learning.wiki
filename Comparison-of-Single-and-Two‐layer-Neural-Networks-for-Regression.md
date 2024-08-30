Suppose data a true data generator is given as $y = 2+3x+6x^2$, while the observed data is Gaussian about the true  generator with a Gaussian noise with standard deviation $\sigma$. We use a single layer neural network of hidden dimension 100 and a Two layer neural network with 10 $\times$ 10 hidden units across two layers to model the true generator (conditional probability). 

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Non-Linear-regression-using-Neural-Networks/Images/true_generator_and_observed_data.png)


![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Non-Linear-regression-using-Neural-Networks/Images/Single_vs_double_lossVsEpoch.png)

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Non-Linear-regression-using-Neural-Networks/Images/Single_layer_two_layer_comparison.png)