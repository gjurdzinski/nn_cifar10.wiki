I'w working on alternative project about RNNs but I've decided to do minimum required for regular project as a backup.

Current best result is 75.08%.

Architecture I'm using:
* Convolution layer (3 input filters, 40 output filters, 5x5 filter size)
* ReLU layer
* Max pooling layer (2x2 filter size)
* Convolution layer (40 input filters, 100 output filters, 5x5 filter size)
* ReLU layer
* Max pooling layer (2x2 filter size)
* Flattening layer (to two dimensions)
* Affine layer (100 * 11 * 11 x 800)
* ReLU layer
* Affine layer (800 x 10)
Weight decay constant: 5e-3

Learning rate: 1e-2 * K / max(K, i) where i is number of iteration

K: 10000

Momentum constant: 0.9

Best result is reached on 54th epoch.

I've prepared my code mostly basing on starter codes for assignments and on codes from lectures (especially from the one about convolutional networks).