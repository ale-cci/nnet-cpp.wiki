# Welcome to the nnet-cpp wiki!

### Set Up:
Try to include the directory
```
#include "nnet-cpp/nnet"
```

### Usages:
Declare a custom neural network:
```
NeuralNetwork network;
network.allocate(NOF_INPUTS, NOF_OUTPUTS, NOF_HIDDEN_LAYERS, 4, 2);
```
Feed forward the input:
``` 
float* output = network.feed_forward(input);
```
Train:
```
network.train(input, expected_output);
```
Loading & save to file: 
```
network.load("filepath.nnet");
network.save("filepath.nnet");
```
**Note:** load works better if the network has been only declared and not allocate