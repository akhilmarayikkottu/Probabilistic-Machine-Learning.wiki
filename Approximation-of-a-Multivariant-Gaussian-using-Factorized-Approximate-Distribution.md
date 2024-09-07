![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/multiv_1_2.png)

Suppose iid samples of data is generated from a multivarient Normal distribution $\mathcal{N}(Z| \mu, \\Lambda)$ with correlated latent variables $Z = [z_1,z_2]$. The number of samples $N_p$ is a user-variable. Our aim is to approximate this ${\it true}$ distribution with a factorized distribution $q(Z) =  q_1(z_1)q_2(z_2)$. Using mean-field theory or factorized approximation, estimate for each latent variable can be estimated:

$$ \text{ln} \bigg(q^*(z_1) \bigg) = \mathrm{E}_{z2} \Bigg[ \text{ln} \bigg( p(Z)\bigg) \Bigg]$$

$$ \text{ln} \bigg(q^*(z_2) \bigg) = \mathrm{E}_{z1} \Bigg[ \text{ln} \bigg( p(Z)\bigg) \Bigg]$$


By expanding the integral (keeping only the factors corresponding to the latent variable being optimized) and completing squares, we get the following Gaussians as the approximate distirbutions:

$$q^*(z_1) = \mathcal{N} (z_1| \mu_1, \\Lambda_{11})$$
$$q^*(z_2) = \mathcal{N} (z_2| \mu_2, \\Lambda_{22})$$

where, $m_1 =  \mu_1-\\Lambda_{11}^{-1} \\Lambda_{12} (\mathrm{E}[z_2] - \mu_2)$ and  $m_2 =  \mu_2-\\Lambda_{22}^{-1} \\Lambda_{21} (\mathrm{E}[z_1] - \mu_1)$ . Since $\mathrm{E}[z_i] = \mu_i$, $m_i = \mathrm{E}[z_i]$ (Makes life easy !!!).

![](https://github.com/akhilmarayikkottu/Probabilistic-Machine-Learning/blob/main/Probabilistic-Programming/Images/multiv_2_2.png)
