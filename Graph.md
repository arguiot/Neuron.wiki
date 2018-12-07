Definition:
```py
def graph(model) # => [TensorFlow - Graph]
```
## Inputs
### `model`
This represent a `[Neuron - Model]` object, that is created using [Model](https://github.com/arguiot/Neuron/wiki/Model) or [Train](https://github.com/arguiot/Neuron/wiki/Train).

## Output: `[TensorFlow - Graph]`
A TensorFlow graph is an object used by Neuron (and moreover TensorFlow) to classify images using the on memory model. Using a separate function to load the graph tends to speed up the classification.