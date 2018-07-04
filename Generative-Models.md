## Autoencoders (basic research domain independent)

_empty_

## GANs Generative Adversarial Networks (basic research domain independent)

**[MINE: Mutual Information Neural Estimation](https://arxiv.org/pdf/1801.04062)** _(Jan 2018)_   
Added a new loss term based on KL divergence between the latent variables of the generator and the output of a statistic network which inputs are the generated distribution (they use the discriminator network for this).

**[InfoGAN: Interpretable Representation Learning by Information Maximizing Generative Adversarial Nets](https://arxiv.org/pdf/1606.03657.pdf)** _(Jun 2016)_  
Generative adversarial network that also maximizes the mutual information between a small subset of the latent variables and the observation.

## Image

**[Progressive Growing of GANs for Improved Quality, Stability, and Variation](https://arxiv.org/pdf/1710.10196.pdf)** [[code](https://github.com/tkarras/progressive_growing_of_gans)] _(Apr 2018)_  
The key idea is to grow both the generator and discriminator progressively: starting from a low resolution, we add new layers that model increasingly fine details as training progresses. This both speeds the training up and greatly stabilizes it. CelebA dataset

## Text

_empty_

## Audio

_empty_