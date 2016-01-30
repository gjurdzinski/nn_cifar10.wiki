I'w working on alternative project about RNNs but I've decided to do minimum required for regular project.
Current best result is 75.08%.
Architecture I'm using:
* Convolution layer (3 input filters, 40 output filters, 5x5 filter size)
* ReLU layer
* Max pooling layer (2x2 filter size)
* Convolution layer (40 input filters, 100 output filters, 5x5 filter size)
* ReLU layer
* Max pooling layer (2x2 filter size)
* Flattening layer (to two dimensions)
* Affine layer (100*11*11 x 800)
* ReLU layer
* Affine layer (800 x 10)
Best result is reached on 54th epoch.