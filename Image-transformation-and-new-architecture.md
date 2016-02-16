I'm still working on dropout but in the meantime I've introduced few changes. First of all I've changed the network architecture. I've two affine layers before softmax. The results are very similar but it should give me more possibilities for manipulation and parameters tuning. The architecture look like this right now:
```
* Convolution layer (40 filters, 5x5 filter size)
* ReLU layer
* Max pooling layer (2x2 filter size)
* Convolution layer (100 filters, 5x5 filter size)
* ReLU layer
* Max pooling layer (2x2 filter size)
* Flattening layer (to two dimensions)
* Affine layer (500 units)
* ReLU layer
* Affine layer (500 units)
* ReLU layer
* Affine layer (100 units)
* ReLU layer
* Affine layer (10 units)
* SoftMax layer
```
On lecture we've learned that simple input image transformation (horizontal flip, slight shift, ...) might help while learning image recognition neural net. This way we artificially "produce" new train samples and prevent overfitting. I've implemented shifting image by random number of pixels (between -4 and 4) horizontally and vertically. It works very well, the error rate reduced to ~18.14%. Overfitting seems to be smaller problem too (), but the net still tends to overfit a bit.