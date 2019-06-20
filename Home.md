# Welcome to the nnet-cpp wiki!

### Install the library:
```
$ git clone https://github.com/ale-cci/nnet-cpp ~/nnet-cpp
$ cd ~/nnet-cpp 
$ sudo make install
```

### Uninstall the library
```
$ cd ~/nnet-cpp
$ sudo make uninstall
```

### Basic Working Example:


```
#include <iostream>
#include <nnet-cpp/nnet>

const int NOF_INPUTS = 2;
const int NOF_OUTPUTS = 1;
const int NOF_SAMPLES = 4;

int main() {
	NeuralNetwork network;
	network.allocate(NOF_INPUTS, NOF_OUTPUTS, 1, 1);


	float training_inputs[NOF_SAMPLES][NOF_INPUTS] = {
		0., 0.,
		1., 0.,
		0., 1.,
		1., 1.
	};

	float training_output[NOF_SAMPLES][NOF_OUTPUTS] = {
		1.,
		1.,
		1.,
		0.
	};


	for (int i=0; i < 1000; ++i)
		network.train(training_inputs[i%NOF_SAMPLES], training_output[i%NOF_SAMPLES]);

}
```

## Index:

### 1. The settings.hpp file

### 2. class NeuralNetwork

  2.1 NeuralNetwork::allocate

  2.2 NeuralNetwork::feed\_forward

  2.3 NeuralNetwork::load

  2.4 NeuralNetwork::save

### 3. class Layer (Docs Working Progress...)

  3.1 Layer::init

  3.2 Layer::feed\_forward

  3.3 Layer::train

  3.4 Layer::save

  3.5 Layer::load

---

## Documentation:

### 2. class NeuralNetwork

##### 2.1 NeuralNetwork::allocate
`void NeuralNetwork::allocate(int inputs, int outputs, int hidden_layers, ...)`

##### 2.2 NeuralNetwork::feed\_forward
`float* NeuralNetwork::feed_forward(float* inputs)`

Params:

- inputs (float\*): array of length NOF\_INPUTS containing the current inputs to feed forward

Returns:

- output (float\*): array of length NOF\_OUTPUTS containing the feed forwarded input

##### 2.3 NeuralNetwork::train
`float NeuralNetwork::train(input, expected_output)`

Updates the network weights

##### 2.4 NeuralNetwork::load
`void NeuralNetwork::load(const char\* filepath)`

Allocates and loads a network previously saved in filepath

##### 2.5 NeuralNetwork::save
`void NeuralNetwork::save(const char\* filepath)`

Saves the network structure and weights values in the given filepath

