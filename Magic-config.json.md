# Magic in `config.json`

All you need to do to change setup for the programs is in `config.json`. Let's take a look of it.

```json
{
  "RUNNING_COMMAND": "__all__",
  "N_PERSON": "AUTO",
  "PERSONS": [],
  "OUTPUT_DIR": "output",
  "IMAGE_DATA": {
    "SIZE": 224,
    "N_FRAME_TAKEN": 200,
    "DIR": "dataset\\data",
    "RANDOM_FACE_SRC_DATA_DIR": "dataset\\random_data_src"
  },
  "MODEL": {
    "EPOCHS": 5,
    "BATCH_SIZE": 32,
    "VALID_SIZE": 0.2,
    "DIR": "models\\models",
    "LATEST": null
  }
}
```
There are some parameters you can change:

1. [`"RUNNING_COMMAND"`](#1)
1. [`"N_PERSON"`](#2)
1. [`"PERSONS"`](#3)
1. [`"OUTPUT_DIR"`](#4)
1. [`"IMAGE_DATA"`](#5)
1. [`"MODEL"`](#6)

## 1 `"RUNNING_COMMAND"` [array | string]<a class="anchor" id="1"></a>
Step that you wish the program to run it. There are:
   * `"__all__"` [DEFAULT] : Running all steps including `Generate Image Data`, `Makin & Training Model`, and `Live Detection` in single command.
   * `"generate-dataset"` : Step that generate image data only
   * `"train-evaluate-model"` : Step that create, train, and evaluate model for image data.<br>
      :warning: Make sure you've already run the `"generate-dataset"` before this.
   * `"live-detection"` : Step that run the `live detection` based on model already trained before.<br>
      :warning: Make sure you've specify "LATEST" in "MODEL" section by your model name and before running this command.

You can select multiple commands using array, example:
```json
"RUNNING_COMMAND":[
   "train-evaluate-model",
   "live-detection"
]
```

## 2 `"N_PERSON"` [string | int]<a class="anchor" id="2"></a>
number of person you wish to be recognized. with args:
   * `"AUTO"` [DEFAULT] : auto set based on `"PERSONS"` param
   * Number[int] : if the parameter argument set to this type please leave `"PERSONS"` param argument with null array `[]`

## 3 `"PERSONS"` [array]<a class="anchor" id="3"></a>
all person name you wish their face to be recognized. Example:

```json
   "PERSONS": [
      "Hyuto",
      "Hyuto_Friend_1",
      "etc"
   ]
```

## 4 `OUTPUT_DIR` [string]<a class="anchor" id="4"></a>
All output saving directory, including `Images Data` and `Models`.

## 5 `"IMAGE_DATA"` [object]<a class="anchor" id="5"></a>
Image configurations for the collected dataset. With args:
   * `"SIZE"` [int] : size of image data with criterion `"SIZE" x "SIZE"`<br>
      ⚠️ If you get memory error please reduce the default value.
   * `"N_FRAME_TAKEN"` [int] : number of frame taken [number of image data] for single person
   * `"DIR"` [string] : dataset folder directory
   * `"RANDOM_FACE_SRC_DATA_DIR"` : random face image source data directory.<br>
      **Note** : you can add more images contain random face that helps for train the model

## 6 `"MODEL"` [object]<a class="anchor" id="6"></a>
Model configurations, with args:
   * `"EPOCHS"` [int] : [epochs](https://stackoverflow.com/a/37268094/14693215) for training model
   * `"BATCH_SIZE"` [int] : [batch size](https://stats.stackexchange.com/a/153535) in training model.<br>
      ⚠️ If you get memory error from default `bacth_size` which is 32 you can reduce it to 16 or 8.
   * `"VALID_SIZE"` [float] : validation data size for validating the model. Recommended value [0.1 - 0.3]
   * `"DIR"` [string] : directory for the saved models
   * `"LATEST"` [string] : latest trained model name.<br>
      ⚠️ This is auto generated when fitting model. To avoid error please leave this argument value to the sistem