Definition:
```py
def load(dataset, method="tensorflow") # => [Neuron - Data]
```
## Inputs
### `dataset`
The `dataset` input is just the path of your database (created in [Data Processing](https://github.com/arguiot/Neuron/wiki/Data-Processing)). It will be a `String`, and it can be relative from the `pwd` directory (working directory)

Example:
```py
dataset = "./Project/DataBase/"
```
### `method`
The `method` will define which software you'll use to train or convert your model. By defaults, it's `tensorflow`, but it can be one of the following:

- `tensorflow` (for TF Lit, Core ML, and Neuron's classify method)
- `createml` (for modern Apple devices)

Example:
```py
method = "createml"
```

## Output (`[Neuron - Data]`)
The `load` function will output Neuron's representation of loaded data. It will be used for other methods such as `train`