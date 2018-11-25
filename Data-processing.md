Before doing anything using Neuron, you need to create / transform your image database.

# Structure

The way of structuring data is pretty straightforward: you just create a folder 📁 that will act as your database. And you create subfolders for each category of objects you want your classifier to detect. And finally, in each subfolder, you just put your images.

Here is what it should look like:
```
Dataset
├── Aloevera
│   ├── aloevera1.jpg
│   ├── aloevera2.jpg
│   ...
│   └── aloevera150.jpg
├── Ashitaba
│   ├── Ashitaba(1).jpg
│   ├── Ashitaba(2).jpg
│   ...
│   └──  Ashitaba(150).png
├── Celery
│   ├── celery(1).jpg
│   ├── celery(2).jpg
│   ...
│   └── celery(150).jpeg
...
```

## Requirements
- There should be at least 20 images per label for the training set, but more is always better. Also, the number of images for each label should be balanced. For example, we don’t use 20 images for Cheetah and 1000 images for Elephant.
- The images can be in any common format. This includes common formats like JPEG and PNG. The images don’t have to be the same size as each other, nor do they have to be any particular size, although it’s best to use images that are at least `299x299` pixels. **If possible, train with images collected in a way that’s similar to how images will be collected for prediction.**
- You should only provide images with variety. For example, images that show animals from many different angles and in different lighting conditions. A classifier trained on nearly identical images for a given label tends to have poorer performance than one trained on a more diverse image set.
- Make sure that the images don't contain any watermarks, text or something else that could decrease the classifier's performances. (Unless you're trying to build a classifier that detects these watermarks)