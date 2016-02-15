I'w working on alternative project about RNNs but I've decided to do minimum required for regular project as a backup.

Current best result is 75.08%.

I've prepared code basing on code provided by Mr Chorowski for the lecture about convolutional neural networks and few assignments. Architecture is a result of experiments with various parameters, chosen initially basing on intuition and recommendations. I've also checked, that a bit bigger nets seem to have similar results but they learn more slowly. It tends to be overfitting a bit (at the end of learning it has ~9% train error) so dropout might be a good idea to test.

Architecture I'm using:
```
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
```
Learning parameters:
    * Weight decay constant: 5e-3
    * Learning rate: 1e-2 * K / max(K, i) where i is number of iteration
    * K: 10000
    * Momentum constant: 0.9

Best result is reached on 54th epoch.