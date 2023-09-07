
## KL-Divergence
(from [Wikipedia][7])


$$
D_{KL}(P\lvert\rvert Q)=\mathbb{E}_{P}\left[ \log\left(\frac{P}{Q}\right)\right]
= -\mathbb{E}_{P}\left[ \log\left(\frac{Q}{P}\right)\right] = \int_x p(x) \log\left(\frac{p(x)}{q(x)}\right) =
\mathbb{E}_{P}\left[ \log P \right] - \mathbb{E}_{P}\left[ \log Q \right]
$$

## Wasserstein  

Following the Kantorovich-Rubinstein duality - taken from the Wasserstein GAN paper [Arjovsky17icml][8] - under the paper assumptions and notations:

$$
\max_{\lvert\rvert f \lvert\rvert_L \leq 1} \mathbb{E}_{x\sim \mathbb{P}_r}\left[f(x)\right] - \mathbb{E}_{x\sim \mathbb{P}_\theta}\left[f(x)\right]
=
\max_{\lvert\rvert f \lvert\rvert_L \leq 1} \mathbb{E}_{x\sim \mathbb{P}_r}\left[f_w(x)\right] - \mathbb{E}_{z\sim \mathbb{P}(z)}\left[f_w(g_\theta(z))\right]
$$

## N-Pairs

Introduced in [Sohn16nips][5]. Used in e.g. [Pirk19arxiv][4]. Analyzed in a 2020 Hinton paper [Hinton20arxiv][6].

$$
\mathcal{L}_{\text{N-pair-mc}} \left( \{ (x_i, x_i^{\pmb +}) \}_{i=1}^N; f \right)
= \frac{1}{N} \sum_{i=1}^N\log \left( 1 + \sum_{j\neq i} \exp \left( f_i^\top f_j^+ - f_i^\top f_i^+ \right) \right)
$$
Where $\{ (x_i, x_i^{\pmb +}) \}_{i=1}^N$ is the set of matching pairs.

## Contrastive Loss

As presented in [Sohn16nips][5]. Introduced in [Hadsell05cvpr][10],  [Hadsell06cvpr][9].

$$
\mathcal{L}_{\text{cont}}^{m} = \pmb{1}\{y_i=y_j\}\lvert\lvert f_i - f_j \rvert\rvert_2^2 + \pmb{1}\{y_i\neq y_j \}\max\left(0, m-\lvert\lvert f_i - f_j \rvert\rvert_2\right)^2
$$

## Triplet Loss

As presented in [Sohn16nips][5]. Introduced in [Weinberger09jmlr][11].

$$
\mathcal{L}_{\text{tri}}^m(x, x^+,x^-;f)= \max \left( 0, \lvert\lvert f-f^+ \rvert\rvert_2^2  - \lvert\lvert f-f^- \rvert\rvert_2^2 + m \right)
$$


## Inception Score

Introduced in [Salimans16nips][2]. Explanation taken from [Barratt18arxiv][1].

The IS uses an Inception v3 Network pre-trained on ImageNet and calculates a statistic of the network’s outputs when applied to generated images.

$$
IS(G) = \exp\left(\mathbb{E}_{x\sim p_g} D_{KL}(p(y\mid x)~\lvert\rvert~p(y)) \right)
$$

## Frechet Inception Distance

(from [Wikipedia][3])
$$
{\displaystyle {\text{FID}}=|\mu -\mu _{w}|^{2}+\operatorname {tr} (\Sigma +\Sigma _{w}-2(\Sigma \Sigma _{w})^{1/2}).}
$$

Where $N(\mu, \Sigma)$ is (a Gaussian approximation to) the distribution of generated images / feature maps,
and $N(\mu_w, \Sigma_w)$ is (an approximation to) the distribution of real images / feature maps.

This metric can be computed for images, as well as for computed feature maps along the network (usually deeper ones, close to the output).


## Fisher Information Matrix
(from [Wikipedia][12])
$$
\mathcal{I}(\theta) = \mathop{\mathbb{E}}_{x}\left\lbrace \nabla_\theta \log f(X; \theta)\cdot\nabla_\theta \log f(X; \theta)^T  \right\rbrace
$$
Or, by-element:
$$
\left[\mathcal{I}(\theta)\right]_{i,j} = \mathop{\mathbb{E}}_{x}\left\lbrace \left(\frac{\partial }{\partial \theta_i}\log f(X; \theta)\right)\cdot\left(\frac{\partial }{\partial \theta_j}\log f(X; \theta)\right)  \right\rbrace
$$

[1]: https://arxiv.org/pdf/1801.01973.pdf
[2]: https://arxiv.org/pdf/1606.03498.pdf
[3]: https://en.wikipedia.org/wiki/Fr%C3%A9chet_inception_distance
[4]: https://arxiv.org/pdf/1906.04312.pdf
[5]: http://www.nec-labs.com/uploads/images/Department-Images/MediaAnalytics/papers/nips16_npairmetriclearning.pdf
[6]: https://arxiv.org/pdf/2002.05709.pdf
[7]: https://en.wikipedia.org/wiki/Relative_entropy
[8]: https://arxiv.org/pdf/1701.07875.pdf%20http://arxiv.org/abs/1701.07875.pdf
[9]: https://ieeexplore.ieee.org/iel5/10925/34374/01640964.pdf?casa_token=59p3Y8nqwPsAAAAA:4K5Ut3ldxfua4HaWsnV6YJn5AQc75VmJc6kVt918STHaVHdjPu6FL03mSVtBntntaAEwCm2O734
[10]: https://ieeexplore.ieee.org/iel5/9901/31472/01467314.pdf?casa_token=2P2nhVVmstIAAAAA:k0NDVzQZrjERHxMPmJKLQ6jRVt1wqeLx97XBBQwCetURDmUHqg-2VAY99oODaVBgyYvS_7f1syk
[11]: http://www.jmlr.org/papers/volume10/weinberger09a/weinberger09a.pdf
[12]: https://en.wikipedia.org/wiki/Fisher_information#Matrix_form
