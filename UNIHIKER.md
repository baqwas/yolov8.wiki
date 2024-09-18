# Introduction
YOLOv8 can be invoked from different platforms. There is even an Android app too! For the limited purposes of development exercises, the following two methods are popular:
* Python script
* Command Line Interface (CLI)

The Python script suits our introductory needs in a more flexible manner. Here are the key steps in our introductory assessment of YOLOv8 for object detection:
* Install ultralytics
* Predict using images and videos
* Use tasks for refined applications:
  * Segment
  * Classify
  * Pose
  * Track
* Train custom models
* Perform advanced search

# Install ultralytics

#3 Folder Preparations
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

`conda activate myenv`

# Install Package
There are four options to install the YOLOv8 package:
* pip
* conda
* git clone
* Docker

## Leverate pip
Using pip, or conda, ensures that [prerequisites](https://github.com/ultralytics/ultralytics/blob/main/pyproject.toml) are installed too. Furthermore, ensuring the appropriate matching versions of the prerequisites are installed instead of manually selecting the specific version numbers. Ultralytics provided the string [export] concatenated to the package name for the pip method. Unfortunately, this method resulting in an unusually deep recursive search for matching version numbers, and it was dropped in favor of the following command which is much simpler:

`pip install ultralytics`

## Validate Installation

python
import ultralytics
exit()

# Basic Test

