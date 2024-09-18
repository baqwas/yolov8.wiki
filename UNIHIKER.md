# Introduction
YOLOv8 can be invoked from different platforms. There is even an Android app too! For the limited purposes of development exercises, the following two methods are popular:
* Python script
* Command Line Interface (CLI)

The Python script suits our introductory needs in a more flexible manner. Here are the key steps in our introductory assessment of YOLOv8 for object detection:
* Install ultralytics
* Predict using:
  * images and
  * videos
* Use tasks for refined applications:
  * Segment
  * Classify
  * Pose
  * Track
* Train custom models
* Perform advanced search

# Install ultralytics

## Folder Preparations
It is prudent to create a virtual environment with its own sub-folder to develop and run Python scripts. This method insulates the rest of the platform from any detrimental effects ensuing from version conflicts with the packages. The first step in creating this virtual environment is to choose a virtual environment manager:
* venv
* conda
* other

## Create Virtual Environment
For the limited purposes of this exercise, we will rely on:
* conda to create the virtual environment
* pip to install the packages (as recommended by Ultralytics)

### Create a working directory
Change the working directory to the folder under which the yolov8 folder will reside. In this example, it is as follows:

`cd ~/projects`

Then create a directory:

`mkdir yolov8`

### Change working directory

`cd yolov8`

### Create a virtual environment

`conda create -n yolov8 python=3.11`

### Create a virtual environment

`conda activate yolov8`

# Install Package
There are four options to install the YOLOv8 package:
* pip
* conda
* git clone
* Docker

The prerequisite packages are: pytz, py-cpuinfo, mpmath, urllib3, tzdata, typing-extensions, tqdm, sympy, six, pyyaml, pyparsing, psutil, pillow, packaging, numpy, networkx, MarkupSafe, kiwisolver, idna, fsspec, fonttools, filelock, cycler, charset-normalizer, certifi, scipy, requests, python-dateutil, opencv-python, jinja2, contourpy, torch, pandas, matplotlib, ultralytics-thop, torchvision, seaborn

There is no need to install these packages ahead of time, since pip will install these to fulfil the prerequisite requirements.

## Leverate pip
Using pip, or conda, ensures that [prerequisites](https://github.com/ultralytics/ultralytics/blob/main/pyproject.toml) are installed too. Furthermore, ensuring the appropriate matching versions of the prerequisites are installed instead of manually selecting the specific version numbers. Ultralytics provided the string [export] concatenated to the package name for the pip method. Unfortunately, this method resulting in an unusually deep recursive search for matching version numbers, and it was dropped in favor of the following command which is much simpler:

`pip install ultralytics`

## Validate Installation

  python
  import ultralytics
  exit()

# Basic Test
The following script is adapted from the Ultralytics [website](https://docs.ultralytics.com/quickstart/#use-ultralytics-with-cli):

```
   from ultralytics import YOLO

   model = YOLO("yolov8n.yaml")                               # Create a new YOLO model from scratch
   model = YOLO("yolov8n.pt")                                 # Load a pretrained YOLO model (recommended for training)
   results = model.train(data="coco8.yaml", epochs=5)         # Train the model using the 'coco8.yaml' dataset for 5 epochs
   results = model.val()                                      # Evaluate the model's performance on the validation set
   results = model("https://ultralytics.com/images/bus.jpg")  # Perform object detection on an image using the model
   success = model.export(format="onnx")                      # Export the model to ONNX format
```

