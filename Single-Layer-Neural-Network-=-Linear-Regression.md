Single layer Neural Networks perform linear regression of the form $t = b_0 + \sum_i w_i x$, where $x$ is the naive input variable or parameter. Magically if we know the non-linear inter-relationship  between these input parameters, we can create features or basis functions that can capture the correlation between the input space (prescribed) and between the input space and the output. There are several techniques for feature extraction using NN architecture. 


Suppose we have a true generator $y = 3+4x+10x^2$. $N_p$ points are sampled from this true generator with a Gaussian noise of $\sigma$ as shown below:

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Non-Linear-regression-using-Neural-Networks/Images/Raw_data_for_Single_layer_NN.png)

If we train a single layer neural network with the naive observed datapoints, the best we can expect is a single line that cuts through the data points as shown below:

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Non-Linear-regression-using-Neural-Networks/Images/Naive_data_in.png)

Next if we magically see that the are polynomial input features such as $\{ 1, x, x^2, x^3 , ... \}$. Let's cap it at $x^5$. Therefore, our feature space or basis is $\{ 1, x, x^2, x^3 , x^4 , x^5 \}$. Noe the input to the single layer Neural Network i sthe feature corresponding to the observed points $x_{obs}$. In some sense, we are building in more information into the network/regression.

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Non-Linear-regression-using-Neural-Networks/Images/Large_number_of_basis.png)

The presence of higher order terms in the basis lets the network overfit to outliers giving higher weigtage to the higher order terms. If we know the form of the underlying generator, which is usually not always, we can can eliminate this overfit. But this not always trivial. We will have to start with a complex model and 'regularize' the weights so that no mode/basis overfits the data

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Non-Linear-regression-using-Neural-Networks/Images/Quadratic_basis.png)


