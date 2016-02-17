Recently a friend of mine told me about library Lasagne. It's quite useful library that provides a lot of functionalities for neural networks, including implemented layers. Using it I have to worry less about implementation and focus on more important aspects of project.

I've rewritten my network in Lasagne. It's performance it very similar to my previous implementation (~18.61% test error rate). It also seems to be implemented more optimally -- computing one epoch takes it ~30s, whereas my old implementation needed ~45s.

Lasagne has already implemented dropout layer in it so I used it. I've tested with few architectures (where to put dropout) and probabilities. I've got best results for dropout layer with p = 0.2 set after each max pooling and dropout layer with p = 0.5 set after each affine layer.

Since dropout prevents overfitting, I've reduces weight decay constant (I've also experimented with no weight decay and I've got pretty descent results, over 80% correctness on test set).

Unfortunately network using dropout needs more time for learning ("turned off" connection doesn't learn at all). Best result was reached in epoch 494. Luckily network implemented in Lasagne work quite fast so I could wait to get such result.

I've also implemented one more image transformation -- horizontal flip. Although it seems not to change too much.

Altogether, current best result is 14.83% test error rate (wdec_const = 1e-3, epoch 494)