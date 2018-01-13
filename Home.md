# Welcome to the nnet-cpp wiki!

### Set Up:
After the installation, include the library in your project with:
```
#include "nnet-cpp/nnet"
```

### Usages:
Declare a custom neural network:
```
NeuralNetwork network;
network.allocate(NOF_INPUTS, NOF_OUTPUTS, NOF_HIDDEN_LAYERS, 4, 2);
```
Input should be a vector of **NOF_INPUTS** cells of type **float**.  
You can feed forward the input vector with:
``` 
float* output = network.feed_forward(input);
```
Update the weights with, so when the next input will be feed forwarded, the output result will be closer to the expected output :
```
network.train(input, expected_output);
```
Loading & save the neural network weights to file: 
```
network.load("filepath.nnet");
network.save("filepath.nnet");
```
**Note:** load works better if the network has been only declared and not allocate