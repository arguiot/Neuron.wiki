Definition:
```py
def model(files, method="tensorflow") # => [Neuron - Model]
```

## Inputs
### `files`
This represents the list of the needed files / exported files of your model.

Example:
```py
files = [
	"./Model.pb",
	"./Labels.txt"
] # Will generally contain 2 files for TensorFlow based models
```

### `method`
The `method` will define which software you'll use to train or convert your model. By defaults, it's `tensorflow`, but it can be one of the following:

- `tensorflow` (for TF Lit, Core ML, and Neuron's classify method)
- `createml` (for modern Apple devices)

Example:
```py
method = "createml"
```
## Outputs (`[Neuron - Model]`)
The `train` function will output Neuron's representation of the trained model. It will be used for other methods such as `export`. It can also be created using `model`