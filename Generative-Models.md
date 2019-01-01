## Autoencoders (basic research domain independent)

**[beta-VAE: Learning Basic Visual Concepts with a Constrained Variational Framework](https://openreview.net/pdf?id=Sy2fzU9gl)** _(Apr 2017)_  
Varational Autoencoder with an adjustable hyperparameter beta that balances latent channel capacity and independence constraints with reconstruction accuracy. It helps to disentangled the latent space.

**[Adversarial Autoencoders](https://arxiv.org/pdf/1511.05644.pdf)** [[code](https://github.com/conan7882/adversarial-autoencoders-tf/)] _(Nov 2015)_  
Similar to the varational autoencoders but the distribution of the latent space is forced with a discriminator as in the GANs.

## GANs Generative Adversarial Networks (basic research domain independent)

**[MetaGAN: An Adversarial Approach to Few-Shot Learning](http://papers.nips.cc/paper/7504-metagan-an-adversarial-approach-to-few-shot-learning.pdf)** _(Dec 2018)_  
New approach for few shot learners, it uses GANs to generate images as the sample domain but classifies them as fake. They help the classifier to improve.

**[Self-Attention Generative Adversarial Networks](https://arxiv.org/pdf/1805.08318.pdf)** _(May 2018)_  
Added self-attention to the GAN in order to create more realistic images. Attention helps to keep spatial contextual information and avoid things like dogs with 2 heads of 8 legs.

**[Primal-Dual Wasserstein GAN](https://arxiv.org/pdf/1805.09575.pdf)** _(May 2018)_  
WGAN that uses the primal formulation of the optimal transport problem in the Generator and the dual formulation in the discriminator.

**[Training Generative Adversarial Networks via Primal-Dual Subgradient Methods: A Lagrangian Perspective on GAN](https://arxiv.org/pdf/1802.01765.pdf)** _(Feb 2018)_  
They relate the minimax game of GANs to finding the saddle points of the Lagrangian function for a convex optimization problem.

**[Spectral Normalization for Generative Adversarial Networks](https://arxiv.org/pdf/1802.05957)** _(Feb 2018)_  
New technique for weight normalization that helps to stabilize the training of the discriminator.

**[MINE: Mutual Information Neural Estimation](https://arxiv.org/pdf/1801.04062)** _(Jan 2018)_   
Added a new loss term based on KL divergence between the latent variables of the generator and the output of a statistic network which inputs are the generated distribution (they use the discriminator network for this).

**[Wasserstein GAN](https://arxiv.org/pdf/1701.07875.pdf)** _(Jan 2017)_  
Improved stability of learning in GANs by using the Wasserstein distance.

**[InfoGAN: Interpretable Representation Learning by Information Maximizing Generative Adversarial Nets](https://arxiv.org/pdf/1606.03657.pdf)** _(Jun 2016)_  
Generative adversarial network that also maximizes the mutual information between a small subset of the latent variables and the observation.

## Image

**[A Style-Based Generator Architecture for Generative Adversarial Networks](https://arxiv.org/pdf/1812.04948.pdf)** [[code* to be released Jan 2019](https://docs.google.com/document/d/1SDbnM1nxLZNuwD8fQkIigUve_SlihgoCmvjN3e388Us/edit)] _(Dec 2018)_  
Face generation based on a source image to have the style of a target image.

**[Large Scale GAN Training for High Fidelity Natural Image Synthesis](https://arxiv.org/pdf/1809.11096.pdf)**  _(Sep 2018)_  
GAN to create images trained over ImageNet and JFT-300M. 

**[Glow: Generative Flow with Invertible 1×1 Convolutions](https://d4mucfpksywv.cloudfront.net/research-covers/glow/paper/glow.pdf)** [[code](https://github.com/openai/glow)] _(Jul 2018)_  
Flow generative model (the decode is the inverse of the encoder, special ways to calculate the inverse of the matrix) of realistic images which uses invertible 1x1 convolutions and affine coupling layers.

**[Progressive Growing of GANs for Improved Quality, Stability, and Variation](https://arxiv.org/pdf/1710.10196.pdf)** [[code](https://github.com/tkarras/progressive_growing_of_gans)] _(Apr 2018)_  
The key idea is to grow both the generator and discriminator progressively: starting from a low resolution, we add new layers that model increasingly fine details as training progresses. This both speeds the training up and greatly stabilizes it. CelebA dataset

**[Attention-GAN for Object Transfiguration in Wild Images](https://arxiv.org/pdf/1803.06798.pdf)** _(Mar 2018)_  
Translation (or style transfer) of images using attention to focus in the part of the image that needs to change.

**[StarGAN: Unified Generative Adversarial Networks for Multi-Domain Image-to-Image Translation](https://arxiv.org/pdf/1711.09020.pdf)** [[code](https://github.com/taki0112/StarGAN-Tensorflow)] _(Nov 2017)_  
Image to Image translation with variational inference to capture attributes. Used CelebA for facial attribute translation.

## Text

**[Fake Sentence Detection as a Training Task for Sentence Encoding](https://arxiv.org/pdf/1808.03840.pdf)** _(Aug 2018)_  
Using fake sentences (word shuffling, word dropping) to improve the encoding of sentences.

## Audio

_empty_

## Video

**[Towards Accurate Generative Models of Video: A New Metric & Challenges](https://arxiv.org/pdf/1812.01717.pdf)** _(Dec 2018)_  
A new metric to measure video generated, the Frechet Video Distance based on the Frechet Inception Distance, and a dataset for video creation using Starcraft.
