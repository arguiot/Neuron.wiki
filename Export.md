Definition:
```py
def export(model, path, method="default")
```
## Inputs
### `model`
This will be the model you've loaded or trained either using [Model](https://github.com/arguiot/Neuron/wiki/Model) or [Train](https://github.com/arguiot/Neuron/wiki/Train/)

### `path`
This represents the list of the exported files of your model. It will depend on your training method:

| Method     | Files                   |
|------------|-------------------------|
| TensorFlow | 2 Files: `.pb` & `.txt` |
| CoreML     | 1 File: `.mlmodel`      |
| TF Lite    | 1 File: `.tflite`       |
| CreateML   | 1 File: `.mlmodel`      |

### `method`
This is where you'll be able to choose TensorFlow's export option: (it only works for `tensorflow` models)
- TensorFlow: `"default"`
- TF Lite: `"tflite"`
- CoreML: `"coreml"`
