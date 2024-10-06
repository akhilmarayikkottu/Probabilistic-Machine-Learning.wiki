
![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Sampling_methods/Images/adaptive_reject_sampling_config.png)


Instead of considering a parametric formulation for $q(z)$ as in regular rejection sampling, we can consider a piece-wise fitted distribution that can be used as the proposal function or distribution. Such an approach will be useful for complex multimodal $p(z)$. Adaptive rejection sampling in general reduces the number of rejections for such distributions by decreasing the area between $p(z)$ and proposal distribution

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Sampling_methods/Images/adaptive_reject_sample.png)