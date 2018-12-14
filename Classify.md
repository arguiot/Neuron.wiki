Definition:
```py
def classify(graph, labels, image) # => Dictionary
```

## Inputs
### `graph`
This will be the preloaded graph from [Graph](https://github.com/arguiot/Neuron/wiki/Graph)
### `labels`
This will be the preloaded labels from [Labels](https://github.com/arguiot/Neuron/wiki/Labels)
### `image`
This represents the path of an image. It can be of the following type:
- PNG
- JPG
- BMP
- GIF

## Output
The output is a dictionary that is conformant to the following model:
```py
{
	"labels": [String],
	"top": String,
	"prob": Float, # Probability of the top label
	"results": {
		LABEL: Float, # The label with its probability
		...
	}
}
```