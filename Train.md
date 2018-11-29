Definition:
```py
def train(data, steps=1000) # => [Neuron - Model]
```
## Inputs
### `data`
The `data` object represents the data you've loaded in [Load](https://github.com/arguiot/Neuron/wiki/Load).

Example:
```py
import neuron_ml as n

dataset = "./Project/DataBase/"
data = n.load(dataset)
```
### `steps` (optional)
> Only works for the `tensorflow` method

By defaults, it's set to `1000`. It represents the number of steps the train function will do until the model is trained. It will basically increase the model accuracy if it's set to a higher value such as `4000`. We recommend staying between `250` and `10000`.

Example:
```py
steps = 2000
```
## Outputs (`[Neuron - Model]`)
The `train` function will output Neuron's representation of the trained model. It will be used for other methods such as `export`. It can also be created using `model`