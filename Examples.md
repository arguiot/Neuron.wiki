Here are some examples of different use cases of Neuron.

- TensorFlow transfer learning:
```py
import neuron_ml as n

data = n.load("./dataset/") # loads and formats the data
model = n.train(data) # train the data
n.export(model, [
	"./Model.pb",
	"./Labels.txt"
]) # Exports everything
n.clean(model) # Clean temporary files
```
- TFLite trainer
```py
import neuron_ml as n

data = n.load("./dataset/") # loads and formats the data
model = n.train(data) # train the data

n.export(model, "./Model.tflite", "tflite")
n.clean(model) # Clean temporary files
```
- CoreML Converter (for iOS 12 and below)
```py
import neuron_ml as n

data = n.load("./dataset/") # loads and formats the data
model = n.train(data) # train the data

n.export(model, "./Model.mlmodel", "coreml")
n.clean(model) # Clean temporary files
```
- CoreML trainer (for iOS 12+, requires macOS Mojave 10.14 and Xcode 10)
```py
import neuron_ml as n

data = n.load("./dataset/", "createml") # loads and formats the data
model = n.train(data) # train the data
n.export(model, "./CreateML.mlmodel") # Export everything

n.clean(model) # Clean temporary files
```
- Load and use a TensorFlow model:
```py
import neuron_ml as n

model = n.model([
	"./Model.pb",
	"./Labels.txt"
]) # Load the model
graph = n.graph(model) # Load the graph
labels = n.labels(model) # Load the labels
n.classify(graph, labels, "./dataset/Celery/celery-1.jpg") # Classify an image using the model
```