VAE是一种生成式模型，如生成手写体数字图片，VAE是集深度学习和统计推断于一体的模型。有趣的是最早几乎同时由两篇paper[1][2]提出，更有趣的是可以从两个视角来看VAE：1）深度学习视角；2）概率模型视角。

1）深度学习视角

VAE也是AE（Auto Encoder）因为其模型训练过程中具有AE的结构，即一个Encoder将输入（手写体图片，展开成向量，并做min-max标准化）压缩为一个低维向量，即编码，另一个Decoder进行解码，将低维向量解压到原始图像尺寸。但是AE不是生成式模型，因为他没法生成我们想要的结果，只是对输入样本进行了编码，即encode。那VAE是怎么做到可以生成图片的呢，很简单，将encoder编码的向量想象成一个分布，decoder的时候从这个分布中采样一个样本再decode，由于我们采样的结果是随机变量，我们生成的结果（图片）是不在我们的训练集中的，是新的。VAE比较精妙或tricky的地方是，模型中的采样层，我们是没有办法进行梯度传递的，VAE使用reparameter技巧，使得整个模型可以使用SGD进行训练。损失函数包括两项：重构损失+正则化项，重构损失可以使用交叉熵或平方误差，正则化损失是encoder输出分布和标准正态分布之间的KL散度。

![](https://jaan.io/images/encoder-decoder.png)

![](https://jaan.io/images/reparametrization.png)

2）概率模型视角
![](file:///C:/Users/Administrator/Desktop/QQ%E6%88%AA%E5%9B%BE20171019164549.png)


reference

[1]. Kingma and Welling. “Auto-Encoding Variational Bayes, International Conference on Learning Representations.” ICLR, 2014.

[2]. Rezende, Mohamed and Wierstra. “Stochastic back-propagation and variational inference in deep latent Gaussian models.” ICML, 2014

[3]. https://jaan.io/what-is-variational-autoencoder-vae-tutorial/

[4]. Tutorial on Variational Autoencoders
